# API Reference

## `Server`

Creates and manages an HTTP server.

```js
new Server(configuration);
```

**Arguments:**

| Name            | Type                 | Description                              |
|-----------------|----------------------|------------------------------------------|
| `configuration` | `ServerConfiguration`| One of the four configuration instances. |

**Throws:**

| Type          | Description                                              |
|---------------|----------------------------------------------------------|
| `ServerError` | The configuration is not a valid `ServerConfiguration`.  |

**Example:**

```js
import Server, { HttpServerConfiguration } from '@boo-labs/server';

const server = new Server(
  new HttpServerConfiguration({
    listen: { port: 3000 },
  }),
);
```

### Server Properties

| Property    | Type          | Description                                                 |
|-------------|---------------|-------------------------------------------------------------|
| `state`     | `ServerState` | Current lifecycle state.                                    |
| `listening` | `boolean`     | Whether the server is listening.                            |
| `ipc`       | `IPCMain`     | The IPC interface. Available while the server is listening. |

#### `server.ipc`

The IPC subsystem. Available while the server is listening.

**Returns:**

`IPCMain`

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
```

See [[IPC]] for details.

### HTTP method registration

`Server` provides convenience methods for registering route middleware. All HTTP method methods share the same signature:

```js
server.get(pathnamePattern, ...middlewares);
```

**Arguments:**

| Name               | Type                                    | Description                                             |
|--------------------|-----------------------------------------|---------------------------------------------------------|
| `pathnamePattern`  | `PathnamePattern \| MiddlewareFunction` | The pathname pattern to match, or the first middleware. |
| `...middlewares`   | `MiddlewareFunction[]`                  | Middleware functions to execute for matching requests.  |

**Returns:**

`this`

**Throws:**

| Type                    | Description                                                                     |
|-------------------------|---------------------------------------------------------------------------------|
| `ServerError`           | The server is not in the `idle` state.                                          |
| `PathnamePatternError`  | The pathname pattern is invalid.                                                |
| `MiddlewareError`       | A middleware is not a function or does not declare exactly two parameters.      |

**Example:**

```js
server.get('/users', listUsers);
```

The following methods are available and share this signature:

| Method            | HTTP method |
|-------------------|-------------|
| `server.get()`    | `GET`       |
| `server.post()`   | `POST`      |
| `server.put()`    | `PUT`       |
| `server.patch()`  | `PATCH`     |
| `server.delete()` | `DELETE`    |
| `server.head()`   | `HEAD`      |
| `server.trace()`  | `TRACE`     |
| `server.query()`  | `QUERY`     |

### `server.use(pathnamePattern, ...middlewares)`

Registers middleware for all HTTP methods.

When the first argument is a string, it is treated as a pathname pattern.
Otherwise, the arguments are treated as middleware functions.

**Arguments:**

| Name               | Type                                    | Description                                             |
|--------------------|-----------------------------------------|---------------------------------------------------------|
| `pathnamePattern`  | `PathnamePattern \| MiddlewareFunction` | The pathname pattern to match, or the first middleware. |
| `...middlewares`   | `MiddlewareFunction[]`                  | Middleware functions to execute.                        |

**Returns:**

`this`

**Throws:**

| Type                   | Description                                          |
|------------------------|------------------------------------------------------|
| `ServerError`          | The server is not in the `idle` state.               |
| `PathnamePatternError` | The pathname pattern is invalid.                     |
| `MiddlewareError`      | A middleware is invalid.                             |

**Example:**

```js
server.use(requestLogger);
server.use('/api', authenticate);
```

### `server.mount(pathnamePattern, router)`

Mounts a router at a pathname prefix.

**Arguments:**

| Name              | Type              | Description                                     |
|-------------------|-------------------|-------------------------------------------------|
| `pathnamePattern` | `PathnamePattern` | Pathname prefix where the router is mounted.    |
| `router`          | `Router`          | The router instance to mount.                   |

**Returns:**

`this`

**Throws:**

| Type                   | Description                                          |
|------------------------|------------------------------------------------------|
| `ServerError`          | The server is not in the `idle` state.               |
| `PathnamePatternError` | The pathname pattern is invalid.                     |
| `ServerError`          | The router is not a `Router` instance.               |

**Example:**

```js
const api = new Router();

api.get('/users', listUsers);

