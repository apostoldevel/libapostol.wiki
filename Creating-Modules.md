# Creating Modules

Modules are the primary extension mechanism in libapostol. They handle HTTP requests, serve files, dispatch to PostgreSQL, and provide WebSocket connectivity.

## Module Hierarchy

```
Module (base interface)
│  ├─ name() → string_view
│  ├─ enabled() → bool
│  ├─ execute(req, resp) → bool      // return true = request handled
│  ├─ heartbeat(now)                  // called every 1 second
│  └─ on_start() / on_stop()
│
├─ ApostolModule (CORS, method dispatch, file serving, PG utilities)
│  ├─ check_location(req) → bool     // path-based filter
│  ├─ init_methods()                  // register method handlers
│  ├─ CORS automatic                  // add_allowed_origin(), add_allowed_header()
│  ├─ reply_error(), serve_file(), content_to_json()
│  └─ pg_result_to_json(), reply_pg(), exec_sql()     [WITH_POSTGRESQL]
│
└─ RoutedModule (path routing + OpenAPI spec generation)
   ├─ init_routes()                   // register routes via RouteBuilder
   ├─ RouteManager                    // {param} extraction, wildcard, priority
   ├─ /docs                           // Swagger UI (CDN)
   ├─ /docs/api.json                  // OpenAPI 3.0 JSON
   └─ /docs/api.yaml                  // OpenAPI 3.0 YAML
```

**Which base class to use:**

| Base Class | When to Use |
|-----------|-------------|
| `Module` | Minimal handler (healthcheck, simple path match) |
| `ApostolModule` | HTTP method dispatch with CORS, file serving, PG utilities |
| `RoutedModule` | Path-based routing with parameters, OpenAPI spec generation |

Most modules should use **RoutedModule** — it provides the richest feature set with minimal boilerplate.

## Worker Modules

Worker modules handle HTTP/WebSocket requests in worker processes.

### Constructor Pattern

```cpp
explicit MyModule(Application& app);
```

Workers receive only `Application&` and self-configure via `app.module_config("MyModule")`:

```cpp
MyModule::MyModule(Application& app)
#ifdef WITH_POSTGRESQL
    : pool_(app.has_db_pool() ? &app.db_pool() : nullptr)
#endif
{
    routes_.set_info("My Module API", "1.0.0", "Description");
}
```

### Registration

Workers are registered in `src/modules/Workers/Workers.hpp`:

```cpp
#pragma once

#include "apostol/application.hpp"
#include "MyModule/MyModule.hpp"

namespace apostol
{

static inline void create_workers(Application& app)
{
    if (app.module_enabled("MyModule") && app.has_db_pool())
        app.module_manager().add_module(std::make_unique<MyModule>(app));
}

} // namespace apostol
```

**Registration order matters** — first match wins. Place more specific modules before generic ones.

## Helper Modules

Helper modules run in a dedicated helper process with a separate event loop and PG pool.

### Constructor Pattern

```cpp
MyHelper(Application& app, EventLoop& loop);
```

Helpers receive an additional `EventLoop&` because they run in a separate process:

```cpp
MyHelper::MyHelper(Application& app, EventLoop& loop)
    : loop_(loop),
      pool_(app.has_db_pool() ? &app.db_pool() : nullptr)
{
}
```

### Registration

Helpers are registered in `src/modules/Helpers/Helpers.hpp`:

```cpp
#pragma once

#include "apostol/application.hpp"

#ifdef WITH_POSTGRESQL
#include "MyHelper/MyHelper.hpp"
#endif

namespace apostol
{

static inline void create_helpers(Application& app, EventLoop& loop)
{
#ifdef WITH_POSTGRESQL
    if (app.module_enabled("MyHelper") && app.has_db_pool())
        app.module_manager().add_module(std::make_unique<MyHelper>(app, loop));
#else
    (void)app;
    (void)loop;
#endif
}

} // namespace apostol
```

## RoutedModule + RouteBuilder API

`RoutedModule` combines `ApostolModule` with a `RouteManager` for path-based routing and automatic OpenAPI spec generation.

### Defining Routes

Override `init_routes()` (not `init_methods()` — it is `final` in RoutedModule):

```cpp
void MyModule::init_routes()
{
    // Simple endpoint
    routes_.add_route("GET", "/api/v1/ping",
        [](const HttpRequest&, HttpResponse& resp, const PathParams&) {
            resp.set_status(HttpStatus::ok)
                .set_body(R"({"ok":true})", "application/json; charset=utf-8");
        })
        .summary("Healthcheck")
        .tag("General")
        .response(200, "OK");

    // Path parameters
    routes_.add_route("GET", "/api/v1/users/{id}",
        [](const HttpRequest&, HttpResponse& resp, const PathParams& params) {
            auto user_id = params["id"];
            resp.set_status(HttpStatus::ok)
                .set_body(fmt::format(R"({{"id":"{}"}})", user_id),
                          "application/json; charset=utf-8");
        })
        .summary("Get user by ID")
        .tag("Users")
        .param("id", "path", "string", true, "User identifier")
        .response(200, "User found")
        .response(404, "User not found");

    // Wildcard route
    routes_.add_route("GET", "/static/*",
        [this](const HttpRequest& req, HttpResponse& resp, const PathParams&) {
            serve_file(req.path, resp, req.method == "HEAD");
        })
        .summary("Serve static files")
        .tag("Files");
}
```

