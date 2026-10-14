# Errors

Most public APIs in `@boo-labs/server` signal failures by throwing errors that extend `Error` and expose a stable, machine-readable `code` property.

```js
try {
  new HttpServerConfiguration({
    listen: { port: -1 },
  });
} catch (error) {
  console.error(error.code);    // 'INVALID_PORT_RANGE'
  console.error(error.message); // 'port must be an integer between 0 and 65535, received: -1.'
}
```

## Error types

Each error type corresponds to a domain of the public API:

| Type                       | Domain                                       |
|----------------------------|----------------------------------------------|
| `ServerConfigurationError` | Server configuration validation.             |
| `RequestError`             | Incoming request processing.                 |
| `ResponseError`            | Outgoing response construction.              |
| `RouterError`              | Router route registration.                   |
| `PathnamePatternError`     | Pathname pattern validation.                 |
| `MiddlewareError`          | Middleware validation.                       |
| `ServerError`              | Server lifecycle and state transitions.      |
| `IPCError`                 | IPC operations.                              |

All error types are exported from the package's TypeScript declarations and extend the native `Error` class. The `code` property is stable across versions for a given error condition.

## Error codes

Each error type exposes a set of predefined codes. These codes are documented separately in the project's wiki:

- [Error codes reference](https://github.com/vgbr-dev/boo-labs/wiki/Errors)

The README documents the **conditions** under which each API throws. Refer to the wiki for the exact `code` value associated with each condition.
