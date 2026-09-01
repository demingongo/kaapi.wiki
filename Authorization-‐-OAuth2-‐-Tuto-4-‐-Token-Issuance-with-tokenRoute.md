# Token Issuance

This page explains how tokens are issued in `@kaapi/oauth2-auth-design`. Token issuance is handled by methods inherited from [`@saurbit/oauth2`](https://saurbit.github.io/website/packages/oauth2/).

---

## `generateAccessToken`

Called after a valid token request is received. You must return an object containing `accessToken` and optionally `refreshToken` and `idToken` (for OIDC flows).

```ts
.generateAccessToken(async ({ client, accessTokenLifetime, origin, scope }) => {
  // Sign a JWT using your preferred key store / JWKS library
  const { token: accessToken } = await jwksAuthority.sign({
    sub: client.id,
    scope: scope?.join(' '),
    exp: Math.floor(Date.now() / 1000) + accessTokenLifetime,
    iss: origin,
  });

  // Persist a refresh token if needed
  const refreshToken = await db.sessions.create({ clientId: client.id, scope });

  return { accessToken, refreshToken };
})
```

For OIDC flows, you can also return an `idToken`:

```ts
.generateAccessToken(async ({ client, accessTokenLifetime, origin }) => {
  const { token: accessToken } = await jwksAuthority.sign({ sub: client.id, iss: origin, exp: Math.floor(Date.now() / 1000) + accessTokenLifetime });
  const idToken = await createIdToken({ sub: client.id, email: client.email });
  return { accessToken, idToken };
})
```

> For the full list of parameters available in the `generateAccessToken` callback (including `codeVerifier`, `nonce`, `dpopProof`, etc.), refer to the [Saurbit OAuth2 docs](https://saurbit.github.io/website/packages/oauth2/).

---

## `generateAccessTokenFromRefreshToken`

Called when a client sends a refresh token grant. Return a new access token.

```ts
.generateAccessTokenFromRefreshToken(async ({ client, accessTokenLifetime, origin }) => {
  const { token: accessToken } = await jwksAuthority.sign({
    sub: client.id,
    exp: Math.floor(Date.now() / 1000) + accessTokenLifetime,
    iss: origin,
  });
  return { accessToken };
})
```

---

## Token Endpoint

The token endpoint is automatically registered by the auth design. Its path defaults to `/oauth2/token` and can be customized via Saurbit builder methods. The `.kaapi().token(request)` method can also be used to handle token requests from a custom route.

---

## Token Types

Token types (Bearer, DPoP) are configured via Saurbit builder methods. See the [Saurbit OAuth2 docs - Token Types](https://saurbit.github.io/website/packages/oauth2/).

---

## `setAccessTokenLifetime`

Sets the default lifetime (in seconds) for issued access tokens. Available from Saurbit.

```ts
.setAccessTokenLifetime(3600) // 1 hour
```

This value is passed as `accessTokenLifetime` in the `generateAccessToken` callback.