server.mount('/api', api);
```

### `server.notFound(handler)`

Registers a handler for requests that do not match any route.

**Arguments:**

| Name      | Type              | Description                                                |
|-----------|-------------------|------------------------------------------------------------|
| `handler` | `NotFoundHandler` | The handler to invoke. Must declare exactly one parameter. |

**Returns:**

`this`

**Throws:**

| Type          | Description                                                                     |
|---------------|---------------------------------------------------------------------------------|
| `ServerError` | The server is not in the `idle` state.                                          |
| `ServerError` | The handler is not a function or does not declare exactly one parameter.        |

**Example:**

```js
server.notFound((exchange) => {
  exchange.response.status(404).json({ error: 'Not Found' });
});
```

### `server.systemError(handler)`

Registers a handler for errors raised during exchange processing.

**Arguments:**

| Name      | Type                 | Description                                                |
|-----------|----------------------|------------------------------------------------------------|
| `handler` | `SystemErrorHandler` | The handler to invoke. Must declare exactly two parameters.|

**Returns:**

`this`

**Throws:**

| Type          | Description                                                                     |
|---------------|---------------------------------------------------------------------------------|
| `ServerError` | The server is not in the `idle` state.                                          |
| `ServerError` | The handler is not a function or does not declare exactly two parameters.       |

**Example:**

```js
server.systemError((error, exchange) => {
  exchange.response.status(500).json({ error: 'Internal Server Error' });
});
```

### `server.listen()`

Starts the server.

**Returns:**

`Promise<void>`

**Throws:**

| Type          | Description                                          |
|---------------|------------------------------------------------------|
| `ServerError` | The server is not in a state that allows listening.  |
| `ServerError` | The server failed to start.                          |

**Example:**

```js
await server.listen();
```

### `server.close()`

Stops the server and releases network resources.

**Returns:**

`Promise<void>`

**Throws:**

| Type          | Description                          |
|---------------|--------------------------------------|
| `ServerError` | The server is not listening.         |
| `ServerError` | The server failed to close.          |

**Example:**

```js
await server.close();
```

### Event methods

`Server` provides three ways to manage event subscriptions:

| Method                 | Description                     |
|------------------------|---------------------------------|
| `on(event, listener)`  | Registers a listener.           |
| `once(event, listener)`| Registers a one-time listener.  |
| `off(event, listener)` | Removes a listener.             |

All three return the server instance.

```js
const listener = (info) => {
  console.log('Exchange ended:', info.id);
};

server.on('exchange:end', listener);
server.off('exchange:end', listener);
```

For convenience, dedicated methods are also available:

| Method                     | Event              |
|----------------------------|--------------------|
| `onListen(listener)`       | `'listen'`         |
| `onClose(listener)`        | `'close'`          |
| `onError(listener)`        | `'error'`          |
| `onExchangeStart(listener)`| `'exchange:start'` |
| `onExchangeEnd(listener)`  | `'exchange:end'`   |
| `onExchangeError(listener)`| `'exchange:error'` |

These methods return the server instance.

### `Symbol.asyncDispose`

Supports asynchronous disposal via `await using`.

See [[Resource-Management]] for details.

---

## `Router`

Creates a reusable routing layer.

```js
new Router();
```

**Returns:**

A new `Router` instance.

**Example:**

```js
const router = new Router();

router.get('/users', listUsers);
router.post('/users', createUser);
```

**HTTP method registration:**

`Router` provides the same HTTP method methods as `Server`, plus `all()`.
All HTTP method methods share the same signature:

```js
router.get(pathnamePattern, ...middlewares);
```

**Arguments:**

| Name              | Type                   | Description                                            |
|-------------------|------------------------|--------------------------------------------------------|
| `pathnamePattern` | `PathnamePattern`      | The pathname pattern to match.                         |
| `...middlewares`  | `MiddlewareFunction[]` | Middleware functions to execute for matching requests. |

**Returns:**

`this`

**Throws:**

| Type                   | Description                                                            |
|------------------------|------------------------------------------------------------------------|
| `PathnamePatternError` | The pathname pattern is invalid.                                       |
| `MiddlewareError`      | A middleware is invalid.                                               |
| `RouterError`          | A route is already registered for the method and pathname pattern.     |

**Example:**

```js
router.get('/users', listUsers);
```

The following methods are available and share this signature:

| Method            | HTTP method |
|-------------------|-------------|
| `router.get()`    | `GET`       |
| `router.post()`   | `POST`      |
| `router.put()`    | `PUT`       |
| `router.patch()`  | `PATCH`     |
| `router.delete()` | `DELETE`    |
| `router.head()`   | `HEAD`      |
| `router.trace()`  | `TRACE`     |
| `router.query()`  | `QUERY`     |

### `router.all(pathnamePattern, ...middlewares)`

Registers middleware for all HTTP methods matching the pathname pattern.

**Arguments:**

| Name              | Type                   | Description                              |
|-------------------|------------------------|------------------------------------------|
| `pathnamePattern` | `PathnamePattern`      | The pathname pattern to match.           |
| `...middlewares`  | `MiddlewareFunction[]` | Middleware functions to execute.         |

**Returns:**

`this`

**Throws:**

| Type                   | Description                                                       |
|------------------------|-------------------------------------------------------------------|
| `PathnamePatternError` | The pathname pattern is invalid.                                  |
| `MiddlewareError`      | A middleware is invalid.                                          |
| `RouterError`          | An `all()` registration already exists for the pathname pattern.  |

**Example:**

```js
router.all('/users', authenticate);
```

### `router.use(...middlewares)`

Registers middleware for all routes in the router.

Unlike `server.use()`, `Router.use()` does not accept a pathname pattern.
It only accepts middleware functions.

**Arguments:**

| Name              | Type                   | Description                                     |
|-------------------|------------------------|-------------------------------------------------|
| `...middlewares`  | `MiddlewareFunction[]` | Middleware functions to execute for all routes. |

**Returns:**

`this`

**Throws:**

| Type              | Description                  |
|-------------------|------------------------------|
| `MiddlewareError` | A middleware is invalid.     |

**Example:**

```js
router.use(authenticate);
```

### Mounting

Routers are mounted on a server using `Server.mount()`. A router cannot be mounted on another router.

See [`server.mount()`](#servermountpathnamepattern-router) for details.

---

## Configuration classes

The four configuration classes are documented in [[Server-Configuration#Implementations]].
