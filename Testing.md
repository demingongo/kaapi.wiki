# Testing

Kaapi, built on top of Hapi, allows you to test routes **without starting the actual HTTP server**, eliminating the overhead and complexity of dealing with real TCP connections. This approach makes your test suite **faster**, **simpler**, and **more reliable**.

You interact directly with the in-memory Hapi server using `server.inject()`, which simulates HTTP requests internally.

---

## Benefits

* **No TCP overhead** — Faster and less error-prone than real network calls.
* **Isolated testing** — Run tests without binding to a port.
* **Easy setup and teardown** — Test logic is self-contained.

---

## Server Setup

The server logic is defined in `src/server.ts`. The `init()` function initializes the server without starting it.

```ts
// src/server.ts

import { Kaapi } from '@kaapi/kaapi';
import Boom from '@hapi/boom';

const app = new Kaapi({
    port: 3000,
    host: 'localhost',
    loggerOptions: {
        level: 'debug'
    },
    docs: {
        title: 'examples-testing'
    }
});

// Routes
app.route({}, () => Boom.notFound('Nothing here'));

app.route({
    method: 'GET',
    path: '/',
    options: {
        description: 'index'
    }
}, () => 'Hello World!');

// Initialize without starting the server
export async function init() {
    await app.base().initialize();
    return app;
};

export async function start() {
    const { base: server } = await app.listen()
    console.log(`Server running at: ${server.info.uri}`);
    return app;
};
```

---

## Writing a Test

You can write route tests using `Mocha` and `@hapi/code`. Here's an example for testing the root (`/`) route.

```ts
// test/example.test.ts

import { Kaapi } from '@kaapi/kaapi';
import { expect } from '@hapi/code';
import { init } from '../src/server';

describe('GET /', () => {
    let app: Kaapi;

    beforeEach(async () => {
        app = await init();
    });

    afterEach(async () => {
        await app.stop();
    });

    it('responds with 200 /', async () => {
        const res = await app.base().inject({
            method: 'get',
            url: '/'
        });

        expect(res.statusCode).to.equal(200);
        expect(res.result).to.equal('Hello World!');
    });
});
```

> The `.inject()` method allows you to simulate HTTP requests entirely in memory — no actual server is started.

---

## Running Tests

Use `ts-node` to run your TypeScript tests directly. Modify your `package.json`:

```json
"scripts": {
  "test": "mocha --require ts-node/register test/**/*.ts"
}
```

Then run your tests:

```bash
npm test
```

---

## Tip

You can create helper functions or shared test setups if your test suite grows. Avoid using `app.listen()` in tests — prefer `app.base().initialize()` to keep things lightweight.

---

## Summary

Kaapi leverages Hapi's in-memory server testing features, making route testing:

* Fast ✅
* Clean ✅
* Simple ✅

Use `server.inject()` via `app.base()` to simulate real requests without starting an HTTP server.

