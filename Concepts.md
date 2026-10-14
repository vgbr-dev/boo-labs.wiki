# Concepts

## Exchange

An `Exchange` represents a single HTTP transaction. It couples the incoming
request with its outgoing response and exposes shared per-request state,
correlation identifiers, and a cancellation signal.

Exchanges are created by the runtime and passed to middleware functions and
handlers. Consumers do not construct exchanges.

```js
server.get('/hello', async (exchange) => {
  exchange.response.json({ message: 'Hello, World!' });
});
```

### Properties

| Property    | Type                      | Description                                                                 |
|-------------|---------------------------|-----------------------------------------------------------------------------|
| `id`        | `string`                  | Unique identifier assigned to the exchange.                                 |
| `traceId`   | `string`                  | W3C trace identifier associated with the exchange.                          |
| `spanId`    | `string`                  | W3C span identifier associated with the server's own span.                  |
| `signal`    | `AbortSignal`             | Cancellation signal for the exchange.                                       |
| `startedAt` | `number`                  | Monotonic timestamp captured when the exchange was created.                 |
| `request`   | `Request`                 | Incoming request.                                                           |
| `response`  | `Response`                | Outgoing response.                                                          |
| `state`     | `Record<string, unknown>` | Mutable per-request state shared between middleware layers.                 |

#### `state`

A plain object used to share request-scoped data between middleware layers.
The same `state` instance is available throughout the exchange lifecycle.

Use `state` for request-scoped data. Avoid using it for application-wide
mutable state.

```js
server.use(async (exchange, next) => {
  exchange.state.requestStartedAt = Date.now();

  await next();
});
```

### Methods

#### `exchange.abort()`

Signals the exchange's cancellation signal. Callers awaiting `exchange.signal`
receive the `abort` event. Subsequent calls have no effect.

**Returns:**

`void`

**Example:**

```js
exchange.abort();
```

---

## Request

A `Request` is an immutable, transport-independent view of an incoming HTTP
message. It exposes normalized request metadata and lazy body access.

Requests are produced by the runtime and exposed as `exchange.request`.
Consumers do not construct requests.

HTTP/2 pseudo-headers are consumed internally and are not exposed through
the request API.

### Request Properties

| Property      | Type                  | Description                                                                 |
|---------------|-----------------------|-----------------------------------------------------------------------------|
| `pathname`    | `string`              | The path component of the request URL.                                      |
| `method`      | `string`              | The HTTP method, normalized to uppercase.                                   |
| `url`         | `string \| undefined` | The request target as provided by the transport.                            |
| `headers`     | `RequestHeaders`      | An immutable, case-insensitive view of the request headers.                 |
| `ip`          | `string \| undefined` | The resolved client IP address.                                             |
| `hostname`    | `string`              | The request hostname.                                                       |
| `query`       | `URLSearchParams`     | A copy of the parsed query parameters.                                      |
| `contentType` | `string \| null`      | The full `Content-Type` header value, or `null` when absent.                |
| `mediaType`   | `string \| null`      | The normalized media type, or `null` when absent.                           |
| `protocol`    | `'http' \| 'https'`   | The resolved protocol scheme.                                               |
| `isSecure`    | `boolean`             | Whether the request resolved to an `https` scheme.                          |
| `httpVersion` | `string \| undefined` | The HTTP version used by the request.                                       |

#### `headers`

The `headers` property exposes an immutable, case-insensitive view of the
incoming request headers. It provides:

| Method       | Returns                                                       | Description                                           |
|--------------|---------------------------------------------------------------|-------------------------------------------------------|
| `get(name)`  | `string \| string[] \| undefined`                             | Returns the header value, or `undefined` when absent. |
| `has(name)`  | `boolean`                                                     | Checks whether the header exists.                     |
| `getNames()` | `string[]`                                                    | Returns the normalized header names.                  |
| `entries()`  | `IterableIterator<[string, string \| string[] \| undefined]>` | Iterates over `[name, value]` pairs.                  |

The headers view is also directly iterable with `for...of`.

```js
const contentType = exchange.request.headers.get('content-type');

for (const [name, value] of exchange.request.headers) {
  console.log(name, value);
}
```

### Request Methods

#### `request.getHeader(name)`

Returns a request header by name. Header names are matched case-insensitively.

**Arguments:**

| Name   | Type     | Description           |
|--------|----------|-----------------------|
| `name` | `string` | The HTTP header name. |

**Returns:**

`string | string[] | undefined` — The header value, or `undefined` when the
header does not exist.

**Example:**

