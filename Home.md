# boo-labs

A collection of zero-dependency JavaScript packages for building server-side and client-side applications with Node.js and WebSocket-based communication.

## Packages

| Package                                                                          | Description                                                                                   |
|----------------------------------------------------------------------------------|-----------------------------------------------------------------------------------------------|
| [`@boo-labs/server`](https://www.npmjs.com/package/@boo-labs/server)             | A zero-dependency HTTP server for Node.js with routing, middleware, and built-in IPC support. |
| [`@boo-labs/ipc-renderer`](https://www.npmjs.com/package/@boo-labs/ipc-renderer) | Client-side IPC communication with a `@boo-labs/server` instance.                             |

## Documentation

### Server

- [[Installation]]
- [[Getting-Started]]
- [[Concepts]]
- [[Routing]]
- [[Server-Configuration]]
- [[Lifecycle-and-Events]]
- [[Resource-Management]]
- [[API-Reference]]
- [[IPC]]
- [[Errors]]

### Integrations

Optional integrations (when available):

- Winston logging
- IPC renderer / client bindings

## Package

```bash
npm install @boo-labs/server
```

```bash
npm install @boo-labs/ipc-renderer
```

Full source and issues: [vgbr-dev/boo-labs](https://github.com/vgbr-dev/boo-labs)
