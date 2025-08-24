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

    const server = app.base(); // access underlying Hapi server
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

## 🧭 Routing

### 🚀 Overview

Kaapi routing is inspired by the simplicity of [Hapi's routing](https://hapi.dev/tutorials/routing/). You can define routes using `app.route()` by specifying the HTTP method and path, along with a handler function.

#### Example

```ts
app.route({
    method: 'GET',
    path: '/',
}, (request, h) => 'Hello World!');
```

You can return strings, objects, or use `h.response()` to customize status codes, headers, and more.

### 🔄 Handling 404s (Not Found)

To provide a custom response when no route matches, simply register a fallback route without any method or path — this acts as a **"catch-all"** route.

#### Example: Custom 404 Page

```ts
import { Kaapi } from '@kaapi/kaapi';

const init = async () => {

    const app = new Kaapi({
        port: 3000,
        host: 'localhost'
    });

    // Register a fallback route (for unmatched requests)
    app.route({}, (request, h) => {
        return h.response('404 Error! Page Not Found!').code(404);
    });

    await app.listen();

    const server = app.base();
    console.log('Server running on %s', server.info.uri);
};

init();
```

> ℹ️ The empty route config `{}` matches any method and any path, so it effectively acts as a global 404 handler.

## 📝 Logger

Kaapi provides built-in logging support via [Winston](https://www.npmjs.com/package/winston) but it also allows you to plug in your own logger implementation if needed.

### ✅ Default Logger (Winston)

By default, __Kaapi__ uses Winston as its logging engine. You can configure Winston by passing loggerOptions during initialization.

#### Example:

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
```

Once initialized, you can log using Kaapi's built-in logger:

```ts
app.log('Hello'); // Defaults to 'info'

app.log.silly('Very detailed log');
app.log.debug('Debugging info');
app.log.verbose('Verbose output');
app.log.info('General info');
app.log.warn('Warnings');
app.log.warning('Alias for warn');
app.log.err('Alias for error');
app.log.error('Errors');
```

### 🔧 Custom Logger Support

You can override the default logger by providing a custom implementation that conforms to the [ILogger](https://github.com/demingongo/kaapi/blob/ba8c818859bd39d7e8691be39bca40d11ad46e38/packages/kaapi/src/services/log.ts#L3) interface.

#### `ILogger` Interface:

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
> ⚠️ When a custom `logger` is provided, the `loggerOptions` setting is ignored.

By setting your own `logger`, `loggerOptions` won't be used.

#### Example with a Custom Logger:

```ts
import myLogger from './myLogger';

const app = new Kaapi({
    port: 3000,
    host: 'localhost',
    logger: myLogger
});

app.log.verbose('Wordy');
```

### 🛠️ Creating a Custom Winston-Based Logger

You can use the `createLogger` utility from Kaapi to easily create a logger based on Winston that adheres to the `ILogger` interface:

```ts
import winston from 'winston';
import { createLogger } from '@kaapi/kaapi';

const myLogger = createLogger({
    level: 'info',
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

myLogger.info('Logger is working');
```

### 🎨 Custom Formatting & Transports

Winston allows powerful customization through formatters and transports.

#### Example: JSON Format (for external ingestion)

```ts
import { Kaapi } from '@kaapi/kaapi';
import winston from 'winston';

const app = new Kaapi({
    port: 3000,
    host: 'localhost',
    loggerOptions: {
        format: winston.format.combine(
          winston.format.timestamp(),
          winston.format.json()
        ),
        transports: [
          new winston.transports.Console(),
        ],
    }
});
```

#### Example: Log to File

```ts
new winston.transports.File({
  filename: 'logs/app.log',
  level: 'info',
});
```

### ☁️ Integrating with External Log Platforms

Since Winston supports a wide range of transports, you can easily integrate your logger with external logging platforms such as **Grafana Loki**, **Logstash**, or **Elastic Stack**.

To do this, simply add the appropriate Winston transport for your target platform.

> 🧭 Check out the official documentation or packages for your preferred log platform to learn how to integrate it with Winston.

Examples:

* [winston-loki](https://www.npmjs.com/package/winston-loki)
* [winston-logstash](https://www.npmjs.com/package/winston-logstash)
* [winston-elasticsearch](https://www.npmjs.com/package/winston-elasticsearch)
* [@opentelemetry/winston-transport](https://www.npmjs.com/package/@opentelemetry/winston-transport)

> For production, we recommend structured JSON logs and using external agents to forward logs reliably.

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

The documentation generation of your API is enabled by default and the result is served at:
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

### Routes

All routes registered to the server will be documented. The method `refreshDocs()` can be called to re-order them alphabetically and register those that were set directly in the `Hapi.Server` without going through __kaapi__.

```ts
app.refreshDocs();
```

You can specify if a route should not be documented by setting the route's property `options.plugins.kaapi.docs` to `false` or `options.plugins.kaapi.docs.disabled` to `true`.

```ts
app.route({
    method: 'GET',
    path: '/hidden/path',
    options: {
        plugins: {
            kaapi: {
                docs: false // or { disabled: true }
            }
        }
    }
}, () => 'You found me!');
```

The documentation generator uses the `Joi` validation to display info of `headers`, `query`, `params`, `payload`.

```ts
import { Kaapi } from '@kaapi/kaapi';
import Joi from 'joi';

const app = new Kaapi({
    port: 3000,
    host: 'localhost'
});

app.route<{ Query: { name?: string } }>({
    method: 'GET',
    path: '/',
    options: {
        description: 'greet someone',
        tags: ['Index'],
        validate: {
            query: Joi.object({
                name: Joi.string().description('The name of the person to greet').trim()
            })
        }
    }
}, ({ query: { name } }) => `Hello ${name || 'World'}!`);

app.listen();
```

The following example shows how to setup a route to upload a file on the server.

```ts
import { Kaapi } from '@kaapi/kaapi';
import inert from '@hapi/inert';
import Joi from 'joi';
import fs from 'node:fs/promises';
import Stream from 'node:stream';
import path from 'node:path';

const init = async () => {

    const app = new Kaapi({
        port: 3000,
        host: 'localhost'
    });

    await app.base().register(inert);

    app.route<{
        Payload: {
            picture: {
                _data: Stream,
                hapi: {
                    filename: string,
                    headers: {
                        'content-type': string
                    }
                }
            }
        }
    }>({
        method: 'POST',
        path: '/upload',
        options: {
            description: 'Upload a picture',
            tags: ['Index'],
            validate: {
                payload: Joi.object({
                    picture: Joi.object().required().tag('files')
                })
            },
            payload: {
                output: 'stream',
                parse: true,
                allow: 'multipart/form-data',
                multipart: { output: 'stream' },
                maxBytes: 1024 * 3_000 // 3MB
            }
        }
    }, async (req) => {
        const pic = req.payload.picture;

        // Save the file
        await fs.writeFile(
            path.join(__dirname, '..', 'uploads', pic.hapi.filename), 
            pic._data
        );

        return 'ok';
    });

    await app.listen();

    console.log('Server running on %s', app.base().info.uri);
};

init();
```
We defined the format of the HTTP payload as multipart, setup a maximum size of 3MB for the file and expect it to be parsed into a stream that we will access in the controller.
In the controller, we create a file on the server from the filename and the stream.
Notice that with `Joi`, we tagged the property `picture` (`.tag('files')`). It is necessary to detect which property should contain the file and generate the correct documentation.

## 📬 Messaging

The Messaging interface is a core abstraction in the framework that enables asynchronous communication between different parts of your application, or with external systems, via various messaging protocols (e.g., Kafka, MQTT, etc.).

### ✨ Purpose

This interface allows developers to integrate messaging systems into their applications with minimal coupling. By defining a standard contract (publish and subscribe), any messaging protocol can be supported through a custom implementation.

### 🧩 Interface Definition

The Messaging interface expects two main methods:

`publish<T = unknown>(topic: string, message: T): Promise<void>`

Publishes a message to a specific topic or channel.
- **Parameters**:
    - `topic` _(string)_ - The destination topic or channel.
    - `message` _(T | unknown)_ - The payload to send (can be object, string, etc).
- **Returns**: A Promise that resolves when the message is successfully sent.

`subscribe<T = unknown>(topic: string, handler: (message: T, sender: IMessagingSender) => Promise<void> | void, conf?: IMessagingSubscribeConfig): Promise<void>`

Subscribes to a specific topic and registers a handler to process incoming messages.
- **Type Parameter**:
    - `T` - The expected type of the message payload (defaults to `unknown`).
- **Parameters**:
    - `topic` _(string)_ - The topic or channel to listen to.
    - `handler` _(function)_ - An async or sync function that receives:
        - `message` _(T)_ - The deserialized message payload.
        - `sender` _(IMessagingSender)_ - An object providing context about the sender or transport (e.g., to reply or acknowledge).
    - `conf` _(IMessagingSubscribeConfig, optional)_ - Protocol-specific subscription configuration. For example, in a Kafka implementation, this can include options like:
        - `groupId`
        - `allowAutoTopicCreation`
        - `sessionTimeout`
        - And other consumer settings.
- **Returns**: A Promise that resolves when the subscription is successfully established.

### 🔧 Implementations

You can create custom implementations of the Messaging interface for different protocols, such as:
- **KafkaMessaging** - Integration with Apache Kafka
- **MQTTMessaging** - Integration with MQTT brokers
- **AMQPMessaging** - Support for RabbitMQ (AMQP)

Each implementation should conform to the interface and handle the underlying protocol-specific logic internally.

### 📦 Example Usage

```ts
// Example: Using a Kafka implementation

import { Kaapi, createLogger } from '@kaapi/kaapi';
import { KafkaMessaging, KafkaMessagingSender, KafkaMessagingSubscribeConfig } from '@kaapi/kafka-messaging';
import { PartitionAssigners } from 'kafkajs';
import winston from 'winston';

/**
 * Define the expected message structure
 */
interface SignupMessage {
    id: number;
    name: string;
}

/**
 * Kafka consumer configuration
 */
const SUBSCRIBE_CONFIG: KafkaMessagingSubscribeConfig = {
    fromBeginning: false,
    allowAutoTopicCreation: false,
    groupId: 'my-group',
    heartbeatInterval: 3000,
    maxBytes: 10 * 1024 * 1024,
    maxBytesPerPartition: 1 * 1024 * 1024,
    maxWaitTimeInMs: 5000,
    metadataMaxAge: 300_000,
    minBytes: 1,
    partitionAssigners: [PartitionAssigners.roundRobin],
    readUncommitted: true,
    rebalanceTimeout: 60_000,
    retry: { retries: 5 },
    sessionTimeout: 30_000,
};

/**
 * Initialize Kafka messaging
 */
const messaging = new KafkaMessaging({
    brokers: ['localhost:9094'],
    name: 'examples-kaapi-messaging',
    logger: createLogger({
        level: 'debug',
        transports: [
            new winston.transports.Console({
                format: winston.format.combine(
                    winston.format.colorize(),
                    winston.format.splat(),
                    winston.format.simple()
                ),
            }),
        ],
    }),
});

/**
 * Initialize the Kaapi app with messaging
 */
const app = new Kaapi({
    port: 3000,
    host: 'localhost',
    messaging,
});

/**
 * Demonstrates how to subscribe and publish a message
 */
async function runExample(): Promise<void> {
    /**
     * Option 1: Use messaging directly (standalone)
     */
    await messaging.subscribe<SignupMessage>('user-signup', (msg, sender: KafkaMessagingSender) => {
        console.log('🔔 Received signup message (via messaging):', msg);
        console.log('📦 Sender info:', sender);
    }, SUBSCRIBE_CONFIG);

    await messaging.publish<SignupMessage>('user-signup', { id: 123, name: 'Alice' });

    /**
     * Option 2: Use Kaapi app (recommended in app lifecycle)
     */
    await app.subscribe<SignupMessage>(
        'user-signup',
        (msg, sender: KafkaMessagingSender) => {
            console.log('🔔 Received signup message (via app):', msg);
            console.log('📦 Sender info:', sender);
        },
        SUBSCRIBE_CONFIG
    );

    await app.publish<SignupMessage>('user-signup', { id: 456, name: 'Bob' });
}

runExample().catch((err) => {
    console.error('❌ Messaging example failed:', err);
});
```

### ✅ When to Use

Use the Messaging interface when you need:
- Loose coupling between services/modules
- Event-driven or message-based communication
- Protocol-agnostic communication that’s easy to extend or swap

## Extend