# Core Builder Methods in `@kaapi/oauth2-auth-design`

This page covers the Kaapi-specific builder methods. These methods are available on all Kaapi flow builders alongside all inherited [Saurbit OAuth2 builder methods](https://saurbit.github.io/website/packages/oauth2/).

---

## Supported Builders

| Grant Type | OAuth2 Builder | OIDC Builder |
|---|---|---|
| Authorization Code | `KaapiAuthorizationCodeFlowBuilder` | `KaapiOIDCAuthorizationCodeFlowBuilder` |
| Client Credentials | `KaapiClientCredentialsFlowBuilder` | `KaapiOIDCClientCredentialsFlowBuilder` |
| Device Authorization | `KaapiDeviceAuthorizationFlowBuilder` | `KaapiOIDCDeviceAuthorizationFlowBuilder` |

---

## `create`

Instantiates the builder. Required options vary by flow type.

For OIDC authorization code and device flows, `parseAuthorizationEndpointData` and OIDC endpoint handlers are accepted at creation time.

```ts
import { KaapiOIDCClientCredentialsFlowBuilder } from '@kaapi/oauth2-auth-design';
import { createLogger } from '@kaapi/kaapi';

const builder = KaapiOIDCClientCredentialsFlowBuilder.create({ logger: createLogger() });
```

All Saurbit builder methods (`setSecuritySchemeName`, `setScopes`, `setAccessTokenLifetime`, `getClient`, `generateAccessToken`, client auth methods, token type, etc.) are available � see [Saurbit docs](https://saurbit.github.io/website/packages/oauth2/).

---

## `tokenVerifier`

*Kaapi-specific.* Defines the function that verifies an access token on incoming requests. Receives the typed Kaapi `Request` object.

**Preferred** over the inherited `verifyToken` method from Saurbit.

```ts
.tokenVerifier(async (request, { token }) => {
  const payload = await jwksAuthority.verify(token);
  if (!payload) return { success: false };
  return { success: true, credentials: { user: { id: payload.sub } } };
})
```

The `credentials` returned here become `request.auth.credentials` in route handlers.

---

## `failedAuthorizationAction`

*Kaapi-specific.* Overrides the default response when token verification fails (defaults to `Boom.unauthorized()`).

```ts
.failedAuthorizationAction(async (request, h) => {
  return h.redirect('/login');
})
```

---

## `parseAuthorizationEndpointData`

*Kaapi-specific. Required for Authorization Code and Device Authorization flows.* Extracts the user-submitted payload from the Kaapi `Request` into the structured data the Saurbit flow expects.

Passed as a constructor option on `KaapiOIDCAuthorizationCodeFlowBuilder` and `KaapiOIDCDeviceAuthorizationFlowBuilder`.

```ts
KaapiOIDCAuthorizationCodeFlowBuilder.create({
  parseAuthorizationEndpointData: async (request) => {
    const payload = request.payload as Record<string, string>;
    return { email: payload.email, password: payload.password, consent: payload.consent };
  },
})
```

---

## `loginFormRenderer` / `consentFormRenderer`

*Kaapi-specific. Optional. Authorization Code flows only.* Custom renderers for the login and consent HTML pages. If omitted, defaults are used.

```ts
KaapiOIDCAuthorizationCodeFlowBuilder.create({
  parseAuthorizationEndpointData: async (request) => { /* ... */ },
  loginFormRenderer: async (request, h, { redirectUri, clientId }) => {
    return h.view('oauth2/login', { redirectUri, clientId });
  },
  consentFormRenderer: async (request, h, { clientId, scope }) => {
    return h.view('oauth2/consent', { clientId, scope });
  },
})
```

---

## Lifecycle Hooks

These are passed as constructor options and run at specific points in the request lifecycle.

| Option | Available on | Description |
|---|---|---|
| `onPreHandler` | All flows | Runs before the auth handler |
| `onInitiateAuthorization` | Auth code flows | Runs when the authorization endpoint is first visited |
| `onProcessAuthorization` | Auth code & device flows | Runs when the user submits the authorization form |
| `onJwksRequest` | OIDC flows | Overrides the JWKS endpoint handler |
| `onDiscoveryRequest` | OIDC flows | Overrides the OIDC discovery endpoint handler |

```ts
KaapiOIDCClientCredentialsFlowBuilder.create({
  onPreHandler: async (request, h) => {
    // Runs before token verification
  },
  onJwksRequest: async (request, h) => {
    return h.response(await jwksAuthority.getJwksEndpointResponse()).code(200);
  },
})
```

---

## Device Flow: `setDeviceCodeLifetime` / `setPollingInterval`

*Kaapi-specific. Device Authorization flows only.*

```ts
KaapiOIDCDeviceAuthorizationFlowBuilder.create({ /* ... */ })
  .setDeviceCodeLifetime(600)   // seconds
  .setPollingInterval(5)        // seconds
```

---

## `.build()` and `.kaapi()`

`.build()` returns a flow object. Call `.kaapi()` on it to get the Kaapi adapter methods.

| `.kaapi()` method | Available on |
|---|---|
| `toAuthDesign()` | All flows |
| `authorizeMiddleware(scopes?)` | All flows |
| `token(request)` | All flows |
| `verifyToken(request)` | All flows |
| `getDiscoveryConfiguration(request?)` | OIDC flows |
| `handleAuthorizationEndpoint(request)` | Auth code & device flows |
| `processAuthorization(request)` | Auth code & device flows |
| `initiateAuthorization(request)` | Auth code flows |

```ts
const flow = KaapiOIDCClientCredentialsFlowBuilder.create()./* ... */.build();
const authDesign = flow.kaapi().toAuthDesign();

await app.extend(authDesign);
app.base().auth.default({ strategy: authDesign.getStrategyName(), mode: 'try' });
```
