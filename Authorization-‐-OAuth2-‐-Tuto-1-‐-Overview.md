# Getting Started with `@kaapi/oauth2-auth-design`

`@kaapi/oauth2-auth-design` integrates [`@saurbit/oauth2`](https://saurbit.github.io/website/packages/oauth2/) with Kaapi. Each flow is built with a Kaapi builder that extends the corresponding Saurbit builder, so all Saurbit configuration methods are available alongside Kaapi-specific ones.

> For everything about token types, client auth methods, PKCE, JWKS, and token generation handlers, refer to the [Saurbit OAuth2 docs](https://saurbit.github.io/website/packages/oauth2/) and [Saurbit OAuth2-JWT docs](https://saurbit.github.io/website/packages/oauth2-jwt/).

---

## Supported Flows

| Flow | OAuth2 builder | OIDC builder |
|---|---|---|
| Authorization Code | `KaapiAuthorizationCodeFlowBuilder` | `KaapiOIDCAuthorizationCodeFlowBuilder` |
| Client Credentials | `KaapiClientCredentialsFlowBuilder` | `KaapiOIDCClientCredentialsFlowBuilder` |
| Device Authorization | `KaapiDeviceAuthorizationFlowBuilder` | `KaapiOIDCDeviceAuthorizationFlowBuilder` |
| Multiple OIDC flows | � | `KaapiOIDCMultipleFlows` |

---

## Basic Usage

Build any flow, wrap it in an auth design, and register it with `app.extend()`.

```ts
import { Kaapi } from '@kaapi/kaapi';
import { KaapiClientCredentialsFlowBuilder } from '@kaapi/oauth2-auth-design';

const flow = KaapiClientCredentialsFlowBuilder
  .create()
  .setSecuritySchemeName('client-credentials')
  .clientSecretBasicAuthenticationMethod()
  .getClient(async (tokenRequest) => {
    // return client or null
  })
  .generateAccessToken(async ({ client, accessTokenLifetime }) => {
    // return { accessToken, ... }
  })
  .tokenVerifier(async (request, { token }) => {
    // return { success: true, credentials: { ... } }
  })
  .build();

const app = new Kaapi({ port: 3000, host: 'localhost' });

const authDesign = flow.kaapi().toAuthDesign();
await app.extend(authDesign);

app.base().auth.default({ strategy: authDesign.getStrategyName(), mode: 'try' });

await app.listen();
```

---

## Using Multiple Flows

For apps that need multiple OAuth2/OIDC flows, use `KaapiOIDCMultipleFlows`. It aggregates flows and exposes shared OIDC discovery and JWKS endpoints.

```ts
import { KaapiOIDCMultipleFlows, KaapiOIDCAuthorizationCodeFlowBuilder, KaapiOIDCClientCredentialsFlowBuilder } from '@kaapi/oauth2-auth-design';

const authCodeFlow = KaapiOIDCAuthorizationCodeFlowBuilder.create({ /* required options */ })./* ... */.build();
const clientCredsFlow = KaapiOIDCClientCredentialsFlowBuilder.create()./* ... */.build();

const multiFlow = new KaapiOIDCMultipleFlows({
  flows: [authCodeFlow, clientCredsFlow],
  discoveryUrl: '/.well-known/openid-configuration',
  securitySchemeName: 'oidc',
  jwksEndpoint: '/.well-known/jwks.json',
  tokenEndpoint: '/oauth2/token',
});

const authDesign = multiFlow.kaapi().toAuthDesign();
await app.extend(authDesign);
```

---

## Tutorial Pages

| Topic | Link |
|---|---|
| Kaapi-specific builder methods | [[Authorization---OAuth2---Tuto-2---Core-Builder-Methods]] |
| Authorization Code flow | [[Authorization---OAuth2---Tuto-3-1---Authorization-Code-Flow-with-authorizationRoute]] |
| Device Authorization flow | [[Authorization---OAuth2---Tuto-3-2---Device-Authorization-Flow-with-authorizationRoute]] |
| Token issuance | [[Authorization---OAuth2---Tuto-4---Token-Issuance-with-tokenRoute]] |
| Token refresh | [[Authorization---OAuth2---Tuto-5---Token-Refresh-Flow-with-refreshTokenRoute]] |
| Access tokens and JWKS | [[Authorization---OAuth2---Tuto-6---Access-Token-and-JWKS]] |
| Multiple flows | [[Authorization---OAuth2---Tuto-7---Multiple-Flows-Builder]] |
