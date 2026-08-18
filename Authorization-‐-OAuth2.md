⚠️ **Important Notice:** This documentation is for <u>**version 0.0.45 and earlier**</u>. It does not reflect the current version of the package.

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

## Example: OpenID Connect Authorization Code Flow

This example sets up an OpenID Connect-compliant Authorization Code flow with:

* Bearer tokens
* PKCE support
* Basic and Post client authentication
* In-memory key store
* Support for ID Token generation

```ts
// oidc-auth-code-flow.ts

import {
    BearerToken,
    ClientSecretBasic,
    ClientSecretPost,
    createInMemoryKeyStore,
    createMatchAuthCodeResult,
    NoneAuthMethod,
    OAuth2ErrorCode,
    OAuth2TokenResponse,
    OIDCAuthorizationCodeBuilder
} from '@kaapi/oauth2-auth-design';

import logger from './logger'
import db from './database'
import renderHtml from './render-html'
import { decode, encode } from './encoder';

const tokenType = new BearerToken();

export default OIDCAuthorizationCodeBuilder
    .create({ logger })
    .setTokenType(tokenType)                                        // optional, default BearerToken
    .setTokenTTL(3600)                                              // 1h
    .addClientAuthenticationMethod(new ClientSecretBasic())         // client authentication methods
    .addClientAuthenticationMethod(new ClientSecretPost())          // client authentication methods
    .addClientAuthenticationMethod(new NoneAuthMethod())            // client authentication methods
    .useAccessTokenJwks(true)                                       // activates JWT access token verification with JWKS
    .jwksRoute(route => route.setPath('/.well-known/jwks.json'))    // optional, default '/oauth2/keys'
    .setJwksKeyStore(createInMemoryKeyStore())                      // store for jwks, in-memory for dev
    .validate(async (_, { jwtAccessTokenPayload }) => {
        // db query
        const user = jwtAccessTokenPayload?.type === 'user' &&
            jwtAccessTokenPayload.sub
            ? await db.users.findById(`${jwtAccessTokenPayload.sub}`)
            : undefined;

        // not found
        if (!user) {
            return { isValid: false }
        }

        // authorized
        return {
            isValid: true,
            credentials: {
                user: {
                    sub: user.id,
                    name: user.name,
                    given_name: user.given_name,
                    email: user.email,
                    type: 'user'
                }
            }
        }
    })
    .authorizationRoute<object, { Payload: { email?: string, password?: string, step?: string, submit?: string } }>(route =>
        route
            .setPath('/oauth2/v2/authorize') // optional, default '/oauth2/authorize'
            .setUsernameField('email')
            .setPasswordField('password')
            .setGETResponseRenderer(async (context, params, req) => {
                // db query
                const client = await db.clients.findById(params.clientId)

                // client not found
                if (!client) {
                    return await renderHtml('authorization-page', { context: { ...context, error: 'invalid_client' }, params, req })
                }

                const session = req.state['kaapisession']
                logger.debug('session', session)
                if (session?.user) {
                    const user = await db.users.findById(session.user)
                    if (user) {
                        return renderHtml('consent-page', { params })
                    }
                }

                return await renderHtml('authorization-page', { context, params, req })
            })
            .setPOSTErrorRenderer(async (context, params, req) => {
                return await renderHtml('authorization-page', { context, params, req })
            })
            .generateCode(async ({ clientId, codeChallenge, scope, nonce }, { payload: { email, password, step, submit }, state }, h) => {
                // db query
                const client = await db.clients.findById(clientId)

                // client not found
                if (!client) {
                    return null
                }

                if (step === 'consent') {
                    if (submit === 'allow') {
                        // code generation
                        const session = state.kaapisession
                        logger.debug('session', session)
                        if (session?.user) {
                            // Consider storing intermediate data instead of fully encoding it into the code string (unless encrypted).
                            return {
                                type: 'code',
                                value: encode({ clientId, codeChallenge, scope, nonce, user: session.user })
                            }
                        }
                    }
                    return { type: 'deny' }
                }

                // invalid payload
                if (!email || !password) return null

                // db query + password validation + code generation
                const user = await db.users.findByCredentials(email, password)
                if (user) {
                    h.state('kaapisession', { user: user.id })
                    return { type: 'continue' }
                }

                return null
            })
            .finalizeAuthorization(async (ctx, params, _req, h) => {
                const matcher = createMatchAuthCodeResult({
                    code: async () => h.redirect(`${ctx.fullRedirectUri}`),
                    continue: async () => renderHtml('consent-page', { params }),
                    deny: async () => h.redirect(`${ctx.fullRedirectUri}`), // use the prepared uri by the framwork
                })

                return matcher(ctx.authorizationResult)
            }))
    .tokenRoute(route =>
        route
            .setPath('/oauth2/token') // optional, default '/oauth2/token'
            .generateToken(async ({
                clientId,
                clientSecret,
                ttl,
                tokenType,
                createJwtAccessToken,
                createIdToken,
                code,
                codeVerifier,
                verifyCodeVerifier
            }, _req) => {

                const decodedCode = decode(code);
                const scope = decodedCode.scope;
                const codeChallenge = decodedCode.codeChallenge;
                const userId = decodedCode.user;
                const nonce = decodedCode.nonce;

                // db query
                const client = await db.clients.findById(clientId)
                const user = await db.users.findById(userId)

                // client or user not found
                if (!client || !user) {
                    return null
                }

                // secret or code verifier validation
                if (clientSecret) {
                    if (client.secret != clientSecret) {
                        return { error: 'invalid_client' }
                    }
                } else if (codeVerifier) {
                    if (!verifyCodeVerifier(codeVerifier, codeChallenge)) {
                        return { error: OAuth2ErrorCode.INVALID_REQUEST, error_description: 'Invalid code exchange' }
                    }
                } else {
                    return { error: OAuth2ErrorCode.INVALID_REQUEST, error_description: 'Token Request was missing the \'client_secret\' parameter.' }
                }

                // no token ttl
                if (!ttl) {
                    return { error: OAuth2ErrorCode.INVALID_REQUEST, error_description: 'Missing ttl' }
                }

                try {
                    if (createJwtAccessToken) {
                        const { token: accessToken } = await createJwtAccessToken({
                            sub: user.id,
                            type: 'user'
                        })
                        const refreshToken = (scope?.split(' ').includes('offline_access') || undefined) && await createJwtAccessToken({
                            sub: user.id,
                            client_id: clientId,
                            scope,
                            exp: Date.now() / 1000 + 604_800, // 7 days

                            type: 'refresh'
                        })
                        return new OAuth2TokenResponse({ access_token: accessToken })
                            .setExpiresIn(ttl)
                            .setRefreshToken(refreshToken?.token)
                            .setScope(scope?.split(' '))
                            .setTokenType(tokenType)
                            .setIdToken(
                                (scope?.split(' ').includes('openid') || undefined) && (await createIdToken?.({
                                    sub: user.id,
                                    name: (scope?.split(' ').includes('profile') || undefined) && user.name,
                                    given_name: (scope?.split(' ').includes('profile') || undefined) && user.given_name,
                                    email: (scope?.split(' ').includes('email') || undefined) && user.email,
                                    nonce
                                }))?.token
                            ) // add id_token if scope has 'openid'
                    }
                } catch (err) {
                    logger.error(err)
                }

                return null
            }))
    .refreshTokenRoute(route =>
        route
            .setPath('/oauth2/token') // optional, default '/oauth2/token'
            .generateToken(async ({ clientId, refreshToken, scope, ttl, tokenType, createJwtAccessToken, createIdToken, verifyJwt }, _req) => {

                // validate refresh token and generate access token as in tokenRoute
                // ...

                return null
            }))
    .setDescription('This API uses OAuth 2 with the authorization code grant flow. [More info](https://oauth.net/2/grant-types/authorization-code/)')
    .setScopes({
        openid: 'Required for OpenID Connect; enables ID token issuance.',
        profile: 'Access to basic profile information such as name and picture.',
        email: 'Access to the user\'s email address and its verification status.',
        offline_access: 'Request a refresh token to access resources when the user is offline.',
        read: 'Read access to protected resources.',
        write: 'Write access to protected resources.',
        admin: 'Grants administrative or elevated privileges.',
    })
    .build();
```