### RouteBuilder Fluent API

Every `add_route()` call returns a `RouteBuilder&` for chaining metadata:

```cpp
routes_.add_route(method, path, handler)
    .summary("Short description")              // OpenAPI summary
    .description("Detailed description")       // OpenAPI description
    .tag("GroupName")                           // OpenAPI tag
    .deprecated(false)                          // Mark as deprecated
    .param(name, in, type, required, desc)     // Path/query parameter
    .request_body(content_type, schema, required)  // Request body
    .response(status_code, description)        // Response status
    .response(status_code, description, schema);   // Response with schema
```

### Path Matching Priority

RouteManager uses 3-pass matching:

1. **Exact match** — `/api/v1/ping`
2. **Parametric match** — `/api/v1/users/{id}` (extracts `id`)
3. **Wildcard match** — `/static/*` (matches any suffix)

### OpenAPI Endpoints

RoutedModule automatically provides these endpoints:

| Endpoint | Content |
|----------|---------|
| `GET /docs` | Swagger UI (loaded from CDN, no static files needed) |
| `GET /docs/api.json` | OpenAPI 3.0 specification (JSON) |
| `GET /docs/api.yaml` | OpenAPI 3.0 specification (YAML) |

The docs path is configurable via `set_docs_path("/custom-docs")`.

Set API metadata in the constructor:

```cpp
routes_.set_info("API Title", "1.0.0", "API Description");
routes_.add_server("https://api.example.com", "Production");
```

## CORS Handling

`ApostolModule` provides built-in CORS support:

```cpp
// In constructor or init_routes():
add_allowed_origin("https://app.example.com");
add_allowed_origin("http://localhost:3000");
add_allowed_header("Authorization");
```

Default allowed headers: `Content-Type`, `X-Requested-With`.

CORS headers are injected automatically on matching requests. `OPTIONS` preflight returns `204 No Content` with `Allow` and CORS headers.

To load allowed origins from OAuth2 provider config:

```cpp
load_allowed_origins(app.providers());
```

## Async PostgreSQL (exec_sql)

`exec_sql()` is the standard pattern for async database queries that don't block the event loop:

```cpp
#include "apostol/pg_exec.hpp"

void MyModule::init_routes()
{
    routes_.add_route("GET", "/api/v1/items",
        [this](const HttpRequest& req, HttpResponse& resp, const PathParams&) {
            exec_sql(*pool_, req, resp,
                "SELECT * FROM api.get_items()",
                [](std::shared_ptr<HttpConnection> conn,
                   std::vector<PgResult> results) {
                    HttpResponse r;
                    if (!results.empty() && results[0].ok()) {
                        reply_pg(r, results);  // formats PG result as JSON
                    } else {
                        reply_error(r, HttpStatus::internal_server_error,
                                    "query failed");
                    }
                    conn->send_response(r);
                });
        });
}
```

**How it works:**

1. `exec_sql()` marks the response as **deferred** (not sent immediately)
2. Captures the `HttpConnection` via `connection_ctx` (shared_ptr)
3. Dispatches the SQL query to `PgPool`
4. When the result arrives (async callback in the event loop):
   - On success: calls your result handler
   - On PG exception: automatically sends a `500` JSON error

### PG Result Utilities

```cpp
// Format PG result as JSON body
void reply_pg(HttpResponse& resp, const std::vector<PgResult>& results,
              std::string_view format = "", std::string_view object_name = "");

// Convert PG result to JSON string
std::string pg_result_to_json(const PgResult& result,
                              std::string_view format = "",
                              std::string_view object_name = "");

// SQL-escape a string literal (no PGconn* needed)
std::string pq_quote_literal(std::string_view val);

// Convert HTTP headers/params to JSON
std::string headers_to_json(const std::vector<std::pair<std::string, std::string>>& headers);
std::string params_to_json(const std::vector<std::pair<std::string, std::string>>& params);
```

## HTTP Utilities

Available as free functions (usable from any module type):

```cpp
#include "apostol/http_utils.hpp"

// Error response: {"error":{"code":N,"message":"..."}}
reply_error(resp, HttpStatus::not_found, "Resource not found");

// Redirect
redirect(resp, "/new-location", HttpStatus::moved_permanently);

// Request info
std::string ip       = get_real_ip(req);       // X-Real-IP
std::string origin   = get_origin(req);         // Origin header
std::string protocol = get_protocol(req);       // X-Forwarded-Proto or "http"
std::string host     = get_host(req);           // Host header
std::string agent    = get_user_agent(req);     // User-Agent

// Parse Authorization header
auto auth = parse_authorization(req.header("Authorization"));
// auth.schema: none | basic | bearer
// auth.token (bearer), auth.username + auth.password (basic)

// Parse body by Content-Type
nlohmann::json body = content_to_json(req);

// URL encode/decode
std::string encoded = url_encode("hello world");   // "hello%20world"
std::string decoded = url_decode("hello%20world");  // "hello world"
```

