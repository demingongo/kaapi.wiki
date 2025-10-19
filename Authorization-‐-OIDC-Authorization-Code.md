# OIDC Authorization Code Builder

The `OIDCAuthorizationCodeBuilder` from `@kaapi/oauth2-auth-design` provides a fully customizable implementation of the **OAuth 2.0 Authorization Code Flow**, including **OpenID Connect** and advanced token handling features.

This builder is used with the `@kaapi/kaapi` framework to support web-based login flows, refresh tokens, consent screens, and secure token issuance using JWT and DPoP.

---

## Key Features

* Full support for **Authorization Code Grant** with optional **PKCE**
* Supports multiple **token types**, including `BearerToken` and `DPoPToken`
* Built-in support for **refresh tokens**
* Custom **login** and **consent** screen rendering
* Support for **client authentication** (basic, post, none)
* **JWT-based access tokens** and optional **JWKS validation**
* Fine-grained **scope control**
* OpenID Connect support with `id_token` issuance

---

## Example Usage

```ts
import {
    ClientSecretBasic,
    ClientSecretPost,
    createInMemoryReplayStore,
    createMatchAuthCodeResult,
    DPoPToken,
    NoneAuthMethod,
    OAuth2ErrorCode,
    OAuth2TokenResponse,
    OIDCAuthorizationCodeBuilder
} from '@kaapi/oauth2-auth-design'

import logger from './logger'
import db from './database'
import { decode, encode } from './encoder'

const tokenType = new DPoPToken()
    .setTTL(300) // 5 minutes
    .setReplayDetector(createInMemoryReplayStore()) // Prevent DPoP replay attacks
    .validateTokenRequest(() => ({ isValid: true })) // Skip DPoP validation for dev

export default OIDCAuthorizationCodeBuilder
    .create({ logger })
    .setTokenType(tokenType) // Use DPoP instead of default Bearer
    .setTokenTTL(3600) // 1 hour access tokens
    .addClientAuthenticationMethod(new ClientSecretBasic())
    .addClientAuthenticationMethod(new ClientSecretPost())
    .addClientAuthenticationMethod(new NoneAuthMethod()) // Optional: no client auth
    .useAccessTokenJwks(true) // Enable JWT verification
    .validate(async (_, { jwtAccessTokenPayload }) => {
        const user = jwtAccessTokenPayload?.type === 'user' &&
            jwtAccessTokenPayload.sub
            ? await db.users.findById(`${jwtAccessTokenPayload.sub}`)
            : undefined;

        if (!user) return { isValid: false }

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
```

---

## Authorization Route

Handles both the login and consent flows.

```ts
    .authorizationRoute(route =>
        route
            .setPath('/oauth2/v2/authorize')
            .setEmailField('email')
            .setPasswordField('password')
            .setGETResponseRenderer(async (context, params, req, h) => {
                const client = await db.clients.findById(params.clientId)
                if (!client) {
                    return h.view('authorization-page', { 
                        ...context, 
                        error: OAuth2ErrorCode.INVALID_CLIENT, 
                        errorMessage: 'Invalid client' 
                    }).code(400)
                }

                const session = req.state['kaapisession']
                if (session?.user) {
                    const user = await db.users.findById(session.user)
                    if (user) {
                        return h.view('consent-page', { clientName: client.name })
                    }
                }

                return h.view('authorization-page', context)
            })
            .setPOSTResponseRenderer(async (context, params, req, h) => {
                return h.view('authorization-page', context).code(context.statusCode)
            })
            .generateCode(async ({ clientId, codeChallenge, scope, nonce }, { payload, state }, h) => {
                const client = await db.clients.findById(clientId)
                if (!client) return null

                if (payload.step === 'consent' && payload.submit === 'allow') {
                    const session = state.kaapisession
                    if (session?.user) {
                        const code = encode({ 
                            clientId, scope, nonce, user: session.user, expiresAt: Date.now() + 10_000, createdAt: Date.now() 
                        })
                        // store code and intermediate data
                        await db.authCodes.insertOne({
                            id: code,
                            clientId,
                            codeChallenge,
                            scope,
                            nonce,
                            user: session.user,
                            expiresAt: Date.now() + 10_000
                        })
                        return {
                            type: 'code',
                            value: code
                        }
                    }
                    return { type: 'deny' }
                }

                const user = await db.users.findByCredentials(payload.email, payload.password)
                if (user) {
                    h.state('kaapisession', { user: user.id })
                    return { type: 'continue' }
                }

                return null
            })
            .finalizeAuthorization(async (ctx, params, _req, h) => {
                const matcher = createMatchAuthCodeResult({
                    code: async () => h.redirect(`${ctx.fullRedirectUri}`),
                    continue: async () => {
                        const client = await db.clients.findById(params.clientId)
                        return h.view('consent-page', { clientName: client.name })
                    },
                    deny: async () => h.redirect(`${ctx.fullRedirectUri}`)
                })

                return matcher(ctx.authorizationResult)
            })
    )
```

---

## Token Route

Exchanges the auth code for tokens, validates client secret or PKCE verifier, and issues:

* **Access Token**
* **Refresh Token** (if `offline_access` scope is used)
* **ID Token** (if `openid` scope is used)

