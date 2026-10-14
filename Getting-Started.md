# Getting Started

```js
import Server, { HttpServerConfiguration } from '@boo-labs/server';

const server = new Server(
  new HttpServerConfiguration({
    listen: {
      host: '127.0.0.1',
      port: 3000,
    },
  }),
);

server.get('/hello', (exchange) => {
  exchange.response.json({ message: 'Hello, World!' });
});

server.onListen(({ endpoint }) => {
  console.log(`Server listening on ${endpoint.displayUrl}`);
});

server.onError((error) => {
  console.error('Server error:', error);
});

await server.listen();
```

## Next steps

- [[Concepts]] — understand the request lifecycle
- [[Routing]] — register routes and mount routers
- [[Server-Configuration]] — configure transports and features
- [[Lifecycle-and-Events]] — observe server activity
