```js
import { Kaapi } from '@kaapi/kaapi';
import {
    OIDCDeviceAuthorizationBuilder,
    createInMemoryKeyStore,
    OAuth2TokenResponse,
    NoneAuthMethod,
} from '@kaapi/oauth2-auth-design';

// Registered clients and their allowed scopes
const REGISTERED_CLIENTS = {
    'service-api-client': ['read', 'write'],
    'internal-service': ['read', 'write', 'admin'],
};

/**
 * In-memory store for device codes
 * @type {Map<string, { clientId: string; scopes: string[]; verified: boolean; userCode: string }>}
 */
const deviceCodesStore = new Map();

const authDesign = OIDCDeviceAuthorizationBuilder.create()
    .strategyName('device-authorization')
    .setTokenTTL(600)
    .setJwksKeyStore(createInMemoryKeyStore())
    .setJwksRotatorOptions({
        intervalMs: 7.862e9,
        timestampStore: createInMemoryKeyStore(),
    })
    .setPublicKeyExpiry(8.64e6)
    .useAccessTokenJwks(true)
    .addClientAuthenticationMethod(new NoneAuthMethod())
    .setScopes({
        read: 'Read access',
        write: 'Write access',
        admin: 'Administrative access',
    })

    // Step 1: Device Authorization Route
    .authorizationRoute((route) =>
        route.setPath('/oauth2/device_authorization').generateCode(async ({ clientId, scope }) => {
            // ✅ Validate client_id
            const allowedScopes = REGISTERED_CLIENTS[clientId];
            if (!allowedScopes) {
                return null; // => { error: "invalid_client" }
            }

            // ✅ Validate and filter scopes
            const requestedScopes = scope?.split(' ') ?? [];
            const grantedScopes = requestedScopes.filter((s) => allowedScopes.includes(s));
            if (grantedScopes.length === 0) return null;

            // ✅ Normally persist to DB/cache
            const deviceCode = `device-${Date.now()}`;
            const userCode = `user-${Math.random().toString(36).substring(2, 8)}`;

            // Store device code with granted scopes
            deviceCodesStore.set(deviceCode, {
                clientId,
                scopes: grantedScopes,
                verified: false,
                userCode,
            });

            return {
                device_code: deviceCode,
                user_code: userCode,
                verification_uri: 'http://localhost:3000/verify',
                verification_uri_complete: `http://localhost:3000/verify?user_code=${userCode}`,
                expires_in: 600,
                interval: 5,
            };
        })
    )

    // Step 2: Token Route (polling for device code)
    .tokenRoute((route) =>
        route
            .setPath('/oauth2/token')
            .generateToken(async ({ deviceCode, clientId, ttl, tokenType, createJwtAccessToken }) => {
                const entry = deviceCodesStore.get(deviceCode);
                if (!entry || entry.clientId !== clientId || !entry.verified) return null;

                const { token: accessToken } = await createJwtAccessToken({
                    sub: 'device-user',
                    scope: entry.scopes,
                });

                // Remove device code after successful exchange
                deviceCodesStore.delete(deviceCode);

                return new OAuth2TokenResponse({ access_token: accessToken })
                    .setExpiresIn(ttl)
                    .setTokenType(tokenType)
                    .setScope(entry.scopes.join(' '));
            })
    )

    // Step 3: JWKS Endpoint
    .jwksRoute((route) => route.setPath('/.well-known/jwks.json'))

    // Step 4: Access Token Validation
    .validate(async (_req, { jwtAccessTokenPayload }) => {
        if (!jwtAccessTokenPayload?.sub) return { isValid: false };

        return {
            isValid: true,
            credentials: {
                user: {
                    id: jwtAccessTokenPayload.sub,
                    scope: jwtAccessTokenPayload.scope ?? [],
                    aud: jwtAccessTokenPayload.aud,
                },
            },
        };
    })

    .build();

const app = new Kaapi({
    port: 3000,
    host: 'localhost',
    docs: {
        host: { url: 'http://localhost:3000' },
    },
});

await app.extend(authDesign);

// /verify endpoint
app.route(
    {
        method: 'GET',
        path: '/verify',
    },
    (request, h) => {
        const userCode = request.query.user_code;
        if (!userCode) {
            return h.response('Missing user_code').code(400);
        }

        // Find device code by user_code
        const entry = Array.from(deviceCodesStore.values()).find((v) => v.userCode === userCode);

        if (!entry) {
            return h.response('Invalid user_code').code(404);
        }

        entry.verified = true;

        return h.response(
            `Device verified successfully for client: ${entry.clientId}, scopes: ${entry.scopes.join(' ')}`
        );
    }
);

app.base().auth.default({
    strategy: authDesign.getStrategyName(),
    mode: 'try',
});

await app.listen();

app.log.info('✅ Kaapi OIDC Device Authorization Server running at http://localhost:3000');
```