Plug it into your Kaapi app like:

```ts
import { Kaapi } from '@kaapi/kaapi';
import oidcAuthCodeFlow from './oidc-auth-code-flow';

const app = new Kaapi({
    port: 3000,
    host: 'localhost',
    docs: {
        host: { url: 'http://localhost:3000' }
    }
});

// register the auth design
await app.extend(oidcAuthCodeFlow);

// set it as default strategy
app.base().auth.default({
    strategy: oidcAuthCodeFlow.getStrategyName(),
    mode: 'try'
});
```

---

## Supported flows

The architecture currently supports:

* **Authorization Code**: `OAuth2AuthorizationCodeBuilder`, `OIDCAuthorizationCodeBuilder`
* **Client Credentials**: `OAuth2ClientCredentialsBuilder`, `OIDCClientCredentialsBuilder`
* **Device Authorization**: `OAuth2DeviceAuthorizationBuilder`, `OIDCDeviceAuthorizationBuilder`

These follow the same design principles: configurable, pluggable, and spec-compliant.

---

## Testing Tips

Because this is just configuration, you can plug this into a Kaapi app and test it using in-memory requests with server.inject() — no need to bind a port. See [Testing](https://github.com/demingongo/kaapi/wiki/Testing).

---

## Reference

### Token Types

* `BearerToken` (default)
* `DPoPToken`

### Utilities

* `createInMemoryKeyStore()` – for local dev/test, creates an in-memory JWKS key store with support for key rotation and retrieval of public/private key pairs
* `createInMemoryReplayStore()` – for local dev/test, creates an in-memory store to detect and prevent replay attacks by tracking and expiring unique values
* `createMatchAuthCodeResult` - reusable matcher function to handle different types of `AuthCodeGeneratorResult`
* `MultipleFlowsBuilder` - builder utility for configuring and composing multiple OAuth2/OIDC flows with shared settings like token endpoints, JWKS, and key management
* `OAuth2ErrorCode` - enumeration of standard OAuth2 error codes (also `StandardOAuth2ErrorCode`, `ExtendedOAuth2ErrorCode`, `OAuth2TokenErrorCode`, `DeviceFlowOAuth2ErrorCode`, `AllOAuth2ErrorCode`)
* `OAuth2TokenResponse` – structured response builder

### Client Authentication Methods

The following client authentication methods are supported out of the box:

* `ClientSecretPost` – Sends `client_id` and `client_secret` in the request body.
* `ClientSecretBasic` – Sends credentials using HTTP Basic Auth header.
* `ClientSecretJwt` – Uses a JWT signed with the client’s secret.
* `PrivateKeyJwt` – Uses a JWT signed with the client’s private key.
* `NoneAuthMethod` – Public client with no authentication (e.g., mobile apps using PKCE).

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
* `JWK` (JSON Web Key as an object, Node.js `jose`)
* `Uint8Array` or `string` (PEM or DER public key)

Return `null` if the key is invalid or the client is unauthorized.

---

## Future Examples (to be added)

* [ ] Authorization Code + PKCE + DPoP
* [ ] Client Credentials Flow
* [ ] Device Code Flow
* [ ] ID Token validation examples
