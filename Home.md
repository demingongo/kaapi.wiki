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

Another logger can be used by the framework as long as it implements the interface [ILogger](https://github.com/demingongo/kaapi/blob/ba8c818859bd39d7e8691be39bca40d11ad46e38/packages/kaapi/src/services/log.ts#L3) (`import { ILogger } from '@kaapi/kaapi';`).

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

## Docs

## Messaging

## Extend