```js
const authorization = exchange.request.getHeader('authorization');
```

#### `request.body()`

Returns the parsed request body.

The request body is consumed at most once. Concurrent calls share the same
in-flight parsing operation. The parsed result is cached and returned on
subsequent calls. If parsing fails, the error is also cached and rethrown
on subsequent calls.

**Returns:**

`Promise<unknown>` — The parsed request body, or `null` when the request
has no body.

**Throws:**

| Type           | Description                                              |
|----------------|----------------------------------------------------------|
| `RequestError` | The request media type is not supported.                 |
| `RequestError` | The request body exceeds the configured limit.           |
| `RequestError` | The request body could not be parsed.                    |
| `RequestError` | The request body stream failed while being read.         |

When the request body exceeds the configured `bodyLimit`, reading the
body fails with `RequestError`. The connection may be closed without a
normal error response.

**Example:**

```js
server.post('/users', async (exchange) => {
  const body = await exchange.request.body();

  exchange.response.status(201).json({ received: body });
});
```

#### Supported media types

`body()` parses the following media types:

| Media type                              | Result                          |
|-----------------------------------------|---------------------------------|
| `application/json`                      | Parsed JSON value               |
| `application/*+json`                    | Parsed JSON value               |
| `application/x-www-form-urlencoded`     | Parsed key/value object         |
| `multipart/form-data`                   | Parsed multipart representation |

Other media types raise `RequestError`.

---

## Response

A `Response` represents an outgoing HTTP response. It is built progressively
by configuring its status, headers, and body. Body description methods do
not send anything to the client. Only `end()` materializes the configured
response and sends it.

Responses are produced by the runtime and exposed as `exchange.response`.
Consumers do not construct responses.

A response can describe at most one body. Once a body has been described,
another body description method throws `BODY_ALREADY_DESCRIBED`.

### Response Properties

| Property      | Type                             | Description                                                         |
|---------------|----------------------------------|---------------------------------------------------------------------|
| `statusCode`  | `number`                         | The HTTP status code configured for the response.                   |
| `statusText`  | `string`                         | The standard reason phrase associated with the current status code. |
| `isCommitted` | `boolean`                        | Whether the response has entered the committed state.               |
| `bodyKind`    | `'none' \| 'buffer' \| 'stream'` | The current body state.                                             |
| `bodyLength`  | `number \| undefined`            | Byte length of the described buffered body, or `undefined`.         |

### Response Methods

#### `response.status(code)`

Sets the HTTP status code. The status code must be a supported final HTTP
status code. Informational status codes (`1xx`) are not supported.

**Arguments:**

| Name   | Type     | Description           |
|--------|----------|-----------------------|
| `code` | `number` | The HTTP status code. |

**Returns:**

`this`

**Throws:**

| Type            | Description                                                   |
|-----------------|---------------------------------------------------------------|
| `ResponseError` | The response has already been committed.                      |
| `ResponseError` | The status code is invalid or unsupported.                    |
| `ResponseError` | An empty-body status was set after a body had been described. |

**Example:**

```js
exchange.response.status(201);
```

#### `response.setHeader(name, value)`

Sets a response header. Calling this method replaces any existing value for
the same header name.

Once a body has been described and a `Content-Type` header has been
established, that header cannot be replaced.

**Arguments:**

| Name    | Type                                       | Description            |
|---------|--------------------------------------------|------------------------|
| `name`  | `string`                                   | The HTTP header name.  |
| `value` | `string \| number \| (string \| number)[]` | The HTTP header value. |

**Returns:**

`this`

**Throws:**

| Type            | Description                                   |
|-----------------|-----------------------------------------------|
| `ResponseError` | The response has already been committed.      |
| `ResponseError` | The header name is invalid.                   |
| `ResponseError` | The header value is invalid.                  |
| `ResponseError` | The `Content-Type` header is already locked.  |

**Example:**

```js
exchange.response.setHeader('Content-Type', 'application/json');
```

#### `response.setHeaders(headers)`

Sets multiple response headers. Existing values are replaced when the
supplied object contains the same header name.

**Arguments:**

| Name      | Type                                                       | Description                  |
|-----------|------------------------------------------------------------|------------------------------|
| `headers` | `Record<string, string \| number \| (string \| number)[]>` | The response headers to set. |

**Returns:**

`this`

**Throws:**

| Type            | Description                                   |
|-----------------|-----------------------------------------------|
| `ResponseError` | The response has already been committed.      |
| `ResponseError` | The headers value is not a plain object.      |
| `ResponseError` | A header name is invalid.                     |
| `ResponseError` | A header value is invalid.                    |
| `ResponseError` | The `Content-Type` header is already locked.  |

