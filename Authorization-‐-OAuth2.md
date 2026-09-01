# @kaapi/oauth2-auth-design

`@kaapi/oauth2-auth-design` is a [Kaapi](https://github.com/demingongo/kaapi) integration layer for [`@saurbit/oauth2`](https://saurbit.github.io/website/packages/oauth2/). It adapts Saurbit's OAuth2/OIDC flow builders to work natively with Kaapi-based request model and plugs them into Kaapi's auth scheme system via `app.extend()`.

> **Saurbit docs** (token types, client auth methods, JWKS, key rotation, PKCE, etc.):
> * [`@saurbit/oauth2`](https://saurbit.github.io/website/packages/oauth2/)
> * [`@saurbit/oauth2-jwt`](https://saurbit.github.io/website/packages/oauth2-jwt/)

---

## Installation

```sh
npm install @kaapi/oauth2-auth-design @saurbit/oauth2 @saurbit/oauth2-jwt
```

---

## Supported Flows

| Flow | OAuth2 builder | OIDC builder |
|---|---|---|
| Authorization Code | `KaapiAuthorizationCodeFlowBuilder` | `KaapiOIDCAuthorizationCodeFlowBuilder` |
| Client Credentials | `KaapiClientCredentialsFlowBuilder` | `KaapiOIDCClientCredentialsFlowBuilder` |
| Device Authorization | `KaapiDeviceAuthorizationFlowBuilder` | `KaapiOIDCDeviceAuthorizationFlowBuilder` |
| Multiple OIDC flows | — | `KaapiOIDCMultipleFlows` |

---

## Integration Pattern

Every flow follows the same three steps:

```ts
// 1. Build the flow
const flow = KaapiOIDCClientCredentialsFlowBuilder
  .create()
  .setSecuritySchemeName('client-credentials')
  .clientSecretBasicAuthenticationMethod()
  .getClient(async (tokenRequest) => lookupClient(tokenRequest))
  .generateAccessToken(async (ctx) => signJwt(ctx))
  .tokenVerifier(async (request, { token }) => verifyJwt(token))
  .build();

// 2. Get the AuthDesign
const authDesign = flow.kaapi().toAuthDesign();

// 3. Register with Kaapi
const app = new Kaapi({ port: 3000 });
await app.extend(authDesign);
app.base().auth.default({ strategy: authDesign.getStrategyName(), mode: 'try' });
```

---

## Example: OIDC Authorization Code Flow

```ts
import { Kaapi } from '@kaapi/kaapi';
import { KaapiOIDCAuthorizationCodeFlowBuilder, createClientResolver } from '@kaapi/oauth2-auth-design';

const flow = KaapiOIDCAuthorizationCodeFlowBuilder
  .create({
    parseAuthorizationEndpointData: async (request) => {
      const payload = request.payload as Record<string, string>;
      return { email: payload.email, password: payload.password, consent: payload.consent };
    },
    onJwksRequest: async (_req, h) => {
      return h.response(await jwksAuthority.getJwksEndpointResponse()).code(200);
    },
  })
  .setSecuritySchemeName('oidc-auth-code')
  .setAccessTokenLifetime(3600)
  .clientSecretBasicAuthenticationMethod()
  .noneAuthenticationMethod()
  .setScopes({
    openid: 'User identity',
    profile: 'Basic profile information',
    email: 'Email address',
    offline_access: 'Refresh tokens',
  })
  .getClientForAuthentication(async ({ clientId }) => {
    const client = await db.clients.findById(clientId);
    if (!client) return null;
    return { id: client.id, grants: ['authorization_code', 'refresh_token'], scopes: client.scopes, redirectUris: [] };
  })
  .getUserForAuthentication(async (_ctx, { email, password }) => {
    const user = await db.users.findByCredentials(email, password);
    if (!user) return { type: 'invalid_credentials' };
    return { type: 'authenticated', user: { id: user.id, email: user.email } };
  })
  .generateAuthorizationCode(({ codeChallenge, scope, nonce }, user) => {
    if (user.consentStatus === 'deny') return { type: 'deny' };
    if (user.consentStatus === 'allow') {
      return { type: 'code', value: encode({ sub: user.id, codeChallenge, scope, nonce }) };
    }
    return { type: 'continue' };
  })
  .getClient(createClientResolver({
    authorizationCode: async ({ code, clientSecret, codeVerifier }) => {
      const decoded = decode(code);
      // validate + return client object or null
    },
    refreshToken: async ({ refreshToken }) => {
      // validate + return client object or null
    },
  }))
  .generateAccessToken(async ({ client, accessTokenLifetime, origin }) => {
    const { token: accessToken } = await jwksAuthority.sign({ sub: client.id, exp: Math.floor(Date.now() / 1000) + accessTokenLifetime, iss: origin });
    return { accessToken, refreshToken: 'opaque-refresh-token', idToken: await createIdToken(client) };
  })
  .generateAccessTokenFromRefreshToken(async ({ client, accessTokenLifetime, origin }) => {
    const { token: accessToken } = await jwksAuthority.sign({ sub: client.id, exp: Math.floor(Date.now() / 1000) + accessTokenLifetime, iss: origin });
    return { accessToken };
  })
  .tokenVerifier(async (_request, { token }) => {
    const payload = await jwksAuthority.verify(token);
    if (!payload) return { success: false };
    return { success: true, credentials: { user: { id: payload.sub } } };
  })
  .setDescription('OIDC Authorization Code flow. [More info](https://oauth.net/2/grant-types/authorization-code/)')
  .build();

const app = new Kaapi({ port: 3000, host: 'localhost', docs: { host: { url: 'http://localhost:3000' } } });
await app.extend(flow.kaapi().toAuthDesign());
app.base().auth.default({ strategy: flow.getSecuritySchemeName(), mode: 'try' });
await app.listen();
```

---

## Exported Classes

### Flow Builders

Each Kaapi builder **extends** its `@saurbit/oauth2` counterpart, so all Saurbit builder methods (`getClient`, `generateAccessToken`, `setScopes`, `clientSecretBasicAuthenticationMethod`, etc.) are available alongside the Kaapi-specific ones.

| Class | Extends |
|---|---|
| `KaapiAuthorizationCodeFlowBuilder` | `AuthorizationCodeFlowBuilder` |
| `KaapiOIDCAuthorizationCodeFlowBuilder` | `OIDCAuthorizationCodeFlowBuilder` |
| `KaapiClientCredentialsFlowBuilder` | `ClientCredentialsFlowBuilder` |
| `KaapiOIDCClientCredentialsFlowBuilder` | `OIDCClientCredentialsFlowBuilder` |
| `KaapiDeviceAuthorizationFlowBuilder` | `DeviceAuthorizationFlowBuilder` |
| `KaapiOIDCDeviceAuthorizationFlowBuilder` | `OIDCDeviceAuthorizationFlowBuilder` |

### Flow Classes (returned by `.build()`)

| Class | `.kaapi()` return type |
|---|---|
| `KaapiAuthorizationCodeFlow` | `KaapiAuthorizationCodeMethods` |
| `KaapiOIDCAuthorizationCodeFlow` | `KaapiOIDCAuthorizationCodeMethods` |
| `KaapiClientCredentialsFlow` | `KaapiMethods` |
| `KaapiOIDCClientCredentialsFlow` | `KaapiOIDCMethods` |
| `KaapiDeviceAuthorizationFlow` | `KaapiDeviceAuthorizationMethods` |
| `KaapiOIDCDeviceAuthorizationFlow` | `KaapiOIDCDeviceAuthorizationMethods` |
| `KaapiOIDCMultipleFlows` | `KaapiOIDCMultipleFlowsMethods` |

### Adapter / Doc Classes

| Class | Description |
|---|---|
| `OAuth2AuthDesign` | `AuthDesign` delegate for a single flow; pass to `app.extend()` |
| `OAuth2MultipleFlowsAuthDesign` | `AuthDesign` delegate for aggregated flows |
| `OIDCAuthUtil` | Produces an `openIdConnect` security scheme in OpenAPI output |

### Utilities

| Export | Description |
|---|---|
| `createClientResolver(handlers)` | Creates a `getClient` function dispatching per grant type |
| `resolveClient(tokenRequest, handlers)` | One-shot version of the same |
| `OAuth2TokenRequest` | Union type: auth code / device / refresh token requests |

---

## `.kaapi()` Methods

| Method | Available on |
|---|---|
| `toAuthDesign()` | All flows |
| `authorizeMiddleware(scopes?)` | All flows |
| `token(request)` | All flows |
| `verifyToken(request)` | All flows |
| `getDiscoveryConfiguration(request?)` | OIDC flows only |
| `handleAuthorizationEndpoint(request)` | Auth code & device flows |
| `processAuthorization(request)` | Auth code & device flows |
| `initiateAuthorization(request)` | Auth code flows only |

---

## Testing

Plug any flow into a Kaapi app and test with `server.inject()` — no port binding needed. See [[Testing]].

