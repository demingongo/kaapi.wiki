# Token Refresh Flow

The refresh token flow allows clients to obtain a new access token without requiring the user to re-authenticate.

Refresh token handling is part of [`@saurbit/oauth2`](https://saurbit.github.io/website/packages/oauth2/). In `@kaapi/oauth2-auth-design`, you configure it using the inherited Saurbit builder methods.

---

## `generateAccessTokenFromRefreshToken`

Define how a new access token is generated when a client sends a refresh token grant.

```ts
.generateAccessTokenFromRefreshToken(async ({ client, accessTokenLifetime, origin, scope }) => {
  // Validate / lookup the client here if needed (via getClient for refreshToken grant)

  const { token: accessToken } = await jwksAuthority.sign({
    sub: client.id,
    scope: scope?.join(' '),
    exp: Math.floor(Date.now() / 1000) + accessTokenLifetime,
    iss: origin,
  });

  return { accessToken };
})
```

---

## `getClient` with Refresh Token Grant

`getClient` (from Saurbit) is called for each token request, including refresh token requests. Use `createClientResolver` to dispatch per grant type:

```ts
import { createClientResolver } from '@kaapi/oauth2-auth-design';

.getClient(createClientResolver({
  authorizationCode: async ({ code, codeVerifier }) => {
    // Exchange authorization code for client
  },
  refreshToken: async ({ refreshToken }) => {
    // Validate the refresh token and return the associated client
    const session = await db.sessions.findByRefreshToken(refreshToken);
    if (!session || session.isExpired()) return null;
    return { id: session.clientId, grants: ['authorization_code', 'refresh_token'], scopes: session.scopes };
  },
  clientCredentials: async ({ clientId, clientSecret }) => {
    // Client credentials grant
  },
}))
```

> For the full parameter list, refer to [Saurbit OAuth2 docs](https://saurbit.github.io/website/packages/oauth2/).

---

## Full Flow: Authorization Code + Refresh

```ts
import { KaapiOIDCAuthorizationCodeFlowBuilder, createClientResolver } from '@kaapi/oauth2-auth-design';

const flow = KaapiOIDCAuthorizationCodeFlowBuilder
  .create({ parseAuthorizationEndpointData: async (req) => ({ /* ... */ }) })
  .setScopes({ openid: 'User identity', offline_access: 'Refresh tokens' })
  .getClientForAuthentication(async ({ clientId }) => {
    const c = await db.clients.findById(clientId);
    return c ? { id: c.id, grants: ['authorization_code', 'refresh_token'], scopes: c.scopes, redirectUris: c.redirectUris } : null;
  })
  .getUserForAuthentication(async (_ctx, { email, password }) => {
    const u = await db.users.findByCredentials(email, password);
    return u ? { type: 'authenticated', user: { id: u.id } } : { type: 'invalid_credentials' };
  })
  .generateAuthorizationCode(({ codeChallenge, scope, nonce }, user) => {
    if (user.consentStatus === 'allow') return { type: 'code', value: encode({ sub: user.id, codeChallenge, scope, nonce }) };
    if (user.consentStatus === 'deny') return { type: 'deny' };
    return { type: 'continue' };
  })
  .getClient(createClientResolver({
    authorizationCode: async ({ code, codeVerifier }) => {
      const d = decode(code);
      return d ? { id: d.sub, grants: ['authorization_code', 'refresh_token'], scopes: d.scope } : null;
    },
    refreshToken: async ({ refreshToken }) => {
      const s = await db.sessions.findByRefreshToken(refreshToken);
      return s ? { id: s.clientId, grants: ['refresh_token'], scopes: s.scopes } : null;
    },
  }))
  .generateAccessToken(async ({ client, accessTokenLifetime, origin }) => {
    const { token: accessToken } = await jwksAuthority.sign({ sub: client.id, iss: origin, exp: Math.floor(Date.now() / 1000) + accessTokenLifetime });
    const refreshToken = await db.sessions.create(client.id);
    return { accessToken, refreshToken };
  })
  .generateAccessTokenFromRefreshToken(async ({ client, accessTokenLifetime, origin }) => {
    const { token: accessToken } = await jwksAuthority.sign({ sub: client.id, iss: origin, exp: Math.floor(Date.now() / 1000) + accessTokenLifetime });
    return { accessToken };
  })
  .tokenVerifier(async (_req, { token }) => {
    const p = await jwksAuthority.verify(token);
    return p ? { success: true, credentials: { user: { id: p.sub } } } : { success: false };
  })
  .build();
```