**Example:**

```js
exchange.response.setHeaders({
  'Content-Type': 'application/json',
  'Cache-Control': 'no-store',
});
```

#### `response.appendHeader(name, value)`

Appends a value to an existing header or creates the header when it does
not exist. Existing scalar values are converted to an array when another
value is appended.

**Arguments:**

| Name    | Type               | Description           |
|---------|--------------------|-----------------------|
| `name`  | `string`           | The HTTP header name. |
| `value` | `string \| number` | The value to append.  |

**Returns:**

`this`

**Throws:**

| Type            | Description                                   |
|-----------------|-----------------------------------------------|
| `ResponseError` | The response has already been committed.      |
| `ResponseError` | The header name is invalid.                   |
| `ResponseError` | The header value is invalid.                  |
| `ResponseError` | The `Content-Type` header is already locked.  |

**Example:**

```js
exchange.response
  .appendHeader('Set-Cookie', 'session=abc')
  .appendHeader('Set-Cookie', 'theme=dark');
```

#### `response.getHeader(name)`

Returns the value of a response header. When the header value is an array,
a copy is returned.

**Arguments:**

| Name   | Type     | Description           |
|--------|----------|-----------------------|
| `name` | `string` | The HTTP header name. |

**Returns:**

`string | number | (string | number)[] | undefined`

**Example:**

```js
const contentType = exchange.response.getHeader('Content-Type');
```

#### `response.hasHeader(name)`

Checks whether a response header exists.

**Arguments:**

| Name   | Type     | Description           |
|--------|----------|-----------------------|
| `name` | `string` | The HTTP header name. |

**Returns:**

`boolean`

**Example:**

```js
if (exchange.response.hasHeader('ETag')) {
  // The response already defines an ETag.
}
```

#### `response.removeHeader(name)`

Removes a response header. Removing a header that does not exist has no
effect.

**Arguments:**

| Name   | Type     | Description           |
|--------|----------|-----------------------|
| `name` | `string` | The HTTP header name. |

**Returns:**

`this`

**Throws:**

| Type            | Description                                   |
|-----------------|-----------------------------------------------|
| `ResponseError` | The response has already been committed.      |
| `ResponseError` | The `Content-Type` header is already locked.  |

**Example:**

```js
exchange.response.removeHeader('X-Debug');
```

#### `response.getHeaders()`

Returns a frozen copy of the configured response headers.

**Returns:**

`Readonly<Record<string, string | number | (string | number)[]>>`

**Example:**

```js
const headers = exchange.response.getHeaders();
```

#### `response.json(data)`

Describes a JSON response body. This method does not send the response. It
serializes the supplied value, sets a default JSON content type when one
has not already been configured, and stores the serialized body until
`end()` is called.

**Arguments:**

| Name   | Type      | Description                     |
|--------|-----------|---------------------------------|
| `data` | `unknown` | The value to serialize as JSON. |

**Returns:**

`this`

**Throws:**

| Type            | Description                                           |
|-----------------|-------------------------------------------------------|
| `ResponseError` | The response has already been committed.              |
| `ResponseError` | Another body has already been described.              |
| `ResponseError` | The current status does not allow a body.             |
| `ResponseError` | The value cannot be serialized as JSON.               |

**Example:**

```js
exchange.response
  .status(201)
  .json({ id: 42, name: 'Alice' })
  .end();
```

#### `response.html(content)`

Describes an HTML response body. This method does not send the response. It
sets a default HTML content type when one has not already been configured.

**Arguments:**

| Name      | Type     | Description       |
|-----------|----------|-------------------|
| `content` | `string` | The HTML content. |

**Returns:**

`this`

**Throws:**

| Type            | Description                                           |
|-----------------|-------------------------------------------------------|
| `ResponseError` | The response has already been committed.              |
| `ResponseError` | Another body has already been described.              |
| `ResponseError` | The current status does not allow a body.             |
| `ResponseError` | The content is not a string.                          |

**Example:**

```js
exchange.response
  .status(200)
  .html('<h1>Hello</h1>')
  .end();
```

#### `response.text(content)`

Describes a plain-text response body. This method does not send the response.
It sets a default plain-text content type when one has not already been
configured.

**Arguments:**

| Name      | Type     | Description             |
|-----------|----------|-------------------------|
| `content` | `string` | The plain-text content. |

**Returns:**

`this`

**Throws:**

