# Resource Management

`Server` implements `Symbol.asyncDispose`, allowing it to participate in
JavaScript's explicit resource management syntax when supported by the
Node.js runtime.

```js
import Server, { HttpServerConfiguration } from '@boo-labs/server';

async function runApplication() {
  await using server = new Server(
    new HttpServerConfiguration({
      listen: {
        port: 3000,
        host: '127.0.0.1',
      },
    }),
  );

  server.get('/hello', (exchange) => {
    exchange.response.text('Hello!');
  });

  await server.listen();

  // Perform application work while the server is active.
}
```

When execution leaves the scope containing the resource declaration, asynchronous disposal is awaited. If the server is listening or starting, `close()` is called. Otherwise, disposal has no effect.

Explicit resource management is an opt-in feature. It requires a Node.js version that supports `using` / `await using` and `Symbol.asyncDispose`. If your runtime does not support it, use `listen()` and `close()` directly.
