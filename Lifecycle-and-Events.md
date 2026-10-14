# Lifecycle and Events

`Server` exposes lifecycle methods and events for observing server activity.

## Starting and stopping

```js
await server.listen();

// Application work...

await server.close();
```

`listen()` starts the server, while `close()` initiates its shutdown. Both return promises.

## Server states

The server transitions through the following lifecycle states:

| State       | Description                                             |
|-------------|---------------------------------------------------------|
| `idle`      | Initial state. The server has not started.              |
| `starting`  | The server is starting up.                              |
| `listening` | The server is listening for incoming connections.       |
| `stopping`  | The server is shutting down.                            |
| `closed`    | The server has closed.                                  |
| `error`     | The server encountered an error and cannot continue.    |

The current state is available through the `state` property. The `listening` property indicates whether the server is currently accepting connections.

## Server events

Subscribe to events using `on()`, `once()`, or remove listeners using
`off()`.

| Event            | Description                                      |
|------------------|--------------------------------------------------|
| `listen`         | The server has successfully started listening.   |
| `close`          | The server has closed.                           |
| `error`          | A server error has occurred.                     |
| `exchange:start` | Emitted when an HTTP exchange begins processing. |
| `exchange:end`   | An HTTP exchange has ended.                      |
| `exchange:error` | Emitted when an HTTP exchange fails.             |

For convenience, `Server` also exposes dedicated subscription methods:

- `onListen()`
- `onClose()`
- `onError()`
- `onExchangeStart()`
- `onExchangeEnd()`
- `onExchangeError()`

These methods return the server instance.

## `listen` event

Emitted when the server has successfully started listening.

```js
server.onListen(({ address, endpoint, elapsed }) => {
  console.log(`Server listening at ${endpoint.displayUrl} in ${elapsed}ms`);
  console.log(`Bound to ${address} (${address.family})`);
  // Bound to [::1]:3000 (IPv6)
});
```

**Payload:**

| Property   | Type       | Description                                           |
|------------|------------|-------------------------------------------------------|
| `address`  | `Address`  | The network address where the server is listening.    |
| `endpoint` | `Endpoint` | The complete application endpoint.                    |
| `elapsed`  | `number`   | Elapsed time in milliseconds since listening started. |

### `Address`

`Address` represents the network address assigned to the running server. It is an immutable value object provided by the runtime. Consumers do not construct addresses.

**Properties:**

| Property      | Type     | Description                                                                    |
|---------------|----------|--------------------------------------------------------------------------------|
| `address`     | `string` | The bound IP address.                                                          |
| `port`        | `number` | The bound TCP port.                                                            |
| `family`      | `string` | The IP address family (`IPv4` or `IPv6`).                                      |
| `displayHost` | `string` | A display-friendly hostname; loopback addresses are normalized to `localhost`. |

**Methods:**

| Method       | Returns       | Description                                           |
|--------------|---------------|-------------------------------------------------------|
| `toObject()` | `AddressInfo` | Returns a plain object representation of the address. |
| `toJSON()`   | `AddressInfo` | Used automatically by `JSON.stringify()`.             |
| `toString()` | `string`      | Returns the canonical `host:port` representation.     |

`Address` supports JSON serialization and string coercion.

```js
address.toString();       // '127.0.0.1:3000' or '[::1]:3000'
JSON.stringify(address);  // { address, port, family, displayHost }
`${address}`;             // '127.0.0.1:3000'
```

### `Endpoint`

`Endpoint` represents the complete application endpoint. It combines the application-layer protocol with the bound network address. It is an immutable value object provided by the runtime. Consumers do not construct endpoints.

**Properties:**

| Property      | Type                | Description                                                                    |
|---------------|---------------------|--------------------------------------------------------------------------------|
| `protocol`    | `'http' \| 'https'` | The application-layer protocol.                                                |
| `address`     | `string`            | The bound IP address.                                                          |
| `port`        | `number`            | The bound TCP port.                                                            |
| `family`      | `string`            | The IP address family (`IPv4` or `IPv6`).                                      |
| `displayHost` | `string`            | A display-friendly hostname; loopback addresses are normalized to `localhost`. |
| `displayUrl`  | `string`            | A display-friendly application URL.                                            |

**Methods:**

| Method       | Returns        | Description                                            |
|--------------|----------------|--------------------------------------------------------|
| `toObject()` | `EndpointData` | Returns a plain object representation of the endpoint. |
| `toJSON()`   | `EndpointData` | Used automatically by `JSON.stringify()`.              |
| `toString()` | `string`       | Returns the canonical URL representation.              |

`Endpoint` supports JSON serialization and string coercion.

```js
endpoint.displayUrl;       // 'http://localhost:3000'
endpoint.toString();       // 'http://127.0.0.1:3000'
JSON.stringify(endpoint);  // { protocol, address, port, family, displayHost, displayUrl }
`${endpoint}`;             // 'http://127.0.0.1:3000'
```