```ts
    .tokenRoute(route =>
        route
            .setPath('/oauth2/token')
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
            }) => {
                const decoded = await db.authCodes.findById(code)
                if (!decoded || clientId != decoded.clientId) {
                    return { error: OAuth2ErrorCode.INVALID_REQUEST, error_description: 'Invalid code' }
                }

                await db.authCodes.deleteOneWithId(code)

                const { user: userId, scope, codeChallenge, nonce, expiresAt } = decoded
                if (expiresAt <= Date.now()) {
                    return { error: OAuth2ErrorCode.INVALID_REQUEST, error_description: 'Invalid code' }
                }

                const client = await db.clients.findById(clientId)
                const user = await db.users.findById(userId)
                if (!client || !user) return null

                if (clientSecret) {
                    if (client.secret !== clientSecret) return { error: 'invalid_client' }
                } else if (codeVerifier) {
                    if (!codeChallenge || !verifyCodeVerifier(codeVerifier, codeChallenge)) {
                        return { error: OAuth2ErrorCode.INVALID_REQUEST, error_description: 'Invalid code exchange' }
                    }
                } else {
                    return { error: OAuth2ErrorCode.INVALID_REQUEST, error_description: 'Missing client_secret' }
                }

                if (!ttl) {
                    return { error: OAuth2ErrorCode.INVALID_REQUEST, error_description: 'Missing ttl' }
                }

                const accessToken = (await createJwtAccessToken?.({ sub: user.id, type: 'user' }))?.token
                const refreshToken = scope?.includes('offline_access') &&
                    (await createJwtAccessToken?.({
                        sub: user.id,
                        client_id: clientId,
                        scope,
                        exp: Date.now() / 1000 + 604_800, // 7 days
                        type: 'refresh'
                    }))?.token

                return new OAuth2TokenResponse({ access_token: accessToken })
                    .setExpiresIn(ttl)
                    .setRefreshToken(refreshToken)
                    .setScope(scope?.split(' '))
                    .setTokenType(tokenType)
                    .setIdToken(
                        scope?.includes('openid') &&
                        (await createIdToken?.({
                            sub: user.id,
                            name: scope?.includes('profile') && user.name,
                            given_name: scope?.includes('profile') && user.given_name,
                            email: scope?.includes('email') && user.email,
                            nonce
                        }))?.token
                    )
            })
    )
```

---

## Refresh Token Route

Refreshes access tokens using valid JWT-based refresh tokens.

```ts
    .refreshTokenRoute(route =>
        route
            .setPath('/oauth2/token')
            .generateToken(async ({ clientId, refreshToken, scope, ttl, tokenType, createJwtAccessToken, createIdToken, verifyJwt }) => {
                const payload = await verifyJwt?.(refreshToken)
                if (!payload || payload.client_id !== clientId || payload.type !== 'refresh') {
                    return { error: OAuth2ErrorCode.INVALID_REQUEST }
                }

                const client = await db.clients.findById(clientId)
                const user = await db.users.findById(payload.sub)
                if (!client || !user) {
                    return { error: OAuth2ErrorCode.INVALID_REQUEST }
                }

                if (!ttl) {
                    return { error: OAuth2ErrorCode.INVALID_REQUEST, error_description: 'Missing ttl' }
                }

                const newScope = scope || payload.scope

                const accessToken = (await createJwtAccessToken?.({ sub: user.id, type: 'user' }))?.token
                const newRefreshToken = newScope?.includes('offline_access') &&
                    (await createJwtAccessToken?.({
                        sub: user.id,
                        client_id: clientId,
                        scope: newScope,
                        exp: Date.now() / 1000 + 604_800,
                        type: 'refresh'
                    }))?.token

                return new OAuth2TokenResponse({ access_token: accessToken })
                    .setExpiresIn(ttl)
                    .setRefreshToken(newRefreshToken)
                    .setScope(newScope?.split(' '))
                    .setTokenType(tokenType)
                    .setIdToken(
                        newScope?.includes('openid') &&
                        (await createIdToken?.({
                            sub: user.id,
                            name: newScope?.includes('profile') && user.name,
                            given_name: newScope?.includes('profile') && user.given_name,
                            email: newScope?.includes('email') && user.email
                        }))?.token
                    )
            })
    )
```

---

## Scopes

```ts
    .setScopes({
        openid: 'Required for OpenID Connect; enables ID token issuance.',
        profile: 'Access to basic profile information such as name and picture.',
        email: 'Access to the user\'s email address and its verification status.',
        offline_access: 'Request a refresh token to access resources when the user is offline.',
        read: 'Read access to protected resources.',
        write: 'Write access to protected resources.',
        admin: 'Grants administrative or elevated privileges.',
        'api.read': 'Read access to a specific API or resource group.'
    })
```

---

## Description

```ts
    .setDescription('This API uses OAuth 2 with the authorization code grant flow. [More info](https://oauth.net/2/grant-types/authorization-code/)')
```

---

## When to Use

Use the Authorization Code flow for **user login via a browser**, particularly when:

* You need to authenticate human users interactively
* You want to issue **ID tokens** using OpenID Connect
* You want to support **refresh tokens** for long-lived sessions
* You need secure, stateful authorization with login & consent screens

