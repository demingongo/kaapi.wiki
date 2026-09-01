# Authorization Code Flow

This guide shows how to implement the Authorization Code flow using `KaapiOIDCAuthorizationCodeFlowBuilder`.

The builder extends Saurbit's `OIDCAuthorizationCodeFlowBuilder`. All Saurbit methods (`getClientForAuthentication`, `getUserForAuthentication`, `generateAuthorizationCode`, `getClient`, `generateAccessToken`, `generateAccessTokenFromRefreshToken`, `setAccessTokenLifetime`, `setScopes`, etc.) are available → see the [Saurbit OAuth2 docs](https://saurbit.github.io/website/packages/oauth2/).

> This page documents the **Kaapi-specific integration**. For the full list of flow builder methods, refer to Saurbit docs.

---

## Constructor Options

`KaapiOIDCAuthorizationCodeFlowBuilder.create(options)` accepts:

| Option | Required | Description |
|---|---|---|
| `parseAuthorizationEndpointData` | Yes | Extracts form data from a Kaapi request into the shape the flow expects |
| `loginFormRenderer` | No | Custom renderer for the login page |
| `consentFormRenderer` | No | Custom renderer for the consent page |
| `onJwksRequest` | No | Handler for the JWKS endpoint |
| `onDiscoveryRequest` | No | Handler for the OIDC discovery endpoint |
| `onPreHandler` | No | Lifecycle hook: runs before the auth handler |
| `onInitiateAuthorization` | No | Lifecycle hook: runs when the authorization endpoint is first visited |
| `onProcessAuthorization` | No | Lifecycle hook: runs when the user submits the form |
| `logger` | No | `ILogger` instance |

---

## Full Example

```ts
import { Kaapi } from '@kaapi/kaapi';
import {
  KaapiOIDCAuthorizationCodeFlowBuilder,
  createClientResolver,
} from '@kaapi/oauth2-auth-design';

const flow = KaapiOIDCAuthorizationCodeFlowBuilder
  .create({
    parseAuthorizationEndpointData: async (request) => {
      const payload = request.payload as Record<string, string>;
      return {
        email: payload.email,
        password: payload.password,
        consent: payload.consent, // 'allow' | 'deny' | undefined
      };
    },
    onJwksRequest: async (_req, h) => {
      return h.response(await jwksAuthority.getJwksEndpointResponse()).code(200);
    },
    onDiscoveryRequest: async (_req, h, discoveryConfig) => {
      return h.response(discoveryConfig).code(200);
    },
  })
  .setSecuritySchemeName('oidc-auth-code')
  .setAccessTokenLifetime(3600)
  .clientSecretBasicAuthenticationMethod()
  .noneAuthenticationMethod()
  .setScopes({
    openid: 'User identity',
    profile: 'Basic profile info',
    email: 'Email address',
    offline_access: 'Issue refresh tokens',
  })

  // Validate client and look it up for the authorization endpoint
  .getClientForAuthentication(async ({ clientId, redirectUri }) => {
    const client = await db.clients.findById(clientId);
    if (!client) return null;
    return {
      id: client.id,
      grants: ['authorization_code', 'refresh_token'],
      scopes: client.scopes,
      redirectUris: client.redirectUris,
    };
  })

  // Validate user credentials
  .getUserForAuthentication(async (_ctx, { email, password }) => {
    const user = await db.users.findByCredentials(email, password);
    if (!user) return { type: 'invalid_credentials' };
    return { type: 'authenticated', user: { id: user.id, email: user.email } };
  })

  // Decide whether to issue a code, ask for consent, or deny
  .generateAuthorizationCode(({ codeChallenge, scope, nonce }, user) => {
    if (user.consentStatus === 'deny') return { type: 'deny' };
    if (user.consentStatus === 'allow') {
      const code = encode({ sub: user.id, codeChallenge, scope, nonce });
      return { type: 'code', value: code };
    }
    return { type: 'continue' }; // show consent form
  })

  // Exchange code or refresh token for a client object
  .getClient(createClientResolver({
    authorizationCode: async ({ code, clientSecret, codeVerifier }) => {
      const decoded = decode(code);
      if (!decoded) return null;
      return { id: decoded.sub, grants: ['authorization_code', 'refresh_token'], scopes: decoded.scope };
    },
    refreshToken: async ({ refreshToken }) => {
      const session = await db.sessions.findByRefreshToken(refreshToken);
      if (!session) return null;
      return { id: session.clientId, grants: ['refresh_token'], scopes: session.scopes };
    },
  }))

  // Issue the access token (and optionally refresh token + id token)
  .generateAccessToken(async ({ client, accessTokenLifetime, origin }) => {
    const { token: accessToken } = await jwksAuthority.sign({
      sub: client.id,
      exp: Math.floor(Date.now() / 1000) + accessTokenLifetime,
      iss: origin,
    });
    const refreshToken = await db.sessions.create(client.id);
    const idToken = await createIdToken(client);
    return { accessToken, refreshToken, idToken };
  })

  // Renew access token from a refresh token
  .generateAccessTokenFromRefreshToken(async ({ client, accessTokenLifetime, origin }) => {
    const { token: accessToken } = await jwksAuthority.sign({
      sub: client.id,
      exp: Math.floor(Date.now() / 1000) + accessTokenLifetime,
      iss: origin,
    });
    return { accessToken };
  })

  // Verify bearer token on incoming authenticated requests
  .tokenVerifier(async (_request, { token }) => {
    const payload = await jwksAuthority.verify(token);
    if (!payload) return { success: false };
    return { success: true, credentials: { user: { id: payload.sub } } };
  })

  .setDescription('OIDC Authorization Code flow')
  .build();

const app = new Kaapi({
  port: 3000,
  host: 'localhost',
  docs: { host: { url: 'http://localhost:3000' } },
});

const authDesign = flow.kaapi().toAuthDesign();
await app.extend(authDesign);
app.base().auth.default({ strategy: authDesign.getStrategyName(), mode: 'try' });

await app.listen();
```

---

## `getDiscoveryConfiguration`

For OIDC flows, `.kaapi().getDiscoveryConfiguration(request?)` returns the discovery document. Use it in a custom route if you do not pass `onDiscoveryRequest` at construction.

```ts
app.base().route({
  method: 'GET',
  path: '/.well-known/openid-configuration',
  options: { auth: false },
  handler: async (request, h) => {
    const config = await flow.kaapi().getDiscoveryConfiguration(request);
    return h.response(config).code(200);
  },
});
```

---

## Using Custom Form Renderers

```ts
KaapiOIDCAuthorizationCodeFlowBuilder.create({
  parseAuthorizationEndpointData: async (request) => { /* ... */ },
  loginFormRenderer: async (request, h, { redirectUri, clientId, usernameField, passwordField }) => {
    return h.view('login', { redirectUri, clientId });
  },
  consentFormRenderer: async (request, h, { clientId, scope, redirectUri }) => {
    return h.view('consent', { clientId, scope });
  },
})
```
