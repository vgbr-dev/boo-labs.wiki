# Server Configuration

`@boo-labs/server` provides four concrete configuration classes. Each one fixes the transport and exposes the same top-level option structure, plus transport-specific connection options.

## Overview

| Class                               | Protocol | Transport | Description              |
|-------------------------------------|----------|-----------|--------------------------|
| `HttpServerConfiguration`           | `http`   | `h1`      | HTTP/1.1 over cleartext. |
| `HttpsServerConfiguration`          | `https`  | `h1s`     | HTTP/1.1 over TLS.       |
| `Http2CleartextServerConfiguration` | `http`   | `h2c`     | HTTP/2 over cleartext.   |
| `Http2SecureServerConfiguration`    | `https`  | `h2`      | HTTP/2 over TLS.         |

All four configurations share the same top-level option structure. The available connection options depend on the selected transport.

## Common Options

Every configuration accepts the following top-level options.

### `connection`

Transport-specific options forwarded to the underlying Node.js server. The accepted shape depends on the selected transport.

**Type:**

Transport-specific. See [Implementations](#implementations) for the accepted options per transport.

**Default:**

`undefined`

**Example:**

```js
const configuration = new HttpServerConfiguration({
  connection: {
    keepAliveTimeout: 5_000,
  },
});
```

### `listen`

Network binding options used when the server starts listening.

**Type:**

`ListenOptionsInput`

**Shape:**

| Property  | Type     | Description                                                   |
|-----------|----------|---------------------------------------------------------------|
| `port`    | `number` | The TCP port on which the server listens.                     |
| `host`    | `string` | The hostname or IP address on which the server listens.       |
| `backlog` | `number` | The maximum number of pending connections that may be queued. |

**Default:**

`undefined`

**Example:**

```js
const configuration = new HttpServerConfiguration({
  listen: {
    host: '127.0.0.1',
    port: 3000,
    backlog: 511,
  },
});
```

### `request`

Options controlling how incoming requests are parsed before they reach your handlers.

**Type:**

`RequestOptionsInput`

**Shape:**

| Property     | Type                | Description                                     |
|--------------|---------------------|-------------------------------------------------|
| `bodyLimit`  | `number`            | Maximum body size in bytes.                     |
| `trustProxy` | `boolean \| number` | Whether (and how much) to trust proxy headers.  |

**Default:**

`undefined`

**Example:**

```js
const configuration = new HttpServerConfiguration({
  request: {
    bodyLimit: 1_048_576,
    trustProxy: false,
  },
});
```

### `response`

Options controlling how outgoing responses are shaped by the server.

**Type:**

`ResponseOptionsInput`

**Shape:**

| Property         | Type      | Description                                                         |
|------------------|-----------|---------------------------------------------------------------------|
| `etag`           | `boolean` | Whether to generate a weak ETag for buffered bodies.                |
| `defaultCharset` | `string`  | Charset appended to eligible Content-Type headers when none is set. |

**Default:**

`undefined`

**Example:**

```js
const configuration = new HttpServerConfiguration({
  response: {
    etag: true,
    defaultCharset: 'utf-8',
  },
});
```

### `static`

Configures static file serving from the filesystem. When this option is set, `root` is required.

**Type:**

`StaticOptionsInput`

**Shape:**

| Property       | Type                | Description                                                     |
|----------------|---------------------|-----------------------------------------------------------------|
| `root`         | `string`            | Filesystem root directory for static files. **Required.**       |
| `index`        | `readonly string[]` | Ordered list of index file names.                               |
| `maxAge`       | `number`            | Cache-Control max-age value in seconds.                         |
| `etag`         | `boolean`           | Whether to generate ETag headers.                               |
| `lastModified` | `boolean`           | Whether to generate Last-Modified headers.                      |
| `fallthrough`  | `boolean`           | Whether to delegate to the next middleware when no file found.  |
| `extensions`   | `readonly string[]` | Extensions to try when the request has no extension.            |
| `dotfiles`     | `boolean`           | Whether to serve dot-prefixed paths.                            |

**Default:**

`undefined`

**Example:**

```js
const configuration = new HttpServerConfiguration({
  static: {
    root: './public',
  },
});
```

### `cors`

Configures Cross-Origin Resource Sharing behavior for the server.

**Type:**

`CORSOptionsInput`

**Shape:**

| Property               | Type                                  | Description                                          |
|------------------------|---------------------------------------|------------------------------------------------------|
| `origin`               | `true \| string \| readonly string[]` | Allowed origin(s).                                   |
| `methods`              | `readonly string[]`                   | Allowed HTTP methods for preflight responses.        |
| `allowedHeaders`       | `readonly string[]`                   | Headers the client is allowed to send.               |
| `exposedHeaders`       | `readonly string[]`                   | Headers the client is allowed to read.               |
| `credentials`          | `boolean`                             | Whether the response may include credentials.        |
| `maxAge`               | `number`                              | How long (in seconds) the preflight may be cached.   |
| `preflightContinue`    | `boolean`                             | Whether to call `next()` on successful preflight.    |
| `optionsSuccessStatus` | `number`                              | Status code used for successful preflight responses. |

**Default:**

`undefined`

**Example:**

```js
const configuration = new HttpServerConfiguration({
  cors: {
    origin: true,
    methods: ['GET', 'POST'],
    credentials: true,
  },
});
```

### `securityHeaders`

Configures a set of security-related HTTP response headers. Each header can be customized or disabled by setting its value to `false`.

**Type:**

`SecurityHeadersOptionsInput`

**Shape:**

All properties accept `string | false`.

| Property                          | Type              | Description                                                    |
|-----------------------------------|-------------------|----------------------------------------------------------------|
| `contentSecurityPolicy`           | `string \| false` | Value for the `Content-Security-Policy` header.                |
| `crossOriginEmbedderPolicy`       | `string \| false` | Value for the `Cross-Origin-Embedder-Policy` header.           |
| `crossOriginOpenerPolicy`         | `string \| false` | Value for the `Cross-Origin-Opener-Policy` header.             |
| `crossOriginResourcePolicy`       | `string \| false` | Value for the `Cross-Origin-Resource-Policy` header.           |
| `originAgentCluster`              | `string \| false` | Value for the `Origin-Agent-Cluster` header.                   |
| `permissionsPolicy`               | `string \| false` | Value for the `Permissions-Policy` header.                     |
| `referrerPolicy`                  | `string \| false` | Value for the `Referrer-Policy` header.                        |
| `strictTransportSecurity`         | `string \| false` | Value for the `Strict-Transport-Security` header.              |
| `xContentTypeOptions`             | `string \| false` | Value for the `X-Content-Type-Options` header.                 |
| `xDnsPrefetchControl`             | `string \| false` | Value for the `X-DNS-Prefetch-Control` header.                 |
| `xDownloadOptions`                | `string \| false` | Value for the `X-Download-Options` header.                     |
| `xFrameOptions`                   | `string \| false` | Value for the `X-Frame-Options` header.                        |
| `xPermittedCrossDomainPolicies`   | `string \| false` | Value for the `X-Permitted-Cross-Domain-Policies` header.      |
| `xXssProtection`                  | `string \| false` | Value for the legacy `X-XSS-Protection` header.                |

**Default:**

`undefined`

**Example:**

```js
const configuration = new HttpServerConfiguration({
  securityHeaders: {
    contentSecurityPolicy: "default-src 'self'",
    xFrameOptions: 'DENY',
  },
});
```

### `rateLimit`

Configures a fixed-window rate limiter applied to incoming requests.

**Type:**

`RateLimitOptionsInput`

**Shape:**

| Property          | Type                      | Description                                              |
|-------------------|---------------------------|----------------------------------------------------------|
| `windowMs`        | `number`                  | Duration of the rate-limit window in milliseconds.       |
| `max`             | `number`                  | Maximum number of requests allowed per window per client.|
| `statusCode`      | `number`                  | HTTP status code returned when the limit is exceeded.    |
| `message`         | `Record<string, unknown>` | JSON body sent when the limit is exceeded.               |
| `standardHeaders` | `boolean`                 | Whether to send the modern `RateLimit-*` headers.        |
| `legacyHeaders`   | `boolean`                 | Whether to send the legacy `X-RateLimit-*` headers.      |

**Default:**

`undefined`

**Example:**

```js
const configuration = new HttpServerConfiguration({
  rateLimit: {
    windowMs: 60_000,
    max: 100,
  },
});
```

### `cookie`

Enables cookie parsing and, optionally, cookie-backed sessions. Sessions require a parser to be configured.

**Type:**

`CookieOptionsInput`

**Shape:**

| Property  | Type                        | Description                          |
|-----------|-----------------------------|--------------------------------------|
| `parser`  | `CookieParserOptionsInput`  | Configures cookie parsing.           |
| `session` | `CookieSessionOptionsInput` | Configures cookie-backed sessions.   |

**Constraint:**

`session` requires `parser` to be configured. Providing `session` without `parser` is rejected at construction time.

**Default:**

`undefined`

**Example:**

```js
const configuration = new HttpServerConfiguration({
  cookie: {
    parser: { decode: true },
    session: {
      keys: ['current-secret'],
    },
  },
});
```

### `csrf`

Enables CSRF protection using the double-submit cookie pattern.

**Type:**

`CSRFOptionsInput`

**Shape:**

| Property      | Type                              | Description                                              |
|---------------|-----------------------------------|----------------------------------------------------------|
| `cookieName`  | `string`                          | Name of the CSRF cookie.                                 |
| `headerName`  | `string`                          | Name of the request header carrying the token.           |
| `safeMethods` | `readonly string[]`               | HTTP methods that skip CSRF validation.                  |
| `tokenBytes`  | `number`                          | Number of random bytes used to generate the token.       |
| `path`        | `string`                          | Cookie `Path` attribute.                                 |
| `domain`      | `string`                          | Cookie `Domain` attribute.                               |
| `secure`      | `boolean`                         | Whether the cookie is marked `Secure`.                   |
| `sameSite`    | `'Strict' \| 'Lax' \| 'None'`     | Cookie `SameSite` attribute.                             |

**Default:**

`undefined`

**Example:**

```js
const configuration = new HttpServerConfiguration({
  csrf: {},
});
```

### `compress`

Enables response compression.

**Type:**

`CompressOptionsInput`

**Shape:**

| Property    | Type                | Description                                                |
|-------------|---------------------|------------------------------------------------------------|
| `threshold` | `number`            | Minimum body size in bytes required to compress.           |
| `level`     | `number`            | Compression level passed to the underlying zlib.           |
| `types`     | `readonly string[]` | Compressible media types.                                  |

**Default:**

`undefined`

**Example:**

```js
const configuration = new HttpServerConfiguration({
  compress: {},
});
```

## Reading the Configuration

Configuration instances are immutable after construction. The configured values are available through getters.

| Getter                          | Returns                                        |
|---------------------------------|------------------------------------------------|
| `configuration.transport`       | The transport identifier.                      |
| `configuration.protocol`        | The application-level protocol.                |
| `configuration.connection`      | The connection options, or `undefined`.        |
| `configuration.listen`          | The listen options, or `undefined`.            |
| `configuration.request`         | The request options, or `undefined`.           |
| `configuration.response`        | The response options, or `undefined`.          |
| `configuration.static`          | The static options, or `undefined`.            |
| `configuration.cors`            | The CORS options, or `undefined`.              |
| `configuration.securityHeaders` | The security headers options, or `undefined`.  |
| `configuration.rateLimit`       | The rate limit options, or `undefined`.        |
| `configuration.cookie`          | The cookie options, or `undefined`.            |
| `configuration.csrf`            | The CSRF options, or `undefined`.              |
| `configuration.compress`        | The compression options, or `undefined`.       |

**Example:**

```js
const configuration = new HttpServerConfiguration({
  listen: { port: 3000 },
  cors: { origin: true },
  cookie: { parser: { decode: true } },
});

configuration.listen;     // { port: 3000, host: undefined, backlog: undefined }
configuration.cors;       // { origin: true, methods: [...], ... }
configuration.cookie;     // { parser: { decode: true } }
configuration.request;    // undefined
```

## Serialization

`configuration.toObject()` returns a plain object representation of the configuration.

**Returns:**

`ServerConfigurationObject`

**Shape:**

| Property          | Type                         | Description                                |
|-------------------|------------------------------|--------------------------------------------|
| `connection`      | `unknown`                    | Connection options, when configured.       |
| `listen`          | `ListenOptionsData`          | Listen options, when configured.           |
| `request`         | `RequestOptionsData`         | Request options, when configured.          |
| `response`        | `ResponseOptionsData`        | Response options, when configured.         |
| `static`          | `StaticOptionsData`          | Static options, when configured.           |
| `cors`            | `CORSOptionsData`            | CORS options, when configured.             |
| `securityHeaders` | `SecurityHeadersOptionsData` | Security headers options, when configured. |
| `rateLimit`       | `RateLimitOptionsData`       | Rate limit options, when configured.       |
| `cookie`          | `CookieOptionsData`          | Cookie options, when configured.           |
| `csrf`            | `CSRFOptionsData`            | CSRF options, when configured.             |
| `compress`        | `CompressOptionsData`        | Compression options, when configured.      |

**Example:**

```js
const configuration = new HttpServerConfiguration({
  listen: { port: 3000 },
  cors: { origin: true },
});

configuration.toObject();
// => {
//   listen: { port: 3000 },
//   cors: { origin: true, methods: [...], ... },
// }
```

## Implementations

### `HttpServerConfiguration`

Configuration for a cleartext HTTP/1.1 server. Use this when TLS is terminated upstream (reverse proxy, load balancer) or not required.

**Constructor:**

```js
new HttpServerConfiguration(options);
```

**Arguments:**

| Name      | Type                              | Description             |
|-----------|-----------------------------------|-------------------------|
| `options` | `HttpServerConfigurationOptions`  | Optional configuration. |

**Transport identity:**

| Property    | Value   |
|-------------|---------|
| `protocol`  | `'http'`|
| `transport` | `'h1'`  |

**Connection options:**

`http.ServerOptions`

**Throws:**

| Type                       | Description                            |
|----------------------------|----------------------------------------|
| `ServerConfigurationError` | The configuration options are invalid. |

**Example:**

```js
import Server, { HttpServerConfiguration } from '@boo-labs/server';

const configuration = new HttpServerConfiguration({
  listen: { host: '127.0.0.1', port: 3000 },
});

const server = new Server(configuration);
```

---

### `HttpsServerConfiguration`

Configuration for an HTTP/1.1 server over TLS. Requires TLS material to be provided through `connection`.

**Constructor:**

```js
new HttpsServerConfiguration(options);
```

**Arguments:**

| Name      | Type                              | Description             |
|-----------|-----------------------------------|-------------------------|
| `options` | `HttpsServerConfigurationOptions` | Optional configuration. |

**Transport identity:**

| Property    | Value    |
|-------------|----------|
| `protocol`  | `'https'`|
| `transport` | `'h1s'`  |

**Connection options:**

`https.ServerOptions`

**Throws:**

| Type                       | Description                            |
|----------------------------|----------------------------------------|
| `ServerConfigurationError` | The configuration options are invalid. |

**Example:**

```js
import { readFile } from 'node:fs/promises';
import Server, { HttpsServerConfiguration } from '@boo-labs/server';

const configuration = new HttpsServerConfiguration({
  connection: {
    key: await readFile('./certs/server.key'),
    cert: await readFile('./certs/server.crt'),
  },
  listen: { host: '127.0.0.1', port: 3000 },
});

const server = new Server(configuration);
```

---

### `Http2CleartextServerConfiguration`

Configuration for a cleartext HTTP/2 server (h2c). Suitable for internal networks or development environments where TLS is not available.

**Constructor:**

```js
new Http2CleartextServerConfiguration(options);
```

**Arguments:**

| Name      | Type                                        | Description             |
|-----------|---------------------------------------------|-------------------------|
| `options` | `Http2CleartextServerConfigurationOptions`  | Optional configuration. |

**Transport identity:**

| Property    | Value   |
|-------------|---------|
| `protocol`  | `'http'`|
| `transport` | `'h2c'` |

**Connection options:**

`http2.ServerOptions`

**Throws:**

| Type                       | Description                            |
|----------------------------|----------------------------------------|
| `ServerConfigurationError` | The configuration options are invalid. |

**Example:**

```js
import Server, { Http2CleartextServerConfiguration } from '@boo-labs/server';

const configuration = new Http2CleartextServerConfiguration({
  listen: { host: '127.0.0.1', port: 3000 },
});

const server = new Server(configuration);
```

---

### `Http2SecureServerConfiguration`

Configuration for an HTTP/2 server over TLS. Requires TLS material to be provided through `connection`.

**Constructor:**

```js
new Http2SecureServerConfiguration(options);
```

**Arguments:**

| Name      | Type                                     | Description             |
|-----------|------------------------------------------|-------------------------|
| `options` | `Http2SecureServerConfigurationOptions`  | Optional configuration. |

**Transport identity:**

| Property    | Value    |
|-------------|----------|
| `protocol`  | `'https'`|
| `transport` | `'h2'`   |

**Connection options:**

`http2.SecureServerOptions`

**Throws:**

| Type                       | Description                            |
|----------------------------|----------------------------------------|
| `ServerConfigurationError` | The configuration options are invalid. |

**Example:**

```js
import { readFile } from 'node:fs/promises';
import Server, { Http2SecureServerConfiguration } from '@boo-labs/server';

const configuration = new Http2SecureServerConfiguration({
  connection: {
    key: await readFile('./certs/server.key'),
    cert: await readFile('./certs/server.crt'),
  },
  listen: { host: '127.0.0.1', port: 3000 },
});

const server = new Server(configuration);
