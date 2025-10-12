# OIDC Client Credentials Builder

The `OIDCClientCredentialsBuilder` from `@kaapi/oauth2-auth-design` is a fluent builder used to configure a **Client Credentials OAuth2 Grant** flow. It’s designed to plug into the `@kaapi/kaapi` framework and enables machine-to-machine authentication with support for JWT-based access tokens and JWKS verification.

## Key Features

* Support for multiple client authentication methods (`client_secret_basic`, `client_secret_post`)
* JWT access token creation and validation using JWKS
* In-memory keystore (ideal for development)
* Customizable `/token` endpoint with token generation logic
* Scopes definition and description
* Built-in logger support
* Optional `id_token` for OpenID Connect support

---

## Example Usage

```ts
import {
    BearerToken,
    ClientSecretBasic,
    ClientSecretPost,
    createInMemoryKeyStore,
    OAuth2ErrorCode,
    OAuth2TokenResponse,
    OIDCClientCredentialsBuilder
} from '@kaapi/oauth2-auth-design'

import logger from './logger'
import db from './database'

export default OIDCClientCredentialsBuilder
    .create({ logger }) // Initialize with logger
    .setTokenType(new BearerToken()) // Use Bearer tokens (default)
    .setTokenTTL(600) // Token lifetime: 10 minutes
    .addClientAuthenticationMethod(new ClientSecretBasic())
    .addClientAuthenticationMethod(new ClientSecretPost())
    .useAccessTokenJwks(true) // Enable JWT access token verification using JWKS
    .jwksRoute(route => route.setPath('/.well-known/jwks.json')) // JWKS endpoint
    .setJwksKeyStore(createInMemoryKeyStore()) // In-memory keystore for development
    .validate(async (_, { jwtAccessTokenPayload }) => {
        // Custom token validation logic
        const user = jwtAccessTokenPayload?.type === 'machine' &&
            jwtAccessTokenPayload?.machine
            ? await db.users.findById(`${jwtAccessTokenPayload.machine}`)
            : undefined;

        if (!user) {
            return { isValid: false };
        }

        return {
            isValid: true,
            credentials: {
                user: {
                    machine: user.id,
                    name: user.name,
                    type: 'machine'
                }
            }
        };
    })
    .tokenRoute(route =>
        route
            .setPath('/oauth2/token') // Token endpoint (optional, default is `/oauth2/token`)
            .generateToken(async ({ clientId, clientSecret, ttl, scope, tokenType, createJwtAccessToken, createIdToken }) => {
                if (!clientSecret) {
                    return { error: OAuth2ErrorCode.INVALID_REQUEST, error_description: 'Missing client_secret.' };
                }

                if (!ttl) {
                    return { error: OAuth2ErrorCode.INVALID_REQUEST, error_description: 'Missing TTL.' };
                }

                const client = await db.clients.findByCredentials(clientId, clientSecret);
                if (!client) {
                    return { error: 'invalid_client' };
                }

                try {
                    if (createJwtAccessToken) {
                        const { token: accessToken } = await createJwtAccessToken({
                            machine: client.details?.id,
                            name: client.details?.name,
                            type: 'machine'
                        });

                        return new OAuth2TokenResponse({ access_token: accessToken })
                            .setExpiresIn(ttl)
                            .setScope(scope?.split(' '))
                            .setTokenType(tokenType)
                            .setIdToken(
                                (scope?.includes('openid') || undefined) && 
                                (await createIdToken?.({ sub: clientId }))?.token
                            );
                    }
                } catch (err) {
                    logger.error(err);
                }

                return null;
            })
    )
    .setDescription('Client credentials grant flow. [More info](https://www.oauth.com/oauth2-servers/access-tokens/client-credentials/)')
    .setScopes({
        'read:data': 'Allows the client to retrieve or query data from the service.',
        'write:data': 'Allows the client to create or update data in the service.',
        'delete:data': 'Allows the client to remove data from the service.',
        'read:config': 'Allows the client to access configuration or metadata settings.',
        'write:config': 'Allows the client to modify configuration or metadata settings.',
        'read:logs': 'Allows the client to retrieve logs or audit trails from the service.',
        'write:logs': 'Allows the client to send or store logs into the system.',
        'execute:tasks': 'Allows the client to trigger or run predefined tasks or jobs.',
        'manage:tokens': 'Allows the client to manage access or refresh tokens for automation.',
        'admin:all': 'Grants full administrative access to all available resources and operations.'
    });
// .build() // Optionally build this as a standalone flow
```

---

## How It Works

1. **Authentication**: Clients authenticate using either `client_secret_basic` or `client_secret_post`.
2. **Token Issuance**: JWT access tokens are issued via `/oauth2/token`, and optionally validated using JWKS.
3. **JWKS Support**: Access tokens can be validated via a public JWKS endpoint.
4. **Validation Hook**: Custom validation logic ensures only authorized machine clients are granted access.
5. **Scopes**: Fine-grained scopes control what each machine client can do.
6. **Token Response**: OAuth2-compliant response includes `access_token`, `expires_in`, and optionally `id_token`.

---

## When to Use

Use this builder when implementing **machine-to-machine authentication** using the **Client Credentials Grant**. It’s ideal for services, internal APIs, automation bots, and microservices that need secure, token-based access without user interaction.

