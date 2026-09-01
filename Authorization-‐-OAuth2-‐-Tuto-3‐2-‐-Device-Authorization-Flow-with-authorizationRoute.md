# Device Authorization Flow

This guide shows how to implement the Device Authorization flow using `KaapiOIDCDeviceAuthorizationFlowBuilder`.

The builder extends Saurbit's `OIDCDeviceAuthorizationFlowBuilder`. All Saurbit methods are available → see the [Saurbit OAuth2 docs](https://saurbit.github.io/website/packages/oauth2/).

---

## Constructor Options

`KaapiOIDCDeviceAuthorizationFlowBuilder.create(options)` accepts:

| Option | Required | Description |
|---|---|---|
| `parseAuthorizationEndpointData` | Yes | Extracts form data from a Kaapi request |
| `loginFormRenderer` | No | Custom renderer for the device login page |
| `onJwksRequest` | No | Handler for the JWKS endpoint |
| `onDiscoveryRequest` | No | Handler for the OIDC discovery endpoint |
| `onPreHandler` | No | Lifecycle hook before auth |
| `onProcessAuthorization` | No | Lifecycle hook on form submission |
| `logger` | No | `ILogger` instance |

---

## Kaapi-Specific Methods

### `setDeviceCodeLifetime(seconds)`

Sets the lifetime of the device code in seconds.

```ts
.setDeviceCodeLifetime(600) // 10 minutes
```

### `setPollingInterval(seconds)`

Sets the interval at which the client should poll the token endpoint.

```ts
.setPollingInterval(5) // 5 seconds
```

### `tokenVerifier`

See [[Authorization-‐-OAuth2-‐-Tuto-2-‐-Core-Builder-Methods#tokenVerifier]].

---

## Example

```ts
import { Kaapi } from '@kaapi/kaapi';
import { KaapiOIDCDeviceAuthorizationFlowBuilder } from '@kaapi/oauth2-auth-design';

const flow = KaapiOIDCDeviceAuthorizationFlowBuilder
  .create({
    parseAuthorizationEndpointData: async (request) => {
      const payload = request.payload as Record<string, string>;
      return {
        userCode: payload.user_code,
        consent: payload.consent,
      };
    },
    onJwksRequest: async (_req, h) => {
      return h.response(await jwksAuthority.getJwksEndpointResponse()).code(200);
    },
  })
  .setSecuritySchemeName('oidc-device')
  .setDeviceCodeLifetime(600)
  .setPollingInterval(5)
  .clientSecretBasicAuthenticationMethod()
  .noneAuthenticationMethod()
  .setScopes({ openid: 'User identity', email: 'Email address' })
  .getClientForAuthentication(async ({ clientId }) => {
    const client = await db.clients.findById(clientId);
    if (!client) return null;
    return { id: client.id, grants: ['urn:ietf:params:oauth:grant-type:device_code'], scopes: client.scopes, redirectUris: [] };
  })
  .getUserForAuthentication(async (_ctx, { userCode, consent }) => {
    const session = await deviceSessions.findByUserCode(userCode);
    if (!session) return { type: 'invalid_credentials' };
    if (consent === 'deny') return { type: 'invalid_credentials' };
    return { type: 'authenticated', user: { id: session.userId } };
  })
  .generateAuthorizationCode((_ctx, user) => {
    if (user.consentStatus === 'allow') {
      return { type: 'code', value: encode({ sub: user.id }) };
    }
    return { type: 'continue' };
  })
  .getClient(async (tokenRequest) => {
    const { deviceCode } = tokenRequest as { deviceCode: string };
    const session = await deviceSessions.findByDeviceCode(deviceCode);
    if (!session) return null;
    return { id: session.clientId, grants: ['urn:ietf:params:oauth:grant-type:device_code'], scopes: session.scopes };
  })
  .generateAccessToken(async ({ client, accessTokenLifetime, origin }) => {
    const { token: accessToken } = await jwksAuthority.sign({
      sub: client.id,
      exp: Math.floor(Date.now() / 1000) + accessTokenLifetime,
      iss: origin,
    });
    return { accessToken };
  })
  .tokenVerifier(async (_request, { token }) => {
    const payload = await jwksAuthority.verify(token);
    if (!payload) return { success: false };
    return { success: true, credentials: { user: { id: payload.sub } } };
  })
  .build();

const app = new Kaapi({ port: 3000, host: 'localhost' });
const authDesign = flow.kaapi().toAuthDesign();
await app.extend(authDesign);
app.base().auth.default({ strategy: authDesign.getStrategyName(), mode: 'try' });
await app.listen();
```
