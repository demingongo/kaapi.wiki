# Core Builder Methods in `@kaapi/oauth2-auth-design`

This section introduces the core methods shared across all builders in `@kaapi/oauth2-auth-design`. These methods are the foundation for defining, customizing, and composing OAuth2 and OIDC authentication flows.

### 🔧 Supported Builders

The architecture currently supports the following grant types and their corresponding builders:

- **Authorization Code**: `OAuth2AuthorizationCodeBuilder`, `OIDCAuthorizationCodeBuilder`
- **Client Credentials**: `OAuth2ClientCredentialsBuilder`, `OIDCClientCredentialsBuilder`
- **Device Authorization**: `OAuth2DeviceAuthorizationBuilder`, `OIDCDeviceAuthorizationBuilder`

---

## `create`

Every builder is instantiated using the static `create` method. It accepts an options object, including a `logger`, the only option that can only be set at creation time.

The logger must implement the `ILogger` interface from `@kaapi/kaapi`.

```ts
import { createLogger } from '@kaapi/kaapi';
import { OAuth2AuthorizationCodeBuilder } from '@kaapi/oauth2-auth-design';

const logger = createLogger();

const builder = OAuth2AuthorizationCodeBuilder.create({ logger });
```

---

## `strategyName`

Defines the name of the strategy. If omitted, a default name is automatically assigned based on the builder type.

```ts
const authDesign = OAuth2AuthorizationCodeBuilder
  .create()
  .strategyName('oauth2-auth-code')
  .build();

console.log(authDesign.getStrategyName()); // oauth2-auth-code
```

### Default Strategy Names

| Builder                          | Default Name               |
|----------------------------------|----------------------------|
| `OAuth2AuthorizationCodeBuilder` | `oauth2-authorization-code` |
| `OIDCAuthorizationCodeBuilder`   | `oauth2-authorization-code` |
| `OAuth2ClientCredentialsBuilder` | `oauth2-client-credentials` |
| `OIDCClientCredentialsBuilder`   | `oauth2-client-credentials` |
| `OAuth2DeviceAuthorizationBuilder` | `oauth2-device-authorization` |
| `OIDCDeviceAuthorizationBuilder`   | `oauth2-device-authorization` |

---

## `setDescription`

Sets a description for the strategy for documentation purposes.

```ts
OAuth2ClientCredentialsBuilder
  .create()
  .setDescription('Client credentials grant flow');
```

---

## `setScopes`

Defines the available scopes and their descriptions for documentation purposes.

```ts
OAuth2ClientCredentialsBuilder.create().setScopes({
  'read:data': 'Allows the client to retrieve or query data from the service.',
  'write:data': 'Allows the client to create or update data in the service.'
});
```

---

## `addClientAuthenticationMethod`

Adds one or more client authentication methods to the strategy. These are used to validate incoming token requests.

### Supported Methods

- `ClientSecretPost`
- `ClientSecretBasic`
- `ClientSecretJwt`
- `PrivateKeyJwt`
- `NoneAuthMethod`

```ts
.addClientAuthenticationMethod(new ClientSecretBasic())
.addClientAuthenticationMethod(new ClientSecretPost())
.addClientAuthenticationMethod(new NoneAuthMethod())
```

---

### `ClientSecretJwt`

Authenticates clients using a JWT signed with a shared secret.

#### Supported Algorithms

- `HS256` (default)
- `HS384`
- `HS512`

#### Example

```ts
import { ClientSecretJwt } from '@kaapi/oauth2-auth-design';

const clientAuthMethod = new ClientSecretJwt()
  .addAlgorithm(ClientSecretJwt.algo.HS256)
  .addAlgorithm(ClientSecretJwt.algo.HS384)
  .addAlgorithm(ClientSecretJwt.algo.HS512)
  .getClientSecret(async (clientId, decoded, clientAssertion) => {
    return 'super-secret-value';
  });
```

---

### `PrivateKeyJwt`

Authenticates clients using a JWT signed with a private key.

#### Supported Algorithms

- RSA: `RS256`, `RS384`, `RS512`
- RSA-PSS: `PS256`, `PS384`, `PS512`
- EC: `ES256`, `ES384`, `ES512`
- EdDSA: `Ed25519`

#### Example

```ts
import { PrivateKeyJwt } from '@kaapi/oauth2-auth-design';

const clientAuthMethod = new PrivateKeyJwt()
  .addAlgorithm(PrivateKeyJwt.algo.RS256)
  .addAlgorithm(PrivateKeyJwt.algo.PS256)
  .addAlgorithm(PrivateKeyJwt.algo.ES256)
  .getPublicKeyForClient(async (clientId, decoded, clientAssertion) => {
    return {
      kty: 'RSA',
      kid: 'client-key-1',
      use: 'sig',
      alg: 'RS256',
      n: '...',
      e: '...'
    };
  });
```

---

## `setTokenType`

Defines the type of access token to issue. Two types are supported:

- `BearerToken` – Default; requires no additional proof.
- `DPoPToken` – Requires cryptographic proof with each use.

```ts
.setTokenType(new BearerToken())
```

---

### `DPoPToken`

A proof-of-possession token that mitigates token replay attacks.

#### Example with TTL and Replay Detection

```ts
import { DPoPToken, createInMemoryReplayStore } from '@kaapi/oauth2-auth-design';

const tokenType = new DPoPToken()
  .setTTL(300)
  .setReplayDetector(createInMemoryReplayStore());
```

#### Example with Custom Validation

```ts
const tokenType = new DPoPToken()
  .validateTokenRequest(async (req, ttl) => {
    return {
      isValid: false,
      message: 'Invalid DPoP token'
    };
  });
```

---

## `jwksRoute`

Customizes the JWKS endpoint. You can change the path and/or provide a custom handler.

```ts
.jwksRoute(route => route
  .setPath('/.well-known/jwks.json')
  .validate((params, request, h) => {
    return params.jwks;
  })
)
```

Default path: `/oauth2/keys`

---

## `tokenRoute`

Defines the token endpoint behavior, including path and token generation logic.

```ts
import { OAuth2ErrorCode, OAuth2TokenResponse } from '@kaapi/oauth2-auth-design';

.tokenRoute(route => route
  .setPath('/oauth2/token')
  .generateToken(async (params, request) => {
    if (!params.clientSecret) {
      return {
        error: OAuth2ErrorCode.INVALID_REQUEST,
        error_description: 'Missing client_secret'
      };
    }

    return new OAuth2TokenResponse({ access_token: 'generated-access-token' })
      .setExpiresIn(params.ttl)
      .setScope([])
      .setTokenType(params.tokenType);
  })
)
```

Default path: `/oauth2/token`

---

## `setTokenTTL`

Sets the default time-to-live (TTL) for issued tokens, in seconds.

```ts
.setTokenTTL(3600)
```

This value is passed to the `generateToken` handler in `tokenRoute`.