| Type            | Description                                           |
|-----------------|-------------------------------------------------------|
| `ResponseError` | The response has already been committed.              |
| `ResponseError` | Another body has already been described.              |
| `ResponseError` | The current status does not allow a body.             |
| `ResponseError` | The content is not a string.                          |

**Example:**

```js
exchange.response
  .text('Hello, world!')
  .end();
```

#### `response.send(body)`

Describes an arbitrary string or binary response body. This method does not
send the response and does not assign a default content type.

**Arguments:**

| Name   | Type                   | Description                          |
|--------|------------------------|--------------------------------------|
| `body` | `string \| Uint8Array` | The response body. Defaults to `''`. |

**Returns:**

`this`

**Throws:**

| Type            | Description                                           |
|-----------------|-------------------------------------------------------|
| `ResponseError` | The response has already been committed.              |
| `ResponseError` | Another body has already been described.              |
| `ResponseError` | The current status does not allow a body.             |
| `ResponseError` | The body is not a string or `Uint8Array`.             |

**Example:**

```js
exchange.response
  .setHeader('Content-Type', 'application/octet-stream')
  .send(buffer)
  .end();
```

#### `response.stream(stream, contentType)`

Describes a readable stream as the response body. This method does not send
the response. The stream is connected to the underlying server response only
when `end()` is called.

**Arguments:**

| Name          | Type              | Description                                       |
|---------------|-------------------|---------------------------------------------------|
| `stream`      | `stream.Readable` | The readable stream.                              |
| `contentType` | `string`          | The content type to use when none is configured.  |

**Returns:**

`this`

**Throws:**

| Type            | Description                                           |
|-----------------|-------------------------------------------------------|
| `ResponseError` | The response has already been committed.              |
| `ResponseError` | Another body has already been described.              |
| `ResponseError` | The current status does not allow a body.             |
| `ResponseError` | The provided value is not a readable stream.          |
| `ResponseError` | The content type is not a string.                     |

**Example:**

```js
exchange.response
  .stream(fileStream, 'application/pdf')
  .end();
```

#### `response.redirect(url, statusCode)`

Describes an HTTP redirect response. The redirect status must be one of
`301`, `302`, `303`, `307`, or `308`.

**Arguments:**

| Name         | Type     | Description                                  |
|--------------|----------|----------------------------------------------|
| `url`        | `string` | The redirect target.                         |
| `statusCode` | `number` | The redirect status code. Defaults to `302`. |

**Returns:**

`this`

**Throws:**

| Type            | Description                                           |
|-----------------|-------------------------------------------------------|
| `ResponseError` | The response has already been committed.              |
| `ResponseError` | Another body has already been described.              |
| `ResponseError` | The URL is empty or not a string.                     |
| `ResponseError` | The status code is not a supported redirect status.   |

**Example:**

```js
exchange.response
  .redirect('/login')
  .end();
```

#### `response.vary(...fields)`

Adds one or more field names to the `Vary` response header. Duplicate values
are ignored. Field names are normalized to lowercase.

**Arguments:**

| Name        | Type       | Description                          |
|-------------|------------|--------------------------------------|
| `...fields` | `string[]` | Header field names to add to `Vary`. |

**Returns:**

`this`

**Throws:**

| Type            | Description                              |
|-----------------|------------------------------------------|
| `ResponseError` | The response has already been committed. |
| `TypeError`     | A field is not a non-empty string.       |

**Example:**

```js
exchange.response.vary('Accept', 'Accept-Encoding');
```

#### `response.cache(seconds)`

Configures a public cache lifetime using `Cache-Control`.

**Arguments:**

| Name      | Type     | Description                            |
|-----------|----------|----------------------------------------|
| `seconds` | `number` | The maximum cache lifetime in seconds. |

**Returns:**

`this`

**Throws:**

| Type            | Description                                     |
|-----------------|-------------------------------------------------|
| `ResponseError` | The response has already been committed.        |
| `ResponseError` | The duration is not a non-negative integer.     |

**Example:**

```js
exchange.response
  .cache(3600)
  .json({ message: 'cached' })
  .end();
```

#### `response.noCache()`

Disables client and intermediary caching for the response.

**Returns:**

`this`

**Throws:**

| Type            | Description                              |
|-----------------|------------------------------------------|
| `ResponseError` | The response has already been committed. |

**Example:**

```js
exchange.response
  .noCache()
  .json({ message: 'private data' })
  .end();
```

#### `response.end()`

Materializes and sends the configured response.

The method is idempotent. The first invocation runs the optional commit
hook, materializes the configured response, and marks it as committed.
Subsequent invocations return the same response without sending again.