## Module Configuration

Modules access their per-module config section:

```cpp
// Check if module is enabled (reads module.<name>.enable)
bool enabled = app.module_enabled("MyModule");         // default: true
bool enabled = app.module_enabled("MyModule", false);  // default: false

// Get module config section (returns nullptr if absent)
const nlohmann::json* cfg = app.module_config("MyModule");
if (cfg) {
    auto timeout = cfg->value("timeout", 30);
    auto endpoints = cfg->value("endpoints", std::vector<std::string>{"/api/*"});
}
```

## Complete Example: Creating a Worker Module

### Step 1: Create the module directory

```
src/modules/Workers/TodoAPI/
├── TodoAPI.hpp
└── TodoAPI.cpp
```

### Step 2: Define the header

```cpp
// TodoAPI.hpp
#pragma once

#include "apostol/routed_module.hpp"
#include <string_view>

namespace apostol
{

class Application;
class PgPool;

class TodoAPI final : public RoutedModule
{
public:
    explicit TodoAPI(Application& app);

    std::string_view name()    const override { return "TodoAPI"; }
    bool             enabled() const override { return true; }

protected:
    void init_routes() override;

private:
#ifdef WITH_POSTGRESQL
    PgPool* pool_{nullptr};
#endif
};

} // namespace apostol
```

### Step 3: Implement the module

```cpp
// TodoAPI.cpp
#include "TodoAPI.hpp"
#include "apostol/application.hpp"
#include "apostol/http.hpp"

#ifdef WITH_POSTGRESQL
#include "apostol/pg.hpp"
#include "apostol/pg_exec.hpp"
#endif

#include <fmt/format.h>

namespace apostol
{

static constexpr std::string_view k_json_ct = "application/json; charset=utf-8";

TodoAPI::TodoAPI(Application& app)
#ifdef WITH_POSTGRESQL
    : pool_(app.has_db_pool() ? &app.db_pool() : nullptr)
#endif
{
    routes_.set_info("Todo API", "1.0.0", "Simple TODO list");
}

void TodoAPI::init_routes()
{
    routes_.add_route("GET", "/api/v1/todos",
        [this](const HttpRequest& req, HttpResponse& resp, const PathParams&) {
#ifdef WITH_POSTGRESQL
            if (pool_) {
                exec_sql(*pool_, req, resp,
                    "SELECT json_agg(t) FROM api.todo t",
                    [](std::shared_ptr<HttpConnection> conn,
                       std::vector<PgResult> results) {
                        HttpResponse r;
                        reply_pg(r, results);
                        conn->send_response(r);
                    });
                return;
            }
#endif
            resp.set_status(HttpStatus::ok)
                .set_body("[]", std::string(k_json_ct));
        })
        .summary("List all TODOs")
        .tag("Todos")
        .response(200, "Array of TODO items");

    routes_.add_route("GET", "/api/v1/todos/{id}",
        [this](const HttpRequest& req, HttpResponse& resp, const PathParams& params) {
#ifdef WITH_POSTGRESQL
            if (pool_) {
                auto sql = fmt::format(
                    "SELECT row_to_json(t) FROM api.todo t WHERE id = {}",
                    pq_quote_literal(params["id"]));
                exec_sql(*pool_, req, resp, std::move(sql),
                    [](std::shared_ptr<HttpConnection> conn,
                       std::vector<PgResult> results) {
                        HttpResponse r;
                        if (!results.empty() && results[0].ok()
                            && results[0].rows() > 0) {
                            reply_pg(r, results);
                        } else {
                            reply_error(r, HttpStatus::not_found, "not found");
                        }
                        conn->send_response(r);
                    });
                return;
            }
#endif
            reply_error(resp, HttpStatus::not_found, "not found");
        })
        .summary("Get TODO by ID")
        .tag("Todos")
        .param("id", "path", "string", true, "TODO identifier")
        .response(200, "TODO item")
        .response(404, "Not found");
}

} // namespace apostol
```

### Step 4: Register in Workers.hpp

```cpp
#pragma once

#include "apostol/application.hpp"
#include "TodoAPI/TodoAPI.hpp"

namespace apostol
{

static inline void create_workers(Application& app)
{
    app.module_manager().add_module(std::make_unique<TodoAPI>(app));
}

} // namespace apostol
```

### Step 5: CMake auto-discovery

No CMake changes needed — `GLOB_RECURSE CONFIGURE_DEPENDS` on `src/modules/*.cpp` picks up new files automatically. CMake re-runs configure when files are added or removed.

### Step 6: Configure

In `conf/default.json`:

```json
{
  "module": {
    "TodoAPI": {
      "enable": true
    }
  }
}
```

### Step 7: Build and test

```bash
./configure --debug --with-postgresql
cmake --build cmake-build-debug --parallel 4
./cmake-build-debug/myapp -p . -c conf/default.json

curl http://localhost:4977/api/v1/todos
curl http://localhost:4977/docs          # Swagger UI
curl http://localhost:4977/docs/api.json # OpenAPI spec
```
