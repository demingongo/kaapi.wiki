# Welcome to the kaapi wiki!

The __kaapi__ project is a flexible, extensible backend framework with messaging and documentation features.


- **Modularity**: Designed for extensibility and modularity, which is great for evolving business needs.
- **Messaging**: Built-in abstractions for messaging (Kafka, custom), ideal for distributed systems.
- **Documentation**: OpenAPI/Postman support.
- **Type Safety**: TypeScript to ensure better maintainability and fewer runtime errors.

# Installation

You can install __kaapi__ from the npm Registry:

```sh
npm install @kaapi/kaapi
```

# Usage

__Kaapi__ is based on [Hapi](https://hapi.dev/) for the REST framework.
That way you can still register Hapi plugins and other stuff you used with Hapi only.

```ts
import { Kaapi } from '@kaapi/kaapi';

const init = async () => {

    const app = new Kaapi({
        port: 3000,
        host: 'localhost'
    });

    await app.listen();

    const server = app.base(); // get hapi server
    console.log('Server running on %s', server.info.uri);
};

process.on('unhandledRejection', (err) => {
    console.log(err);
    process.exit(1);
});

init();
```

- The app is an instance of `Kaapi`. 
- The server is started with the method `await app.listen()`.
- `Hapi.Server` can be retrieved from `app.base()`.

## Routing

### Overview

As easy as [Hapi Routing](https://hapi.dev/tutorials/routing/).

```ts
app.route({
    method: 'GET',
    path: '/',
}, (request, h) => 'Hello World!');
```

### 404 Handling

The following example shows how to setup a route to return a custom 404 response.

```ts
import { Kaapi } from '@kaapi/kaapi';

const init = async () => {

    const app = new Kaapi({
        port: 3000,
        host: 'localhost'
    });

    app.route({}, (request, h) => h.response('404 Error! Page Not Found!').code(404));

    await app.listen();

    const server = app.base();
    console.log('Server running on %s', server.info.uri);
};

init();
```

## Logger

### Default

By default, __kaapi__ uses the logger [winston](https://www.npmjs.com/package/winston). It can be configured at initialization.

```ts
import winston from 'winston';
import { Kaapi } from '@kaapi/kaapi';

const loggerOpts: winston.LoggerOptions = {
  level: 'debug'
};

const app = new Kaapi({
    port: 3000,
    host: 'localhost',
    loggerOptions: loggerOpts
});

app.log('DEBUGGING');
app.log.silly('Trivial');
app.log.debug('Explicitly DEBUGGING');
app.log.verbose('Rambling');
app.log.info('Details');
app.log.warn('Caution');
app.log.warning('Caution');
app.log.err('Exception');
app.log.error('Exception');
```

### Custom

Another logger can be used by the framework as long as it implements the interface [ILogger](https://github.com/demingongo/kaapi/blob/ba8c818859bd39d7e8691be39bca40d11ad46e38/packages/kaapi/src/services/log.ts#L3) (`import { ILogger } from '@kaapi/kaapi'`).

```ts
interface ILogger {
    (...args: unknown[]): void
    silly: (...args: unknown[]) => void;
    debug: (...args: unknown[]) => void;
    verbose: (...args: unknown[]) => void;
    info: (...args: unknown[]) => void;
    warn: (...args: unknown[]) => void;
    warning: (...args: unknown[]) => void;
    err: (...args: unknown[]) => void;
    error: (...args: unknown[]) => void;
}
```

By setting your own `logger`, `loggerOptions` won't be used.

```ts
import myLogger from './myLogger';

const app = new Kaapi({
    port: 3000,
    host: 'localhost',
    logger: myLogger
});

app.log.verbose('Wordy');
```

You can easily create a `winston` logger that implements `ILogger` and use it wherever you need.

```ts
import winston from 'winston';
import { createLogger } from '@kaapi/kaapi';

const myLogger = createLogger({
    transports: [
        new winston.transports.Console({
            format: winston.format.combine(
                winston.format.colorize(),
                winston.format.splat(),
                winston.format.simple()
            ),
        }),
    ],
});

myLogger.info('Facts');
```

## Auth

### Minimal

If you are familiar with [Hapi Authentication](https://hapi.dev/tutorials/auth/), you already know about schemes and strategies.

With __kaapi__, you can also overwrite the default auth mode to `'required'` in a route just by setting a property `auth: true`.

```ts
app.base().auth.strategy('session', 'cookie', {
    name: 'sid-example',
    password: '!wsYhFA*C2U6nz=Bu^%A@^F#SF3&kSR6',
    isSecure: false
});

app.base().auth.default({
    strategies: [ 'session' ],
    mode: 'try' // default
});

app.route({
    method: 'GET',
    auth: true, // mode: 'required'
    path: '/profile'
}, ({ auth: { credentials: { user } } }) => `Hello ${user && 'name' in user ? user.name : 'World'}!`);
```

This is useful if some paths of your app require to be authorized and others don't but could still use the user's credentials if authenticated. 

### Auth designs

In the framework, authorization flows extend the class `AuthDesign`. `AuthDesign` is just a type of __kaapi plugins__. We will learn more about them at the title [Extend](#Extend).

The framework already proposes a set of customizable auth designs.

### Bearer

```ts
import { Kaapi, BearerAuthDesign } from '@kaapi/kaapi';

const bearerAuthDesign = new BearerAuthDesign({
    strategyName: 'bearer-auth-design',
    auth: {
        async validate(_request, token, _h) {

            // if not ok
            if (token != 'secret') {
                return {
                    isValid: false,
                    message: '' // will not try further auth methods if there is a message
                }

                // or if you need to stop there and return a different HTTP code/message
                // return Boom.unauthorized()
            }

            // ok
            return {
                isValid: true,
                artifacts: { /* ... */ },
                credentials: {
                    user: {
                        name: 'admin',
                        /* ... */
                    }
                }
            };
        },
    }
});

const app = new Kaapi({
    port: 3000,
    host: 'localhost',
    extend: [ bearerAuthDesign ],
    routes: {
        auth: {
            strategy: bearerAuthDesign.getStrategyName(), // or 'bearer-auth-design'
            mode: 'try'
        }
    }
});
```
In the argument:
- `strategyName`: the name of the strategy. Default: `bearer-auth-design`.
- `auth.validate`: an async method that receives the request and the token. It returns an object that has `isValid: true` with `credentials` and `artifacts` or `isValid: false` with eventually a message.

### Basic auth

```ts
import { Kaapi, BasicAuthDesign } from '@kaapi/kaapi';

const basicAuthDesign = new BasicAuthDesign({
    strategyName: 'basic-auth-design',
    auth: {
        async validate(_, username, password) {
            // if ok
            if (username == 'admin' && password == 'password') {
                return {
                    isValid: true,
                    credentials: {
                        user: {
                            name: 'admin'
                        }
                    }
                };
            }

            // not ok
            return {
                isValid: false
            };
        }
    }
});

const app = new Kaapi({
    port: 3000,
    host: 'localhost',
    extend: [ basicAuthDesign ],
    routes: {
        auth: {
            strategy: basicAuthDesign.getStrategyName(), // or 'basic-auth-design'
            mode: 'try'
        }
    }
});
```

In the argument:
- `strategyName`: the name of the strategy. Default: `basic-auth-design`.
- `auth.validate`: an async method that receives the request, the username and the password. It returns an object that has `isValid: true` with `credentials` and `artifacts` or `isValid: false` with eventually a message.

### API Key

```ts
import { Kaapi, APIKeyAuthDesign } from '@kaapi/kaapi';

const apiKeyAuthDesign = new APIKeyAuthDesign({
    strategyName: 'api-key-auth-design',
    auth: {
        async validate(_, token) {
            if (token == 'secret') {
                return {
                    isValid: true,
                    credentials: {
                        user: {
                            name: 'admin'
                        }
                    }
                }
            }
            return {
                isValid: false
            }
        },
        headerTokenType: 'Session'
    }, 
    key: 'authorization'
})
.inHeader()
.setDescription('Session token type');


const app = new Kaapi({
    port: 3000,
    host: 'localhost',
    extend: [ apiKeyAuthDesign ],
    routes: {
        auth: {
            strategy: apiKeyAuthDesign.getStrategyName(), // or 'api-key-auth-design'
            mode: 'try'
        }
    }
});
```

In the argument:
- `strategyName`: the name of the strategy. Default: `api-key-auth-design`.
- `auth.validate`: an async method that receives the request and the token. It returns an object that has `isValid: true` with `credentials` and `artifacts` or `isValid: false` with eventually a message.
- `auth.headerTokenType`: if the token should be send in the headers, it is the word that should prefix the token. It is case insensitive. Default: `''` _(not prefixed)_
- `key`: the name of the header, query param or cookie. It is case insensitive. Default: 'authorization'.

### Usage in routes

Use `auth` parameter of the route to use the default strategy (or strategies) in `mode` `'required'` 

```ts
app.route({
    method: 'GET',
    auth: true, // uses default with mode: 'required'
    path: '/profile'
}, ({ auth: { credentials: { user } } }) => `Hello ${user && 'name' in user ? user.name : 'World'}!`);
```
Or specify strategies to use like you would do in Hapi.
```ts
app.route({
    method: 'GET',
    path: '/profile',
    options: {
        auth: {
            strategy: 'api-key-auth-design',
            mode: 'required'
        }
    }
}, ({ auth: { credentials: { user } } }) => `Hello ${user && 'name' in user ? user.name : 'World'}!`);

```

## Docs

By default, the documentation generation of your API is enabled and the result is served at:
- `/docs/api`: to access swagger ui,
- `/docs/api/schema`: to access OpenAPI schema,
- `/docs/api/schema?format=postman`: to access Postman collection.

You can add more info to the documentation and change the default path (`/docs/api`) to something else if you want.

The following example shows how to setup the documentation to define the host, title, license and update the UI of swagger.

```ts
import { Kaapi } from '@kaapi/kaapi'

const app = new Kaapi({
    docs: {
        disabled: false,
        path: '/docs/api',
        host: {
            url: 'http://{domain}:{port}',
            description: 'development',
            variables: {
                domain: {
                    default: 'localhost',
                    enum: [
                        'localhost',
                        '127.0.0.1'
                    ],
                    description: 'Dev domain'
                },
                port: {
                    default: '3000'
                }
            }
        },
        title: 'KaAPI',
        license: {
            name: 'ISC',
            url: 'https://opensource.org/license/isc-license-txt'
        },
        ui: {
            swagger: {
                customCssUrl: '/public/swagger-ui.css',
                customSiteTitle: 'KaAPI documentation'
            }
        }
    }
});
```

## Messaging

## Extend