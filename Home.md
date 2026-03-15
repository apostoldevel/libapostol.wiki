# libapostol

**libapostol** is a high-performance C++20 framework for building backend applications and system services on Linux.

> **A**synchronous **POST** **O**rchestration **L**oop — HTTP server and PostgreSQL sockets share a single `epoll` event loop per worker, eliminating intermediary layers and delivering predictable sub-millisecond latency.

**Define routes — get Swagger for free.** Inherit from `RoutedModule`, register endpoints via the `RouteBuilder` fluent API, and libapostol automatically generates an OpenAPI 3.0 spec with interactive [Swagger UI](https://swagger.io/tools/swagger-ui/) at `/docs`. No external tools, code generation, or hand-written YAML.

## Key Features

| Category | Highlights |
|----------|-----------|
| **Core** | EventLoop (epoll + timerfd + signalfd), process model (master/worker/helper/single), JSON config with hot-reload, gzip log rotation, crash handler with `addr2line` backtraces |
| **Networking** | Non-blocking TCP with SO_REUSEPORT, HTTP/1.1 (llhttp parser, keep-alive, chunked), WebSocket (RFC 6455), UDP, TLS (OpenSSL) |
| **PostgreSQL** | Async connection pool (libpq + epoll), LISTEN/NOTIFY, deferred query dispatch (`exec_sql`), connection string builder with env var support |
| **REST API** | RoutedModule with RouteBuilder fluent API, path parameters (`{id}`), wildcard routes, automatic OpenAPI 3.0 spec generation, built-in Swagger UI at `/docs` |
| **Security** | JWT verification (HS/RS/ES/PS algorithms via jwt-cpp), OAuth2 provider cache, BotSession (service account auth), CORS |
| **Clients** | FetchClient (CurlClient or HttpClient, runtime-selectable), SmtpClient (async STARTTLS), WsClient (async WebSocket with reconnect) |
| **Utilities** | Base64 (RFC 4648), file utils (SHA256, MIME detection), HTTP utils, YAML writer, RouteManager |

## Technology Stack

| Library | Version | Purpose |
|---------|---------|---------|
| [nlohmann/json](https://github.com/nlohmann/json) | 3.11.3 | JSON parsing and serialization |
| [{fmt}](https://github.com/fmtlib/fmt) | 11.1.4 | String formatting (replaces `std::format`) |
| [llhttp](https://github.com/nodejs/llhttp) | 9.2.1 | HTTP/1.1 parser (~50 KB C library) |
| [OpenSSL](https://www.openssl.org/) | system | TLS/SSL, JWT cryptography |
| [libcurl](https://curl.se/libcurl/) | system | Async HTTP client backend |
| [libpq](https://www.postgresql.org/docs/current/libpq.html) | system | PostgreSQL async client |
| [zlib](https://zlib.net/) | system | Log compression |
| [Catch2](https://github.com/catchorg/Catch2) | 3.7.1 | Unit testing (FetchContent, test builds only) |

**Standard:** C++20 (`-std=c++20`). **Compilers:** GCC 12+ (Debian bookworm), Clang 16+. **Platform:** Linux (epoll).

## Compile-Time Feature Flags

All three optional dependencies can be disabled for a minimal build:

| Flag | Default | Enables |
|------|---------|---------|
| `WITH_POSTGRESQL` | ON | PgPool, async queries, LISTEN/NOTIFY, BotSession |
| `WITH_SSL` | ON | TLS sockets, JWT, SmtpClient, HTTPS |
| `WITH_CURL` | ON | FetchClient uses libcurl backend (fallback: built-in HttpClient) |

## Wiki

- **[Getting Started](Getting-Started)** — create a project, build, run, add PostgreSQL
- **[Architecture](Architecture)** — event loop, process model, module dispatch, HTTP lifecycle
- **[Configuration](Configuration)** — JSON config reference, CLI flags, environment variables
- **[Creating Modules](Creating-Modules)** — Module hierarchy, RoutedModule, RouteBuilder API, examples
- **[Creating Processes](Creating-Processes)** — ProcessModule, CustomProcess, BotSession, LISTEN/NOTIFY
- **[API Reference](API-Reference)** — complete catalog of public API (all 36 headers)

## Template Projects

libapostol ships with a project generator (`install.sh`) that creates a ready-to-build application from a template. Two reference builds demonstrate real-world module composition:

- **[Apostol](https://github.com/apostoldevel/apostol)** — HTTP-to-PostgreSQL gateway: PGHTTP + WebServer + PGFetch
- [Apostol](https://github.com/apostoldevel/apostol) + [db-platform](https://github.com/apostoldevel/db-platform) — **Apostol CRM**[^crm] — full-stack backend: OAuth2, REST API, file serving, WebSocket pub/sub, background processes

## Links

- **GitHub:** [apostoldevel/libapostol](https://github.com/apostoldevel/libapostol)
- **Apostol:** [apostoldevel/apostol](https://github.com/apostoldevel/apostol)
- **db-platform:** [apostoldevel/db-platform](https://github.com/apostoldevel/db-platform)

---

[^crm]: **Apostol CRM** is an abstract term, not a standalone product. It refers to any project
that uses both the [Apostol](https://github.com/apostoldevel/apostol) C++ framework and
[db-platform](https://github.com/apostoldevel/db-platform) together through purpose-built
modules and processes. Each framework can be used independently; combined, they form a
full-stack backend platform.
