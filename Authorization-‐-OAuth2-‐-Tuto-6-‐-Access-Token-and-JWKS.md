# Access Tokens and JWKS

Access tokens are issued and verified by your application. `@kaapi/oauth2-auth-design` integrates with [`@saurbit/oauth2-jwt`](https://saurbit.github.io/website/packages/oauth2-jwt/) to provide JWT utilities and JWKS key management.

> For the full JWT and JWKS API (key stores, key rotation, DPoP, etc.), refer to [Saurbit OAuth2-JWT docs](https://saurbit.github.io/website/packages/oauth2-jwt/).

---

## Token Verification

Use `tokenVerifier` (Kaapi-specific) to define how incoming bearer tokens are verified on protected routes.

```ts
.tokenVerifier(async (request, { token }) => {
  // token is the raw bearer token string extracted from the Authorization header

  const payload = await jwksAuthority.verify(token);
  if (!payload) return { success: false };

  return {
    success: true,
    credentials: {
      user: { id: payload.sub, email: payload.email },
    },
  };
})
```

The `credentials` object is available as `request.auth.credentials` in your route handlers.

---

## Signing JWTs

Use any JWT library or `@saurbit/oauth2-jwt` to sign tokens in your `generateAccessToken` handler.

```ts
import { JwksAuthority } from '@saurbit/oauth2-jwt';

const jwksAuthority = new JwksAuthority({
  keyStore: createInMemoryKeyStore(),  // from @saurbit/oauth2-jwt
  algorithms: ['RS256'],
});

// In your flow builder:
.generateAccessToken(async ({ client, accessTokenLifetime, origin }) => {
  const { token: accessToken } = await jwksAuthority.sign({
    sub: client.id,
    iss: origin,
    exp: Math.floor(Date.now() / 1000) + accessTokenLifetime,
  });
  return { accessToken };
})
```

---

## JWKS Endpoint

For OIDC flows, expose the public keys via the `onJwksRequest` hook passed at construction. If omitted, the flow uses its own default JWKS endpoint from Saurbit.

```ts
KaapiOIDCClientCredentialsFlowBuilder.create({
  onJwksRequest: async (request, h) => {
    const jwks = await jwksAuthority.getJwksEndpointResponse();
    return h.response(jwks).code(200);
  },
})
```

---

## OIDC Discovery

For OIDC flows, the discovery document is available from `.kaapi().getDiscoveryConfiguration(request?)`. Pass `onDiscoveryRequest` at construction to customize the endpoint, or call the method from a custom route.

```ts
KaapiOIDCClientCredentialsFlowBuilder.create({
  onDiscoveryRequest: async (request, h, discoveryConfig) => {
    return h.response(discoveryConfig).code(200);
  },
})
```

---

## Key Stores and Key Rotation

Key stores and rotation are managed by `@saurbit/oauth2-jwt`. See [Saurbit OAuth2-JWT docs](https://saurbit.github.io/website/packages/oauth2-jwt/) for:

- `createInMemoryKeyStore()` - in-memory key store (dev/test only)
- `JwksKeyStore` interface - implement for custom persistence (Redis, database, vault)
- Key rotation intervals and timestamp stores
- Public key TTL and expiry
