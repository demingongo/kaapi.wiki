# @kaapi/oauth2-auth-design

The `@kaapi/oauth2-auth-design` package is a utility for building standardized, composable **OAuth2 authorization flows** within Kaapi applications.

It helps define:

* Token types (e.g. Bearer, DPoP)
* Client authentication methods
* Token endpoints
* Authorization logic
* JWKS exposure
* Scope and flow-specific validation

This package is ideal for quickly scaffolding OAuth2 servers in compliance with standards like OpenID Connect.

---

## Features

* ✅ Modular design for OAuth2 authorization flows
* 🔑 Support for **Authorization Code** flow with or without PKCE
* 🔐 Support for client authentication methods (e.g., `client_secret_post`, `client_secret_basic`, `client_secret_jwt`, `private_key_jwt`, `none`)
* 📜 Built-in **JWKS** key exposure route
* 📦 In-memory JWKS support for development and testing
* 📘 Built-in OpenAPI description support
* 🧩 Easily extendable for future flows (coming soon)

---

## Example: OpenID Authorization Code Flow

This example sets up an OpenID Connect-compliant Authorization Code flow with:

* Bearer tokens
* PKCE support
* Basic and Post client authentication
* In-memory key store
* Support for ID Token generation

```ts
import {
    OAuth2TokenResponse,
    BearerToken,
    OpenIDAuthDesignBuilder,
    ClientSecretPost,
    ClientSecretBasic,
    getInMemoryJWKSStore
} from '@kaapi/oauth2-auth-design';

const tokenType = new BearerToken();

export const openIDDesignV1 = OpenIDAuthDesignBuilder
    .create()
    .setTokenType(tokenType)
    .setTokenTTL(36000) // 10 hours
    .addClientAuthenticationMethod(new ClientSecretPost())
    .addClientAuthenticationMethod(new ClientSecretBasic())
    .additionalConfiguration({
        ...tokenType.configuration
    })
    .validate(async (req, { token }) => {
        if (token !== 'generated_access_token') {
            return { isValid: false };
        }

        return {
            isValid: true,
            credentials: {
                user: {
                    sub: '248289761001',
                    name: 'Jane Doe',
                    given_name: 'Jane',
                }
            }
        };
    })
    .setJwksStore(getInMemoryJWKSStore())
    .jwksRoute(route => route.setPath('/oauth2/v1/keys'))
    .authorizationRoute<object, { Payload: { email: string, password: string } }>(route =>
        route
            .setPath('/oauth2/v1/authorization')
            .setClientId('testabc')
            .setEmailField('email')
            .setPasswordField('password')
            .generateCode(async ({ clientId, codeChallenge, scope, nonce }, { payload: { email, password } }) => {
                if (email === 'janed@example.com' && password === '1234') {
                    return JSON.stringify({ clientId, codeChallenge, scope, nonce, user: '248289761001' });
                }

                return null;
            })
    )
    .tokenRoute(route =>
        route
            .setPath('/oauth2/v1/token')
            .generateToken(async ({ clientId, clientSecret, code, codeVerifier, redirectUri, ttl, createIDToken }, _req) => {
                if (!clientSecret && !codeVerifier) {
                    return { error: 'invalid_request', error_description: 'Missing client_secret or code_verifier.' };
                }

                const accessToken = 'generated_access_token';
                const refreshToken = 'generated_refresh_token';
                const scope: string[] = ['openid'];

                return new OAuth2TokenResponse({ access_token: accessToken })
                    .setExpiresIn(ttl)
                    .setRefreshToken(refreshToken)
                    .setScope(scope)
                    .setIDToken(await createIDToken?.({
                        sub: '248289761001',
                        name: 'Jane Doe',
                        email: 'janed@example.com',
                        email_verified: true
                    }))
                    .setTokenType(tokenType);
            })
    )
    .refreshTokenRoute('/oauth2/ac/token', async ({ refreshToken }, _req, h) => {
        // TODO: validate refresh token
        return h.response({ error: 'invalid_token' }).code(400);
    })
    .setDescription('This API uses OAuth 2 with the authentication code grant flow. [More info](https://oauth.net/2/grant-types/authorization-code/)')
    .setScopes({
        profile: 'Access to your profile information',
        email: 'Access to your email address',
        offline_access: 'Access to your data when you are not connected'
    })
    .build();
```

---

## Extensibility (coming soon)

The architecture supports future additions of:

* `ClientCredentialsAuthDesignBuilder`
* `DeviceFlowAuthDesignBuilder`
* `JWTBearerTokenFlowBuilder`
* and more...

These will follow the same design principles: configurable, pluggable, and spec-compliant.

---

## Testing Tips

Because this is just configuration, you can plug this into a Kaapi app and test it using in-memory requests with `server.inject()` — no need to bind a port.

---

## Reference

### Token Types

* `BearerToken` (default)
* `DPoPToken` (WIP support)

### Utilities

* `getInMemoryJWKSStore()` – for local dev/test
* `OAuth2TokenResponse` – structured response builder

### Client Authentication Methods

The following client authentication methods are supported out of the box:

* `ClientSecretPost` – Sends `client_id` and `client_secret` in the request body.
* `ClientSecretBasic` – Sends credentials using HTTP Basic Auth header.
* `ClientSecretJwt` – Uses a JWT signed with the client’s secret.
* `PrivateKeyJwt` – Uses a JWT signed with the client’s private key.
* `none` – Public client with no authentication (e.g., mobile apps using PKCE).

You can add any combination of these via:

```ts
.addClientAuthenticationMethod(new ClientSecretPost())
.addClientAuthenticationMethod(new ClientSecretBasic())
```

They’ll be announced in the server’s OpenID configuration and used to validate incoming token requests.

### `ClientSecretJwt` – Client Authentication Method

`ClientSecretJwt` is an OAuth 2.0 client authentication method where the client authenticates using a JWT signed with its **client secret**. This is typically used in confidential client-server environments.

#### Supported Algorithms

You can specify one or more HMAC-based algorithms:

* `HS256` (default)
* `HS384`
* `HS512`

#### Example Usage

```ts
import { ClientSecretJwt } from '@kaapi/oauth2-auth-design';

const clientAuthMethod = new ClientSecretJwt()
    .addAlgorithm(ClientSecretJwt.algo.HS256) // optional: default is HS256
    .addAlgorithm(ClientSecretJwt.algo.HS384)
    .addAlgorithm(ClientSecretJwt.algo.HS512)
    .getClientSecret(async (clientId, decoded, clientAssertion) => {
        // Retrieve and return the client secret associated with the clientId
        // This secret will be used to verify the JWT signature

        console.log('Client ID:', clientId);
        console.log('Decoded JWT:', decoded);
        console.log('Assertion Token:', clientAssertion);

        // Return a string or Uint8Array representing the secret
        return 'super-secret-value';
    });
```

#### Parameters in `getClientSecret(...)`

| Parameter         | Type         | Description                            |
| ----------------- | ------------ | -------------------------------------- |
| `clientId`        | `string`     | The client identifier from the request |
| `decoded`         | `JWTPayload` | The decoded JWT payload                |
| `clientAssertion` | `string`     | The raw JWT provided by the client     |

The function should return:

* The **secret** as a `string` or `Uint8Array` (to verify the JWT signature)
* Or `null` if the client is not recognized or validation should fail

### `PrivateKeyJwt` – Client Authentication Method

`PrivateKeyJwt` is a robust OAuth 2.0 client authentication method that allows the client to authenticate using a **JWT signed with its private key**. This is suitable for high-security or server-to-server use cases where public-key cryptography is preferred over shared secrets.

#### Supported Algorithms

The following asymmetric signing algorithms are supported:

* `RS256`, `RS384`, `RS512` (RSA) (default: `RS256`)
* `PS256`, `PS384`, `PS512` (RSA-PSS)
* `ES256`, `ES384`, `ES512` (Elliptic Curve)
* `EdDSA` (Ed25519)

#### Example Usage

```ts
import { PrivateKeyJwt } from '@kaapi/oauth2-auth-design';

const clientAuthMethod = new PrivateKeyJwt()
    .addAlgorithm(PrivateKeyJwt.algo.RS256) // optional: default is RS256
    .addAlgorithm(PrivateKeyJwt.algo.PS256)
    .addAlgorithm(PrivateKeyJwt.algo.ES256)
    .getPublicKeyForClient(async (clientId, decoded, clientAssertion) => {
        // Retrieve and return the public key associated with the clientId
        // This key will be used to verify the JWT's signature

        console.log('Client ID:', clientId);
        console.log('Decoded JWT:', decoded);
        console.log('Assertion Token:', clientAssertion);

        // Return a public key as one of the following:
        // - CryptoKey (Web Crypto API)
        // - KeyObject (Node.js crypto)
        // - JWK (as object)
        // - PEM or DER as string or Uint8Array

        return {
            kty: 'RSA',
            kid: 'client-key-1',
            use: 'sig',
            alg: 'RS256',
            n: '...', // modulus
            e: '...'  // exponent
        };
    });
```

---

### Parameters in `getPublicKeyForClient(...)`

| Parameter         | Type         | Description                                 |
| ----------------- | ------------ | ------------------------------------------- |
| `clientId`        | `string`     | The client identifier                       |
| `decoded`         | `JWTPayload` | The decoded JWT payload                     |
| `clientAssertion` | `string`     | The raw signed JWT received from the client |

Your handler must return one of the following key formats:

* `CryptoKey` (Web Crypto, browser or Node 18+)
* `KeyObject` (Node.js `crypto`)
* `JWK` (JSON Web Key as an object)
* `Uint8Array` or `string` (PEM or DER public key)

Return `null` if the key is invalid or the client is unauthorized.

---

## Future Examples (to be added)

* [ ] Authorization Code + PKCE + DPoP
* [ ] Client Credentials Flow
* [ ] Resource Owner Password Credentials (ROPC)
* [ ] Device Code Flow
* [ ] JWT Bearer Grant
* [ ] ID Token validation examples
