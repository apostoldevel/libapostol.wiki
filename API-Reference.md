# API Reference

Complete catalog of the libapostol public API surface. All declarations live in `include/apostol/` headers under the `apostol` namespace.

Conditional APIs are marked: `(WITH_POSTGRESQL)`, `(WITH_SSL)`, `(WITH_CURL)`.

---

## Table of Contents

- [Core & Lifecycle](#core--lifecycle)
  - [module.hpp](#modulehpp)
  - [apostol_module.hpp](#apostol_modulehpp)
  - [routed_module.hpp](#routed_modulehpp)
  - [route_manager.hpp](#route_managerhpp)
  - [application.hpp](#applicationhpp)
- [HTTP & Networking](#http--networking)
  - [http.hpp](#httphpp)
  - [http_utils.hpp](#http_utilshpp)
  - [http_client.hpp](#http_clienthpp)
  - [http_proxy.hpp](#http_proxyhpp)
  - [tcp.hpp](#tcphpp)
  - [tcp_client.hpp](#tcp_clienthpp)
- [WebSocket](#websocket)
  - [websocket.hpp](#websockethpp)
  - [ws_client.hpp](#ws_clienthpp)
- [Event Loop](#event-loop)
  - [event_loop.hpp](#event_loophpp)
- [PostgreSQL](#postgresql)
  - [pg.hpp](#pghpp)
  - [pg_utils.hpp](#pg_utilshpp)
  - [pg_exec.hpp](#pg_exechpp)
  - [bot_session.hpp](#bot_sessionhpp)
  - [custom_process.hpp](#custom_processhpp)
  - [process_module.hpp](#process_modulehpp)
- [Authentication & Security](#authentication--security)
  - [jwt.hpp](#jwthpp)
  - [oauth_providers.hpp](#oauth_providershpp)
  - [site_config.hpp](#site_confighpp)
- [Configuration & Logging](#configuration--logging)
  - [config.hpp](#confighpp)
  - [settings.hpp](#settingshpp)
  - [logger.hpp](#loggerhpp)
  - [process.hpp](#processhpp)
- [Utilities](#utilities)
  - [base64.hpp](#base64hpp)
  - [file_utils.hpp](#file_utilshpp)
  - [crash_handler.hpp](#crash_handlerhpp)
  - [yaml_writer.hpp](#yaml_writerhpp)
- [HTTP Clients](#http-clients)
  - [fetch_client.hpp](#fetch_clienthpp)
  - [curl_client.hpp](#curl_clienthpp)
- [Communication](#communication)
  - [smtp_client.hpp](#smtp_clienthpp)
- [UDP](#udp)
  - [udp.hpp](#udphpp)
  - [udp_client.hpp](#udp_clienthpp)

---

## Core & Lifecycle

### module.hpp

Base module interface and module manager.

#### Module

Abstract base class for all Apostol modules.

| Method | Description |
|--------|-------------|
| `virtual string_view name() const = 0` | Identifier used in config lookup and module registration |
| `virtual string_view title() const` | Display name for process title and logs (defaults to `name()`) |
| `virtual bool enabled() const = 0` | When false, module is excluded from execute and heartbeat |
| `virtual bool execute(const HttpRequest&, HttpResponse&) = 0` | Handle HTTP request; return true if handled |
| `virtual void heartbeat(time_point now)` | Called periodically (typically every second) by worker timer |
| `virtual void on_start()` | Called once when worker event loop starts |
| `virtual void on_stop()` | Called once when worker event loop is about to stop |

#### ModuleManager

Owns modules and dispatches HTTP requests and heartbeats.

| Method | Description |
|--------|-------------|
| `void add_module(unique_ptr<Module> m)` | Transfer ownership of a module to this manager |
| `bool execute(const HttpRequest&, HttpResponse&)` | Dispatch to first enabled module that handles the request |
| `void heartbeat(time_point now)` | Call heartbeat() on every enabled module |
| `size_t count() const noexcept` | Number of registered modules (enabled + disabled) |
| `Module* module(size_t i)` | Access module by index |
| `void on_start()` | Call on_start() on all modules |
| `void on_stop()` | Call on_stop() on all modules |
| `string module_names() const` | Comma-separated names of enabled modules |

---

### apostol_module.hpp

HTTP method-dispatch module with CORS support.

#### ApostolModule

Base class for modules that dispatch HTTP requests by method. Inherits `Module`.

| Method | Description |
|--------|-------------|
| `bool execute(const HttpRequest&, HttpResponse&) override` | Dispatch by method after check_location() |
| `virtual bool check_location(const HttpRequest&) const` | Return true if this module handles the request path (default: true) |
| `virtual void init_methods() = 0` | Override to register handlers via add_method() |
| `void add_method(string name, MethodFn fn)` | Register an HTTP method handler |
| `void add_allowed_origin(string origin)` | Add CORS allowed origin (or "*" for any) |
| `void add_allowed_header(string header)` | Add to Access-Control-Allow-Headers |
| `bool is_origin_allowed(string_view origin) const` | Check if origin is in the allow-list |
| `void load_allowed_origins(const OAuthProviders&)` | Populate allow-list from OAuth2 provider cache |
| `void cors(const HttpRequest&, HttpResponse&)` | Inject CORS headers if origin is allowed |
| `virtual void do_options(const HttpRequest&, HttpResponse&)` | Default OPTIONS response (204 No Content) |
| `virtual void method_not_allowed(const HttpRequest&, HttpResponse&)` | Default 405 response |
| `static string get_real_ip(const HttpRequest&)` | Return X-Real-IP header value |
| `static string get_origin(const HttpRequest&)` | Return Origin header value |
| `static string get_protocol(const HttpRequest&)` | Return X-Forwarded-Proto (or "http") |
| `static string get_host(const HttpRequest&)` | Return Host header (or "localhost") |
| `static void redirect(HttpResponse&, string_view location, HttpStatus)` | Set redirect response (default 302) |
| `static void reply_error(HttpResponse&, HttpStatus, string_view msg)` | Set JSON error body |
| `static void reply_error(HttpResponse&, int code, string_view msg)` | Set JSON error body (numeric code) |
| `static string get_user_agent(const HttpRequest&, string_view default_agent)` | Return User-Agent header value |
| `static json content_to_json(const HttpRequest&)` | Parse body by Content-Type to JSON |
| `static Authorization parse_authorization(string_view)` | Parse Bearer/Basic from Authorization header |
| `static string url_encode(string_view)` | RFC 3986 percent-encoding |
| `static string url_decode(string_view)` | URL-decode %XX and + |
| `static string json_escape(string_view)` | Escape special JSON characters |
| `static bool match_path(string_view, const vector<string>&)` | Check path against glob patterns |
| `bool serve_file(const path&, HttpResponse&, bool head_only)` | Serve file with MIME type detection |
| `bool try_files(const path& root, const HttpRequest&, HttpResponse&, bool head_only, const vector<string>& fallbacks)` | Serve static content with try-files fallback (like nginx) |
| `static string_view mime_type(const string& ext)` | Map file extension to MIME type |
| `static string pq_quote_literal(string_view)` | SQL-escape string literal without PGconn `(WITH_POSTGRESQL)` |
| `static string headers_to_json(const vector<pair<string,string>>&)` | Convert HTTP headers to JSON object string `(WITH_POSTGRESQL)` |
| `static string params_to_json(const vector<pair<string,string>>&)` | Convert URL params to JSON object string `(WITH_POSTGRESQL)` |
| `static int check_pg_error(string_view json, string& error_message)` | Parse PG error from JSON result `(WITH_POSTGRESQL)` |
| `static HttpStatus error_code_to_status(int error_code)` | Map PG error code to HTTP status `(WITH_POSTGRESQL)` |

**Type alias:**

| Alias | Definition |
|-------|------------|
| `MethodFn` | `function<void(const HttpRequest&, HttpResponse&)>` |

---

### routed_module.hpp

Module with path-based routing and OpenAPI spec generation. Inherits `ApostolModule`.

#### RoutedModule

| Method | Description |
|--------|-------------|
| `const RouteManager& routes() const` | Access the RouteManager (for openapi_spec()) |
| `void set_docs_path(string_view path)` | Set custom docs endpoint path (default: "/docs") |
| `virtual void init_routes() = 0` | Override to register routes (called once, lazily) |
| `void init_methods() final` | Wired automatically; delegates to routes_.dispatch() |
| `bool check_location(const HttpRequest&) const override` | Delegates to routes_.has_route() |

---

### route_manager.hpp

Standalone path router with OpenAPI 3.0 metadata generation.

#### PathParams

| Method | Description |
|--------|-------------|
| `string operator[](string_view name) const` | Get param value by name (empty if not found) |
| `bool has(string_view name) const` | Check if param exists |

#### RouteManager

| Method | Description |
|--------|-------------|
| `RouteManager()` | Constructor |
| `void set_base_path(string_view base)` | Set base path prefix for all routes |
| `const string& base_path() const` | Get current base path |
| `RouteBuilder& add_route(string_view method, string_view path, Handler handler)` | Register a route and return builder for metadata |
| `bool dispatch(const HttpRequest&, HttpResponse&)` | Match and invoke route handler |
| `bool has_route(string_view path) const` | Check if any route matches path |
| `void set_info(string_view title, string_view version, string_view description)` | Set OpenAPI info block |
| `void add_server(string_view url, string_view description)` | Add OpenAPI server entry |
| `json openapi_spec() const` | Generate complete OpenAPI 3.0 JSON spec |
| `size_t size() const noexcept` | Number of registered routes |

**Type alias:**

| Alias | Definition |
|-------|------------|
| `Handler` | `function<void(const HttpRequest&, HttpResponse&, const PathParams&)>` |

#### RouteBuilder

Fluent API for adding OpenAPI metadata to routes.

| Method | Description |
|--------|-------------|
| `RouteBuilder& summary(string_view)` | Set route summary |
| `RouteBuilder& description(string_view)` | Set route description |
| `RouteBuilder& tag(string_view)` | Set route tag (grouping) |
| `RouteBuilder& deprecated(bool)` | Mark route as deprecated |
| `RouteBuilder& param(string_view name, string_view in, string_view type, bool required, string_view desc)` | Add parameter definition |
| `RouteBuilder& request_body(string_view content_type, const json& schema, bool required)` | Add request body schema |
| `RouteBuilder& response(int status, string_view desc, const json& schema)` | Add response definition |

---

### application.hpp

Master/worker process model and application lifecycle.

#### Application

| Method | Description |
|--------|-------------|
| `explicit Application(string_view name = "apostol")` | Constructor |
| `int run(int argc, char* argv[])` | Main entry point; call from main() |
| `string_view app_name() const noexcept` | Application name |
| `ProcessRole role() const noexcept` | Current process role |
| `Logger& logger() noexcept` | Application logger |
| `const Config& config() const noexcept` | Loaded configuration |
| `ModuleManager& module_manager() noexcept` | Module manager |
| `void start_http_server(EventLoop&, uint16_t port)` | Set up non-blocking HTTP server |
| `uint16_t http_port() const noexcept` | Port HTTP server is listening on |
| `void set_info(string_view name, string_view version, string_view description)` | Set application identity (before run()) |
| `const AppSettings& settings() const noexcept` | Access validated settings |
| `PgPool& setup_db(EventLoop&, string conninfo, size_t min, size_t max)` | Create and start PgPool `(WITH_POSTGRESQL)` |
| `PgPool& db_pool()` | Access PgPool (throws if not set up) `(WITH_POSTGRESQL)` |
| `PgPool& db_pool(string_view role)` | Access named PgPool by role `(WITH_POSTGRESQL)` |
| `bool has_db_pool() const noexcept` | True if setup_db() was called `(WITH_POSTGRESQL)` |
| `void stop_db() noexcept` | Explicitly destroy PgPool |
| `void set_ws_handler(WsHandler h)` | Register WebSocket upgrade handler |
| `bool module_enabled(string_view name, bool default_val) const` | Check if module is enabled in config |
| `const json* module_config(string_view name) const noexcept` | Return pointer to module config section |
| `path resolve_path(string_view path, string_view default_name) const` | Resolve path against prefix |
| `EventLoop& worker_loop()` | EventLoop of current worker/single process |
| `void set_worker_loop(EventLoop&)` | Set worker event loop (for tests) |
| `const OAuthProviders& providers() const noexcept` | Access OAuth2 provider cache |
| `void load_providers(const path& dir)` | Load OAuth2 providers from directory |
| `const SiteConfigs& sites() const noexcept` | Access site configurations |
| `Logger& stream_logger()` | Dedicated stream logger (created on demand) |
| `void add_custom_process(unique_ptr<CustomProcess>)` | Register custom background process `(WITH_POSTGRESQL)` |
| `void add_custom_process(unique_ptr<ProcessModule>)` | Register process module (wraps in ModuleProcess) `(WITH_POSTGRESQL)` |

**Protected virtual hooks:**

| Method | Description |
|--------|-------------|
| `virtual void on_start()` | Called in master/single before workers spawn |
| `virtual void on_reload()` | Called in master after config reload (SIGHUP) |
| `virtual void on_worker_start(EventLoop&)` | Called in each worker; register HTTP handlers here |
| `virtual void on_helper_start(EventLoop&)` | Called in helper process |
| `virtual void create_custom_processes()` | Override to register custom processes |

**Type alias:**

| Alias | Definition |
|-------|------------|
| `WsHandler` | `function<void(EventLoop&, WsConnection, const HttpRequest&)>` |

---

## HTTP & Networking

### http.hpp

HTTP/1.1 request/response types, parsers, and connection manager.

#### HttpStatus (enum)

| Value | Code |
|-------|------|
| `switching_protocols` | 101 |
| `ok` | 200 |
| `created` | 201 |
| `no_content` | 204 |
| `moved_permanently` | 301 |
| `found` | 302 |
| `not_modified` | 304 |
| `bad_request` | 400 |
| `unauthorized` | 401 |
| `forbidden` | 403 |
| `not_found` | 404 |
| `not_allowed` | 405 |
| `conflict` | 409 |
| `gone` | 410 |
| `unprocessable_entity` | 422 |
| `too_many_requests` | 429 |
| `internal_server_error` | 500 |
| `not_implemented` | 501 |
| `bad_gateway` | 502 |
| `service_unavailable` | 503 |

**Free function:**

| Function | Description |
|----------|-------------|
| `string_view status_text(HttpStatus) noexcept` | Standard reason phrase for status code |

#### HttpRequest (struct)

| Field | Type | Description |
|-------|------|-------------|
| `method` | `string` | "GET", "POST", etc. |
| `path` | `string` | Request path (query stripped) |
| `query` | `string` | Raw query string (no leading '?') |
| `version` | `string` | "HTTP/1.1" |
| `headers` | `vector<pair<string,string>>` | Request headers (order preserved) |
| `params` | `vector<pair<string,string>>` | URL-decoded query parameters |
| `cookies` | `vector<pair<string,string>>` | Parsed Cookie header |
| `body` | `string` | Request body |
| `peer_ip` | `string` | Client IP address |
| `peer_port` | `uint16_t` | Client port |
| `socket_fd` | `int` | Socket file descriptor |
| `connection_ctx` | `shared_ptr<void>` | Opaque handle for deferred responses |

| Method | Description |
|--------|-------------|
| `string header(string_view name) const` | Case-insensitive header lookup |
| `bool keep_alive() const` | True if connection should be kept alive |
| `string param(string_view name, string_view def) const` | URL-decoded query-param lookup |
| `string cookie(string_view name, string_view def) const` | Cookie lookup |
| `string content_type() const` | Value of Content-Type header |
| `size_t content_length() const` | Numeric Content-Length value |

#### HttpResponse

| Method | Description |
|--------|-------------|
| `HttpResponse& set_status(int code, string text)` | Set status code and reason phrase |
| `HttpResponse& set_status(HttpStatus)` | Set status with standard reason phrase |
| `HttpResponse& set_header(string name, string value)` | Replace header (dedup by name) |
| `HttpResponse& add_header(string name, string value)` | Append header (no dedup, for Set-Cookie) |
| `HttpResponse& del_header(string_view name)` | Remove all headers matching name |
| `HttpResponse& set_body(string body, string content_type)` | Set body and Content-Type |
| `HttpResponse& suppress_body() noexcept` | Suppress body for HEAD (Content-Length still set) |
| `HttpResponse& set_close(bool)` | Add "Connection: close" |
| `HttpResponse& set_cookie(string_view name, string_view value, string_view path, int max_age, bool http_only, string_view same_site, bool secure, string_view domain)` | Append Set-Cookie header |
| `HttpResponse& set_deferred(bool) noexcept` | Mark response as deferred (async) |
| `bool is_deferred() const noexcept` | Check if deferred |
| `HttpResponse& clear()` | Reset to default state (200 OK) |
| `string serialize() const` | Serialize to complete HTTP/1.1 response string |

#### HttpParser

Push-parser for HTTP requests (wraps llhttp).

| Method | Description |
|--------|-------------|
| `void set_handler(Handler h)` | Set callback for complete requests |
| `bool feed(const char* data, size_t len)` | Feed raw bytes; false on parse error |
| `string_view error() const noexcept` | Description of last parse error |

**Type alias:** `Handler = function<void(HttpRequest)>`

#### HttpClientResponse (struct)

| Field | Type | Description |
|-------|------|-------------|
| `status_code` | `int` | HTTP status code |
| `status_text` | `string` | Reason phrase |
| `version` | `string` | "HTTP/1.1" |
| `headers` | `vector<pair<string,string>>` | Response headers |
| `body` | `string` | Response body |

| Method | Description |
|--------|-------------|
| `string header(string_view name) const` | Case-insensitive header lookup |
| `size_t content_length() const` | Numeric Content-Length value |

#### HttpResponseParser

Push-parser for HTTP responses (mirrors HttpParser).

| Method | Description |
|--------|-------------|
| `void set_handler(Handler h)` | Set callback for complete responses |
| `bool feed(const char* data, size_t len)` | Feed raw bytes; false on parse error |
| `string_view error() const noexcept` | Description of last parse error |

**Type alias:** `Handler = function<void(HttpClientResponse)>`

#### HttpConnection

Owns a TcpConnection and HttpParser. Supports async writes and sendfile(2).

| Method | Description |
|--------|-------------|
| `explicit HttpConnection(TcpConnection, EventLoop*)` | Constructor (loop enables async writes) |
| `int fd() const noexcept` | Socket file descriptor |
| `bool closed() const noexcept` | True if connection is closed |
| `bool on_readable(RequestHandler)` | Read, parse, call handler; false on EOF/error |
| `void send_response(const HttpResponse&)` | Write response (async if needed) |
| `void send_file(const string& path, string_view mime_type)` | Send file via sendfile(2) zero-copy |
| `bool on_writable()` | Drain pending writes (call on EPOLLOUT) |
| `bool has_pending_writes() const noexcept` | True if buffered data or file transfer active |
| `TcpConnection release_tcp()` | Transfer TCP connection ownership out |

**Type alias:** `RequestHandler = function<void(const HttpRequest&, HttpResponse&)>`

---

### http_utils.hpp

Free functions for HTTP request/response handling.

| Function | Description |
|----------|-------------|
| `bool match_path(string_view path, const vector<string>& patterns)` | Check path against glob patterns (trailing '*') |
| `string json_escape(string_view s)` | Escape JSON special characters |
| `void reply_error(HttpResponse&, HttpStatus, string_view msg)` | Set JSON error body |
| `void reply_error(HttpResponse&, int code, string_view msg)` | Set JSON error body (numeric code) |
| `string get_real_ip(const HttpRequest&)` | Return X-Real-IP header value |
| `string get_origin(const HttpRequest&)` | Return Origin header value |
| `string get_protocol(const HttpRequest&)` | Return X-Forwarded-Proto (or "http") |
| `string get_host(const HttpRequest&)` | Return Host header (or "localhost") |
| `string get_user_agent(const HttpRequest&, string_view default_agent)` | Return User-Agent header value |
| `string get_hostname()` | Return system hostname via gethostname(2) |
| `void redirect(HttpResponse&, string_view location, HttpStatus)` | Set redirect response (default 302) |
| `bool is_private_ip(string_view ip)` | True if IP is loopback or RFC 1918 private |
| `Authorization parse_authorization(string_view header_value)` | Parse Bearer/Basic Authorization header |
| `string url_encode(string_view s)` | RFC 3986 percent-encoding |
| `string url_decode(string_view s)` | URL-decode %XX and + |
| `json parse_form_body(string_view body)` | Parse form-encoded body to JSON object |
| `json content_to_json(const HttpRequest&)` | Parse body by Content-Type to JSON |

#### Authorization (struct)

| Field | Type | Description |
|-------|------|-------------|
| `schema` | `Schema` | `none`, `basic`, or `bearer` |
| `token` | `string` | Bearer token |
| `username` | `string` | Basic username (decoded) |
| `password` | `string` | Basic password (decoded) |

**Enum:** `Authorization::Schema { none, basic, bearer }`

---

### http_client.hpp

Native async HTTP client built on TcpClient + HttpResponseParser.

#### HttpClient

| Method | Description |
|--------|-------------|
| `explicit HttpClient(EventLoop&)` | Constructor |
| `void request(string_view method, string_view url, string_view body, const Headers&, ResponseHandler, ErrorHandler)` | Full async HTTP request |
| `void get(string_view url, const Headers&, ResponseHandler, ErrorHandler)` | GET shorthand |
| `void post(string_view url, string_view body, const Headers&, ResponseHandler, ErrorHandler)` | POST shorthand |
| `void set_timeout(milliseconds ms)` | Set request timeout (default 30s) |
| `void set_tls(bool enable, bool verify)` | Enable TLS `(WITH_SSL)` |

**Type aliases:**

| Alias | Definition |
|-------|------------|
| `ResponseHandler` | `function<void(HttpClientResponse)>` |
| `ErrorHandler` | `function<void(string_view)>` |
| `Headers` | `vector<pair<string, string>>` |

---

### http_proxy.hpp

Bidirectional HTTP relay to upstream servers.

#### HttpProxy

| Method | Description |
|--------|-------------|
| `HttpProxy(EventLoop&, string_view upstream_host, uint16_t upstream_port)` | Constructor |
| `void forward(const HttpRequest&, SendResponse, function<void(string_view)> on_error)` | Forward request to upstream, invoke callback with response |
| `void set_timeout(milliseconds ms)` | Set forward timeout (default 30s) |
| `void set_tls(bool enable)` | Enable TLS to upstream `(WITH_SSL)` |

**Type alias:** `SendResponse = function<void(const HttpResponse&)>`

#### HttpProxyManager

| Method | Description |
|--------|-------------|
| `explicit HttpProxyManager(EventLoop&)` | Constructor |
| `HttpProxy& add(string_view host, uint16_t port)` | Add a proxy to upstream target |
| `void cleanup()` | Remove completed proxy instances |

---

### tcp.hpp

Non-blocking TCP connection and listener primitives.

#### TcpConnection

Owns a single non-blocking TCP client socket. Destruction closes fd.

| Method | Description |
|--------|-------------|
| `TcpConnection(int fd, sockaddr_storage, socklen_t) noexcept` | Take ownership of connected fd |
| `int fd() const noexcept` | Socket file descriptor |
| `string peer_address() const` | Peer IP address string |
| `uint16_t peer_port() const noexcept` | Peer port number |
| `ssize_t read(void* buf, size_t len) noexcept` | Non-blocking read (0=EOF, -1=EAGAIN) |
| `ssize_t write(const void* buf, size_t len) noexcept` | Non-blocking write (-1=EAGAIN) |

#### TcpListener

Non-blocking TCP listening socket with SO_REUSEPORT.

| Method | Description |
|--------|-------------|
| `explicit TcpListener(uint16_t port, int backlog)` | Bind and listen (0 = OS picks port) |
| `static TcpListener borrow_fd(int fd)` | Wrap existing fd without ownership |
| `int fd() const noexcept` | Socket file descriptor |
| `uint16_t local_port() const` | Bound port via getsockname |
| `optional<TcpConnection> accept()` | Non-blocking accept (nullopt on EAGAIN) |

---

### tcp_client.hpp

Async non-blocking TCP client with EventLoop integration.

#### TcpClientState (enum)

`Idle`, `Resolving`, `Connecting`, `TlsHandshake`, `Connected`, `Closing`, `Closed`, `Error`

#### TcpClient

| Method | Description |
|--------|-------------|
| `explicit TcpClient(EventLoop&)` | Constructor |
| `void connect(string_view host, uint16_t port)` | Start async connect (DNS is synchronous) |
| `void send(string_view data)` | Enqueue data for sending |
| `void close()` | Initiate graceful close |
| `TcpClientState state() const noexcept` | Current connection state |
| `int fd() const noexcept` | Socket file descriptor |
| `bool connected() const noexcept` | True if state is Connected |
| `void on_connect(function<void()>)` | Set connect callback |
| `void on_data(function<void(const char*, size_t)>)` | Set data received callback |
| `void on_close(function<void()>)` | Set close callback |
| `void on_error(function<void(string_view)>)` | Set error callback |
| `void set_connect_timeout(milliseconds ms)` | Set connection timeout |
| `void set_idle_timeout(milliseconds ms)` | Set idle timeout |
| `void enable_tls(bool verify)` | Enable TLS (call before connect()) `(WITH_SSL)` |
| `void start_tls()` | Upgrade plain connection to TLS (STARTTLS) `(WITH_SSL)` |

---

## WebSocket

### websocket.hpp

WebSocket protocol implementation (RFC 6455).

**Constants:**

| Constant | Value | Description |
|----------|-------|-------------|
| `WS_OP_CONTINUATION` | `0x0` | Continuation frame |
| `WS_OP_TEXT` | `0x1` | Text frame |
| `WS_OP_BINARY` | `0x2` | Binary frame |
| `WS_OP_CLOSE` | `0x8` | Close frame |
| `WS_OP_PING` | `0x9` | Ping frame |
| `WS_OP_PONG` | `0xA` | Pong frame |

**Free functions:**

| Function | Description |
|----------|-------------|
| `string ws_accept_key(string_view key)` | Compute Sec-WebSocket-Accept from key |
| `bool is_ws_upgrade(const HttpRequest&)` | True if request is a WebSocket upgrade |
| `string ws_build_frame(uint8_t opcode, string_view payload, bool fin)` | Build server-to-client frame (no mask) |
| `string ws_build_client_frame(uint8_t opcode, string_view payload, bool fin)` | Build client-to-server frame (with mask) |
| `optional<WsConnection> ws_upgrade(HttpConnection&, const HttpRequest&)` | Accept WebSocket upgrade; returns WsConnection |

#### WsParser

Push-parser for WebSocket frames. Handles masking, fragmentation, control frames.

| Method | Description |
|--------|-------------|
| `void set_handler(MessageHandler h)` | Set message callback |
| `bool feed(const char* data, size_t len)` | Feed raw bytes; false on protocol error |
| `string_view error() const noexcept` | Description of last error |

**Type alias:** `MessageHandler = function<void(uint8_t opcode, string payload)>`

#### WsConnection

Owns a TcpConnection after WebSocket upgrade.

| Method | Description |
|--------|-------------|
| `explicit WsConnection(TcpConnection)` | Constructor |
| `int fd() const noexcept` | Socket file descriptor |
| `bool on_readable(MessageHandler, CloseHandler)` | Read and deliver messages; false on close/EOF |
| `void send_text(string_view)` | Send text frame |
| `void send_binary(string_view)` | Send binary frame |
| `void send_ping(string_view data)` | Send ping frame |
| `void send_close(uint16_t code, string_view reason)` | Send close frame |

---

### ws_client.hpp

Async WebSocket client with auto-reconnect, codecs, and request/response correlation.

#### WsMessage (struct)

| Field | Type | Description |
|-------|------|-------------|
| `type` | `Type` | Request, Response, or Error |
| `id` | `string` | Correlation ID |
| `action` | `string` | Action/method name (Request only) |
| `payload` | `json` | JSON payload |
| `error_code` | `string` | Error code (Error only) |
| `error_description` | `string` | Error description (Error only) |

| Method | Description |
|--------|-------------|
| `string to_json() const` | Default serialization to JSON string |
| `static WsMessage from_json(string_view)` | Deserialize from JSON string |

**Enum:** `WsMessage::Type { Request, Response, Error }`

#### WsCodec (struct)

Strategy interface for custom wire formats (OCPP, JSON-RPC, etc.).

| Method | Description |
|--------|-------------|
| `virtual string serialize(const WsMessage&) const = 0` | Encode message to wire format |
| `virtual WsMessage deserialize(string_view) const = 0` | Decode from wire format |

#### WsClientState (enum)

`Idle`, `Connecting`, `Upgrading`, `Connected`, `Closing`, `Reconnecting`, `Closed`, `Error`

#### WsClient

| Method | Description |
|--------|-------------|
| `explicit WsClient(EventLoop&)` | Constructor |
| `void connect(string_view url, const vector<string>& protocols, const vector<pair<string,string>>& headers)` | Connect to WebSocket URL |
| `void close(uint16_t code, string_view reason)` | Initiate close |
| `void reconnect()` | Force close and reconnect |
| `bool connected() const noexcept` | True if state is Connected |
| `WsClientState state() const noexcept` | Current state |
| `void send_text(string_view)` | Send text frame |
| `void send_binary(string_view)` | Send binary frame |
| `void send_ping(string_view data)` | Send ping frame |
| `void send(const WsMessage&, ResponseHandler, milliseconds timeout)` | Send message with response correlation |
| `void on_connect(function<void()>)` | Set connect callback |
| `void on_message(MessageHandler)` | Set raw message callback |
| `void on_close(CloseHandler)` | Set close callback |
| `void on_error(ErrorHandler)` | Set error callback |
| `void on_action(string_view action, ActionHandler)` | Register handler for incoming action |
| `void auto_reconnect(bool enable)` | Enable/disable auto-reconnect |
| `void set_reconnect_max_delay(seconds max)` | Set max reconnect delay (default 60s) |
| `void set_ping_interval(seconds interval)` | Set ping interval (default 30s) |
| `void set_connect_timeout(milliseconds ms)` | Set connection timeout |
| `void set_codec(unique_ptr<WsCodec>)` | Set custom codec for serialization |
| `void enable_tls(bool verify)` | Enable TLS `(WITH_SSL)` |

**Type aliases:**

| Alias | Definition |
|-------|------------|
| `MessageHandler` | `function<void(uint8_t opcode, string payload)>` |
| `CloseHandler` | `function<void(uint16_t code, string_view reason)>` |
| `ErrorHandler` | `function<void(string_view error)>` |
| `ResponseHandler` | `function<void(const WsMessage& response)>` |
| `ActionHandler` | `function<void(WsClient&, const WsMessage& request, WsMessage& response)>` |

---

## Event Loop

### event_loop.hpp

Single-threaded event loop based on epoll + timerfd + signalfd.

#### EventLoop

| Method | Description |
|--------|-------------|
| `EventLoop()` | Constructor (creates epoll fd) |
| `void run()` | Block until stop() is called |
| `void stop() noexcept` | Request loop termination |
| `bool running() const noexcept` | True if loop is running |
| `void add_io(int fd, uint32_t events, IOCallback)` | Register fd for epoll monitoring |
| `void modify_io(int fd, uint32_t events)` | Change monitored events for registered fd |
| `void remove_io(int fd)` | Remove fd from epoll (does not close it) |
| `TimerId add_timer(milliseconds interval, TimerCallback, bool repeat)` | Add timer; returns id for cancellation |
| `void cancel_timer(TimerId id)` | Cancel and destroy a timer |
| `void add_signal(int signum, SignalCallback)` | Register signal handler via signalfd |
| `void remove_signal(int signum)` | Unregister signal handler |

**Type aliases:**

| Alias | Definition |
|-------|------------|
| `IOCallback` | `function<void(uint32_t events)>` |
| `TimerCallback` | `function<void()>` |
| `SignalCallback` | `function<void(const signalfd_siginfo&)>` |
| `TimerId` | `int` |

**Constants:**

| Constant | Value | Description |
|----------|-------|-------------|
| `kInvalidTimer` | `-1` | Sentinel for unset timer |

---

## PostgreSQL

### pg.hpp `(WITH_POSTGRESQL)`

Async PostgreSQL connection pool with LISTEN/NOTIFY.

#### PgResult

RAII wrapper over PGresult* (PQclear in destructor).

| Method | Description |
|--------|-------------|
| `explicit PgResult(PGresult*)` | Take ownership of result |
| `ExecStatusType status() const` | PQresultStatus |
| `const char* status_string() const` | PQresStatus |
| `const char* error_message() const` | PQresultErrorMessage |
| `int rows() const` | PQntuples |
| `int columns() const` | PQnfields |
| `const char* column_name(int col) const` | PQfname |
| `int column_index(const char* name) const` | PQfnumber |
| `Oid column_type(int col) const` | PQftype |
| `bool is_null(int row, int col) const` | PQgetisnull |
| `const char* value(int row, int col) const` | PQgetvalue |
| `int length(int row, int col) const` | PQgetlength |
| `bool ok() const` | True if PGRES_TUPLES_OK or PGRES_COMMAND_OK |
| `PGresult* handle() const` | Raw handle (do not call PQclear) |

#### PgQuery

Async query with completion callbacks.

| Method | Description |
|--------|-------------|
| `explicit PgQuery(string sql, bool quiet)` | Constructor |
| `PgQuery& on_result(ResultHandler)` | Set result callback |
| `PgQuery& on_exception(ExceptionHandler)` | Set exception callback |
| `uint64_t id() const` | Unique query ID |
| `const string& sql() const` | SQL text |
| `bool quiet() const` | True if logging is suppressed |
| `bool canceled() const` | True if cancel was requested |
| `void mark_canceled()` | Mark query as canceled |
| `void deliver(vector<PgResult>)` | Invoke result handler |
| `void fail(string_view error)` | Invoke exception handler |

**Type aliases:**

| Alias | Definition |
|-------|------------|
| `ResultHandler` | `function<void(vector<PgResult>)>` |
| `ExceptionHandler` | `function<void(string_view)>` |

#### PgConnState (enum)

`Connecting`, `Ready`, `Busy`, `Error`

#### PgConnection

Single async libpq connection with EventLoop integration.

| Method | Description |
|--------|-------------|
| `explicit PgConnection(string conninfo)` | Constructor |
| `bool connect_start()` | Start non-blocking connect |
| `PostgresPollingStatusType connect_poll()` | Poll connection handshake |
| `bool reset_start()` | Start async connection reset |
| `PostgresPollingStatusType reset_poll()` | Poll reset progress |
| `bool send_query(const string& sql)` | Send async query (Ready state required) |
| `bool cancel(string& errbuf)` | Cancel running query via PQcancel |
| `vector<PgResult> collect_results()` | Consume input and collect results |
| `bool flush()` | Flush output buffer |
| `int consume_notify(const function<void(const char*, const char*)>&)` | Check for NOTIFY messages |
| `int fd() const` | Socket file descriptor |
| `bool connected() const` | True if connection is established |
| `PgConnState state() const` | Current connection state |
| `void set_state(PgConnState)` | Set connection state |
| `bool resetting() const` | True if connection is being reset |
| `bool needs_flush() const` | True if output buffer needs flushing |
| `const char* error_message() const` | Current error message |
| `PgQuery* current_query() const` | Currently executing query |
| `void set_current_query(PgQuery*)` | Set current query |
| `const char* pg_host() const` | Connected host |
| `const char* pg_port() const` | Connected port |
| `const char* pg_user() const` | Connected user |
| `const char* pg_dbname() const` | Connected database |
| `int backend_pid() const` | PostgreSQL backend PID |
| `void set_notice_callback(NoticeCallback)` | Set notice message callback |

**Type alias:** `NoticeCallback = function<void(const char* message)>`

#### PgPool

Connection pool with EventLoop integration, reconnect, and LISTEN/NOTIFY.

| Method | Description |
|--------|-------------|
| `PgPool(EventLoop&, string conninfo, size_t min, size_t max, Logger*)` | Constructor |
| `void start()` | Open min_conns and register with event loop |
| `QueryId execute(string sql, ResultHandler, ExceptionHandler, bool quiet)` | Schedule async query; returns QueryId |
| `bool cancel(QueryId id)` | Cancel running or queued query |
| `void heartbeat()` | Check health, reconnect dead connections |
| `void listen(const string& channel, NotifyHandler)` | Subscribe to PostgreSQL NOTIFY channel |
| `void unlisten(string_view channel)` | Unsubscribe from channel |
| `size_t connection_count() const` | Number of connections in pool |
| `size_t queue_size() const` | Number of queued queries |

**Type aliases:**

| Alias | Definition |
|-------|------------|
| `QueryId` | `uint64_t` |
| `NotifyHandler` | `function<void(string_view channel, string_view payload)>` |

---

### pg_utils.hpp `(WITH_POSTGRESQL)`

Free functions for PG result conversion and SQL utilities.

| Function | Description |
|----------|-------------|
| `string pg_result_to_json(const PgResult&, string_view format, string_view object_name)` | Format PgResult as JSON (auto/array/null wrapping) |
| `void reply_pg(HttpResponse&, const vector<PgResult>&, string_view format, string_view object_name)` | Set response body from PG results |
| `string pg_sql_to_json(const PgResult&)` | Serialize PgResult as JSON array from raw SQL columns |
| `void reply_sql(HttpResponse&, const vector<PgResult>&)` | Like reply_pg() for raw SQL results |
| `string pq_quote_literal(string_view val)` | SQL-escape string literal without PGconn |
| `string headers_to_json(const vector<pair<string,string>>&)` | Convert HTTP headers to JSON object string |
| `string params_to_json(const vector<pair<string,string>>&)` | Convert URL params to JSON object string |
| `int check_pg_error(string_view json, string& error_message)` | Parse error from PG result JSON |
| `HttpStatus error_code_to_status(int error_code)` | Map PG error code to HTTP status |
| `string form_to_json(string_view form_body)` | URL-encoded form params to JSON object |

---

### pg_exec.hpp `(WITH_POSTGRESQL)`

Deferred PG dispatch helper.

| Function | Description |
|----------|-------------|
| `void exec_sql(PgPool&, const HttpRequest&, HttpResponse&, string sql, PgResultHandler)` | Deferred PG dispatch: mark response deferred, execute SQL, invoke handler with results |

**Type alias:** `PgResultHandler = function<void(shared_ptr<HttpConnection>, vector<PgResult>)>`

---

### bot_session.hpp `(WITH_POSTGRESQL)`

OAuth2 "apibot" session manager via PostgreSQL.

#### BotSession

| Method | Description |
|--------|-------------|
| `BotSession(PgPool&, string agent, string host)` | Constructor |
| `const string& session() const noexcept` | Current session string (empty if not authenticated) |
| `bool valid() const noexcept` | True if session is non-empty and not expired |
| `void set_credentials(string client_id, string client_secret, string username)` | Set OAuth2 credentials |
| `void refresh_if_needed()` | Call from heartbeat; refreshes session if expired |
| `void sign_out()` | Sign out current session |
| `void execute_action(const string& id, string_view action, ResultHandler, ExceptionHandler)` | Authorize + execute object action |

---

### custom_process.hpp `(WITH_POSTGRESQL)`

Base class for custom background processes.

#### CustomProcess

| Method | Description |
|--------|-------------|
| `virtual string_view name() const = 0` | Process name for config and registration |
| `virtual string_view title() const` | Display name for process title (defaults to name()) |
| `virtual void on_start(EventLoop&, Application&) = 0` | Called after EventLoop + PgPool are ready |
| `virtual void heartbeat(time_point now)` | Called every second |
| `virtual void on_stop()` | Called before EventLoop destruction |

---

### process_module.hpp `(WITH_POSTGRESQL)`

Abstract base for process business logic and generic wrapper.

#### ProcessModule

| Method | Description |
|--------|-------------|
| `virtual string_view name() const = 0` | Module name for logs and process title |
| `virtual void on_start(EventLoop&, Application&) = 0` | Called after EventLoop + PgPool are ready |
| `virtual void heartbeat(time_point now)` | Called every second |
| `virtual void on_stop()` | Called before EventLoop destruction |

#### ModuleProcess

Generic CustomProcess that wraps a ProcessModule. Delegates all lifecycle methods.

| Method | Description |
|--------|-------------|
| `explicit ModuleProcess(unique_ptr<ProcessModule>)` | Constructor; takes ownership of module |
| `string_view name() const override` | Delegates to module->name() |
| `void on_start(EventLoop&, Application&) override` | Delegates to module->on_start() |
| `void heartbeat(time_point) override` | Delegates to module->heartbeat() |
| `void on_stop() override` | Delegates to module->on_stop() |

---

## Authentication & Security

### jwt.hpp `(WITH_SSL)`

JWT creation, verification, and HMAC utilities.

**Types:**

| Type | Description |
|------|-------------|
| `JwtExpiredError` | Exception: token has expired |
| `JwtVerificationError` | Exception: signature invalid or token otherwise invalid |

#### JwtClaims (struct)

| Field | Type | Description |
|-------|------|-------------|
| `sub` | `string` | Subject (session ID) |
| `aud` | `string` | Audience (OAuth2 client ID) |
| `iss` | `string` | Issuer |

**Free functions:**

| Function | Description |
|----------|-------------|
| `JwtClaims verify_jwt(string_view token, const OAuthProviders&, const JwtKeyResolver&)` | Verify JWT against OAuth2 provider cache (HS/RS/ES/PS algorithms) |
| `string create_jwt(const OAuthProviders&, int expires_in_secs)` | Create HS256 JWT signed with default "web" app secret |
| `string verify_and_resign_jwt(string_view token, const OAuthProviders&, const JwtKeyResolver&)` | Verify any-algorithm token, re-sign as HS256 |
| `string hmac_sha256_hex(string_view key, string_view data)` | HMAC-SHA256 as lowercase hex string |

**Type alias:** `JwtKeyResolver = function<string(string_view kid)>`

---

### oauth_providers.hpp

OAuth2 provider configuration cache.

#### OAuthApp (struct)

| Field | Type | Description |
|-------|------|-------------|
| `provider` | `string` | Provider filename (e.g. "default", "google") |
| `name` | `string` | App section name (e.g. "web", "service") |
| `client_id` | `string` | Unique identifier |
| `client_secret` | `string` | Secret for JWT/OAuth2 |
| `algorithm` | `string` | JWT algorithm (e.g. "HS256") |
| `issuers` | `vector<string>` | JWT iss claim values |
| `javascript_origins` | `vector<string>` | CORS origins |
| `redirect_uris` | `vector<string>` | Allowed redirect URIs |
| `allowed_ips` | `vector<string>` | IP whitelist |
| `scopes` | `vector<string>` | Allowed OAuth2 scopes |
| `auth_uri` | `string` | Authorization endpoint |
| `token_uri` | `string` | Token exchange endpoint |
| `cert_uri` | `string` | JWKS public key endpoint |

#### OAuthProviders

| Method | Description |
|--------|-------------|
| `void load(const path& oauth2_dir)` | Load all *.json files from directory |
| `void clear()` | Clear all loaded applications |
| `const vector<OAuthApp>& apps() const noexcept` | All loaded applications |
| `const OAuthApp* find_by_client_id(string_view) const` | Find app by client_id |
| `const OAuthApp* find(string_view provider, string_view app_name) const` | Find by provider + app name |
| `const OAuthApp* find_default(string_view app_name) const` | Find default provider app by name |
| `pair<string,string> credentials(string_view app_name) const` | Get {client_id, client_secret} for app |
| `vector<string> allowed_origins() const` | Collect all unique javascript_origins |

---

### site_config.hpp

Per-site configuration loaded from conf/sites/*.json.

#### SiteOAuth2 (struct)

| Field | Type | Description |
|-------|------|-------------|
| `identifier` | `string` | Login page URL |
| `secret` | `string` | Password page URL |
| `consent` | `string` | Consent screen URL (`prompt=consent`) |
| `callback` | `string` | Success redirect URL |
| `error` | `string` | Error redirect URL |
| `debug` | `string` | Debug redirect URL |

#### SiteConfig (struct)

| Field | Type | Description |
|-------|------|-------------|
| `hosts` | `vector<string>` | Hostnames this config applies to |
| `root` | `string` | Document root |
| `oauth2` | `SiteOAuth2` | OAuth2 redirect URLs |

#### SiteConfigs

| Method | Description |
|--------|-------------|
| `void load(const path& sites_dir)` | Load all *.json from directory |
| `void clear()` | Clear all configurations |
| `const SiteConfig* find(string_view hostname) const` | Find config by hostname |
| `const vector<SiteConfig>& configs() const noexcept` | All loaded configs |

---

## Configuration & Logging

### config.hpp

Type-safe JSON configuration with environment variable expansion.

#### ConfigError

Exception type for configuration errors. Inherits `std::runtime_error`.

#### Config

| Method | Description |
|--------|-------------|
| `static Config from_file(const path&)` | Load from file; throws ConfigError |
| `static Config from_string(string_view json)` | Load from JSON string |
| `void reload()` | Reload from same file (SIGHUP hot-reload) |
| `const path& path() const noexcept` | Source file path |
| `string get_string(string_view key_path) const` | Get required string (throws if missing) |
| `optional<string> get_string_opt(string_view key_path) const` | Get optional string |
| `string get_string(string_view key_path, string_view default_value) const` | Get string with default |
| `int64_t get_int(string_view key_path) const` | Get required integer |
| `int64_t get_int(string_view key_path, int64_t default_value) const` | Get integer with default |
| `bool get_bool(string_view key_path) const` | Get required boolean |
| `bool get_bool(string_view key_path, bool default_value) const` | Get boolean with default |
| `Config get_section(string_view key_path) const` | Get sub-object as Config view |
| `bool has(string_view key_path) const noexcept` | Check if key path exists |
| `const json& json() const noexcept` | Direct access to underlying JSON |

Key paths use dot notation: `"server.port"`, `"database.host"`.

String values support `${VAR_NAME}` environment variable expansion.

---

### settings.hpp

Typed, validated application settings populated from Config.

#### ValidationError (struct)

| Field | Type | Description |
|-------|------|-------------|
| `key` | `string` | Config key path |
| `message` | `string` | Human-readable description |

#### AppSettings (struct)

**Application identity:**

| Field | Default | Description |
|-------|---------|-------------|
| `name` | `APP_NAME` | Application name |
| `description` | `APP_DESCRIPTION` | Application description |
| `version` | `APP_VERSION` | Application version |
| `locale` | `APP_DEFAULT_LOCALE` | Default locale |

**Paths:**

| Field | Default | Description |
|-------|---------|-------------|
| `prefix` | `APP_PREFIX` | Base directory for all paths |
| `conf_prefix` | `APP_CONF_PREFIX` | Config subdirectory |
| `conf_file` | resolved | Configuration file path |
| `pid_file` | resolved | PID file path |
| `lock_file` | resolved | Lock file path |
| `error_log` | resolved | Error log path |
| `access_log` | resolved | Access log path |
| `stream_log` | resolved | Stream log path |
| `postgres_log` | resolved | PostgreSQL log path |
| `doc_root` | resolved | Document root |
| `cache_prefix` | resolved | Cache directory |

**Logging:**

| Field | Default | Description |
|-------|---------|-------------|
| `log_level` | `APP_DEFAULT_LOG_LEVEL` | Minimum log level |
| `log_max_size` | `APP_DEFAULT_LOG_MAX_SIZE` | Max log file size before rotation |
| `log_keep_rotated` | `5` | Number of rotated logs to keep |
| `log_compress` | `true` | Gzip rotated logs |

**Server:**

| Field | Default | Description |
|-------|---------|-------------|
| `server_listen` | `APP_DEFAULT_LISTEN` | Listen address |
| `server_port` | `APP_DEFAULT_PORT` | Listen port |
| `server_backlog` | `APP_DEFAULT_LISTEN_BACKLOG` | listen() backlog |
| `server_timeout` | `APP_DEFAULT_SERVER_TIMEOUT` | Request timeout (ms) |

**Process model:**

| Field | Default | Description |
|-------|---------|-------------|
| `workers` | `APP_DEFAULT_WORKERS` | Number of worker processes |
| `master` | `false` | Use master/worker process model |
| `helper` | `false` | Spawn helper process |
| `daemon` | `false` | Run as daemon |

**System:**

| Field | Default | Description |
|-------|---------|-------------|
| `user` | `APP_DEFAULT_USER` | Run as user |
| `group` | `APP_DEFAULT_GROUP` | Run as group |
| `limit_nofile` | `0` | File descriptor limit (0 = system default) |

**PostgreSQL:**

| Field | Default | Description |
|-------|---------|-------------|
| `pg_connect` | `false` | Enable PG connections |
| `pg_notice` | `false` | Enable PG notice logging |
| `pg_connect_timeout` | `APP_DEFAULT_PG_CONNECT_TIMEOUT` | Connection timeout (seconds) |
| `pg_conninfo_worker` | `""` | Worker pool conninfo |
| `pg_conninfo_helper` | `""` | Helper pool conninfo |
| `pg_conninfo_kernel` | `""` | Kernel pool conninfo |
| `pg_pool_min` | `1` | Minimum pool connections |
| `pg_pool_max` | `5` | Maximum pool connections |

| Method | Description |
|--------|-------------|
| `AppSettings()` | Constructor; resolves default paths from prefix |
| `void populate(const Config&)` | Override fields from JSON config |
| `vector<ValidationError> validate() const` | Strict validation |
| `path resolve(string_view relative) const` | Resolve relative path against prefix |
| `int effective_workers() const` | Workers if > 0, else nproc |
| `static string build_pg_conninfo(const Config&, string_view role, int timeout)` | Build PG conninfo from config + env vars |

---

### logger.hpp

Structured logging with multiple targets and gzip rotation.

#### LogLevel (enum)

| Value | Level |
|-------|-------|
| `emerg` | 0 — system is unusable |
| `alert` | 1 — action must be taken immediately |
| `crit` | 2 — critical conditions |
| `error` | 3 — error conditions |
| `warn` | 4 — warning conditions |
| `notice` | 5 — normal but significant |
| `info` | 6 — informational |
| `debug` | 7 — debug-level |

**Free functions:**

| Function | Description |
|----------|-------------|
| `string_view level_name(LogLevel) noexcept` | Level name string |
| `LogLevel level_from_string(string_view)` | Parse level from string |

#### LogTarget (struct)

Abstract log output target.

| Method | Description |
|--------|-------------|
| `virtual void write(LogLevel, string_view message) = 0` | Write log message |
| `virtual void flush()` | Flush buffered output |
| `virtual void reopen()` | Reopen file handles (log rotation) |

#### StderrTarget

| Method | Description |
|--------|-------------|
| `StderrTarget()` | Constructor (detects TTY for colors) |
| `void write(LogLevel, string_view) override` | Write to stderr |

#### FileTarget

| Method | Description |
|--------|-------------|
| `FileTarget(string path, size_t max_size, int max_backups, bool compress)` | Constructor with rotation settings |
| `void write(LogLevel, string_view) override` | Write to file (rotates if over max_size) |
| `void flush() override` | Flush file descriptor |
| `void reopen() override` | Close and reopen file |
| `void set_max_size(size_t bytes) noexcept` | Set max file size |
| `void set_max_backups(int n) noexcept` | Set number of rotated backups |
| `void set_compress(bool) noexcept` | Enable/disable gzip compression |

**Constants:** `k_default_max_size`, `k_default_max_backups`

#### SyslogTarget

| Method | Description |
|--------|-------------|
| `explicit SyslogTarget(string ident)` | Constructor with syslog identifier |
| `void write(LogLevel, string_view) override` | Write to syslog |

#### Logger

| Method | Description |
|--------|-------------|
| `void add_target(unique_ptr<LogTarget>)` | Add log output target |
| `void set_file_target(string path, size_t max_size, int max_backups, bool compress)` | Replace or add FileTarget |
| `void set_level(LogLevel) noexcept` | Set minimum log level |
| `LogLevel level() const noexcept` | Get current log level |
| `void log(LogLevel, string_view message)` | Write log message |
| `void log(LogLevel, fmt::format_string, Args...)` | Write formatted log message |
| `void emerg(fmt::format_string, Args...)` | Log at emerg level |
| `void alert(fmt::format_string, Args...)` | Log at alert level |
| `void crit(fmt::format_string, Args...)` | Log at crit level |
| `void error(fmt::format_string, Args...)` | Log at error level |
| `void warn(fmt::format_string, Args...)` | Log at warn level |
| `void notice(fmt::format_string, Args...)` | Log at notice level |
| `void info(fmt::format_string, Args...)` | Log at info level |
| `void debug(fmt::format_string, Args...)` | Log at debug level |
| `void flush()` | Flush all targets |
| `void reopen()` | Reopen all FileTarget handles |

**Global logger:**

| Function | Description |
|----------|-------------|
| `Logger& global_logger() noexcept` | Access global logger singleton |
| `void log_emerg(fmt::format_string, Args...)` | Log to global logger at emerg |
| `void log_error(fmt::format_string, Args...)` | Log to global logger at error |
| `void log_warn(fmt::format_string, Args...)` | Log to global logger at warn |
| `void log_notice(fmt::format_string, Args...)` | Log to global logger at notice |
| `void log_info(fmt::format_string, Args...)` | Log to global logger at info |
| `void log_debug(fmt::format_string, Args...)` | Log to global logger at debug |

---

### process.hpp

Process role definitions and child process metadata.

#### ProcessRole (enum)

| Value | Description |
|-------|-------------|
| `master` | Master process (manages children) |
| `single` | No fork; all in one process (default) |
| `worker` | HTTP request handler process |
| `helper` | Background helper process |
| `custom` | User-defined background process |
| `signaller` | Signal sender process (-s flag) |

**Free function:**

| Function | Description |
|----------|-------------|
| `string_view role_name(ProcessRole) noexcept` | Human-readable role name |

#### ChildInfo (struct)

| Field | Type | Description |
|-------|------|-------------|
| `pid` | `pid_t` | Child process ID |
| `role` | `ProcessRole` | Worker, helper, or custom |
| `name` | `string` | Process name |
| `shutting_down` | `bool` | True = do not respawn on exit |

---

## Utilities

### base64.hpp

Base64 encoding/decoding (RFC 4648).

| Function | Description |
|----------|-------------|
| `string base64_encode(string_view input)` | Encode binary data to base64 |
| `string base64_decode(string_view input)` | Decode base64 to binary (throws on invalid input) |

---

### file_utils.hpp

Filesystem utilities.

| Function | Description |
|----------|-------------|
| `bool create_directories(const path&)` | Create directory tree (mkdir -p) |
| `void delete_file(const path&) noexcept` | Remove file (silent if not exists) |
| `bool write_file(const path&, string_view data)` | Write data to file, creating parent dirs |
| `string sha256_hex(string_view data)` | SHA256 hex digest (OpenSSL EVP) |
| `string_view file_mime_type(string_view extension)` | MIME type from file extension |
| `bool is_safe_path(string_view path)` | True if path has no "..", nulls, or empty segments |

---

### crash_handler.hpp

Fatal signal handler with backtrace and addr2line integration.

| Function | Description |
|----------|-------------|
| `void install_crash_handler(string_view log_file) noexcept` | Install SIGSEGV/SIGFPE/SIGILL/SIGBUS/SIGABRT handlers |
| `void setup_crash_altstack() noexcept` | Re-arm alternate signal stack after fork |
| `void set_crash_log_path(string_view log_file) noexcept` | Update error log path without reinstalling handlers |

---

### yaml_writer.hpp

JSON to YAML converter for OpenAPI specs.

| Function | Description |
|----------|-------------|
| `string json_to_yaml(const json& j, int indent)` | Convert JSON value to YAML string |

---

## HTTP Clients

### fetch_client.hpp

Runtime-selectable HTTP client wrapper (CurlClient or HttpClient).

#### FetchResponse (struct)

| Field | Type | Description |
|-------|------|-------------|
| `status_code` | `int` | HTTP status code |
| `body` | `string` | Response body |
| `headers` | `vector<pair<string,string>>` | Response headers |

#### FetchClient

| Method | Description |
|--------|-------------|
| `explicit FetchClient(EventLoop&, Backend = auto_select)` | Constructor with backend selection |
| `Backend active_backend() const` | Which backend is actually in use |
| `void request(string_view method, string_view url, string_view body, const Headers&, DoneHandler, ErrorHandler)` | Full async HTTP request |
| `void get(string_view url, const Headers&, DoneHandler, ErrorHandler)` | GET shorthand |
| `void post(string_view url, string_view body, const Headers&, DoneHandler, ErrorHandler)` | POST shorthand |
| `void set_timeout(long ms)` | Set request timeout |
| `void set_proxy(string_view proxy)` | Set HTTP proxy `(WITH_CURL)` |

**Type aliases:**

| Alias | Definition |
|-------|------------|
| `Headers` | `vector<pair<string, string>>` |
| `DoneHandler` | `function<void(FetchResponse)>` |
| `ErrorHandler` | `function<void(string_view)>` |

**Enum:** `Backend { auto_select, curl, http }`

---

### curl_client.hpp `(WITH_CURL)`

Async libcurl multi wrapper integrated with EventLoop.

#### CurlResponse (struct)

| Field | Type | Description |
|-------|------|-------------|
| `status_code` | `int` | HTTP status code |
| `body` | `string` | Response body |
| `headers` | `vector<pair<string,string>>` | Response headers |

#### CurlClient

| Method | Description |
|--------|-------------|
| `explicit CurlClient(EventLoop&)` | Constructor |
| `void perform(string_view url, string_view method, string_view content, const vector<pair<string,string>>&, DoneHandler, FailHandler, WriteHandler)` | Full async HTTP request |
| `void get(string_view url, const vector<pair<string,string>>&, DoneHandler, FailHandler)` | GET shorthand |
| `void post(string_view url, string_view content, const vector<pair<string,string>>&, DoneHandler, FailHandler)` | POST shorthand |
| `void set_timeout(long ms) noexcept` | Set request timeout |
| `void set_proxy(string_view proxy)` | Set HTTP proxy |

**Type aliases:**

| Alias | Definition |
|-------|------------|
| `DoneHandler` | `function<void(CurlResponse)>` |
| `FailHandler` | `function<void(int curl_code, string_view error)>` |
| `WriteHandler` | `function<void(string_view chunk)>` |

---

## Communication

### smtp_client.hpp `(WITH_SSL)`

Async SMTP client with STARTTLS support.

#### SmtpConfig (struct)

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `host` | `string` | — | SMTP server hostname |
| `port` | `uint16_t` | `587` | 25=plain, 587=STARTTLS, 465=implicit TLS |
| `username` | `string` | — | Auth username |
| `password` | `string` | — | Auth password |
| `from` | `string` | — | Envelope sender (defaults to username) |

#### SmtpMessage (struct)

| Field | Type | Description |
|-------|------|-------------|
| `from` | `string` | Sender address |
| `to` | `vector<string>` | Recipient addresses |
| `subject` | `string` | Message subject |
| `body` | `string` | Message body |
| `content_type` | `string` | Body content type (default "text/plain") |
| `on_done` | `function<void(const SmtpMessage&)>` | Success callback |
| `on_error` | `function<void(const SmtpMessage&, string_view)>` | Error callback |

#### SmtpClient

| Method | Description |
|--------|-------------|
| `SmtpClient(EventLoop&, const SmtpConfig&)` | Constructor |
| `SmtpMessage& add_message()` | Add message to send queue |
| `void send_mail()` | Connect and send all queued messages |
| `bool active() const noexcept` | True if sending is in progress |

---

## UDP

### udp.hpp

Non-blocking UDP socket primitives.

#### UdpDatagram (struct)

| Field | Type | Description |
|-------|------|-------------|
| `data` | `string` | Datagram payload |
| `peer_addr` | `sockaddr_storage` | Sender address |
| `peer_len` | `socklen_t` | Sender address length |

| Method | Description |
|--------|-------------|
| `string peer_ip() const` | Sender IP address string |
| `uint16_t peer_port() const` | Sender port number |

#### UdpSocket

RAII wrapper for non-blocking UDP socket.

| Method | Description |
|--------|-------------|
| `explicit UdpSocket(uint16_t port, string_view bind_addr)` | Bind UDP socket |
| `int fd() const noexcept` | Socket file descriptor |
| `uint16_t local_port() const` | Bound port number |
| `optional<UdpDatagram> recv()` | Non-blocking receive (nullopt on EAGAIN) |
| `ssize_t send(const void* data, size_t len, const sockaddr_storage&, socklen_t)` | Send datagram to address |
| `ssize_t reply(const UdpDatagram&, string_view data)` | Reply to datagram sender |

---

### udp_client.hpp

Async UDP client with EventLoop integration.

#### UdpClient

| Method | Description |
|--------|-------------|
| `UdpClient(EventLoop&, uint16_t local_port, string_view bind_addr)` | Constructor |
| `void start()` | Register socket with EventLoop |
| `void stop()` | Remove from EventLoop |
| `bool running() const noexcept` | True if registered with EventLoop |
| `int fd() const noexcept` | Socket file descriptor |
| `uint16_t local_port() const` | Bound port number |
| `ssize_t send_to(string_view data, string_view host, uint16_t port)` | Send to host:port (DNS resolved) |
| `ssize_t send_to(string_view data, const sockaddr_storage&, socklen_t)` | Send to raw address |
| `ssize_t reply(const UdpDatagram&, string_view data)` | Reply to datagram sender |
| `void on_datagram(function<void(const UdpDatagram&)>)` | Set datagram received callback |
| `void on_error(function<void(string_view)>)` | Set error callback |
