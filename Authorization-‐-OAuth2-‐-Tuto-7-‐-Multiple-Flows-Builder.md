# Multiple OIDC Flows

`KaapiOIDCMultipleFlows` aggregates multiple OIDC flows into a single auth design. It registers all strategies, exposes shared OIDC discovery and JWKS endpoints, and handles routing to the correct token endpoint.

---

## When to Use

Use `KaapiOIDCMultipleFlows` when your application needs to support more than one OIDC grant type simultaneously for example, both Authorization Code and Client Credentials.

---

## Constructor

```ts
new KaapiOIDCMultipleFlows(options)
```

| Option | Required | Description |
|---|---|---|
| `flows` | Yes | Array of built flow objects (from `.build()`) |
| `securitySchemeName` | Yes | Name for the aggregated OpenAPI security scheme |
| `discoveryUrl` | No | Path for the OIDC discovery document (default: `/.well-known/openid-configuration`) |
| `jwksEndpoint` | No | Path for the JWKS endpoint (default: `/oauth2/keys`) |
| `tokenEndpoint` | No | Path for the token endpoint (default: `/oauth2/token`) |

---

## Example

```ts
import { Kaapi } from '@kaapi/kaapi';
import {
  KaapiOIDCMultipleFlows,
  KaapiOIDCAuthorizationCodeFlowBuilder,
  KaapiOIDCClientCredentialsFlowBuilder,
  createClientResolver,
} from '@kaapi/oauth2-auth-design';

// Build individual flows (configure each fully before passing)
const authCodeFlow = KaapiOIDCAuthorizationCodeFlowBuilder
  .create({
    parseAuthorizationEndpointData: async (req) => {
      const p = req.payload as Record<string, string>;
      return { email: p.email, password: p.password, consent: p.consent };
    },
    onJwksRequest: async (_req, h) => h.response(await jwksAuthority.getJwksEndpointResponse()).code(200),
  })
  .setSecuritySchemeName('oidc-auth-code')
  .setAccessTokenLifetime(3600)
  .clientSecretBasicAuthenticationMethod()
  .noneAuthenticationMethod()
  .setScopes({ openid: 'User identity', email: 'Email', offline_access: 'Refresh tokens' })
  .getClientForAuthentication(async ({ clientId }) => getClientFromDb(clientId))
  .getUserForAuthentication(async (_ctx, { email, password }) => validateUser(email, password))
  .generateAuthorizationCode(({ codeChallenge, scope, nonce }, user) => {
    if (user.consentStatus === 'allow') return { type: 'code', value: encode({ sub: user.id, codeChallenge, scope, nonce }) };
    if (user.consentStatus === 'deny') return { type: 'deny' };
    return { type: 'continue' };
  })
  .getClient(createClientResolver({
    authorizationCode: async ({ code }) => decodeCodeToClient(code),
    refreshToken: async ({ refreshToken }) => lookupRefreshToken(refreshToken),
  }))
  .generateAccessToken(async ({ client, accessTokenLifetime, origin }) => ({
    accessToken: await signJwt({ sub: client.id, iss: origin, exp: Math.floor(Date.now() / 1000) + accessTokenLifetime }),
    refreshToken: await createRefreshToken(client.id),
  }))
  .generateAccessTokenFromRefreshToken(async ({ client, accessTokenLifetime, origin }) => ({
    accessToken: await signJwt({ sub: client.id, iss: origin, exp: Math.floor(Date.now() / 1000) + accessTokenLifetime }),
  }))
  .tokenVerifier(async (_req, { token }) => {
    const p = await jwksAuthority.verify(token);
    return p ? { isValid: true, credentials: { user: { id: p.sub } } } : { isValid: false };
  })
  .build();

const clientCredsFlow = KaapiOIDCClientCredentialsFlowBuilder
  .create({ onJwksRequest: async (_req, h) => h.response(await jwksAuthority.getJwksEndpointResponse()).code(200) })
  .setSecuritySchemeName('oidc-client-creds')
  .setAccessTokenLifetime(1800)
  .clientSecretBasicAuthenticationMethod()
  .setScopes({ 'read:data': 'Read', 'write:data': 'Write' })
  .getClient(async ({ clientId, clientSecret }) => validateMachineClient(clientId, clientSecret))
  .generateAccessToken(async ({ client, accessTokenLifetime, origin }) => ({
    accessToken: await signJwt({ sub: client.id, iss: origin, exp: Math.floor(Date.now() / 1000) + accessTokenLifetime }),
  }))
  .tokenVerifier(async (_req, { token }) => {
    const p = await jwksAuthority.verify(token);
    return p ? { isValid: true, credentials: { app: { id: p.sub } } } : { isValid: false };
  })
  .build();

// Aggregate into a single auth design
const multiFlow = new KaapiOIDCMultipleFlows({
  flows: [authCodeFlow, clientCredsFlow],
  securitySchemeName: 'oidc',
  discoveryUrl: '/.well-known/openid-configuration',
  jwksEndpoint: '/.well-known/jwks.json',
  tokenEndpoint: '/oauth2/token',
});

const app = new Kaapi({ port: 3000, host: 'localhost', docs: { host: { url: 'http://localhost:3000' } } });

const authDesign = multiFlow.kaapi().toAuthDesign();
await app.extend(authDesign);

// Optionally set default strategies
app.base().auth.default({ strategies: authDesign.getStrategyName(), mode: 'try' });

await app.listen();
```

---

## `.kaapi()` Methods on `KaapiOIDCMultipleFlows`

| Method | Description |
|---|---|
| `toAuthDesign()` | Returns an `OAuth2MultipleFlowsAuthDesign` for `app.extend()` |
| `authorizeMiddleware(scopes?)` | Returns a scheme handler checking any registered strategy |
| `token(request)` | Routes the token request to the appropriate flow |
| `verifyToken(request)` | Verifies the token against all registered flows |
| `getDiscoveryConfiguration(request?)` | Returns the aggregated OIDC discovery document |

---

## OpenAPI / Swagger

`KaapiOIDCMultipleFlows` uses `OIDCAuthUtil` internally to emit an `openIdConnect` security scheme in the OpenAPI output, using `discoveryUrl` as the `openIdConnectUrl`.
