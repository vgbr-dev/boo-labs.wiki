# Installation

## Requirements

- Node.js 22 or later.

## Install

```bash
npm install @boo-labs/server
```

## Imports

`@boo-labs/server` is an ECMAScript module (ESM).

```js
import Server, {
  Router,
  HttpServerConfiguration,
  HttpsServerConfiguration,
  Http2CleartextServerConfiguration,
  Http2SecureServerConfiguration,
} from '@boo-labs/server';
```

## Exported types

The package includes TypeScript declarations for its public API.

### Routing and exchange types

- `Exchange`
- `Request`
- `RequestHeaders`
- `Response`
- `MiddlewareFunction`
- `NextFunction`
- `NotFoundHandler`
- `SystemErrorHandler`
- `PathnamePattern`

### Listen event types

- `Address`
- `Endpoint`
- `ListenEventData`
- `CloseEventData`

### Lifecycle event types

- `ExchangeStartInfo`
- `ExchangeEndInfo`
- `ExchangeErrorInfo`

### Server types

- `ServerState`
- `HTTPMethod`
- `Protocol`
- `Transport`
- `BodyKind`

### Configuration types

- `HttpServerConfigurationOptions`
- `HttpsServerConfigurationOptions`
- `Http2CleartextServerConfigurationOptions`
- `Http2SecureServerConfigurationOptions`
- `ServerConfiguration`

### IPC types

- `IPCMain`

These are TypeScript declarations for consumers and do not require TypeScript at runtime.
