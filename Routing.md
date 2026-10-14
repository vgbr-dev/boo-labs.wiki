# Routing

Routes associate an HTTP method and a pathname pattern with one or more middleware functions. Routes can be registered directly on the server or grouped into reusable routers.

## Supported HTTP methods

Both `Server` and `Router` provide convenience methods for the following HTTP methods:

| Method     | `Server` | `Router` | Notes                                  |
|------------|----------|----------|----------------------------------------|
| `get()`    | ✅       | ✅       |                                        |
| `post()`   | ✅       | ✅       |                                        |
| `put()`    | ✅       | ✅       |                                        |
| `patch()`  | ✅       | ✅       |                                        |
| `delete()` | ✅       | ✅       |                                        |
| `head()`   | ✅       | ✅       |                                        |
| `trace()`  | ✅       | ✅       |                                        |
| `query()`  | ✅       | ✅       | Carries the query in the request body. |
| `all()`    | ❌       | ✅       | Registers for any HTTP method.         |

`OPTIONS` does not have a dedicated registration method. It is handled automatically by the server (see [Automatic OPTIONS](#automatic-options)).

`QUERY` is a standardized HTTP method that carries its query in the request body rather than in the URI. It is safe, idempotent, and cacheable. See the [MDN documentation](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Methods/QUERY) for the full specification.

## Route registration

Routes are registered with a pathname pattern and one or more middleware functions:

```js
server.get('/users', listUsers);
server.post('/users', createUser);
```

The same applies to routers:

```js
const router = new Router();

router.get('/users', listUsers);
router.post('/users', createUser);
```

## Route patterns

Pathname patterns support named parameters and wildcards. These patterns are used exclusively for **matching** — the values captured by named parameters are not exposed to the handler.

| Syntax            | Example       | Description                              |
|-------------------|---------------|------------------------------------------|
| Literal           | `/users`      | Matches the exact pathname.              |
| Named parameter   | `/users/:id`  | Matches a single segment.                |
| Named parameter   | `/users/{id}` | Alternative syntax for named parameters. |
| Trailing wildcard | `/files/*`    | Matches any trailing segment.            |
| Global wildcard   | `*`           | Matches any pathname.                    |

A pathname pattern must:

- Be a non-empty string.
- Not exceed **512 characters**.
- Start with `/`, or be exactly `*`.
- Not contain duplicate parameter names.

Invalid patterns are rejected at registration time.

> **Note**
>
> Named parameters and wildcards are used only for matching. Captured values are not exposed on the exchange. To read a path segment, parse `exchange.request.pathname` (for example with `URL` or a simple split).

## Router mounting

A router can be mounted on a server at a pathname prefix:

```js
const router = new Router();

router.get('/users', listUsers);
router.post('/users', createUser);

server.mount('/api', router);
// Routes are available at /api/users
```

Routers cannot be attached through `use()`. Use `mount()`.

## Automatic OPTIONS

`OPTIONS` requests are handled automatically for every registered pathname pattern. The response includes the methods registered for that pattern:

```http
HTTP/1.1 204 No Content
Allow: GET, POST
Access-Control-Allow-Methods: GET, POST
Access-Control-Allow-Headers: Content-Type, Authorization
```

You do not need to register `OPTIONS` manually.

## `Server.use()` vs `Router.use()`

The two methods have different signatures:

| Method         | Signature                                                   |
|----------------|-------------------------------------------------------------|
| `server.use()` | `use(middleware)` or `use(pathnamePattern, ...middlewares)` |
| `router.use()` | `use(...middlewares)` — no pathname pattern                 |

`Router.use()` only accepts middleware functions. To register middleware for a pathname pattern, use `server.use(pathnamePattern, ...)` or mount a router with `server.mount(pathnamePattern, router)`.