**Returns:**

`this`

**Example:**

```js
exchange.response
  .status(200)
  .json({ message: 'ok' })
  .end();
```

---

## Middleware

Middleware functions process an exchange before, during, or after route
handling. They run in registration order and receive the current exchange
and a `next` function that delegates execution to the next layer.

### Middleware Signature

```js
type MiddlewareFunction = (
  exchange: Exchange,
  next: NextFunction,
) => void | Promise<void>;

type NextFunction = () => void | Promise<void>;
```

A middleware function must declare **exactly two parameters**: `exchange`
and `next`. Registering a function with a different number of parameters
is rejected at registration time.

### Execution order

Middleware runs in the order it is registered. Calling `next()` continues
processing through the remaining middleware and route handlers. Awaiting
`next()` allows middleware to perform additional work after downstream
processing completes.

A middleware can stop the pipeline by completing the response without
calling `next()`.

```js
const requestLogger = async (exchange, next) => {
  const { method, pathname } = exchange.request;
  const startedAt = performance.now();

  console.log(`Incoming request: ${method} ${pathname}`);

  try {
    await next();
  } finally {
    const duration = (performance.now() - startedAt).toFixed(2);

    console.log(
      `Request finished: ${method} ${pathname} (${duration} ms)`,
    );
  }
};

server.use(requestLogger);
```

### Scope

Middleware can be registered at the following scopes:

| Scope           | Registration                              | Applies to                                            |
|-----------------|-------------------------------------------|-------------------------------------------------------|
| Global          | `server.use(middleware)`                  | Every incoming request.                               |
| Pathname-scoped | `server.use(pathnamePattern, middleware)` | Requests whose pathname matches the pattern.          |
| Route-scoped    | `server.get(pathnamePattern, middleware)` | Requests whose method and pathname match.             |
| Router-scoped   | `router.use(middleware)`                  | Requests handled by routes registered on that router. |

`Router` does not expose pathname-scoped `use()`. Registering middleware
with a pathname on a router is not supported. Use `server.use(pathname, ...)`
or `server.mount(pathname, router)` instead.

```js
// Global middleware.
server.use(requestLogger);

// Pathname-scoped middleware.
server.use('/api', authenticate);

// Route-scoped middleware.
server.get('/users', listUsers);

// Router-scoped middleware.
const usersRouter = new Router();
usersRouter.use(requireAuth);
usersRouter.get('/users', listUsers);

server.mount('/api', usersRouter);
```

### Fallback handlers

When no middleware or route handler completes the response, the server
invokes fallback handlers. These handlers have different signatures from
middleware and do not receive a `next` function.

- [`NotFoundHandler`](#not-found-handling) — invoked when no route matches the request.
- [`SystemErrorHandler`](#system-error-handling) — invoked when an error propagates during processing.

---

## Not Found Handling

A not-found handler resolves an exchange that did not match any registered
route. It is registered with `server.notFound(handler)`.

### Signature

```js
type NotFoundHandler = (exchange: Exchange) => void | Promise<void>;
```

A not-found handler must declare **exactly one parameter**: `exchange`.
Registering a function with a different number of parameters is rejected
at registration time.

### Default behavior

If no not-found handler is registered, the server responds with a `404`
status and a JSON body:

```json
{ "error": "Not Found" }
```

### Custom handler

```js
server.notFound((exchange) => {
  exchange.response.status(404).json({
    error: 'Not Found',
    path: exchange.request.pathname,
  });
});
```

Registering a new not-found handler replaces the previous one.

---

## System Error Handling

A system error handler resolves an error that propagates during request
processing. It is registered with `server.systemError(handler)`.

**Signature:**

```js
type SystemErrorHandler = (
  error: Error,
  exchange: Exchange,
) => void | Promise<void>;
```

A system error handler must declare **exactly two parameters**: `error`
and `exchange`. Registering a function with a different number of
parameters is rejected at registration time.

**Default behavior:**

If no system error handler is registered, the server responds with a `500`
status and a JSON body:

```json
{ "error": "Internal Server Error" }
```

The default handler is invoked only when the response has not been
committed. If the response is already committed, the error is reported
through the `exchange:error` event and no response is sent.

**Custom handler:**

```js
server.systemError((error, exchange) => {
  console.error('Unhandled exchange error:', error);

  exchange.response.status(500).json({
    error: 'Internal Server Error',
  });
});
```

Registering a new system error handler replaces the previous one.

Choose response behavior appropriate to the state of the exchange. A
response that has already been committed cannot be replaced with a new
error response.