## `close` event

Emitted when the server has closed.

```js
server.onClose(({ elapsed }) => {
  console.log(`Server closed in ${elapsed}ms`);
});
```

**Payload:**

| Property  | Type     | Description                                        |
|-----------|----------|----------------------------------------------------|
| `elapsed` | `number` | Elapsed time in milliseconds since shutdown began. |

## `error` event

Emitted when a server-level error occurs.

```js
server.onError((error) => {
  console.error('Server error:', error);
});
```

**Payload:**

The payload is an `Error` instance.

## `exchange:start` event

Emitted when an HTTP exchange begins processing.

```js
server.onExchangeStart((info) => {
  console.log('Exchange started:', info.id);
  console.log('Request:', info.request.method, info.request.pathname);
});
```

**Payload:**

| Property              | Type        | Description                                      |
|-----------------------|-------------|--------------------------------------------------|
| `id`                  | `string`    | Unique identifier for the exchange.              |
| `traceId`             | `string`    | W3C trace identifier for the exchange.           |
| `request.method`      | `string`    | HTTP method of the incoming request.             |
| `request.pathname`    | `string`    | Pathname of the incoming request.                |
| `response`            | `object`    | Response metadata.                               |
| `response.statusCode` | `number`    | The status code assigned to the response.        |
| `timing.startedAt`    | `number`    | Monotonic timestamp when the exchange started.   |
| `timing.endedAt`      | `undefined` | Not available while the exchange is in progress. |
| `timing.duration`     | `undefined` | Not available while the exchange is in progress. |
| `outcome`             | `'pending'` | The exchange is still being processed.           |
| `error`               | `undefined` | No error has been recorded at this stage.        |

## `exchange:error` event

Emitted when an error occurs during exchange processing, before the exchange reaches a terminal state.

An exchange can emit `exchange:error` and later emit `exchange:end`. The `exchange:error` event carries a **non-terminal** snapshot: the exchange has encountered an error, but processing may still complete.

```js
server.onExchangeError((info) => {
  console.error('Exchange failed:', info.id, info.error);
  console.log('Request:', info.request.method, info.request.pathname);
});
```

**Payload:**

| Property              | Type        | Description                                      |
|-----------------------|-------------|--------------------------------------------------|
| `id`                  | `string`    | Unique identifier for the exchange.              |
| `traceId`             | `string`    | W3C trace identifier for the exchange.           |
| `request.method`      | `string`    | HTTP method of the incoming request.             |
| `request.pathname`    | `string`    | Pathname of the incoming request.                |
| `response`            | `object`    | Response metadata.                               |
| `response.statusCode` | `number`    | The status code assigned at this point.          |
| `timing.startedAt`    | `number`    | Monotonic timestamp when the exchange started.   |
| `timing.endedAt`      | `undefined` | Not available in a non-terminal snapshot.        |
| `timing.duration`     | `undefined` | Not available in a non-terminal snapshot.        |
| `outcome`             | `'error'`   | The exchange has encountered an error.           |
| `error`               | `Error`     | The error that occurred.                         |

## `exchange:end` event

Emitted when an HTTP exchange reaches a terminal state.

The `exchange:end` event carries a **terminal** snapshot. Timing information is always fully populated. The `error` property is `undefined` when the exchange completed successfully.

```js
server.onExchangeEnd((info) => {
  console.log('Exchange completed:', info.id, info.outcome);
  console.log('Duration:', info.timing.duration, 'ms');
});
```

**Payload:**

| Property              | Type                   | Description                                                                  |
|-----------------------|------------------------|------------------------------------------------------------------------------|
| `id`                  | `string`               | Unique identifier for the exchange.                                          |
| `traceId`             | `string`               | W3C trace identifier for the exchange.                                       |
| `request.method`      | `string`               | HTTP method of the incoming request.                                         |
| `request.pathname`    | `string`               | Pathname of the incoming request.                                            |
| `response`            | `object`               | Response metadata.                                                           |
| `response.statusCode` | `number`               | The status code assigned to the response.                                    |
| `timing.startedAt`    | `number`               | Monotonic timestamp when the exchange started.                               |
| `timing.endedAt`      | `number`               | Monotonic timestamp when the exchange ended.                                 |
| `timing.duration`     | `number`               | Elapsed time in milliseconds.                                                |
| `outcome`             | `'success' \| 'error'` | Processing outcome.                                                          |
| `error`               | `Error \| undefined`   | The error that caused failure, or `undefined` when `outcome` is `'success'`. |

## Event subscription

Use `on()`, `once()`, and `off()` to manage event subscriptions. Each
method returns the server instance.

```js
const listener = (info) => {
  console.log('Exchange ended:', info.id);
};

server.on('exchange:end', listener);
server.off('exchange:end', listener);
```
