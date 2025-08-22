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

```ts
import { Kaapi } from '@kaapi/kaapi';

const init = async () => {

    const app = new Kaapi({
        port: 3000,
        host: 'localhost'
    });

    await app.listen();
    console.log('Server running on %s', app.hapi().info.uri);
};

process.on('unhandledRejection', (err) => {

    console.log(err);
    process.exit(1);
});

init();
```