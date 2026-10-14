# IPC

`@boo-labs/server` provides an IPC API for communication between the server and connected clients over WebSocket. The API supports named channels for request-response operations (`invoke`) and one-way events (`event`).

The IPC subsystem is exposed through `server.ipc`. It is available only while the server is listening.

## Accessing IPC

`server.ipc` returns the IPC interface when the server is listening. If the server is not listening, accessing `server.ipc` throws `ServerError`.

**Throws:**

| Type          | Description                                  |
|---------------|----------------------------------------------|
| `ServerError` | The server is not currently listening.       |

**Example:**

```js
await server.listen();

server.ipc.handle('users:get', async (id) => {
  return usersRepository.findById(id);
});

server.ipc.on('analytics:event', (event) => {
  analytics.record(event);
});
```

## Endpoint

The IPC endpoint is fixed at `/ipc`. Clients connect through WebSocket and exchange JSON messages using the IPC protocol.

## Transport support

IPC relies on WebSocket upgrades. If the selected transport does not provide WebSocket upgrade support, the IPC interface cannot accept connections even when the server is listening.

## Invoke handlers

`server.ipc.handle(channel, handler)` registers a handler for a named channel. The handler receives the request data and may return a value or a promise. Successful results are serialized into the protocol response.

Handlers registered for different channels can execute concurrently. Requests are not serialized through a global queue.

Registering a handler for an existing channel replaces the previous handler.

**Arguments:**

| Name      | Type         | Description                                              |
|-----------|--------------|----------------------------------------------------------|
| `channel` | `string`     | Name of the IPC channel. Must be a non-empty string.     |
| `handler` | `IPCHandler` | Function invoked when a request targets the channel.     |

**Returns:**

`this`

**Throws:**

| Type       | Description                                |
|------------|--------------------------------------------|
| `IPCError` | The channel is not a non-empty string.     |
| `IPCError` | The handler is not a function.             |
| `IPCError` | The IPC subsystem has been closed.         |

**Example:**

```js
server.ipc.handle('users:get', async (id) => {
  const user = await usersRepository.findById(id);

  if (!user) {
    throw new Error('User not found');
  }

  return user;
});
```

### Removing handlers

`server.ipc.removeHandler(channel)` removes a registered handler.

**Arguments:**

| Name      | Type     | Description                  |
|-----------|----------|------------------------------|
| `channel` | `string` | Name of the IPC channel.     |

**Returns:**

`this`

**Throws:**

| Type       | Description                                |
|------------|--------------------------------------------|
| `IPCError` | The channel is not a non-empty string.     |
| `IPCError` | The IPC subsystem has been closed.         |

**Example:**

```js
server.ipc.removeHandler('users:get');
```

## Event listeners

`server.ipc.on(channel, listener)` registers a listener for events received on a channel. Multiple listeners can be registered for the same channel.

Listener failures are isolated so that an exception in one listener does not prevent the remaining listeners from being invoked.

**Arguments:**

| Name       | Type               | Description                                                |
|------------|--------------------|------------------------------------------------------------|
| `channel`  | `string`           | Name of the IPC event channel.                             |
| `listener` | `IPCEventListener` | Function invoked when an event is emitted for the channel. |

**Returns:**

`this`

**Throws:**

| Type       | Description                                |
|------------|--------------------------------------------|
| `IPCError` | The channel is not a non-empty string.     |
| `IPCError` | The listener is not a function.            |
| `IPCError` | The IPC subsystem has been closed.         |

**Example:**

```js
server.ipc.on('notification', (data) => {
  console.log('Notification received:', data);
});
```

### Removing listeners

`server.ipc.off(channel, listener)` removes a previously registered listener.

**Arguments:**

| Name       | Type               | Description                          |
|------------|--------------------|--------------------------------------|
| `channel`  | `string`           | Name of the IPC event channel.       |
| `listener` | `IPCEventListener` | The listener to remove.              |

**Returns:**

`this`

**Throws:**

| Type       | Description                                |
|------------|--------------------------------------------|
| `IPCError` | The channel is not a non-empty string.     |
| `IPCError` | The listener is not a function.            |
| `IPCError` | The IPC subsystem has been closed.         |

**Example:**

```js
const listener = (data) => console.log(data);

server.ipc.on('notification', listener);
server.ipc.off('notification', listener);
```

## Wire protocol

The IPC protocol uses JSON messages transmitted as WebSocket text frames.

### Invoke request

```json
{
  "type": "invoke",
  "channel": "users:get",
  "id": "42",
  "data": { "id": 1 }
}
```

The client supplies `id` to correlate the response with its request.

### Event request

```json
{
  "type": "event",
  "channel": "notification",
  "data": { "msg": "hello" }
}
```

Events are one-way messages and do not produce a response.

### Successful response

```json
{
  "type": "response",
  "id": "42",
  "result": { "id": 1, "name": "Alice" }
}
```

### Error response

```json
{
  "type": "response",
  "id": "42",
  "error": {
    "code": "IPC_HANDLER_ERROR",
    "message": "User not found"
  }
}
```

A failed invocation produces an error response when its request identifier can be recovered. Thrown `Error` instances use `IPC_HANDLER_ERROR` and their message. Error-like values with `code` and `message` properties may preserve those values.

## Lifecycle

The IPC subsystem is closed when the server closes. Existing connections are closed, and registered handlers and listeners are cleared.

Operations performed after IPC has closed throw `IPCError`.
