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
* 🔐 Support for client authentication methods (e.g., `client_secret_post`, `client_secret_basic`)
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
    .validate(async (req, token) => {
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

### Client Auth Methods

* `ClientSecretPost`
* `ClientSecretBasic`
* (Planned: `ClientSecretJwt`, `PrivateKeyJwt`)

### Utilities

* `getInMemoryJWKSStore()` – for local dev/test
* `OAuth2TokenResponse` – structured response builder

---

## Future Examples (to be added)

* [ ] Authorization Code + PKCE + DPoP
* [ ] Client Credentials Flow
* [ ] Resource Owner Password Credentials (ROPC)
* [ ] Device Code Flow
* [ ] JWT Bearer Grant
* [ ] ID Token validation examples
