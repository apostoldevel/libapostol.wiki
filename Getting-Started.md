# Getting Started

This guide walks you through creating your first libapostol project, understanding its structure, adding PostgreSQL, and building real-world applications like [Apostol](https://github.com/apostoldevel/apostol).

## Prerequisites

| Requirement | Version | Notes |
|-------------|---------|-------|
| C++ compiler | GCC 12+ or Clang 16+ | Must support C++20 |
| CMake | 3.25+ | Build system |
| zlib | any | **Required** — log compression |
| OpenSSL | any | Optional (`WITH_SSL`) — TLS, JWT, SMTP |
| libcurl | any | Optional (`WITH_CURL`) — HTTP client backend |
| libpq (PostgreSQL) | any | Optional (`WITH_POSTGRESQL`) — async database |
| git | any | For FetchContent dependencies and project init |

**Debian/Ubuntu:**

```bash
sudo apt install build-essential cmake git zlib1g-dev
# Optional:
sudo apt install libssl-dev libcurl4-openssl-dev libpq-dev
```

## Creating a Project from Template

### Run install.sh

```bash
bash <(curl -sL https://raw.githubusercontent.com/apostoldevel/libapostol/master/install.sh)
```

Or from a local clone:

```bash
git clone https://github.com/apostoldevel/libapostol.git
bash libapostol/install.sh
```

The script prompts for:

```
Project name [myapp]: myapp
Project description [A project based on the Apostol framework.]: My first app
```

> **Note:** The rest of this guide assumes the default project name `myapp`. If you chose a different name, substitute it in all commands and paths below.

### What You Get

```
myapp/
├── src/
│   ├── app/main.cpp                    ← Entry point (Application subclass)
│   ├── lib/libapostol/                 ← Framework (as static library)
│   └── modules/
│       ├── Workers/
│       │   ├── WebService/             ← Example REST module (RoutedModule)
│       │   │   ├── WebService.hpp
│       │   │   └── WebService.cpp
│       │   └── Workers.hpp             ← Worker registration
│       └── Helpers/
│           └── Helpers.hpp             ← Helper registration (empty)
├── conf/default.json                   ← Configuration
├── configure                           ← Build wrapper script
├── CMakeLists.txt                      ← Project build
└── ...
```

### Build

```bash
cd myapp
./configure --debug
cmake --build cmake-build-debug --parallel $(nproc)
```

### Run (development mode)

The default config sets `"prefix": "/etc/myapp/"` — the production working directory (used after `sudo cmake --install`). For local development, change it to the current directory:

Edit `conf/default.json`:

```diff
-  "prefix": "/etc/myapp/",
+  "prefix": ".",
```

Then create the required directories and start:

```bash
mkdir -p logs
./cmake-build-debug/myapp -p . -c conf/default.json
```

> **Why `-p .`?** The `-c` flag resolves the config path relative to the working prefix. Without `-p .`, the compiled-in default (`/etc/myapp/`) is used and the config file isn't found.

> **Tip:** CLI flags are documented in [Configuration](Configuration). The most useful for development: `-c <config>` (config file), `-p <prefix>` (working directory), `-w <N>` (worker count).

### Verify

```bash
curl http://localhost:4977/api/v1/ping
# → {"ok":true,"message":"OK"}

curl http://localhost:4977/api/v1/time
# → {"serverTime":1740000000}

curl http://localhost:4977/docs
# → Swagger UI (OpenAPI documentation)

curl http://localhost:4977/docs/api.json
# → OpenAPI 3.0 spec (JSON)

curl http://localhost:4977/healthz
# → ok
```

## Understanding the Template

### main.cpp

The entry point defines an `Application` subclass:

```cpp
class MyappApp final : public Application
{
public:
    MyappApp() : Application("myapp") {}

protected:
    void on_worker_start(EventLoop& loop) override
    {
        // 1. Setup PostgreSQL pool (if configured)
#ifdef WITH_POSTGRESQL
        const auto& conninfo = settings().pg_conninfo_worker;
        if (!conninfo.empty())
            setup_db(loop, conninfo, settings().pg_pool_min, settings().pg_pool_max);
#endif

        // 2. Register modules
        module_manager().add_module(
            std::make_unique<HeartbeatModule>(module_enabled("heartbeat")));
        create_workers(*this);

        // 3. Start HTTP server
        start_http_server(loop, settings().server_port);
    }
};

int main(int argc, char* argv[])
{
    MyappApp app;
    app.set_info(APP_NAME, APP_VERSION, APP_DESCRIPTION);
    return app.run(argc, argv);
}
```

`Application::run()` handles everything: config loading, signal handling, daemonization, fork (if master mode), graceful shutdown.

### Workers.hpp

Module registration — one line per module:

```cpp
static inline void create_workers(Application& app)
{
    app.module_manager().add_module(std::make_unique<WebService>(app));
}
```

### WebService

The template includes a `RoutedModule` with `/api/v1/ping` and `/api/v1/time` endpoints:

```cpp
void WebService::init_routes()
{
    routes_.add_route("GET", "/api/v1/ping",
        [](const HttpRequest&, HttpResponse& resp, const PathParams&) {
            resp.set_status(HttpStatus::ok)
                .set_body(R"({"ok":true,"message":"OK"})",
                          "application/json; charset=utf-8");
        })
        .summary("Ping healthcheck")
        .tag("General")
        .response(200, "OK");
    // ...
}
```

Routes are automatically exposed as OpenAPI spec at `/docs/api.json` and visualized via Swagger UI at `/docs`.

### conf/default.json

See [Configuration](Configuration) for a complete reference. Key settings:

```json
{
  "prefix": ".",
  "server": {
    "listen": "127.0.0.1",
    "port": 4977
  },
  "module": {
    "WebService": { "enable": true }
  },
  "postgres": {
    "connect": false
  }
}
```

The `prefix` field sets the working directory for all relative paths (logs, PID files, cache, doc root). Use `"."` for development; change to an absolute path (e.g. `"/etc/myapp/"`) for production deployment.

## Adding PostgreSQL

### Step 1: Configure and rebuild

```bash
./configure --debug --with-postgresql
cmake --build cmake-build-debug --parallel $(nproc)
```

### Step 2: Set connection parameters

Edit `conf/default.json`:

```json
{
  "postgres": {
    "connect": true,
    "worker": {
      "host": "localhost",
      "port": "5432",
      "dbname": "mydb",
      "user": "daemon",
      "password": "secret",
      "sslmode": "disable"
    },
    "pool": { "min": 5, "max": 10 }
  }
}
```

Or use environment variables:

```bash
export PGHOST=localhost PGDATABASE=mydb PGUSER=daemon PGPASSWORD=secret
```

### Step 3: Use database in routes

The template `WebService` already includes a conditional `/api/v1/db/ping` endpoint that activates when a PG pool is available:

```cpp
if (pool_) {
    routes_.add_route("GET", "/api/v1/db/ping",
        [this](const HttpRequest& req, HttpResponse& resp, const PathParams&) {
            exec_sql(*pool_, req, resp, "SELECT 1",
                [](std::shared_ptr<HttpConnection> conn,
                   std::vector<PgResult> results) {
                    HttpResponse r;
                    if (!results.empty() && results[0].ok()) {
                        r.set_status(HttpStatus::ok)
                            .set_body(R"({"ok":true,"message":"OK"})",
                                      "application/json; charset=utf-8");
                    } else {
                        reply_error(r, HttpStatus::internal_server_error,
                                    "query failed");
                    }
                    conn->send_response(r);
                });
        });
}
```

### Step 4: Test

```bash
./cmake-build-debug/myapp -p . -c conf/default.json
curl http://localhost:4977/api/v1/db/ping
# → {"ok":true,"message":"OK"}
```

## From myapp to Apostol

The [Apostol](https://github.com/apostoldevel/apostol) build is a minimal HTTP-to-PostgreSQL gateway assembled from three reusable modules. Here's how to evolve the template into it.

### Step 1: Replace WebService with PGHTTP + WebServer

Remove the WebService module directory. Add [PGHTTP](https://github.com/apostoldevel/module-PGHTTP) (dispatches HTTP requests to PL/pgSQL functions) and [WebServer](https://github.com/apostoldevel/module-WebServer) (serves static files):

```
src/modules/Workers/
├── PGHTTP/
│   ├── PGHTTP.hpp
│   └── PGHTTP.cpp
├── WebServer/
│   ├── WebServer.hpp
│   └── WebServer.cpp
└── Workers.hpp
```

Update `Workers.hpp`:

```cpp
static inline void create_workers(Application& app)
{
    if (app.module_enabled("PGHTTP") && app.has_db_pool())
        app.module_manager().add_module(std::make_unique<PGHTTP>(app));

    app.module_manager().add_module(std::make_unique<WebServer>(app));
}
```

### Step 2: Add PGFetch as helper

Add [PGFetch](https://github.com/apostoldevel/module-PGFetch) (sends outgoing HTTP requests triggered by LISTEN/NOTIFY from the database):

```
src/modules/Helpers/
├── PGFetch/
│   ├── PGFetch.hpp
│   └── PGFetch.cpp
└── Helpers.hpp
```

Update `Helpers.hpp`:

```cpp
static inline void create_helpers(Application& app, EventLoop& loop)
{
    if (app.module_enabled("PGFetch") && app.has_db_pool())
        app.module_manager().add_module(std::make_unique<PGFetch>(app, loop));
}
```

### Step 3: Enable master/helper mode

Update `conf/default.json`:

```json
{
  "process": {
    "master": true,
    "helper": true
  }
}
```

### Step 4: Wire on_helper_start

Update `main.cpp` to add `on_helper_start()`:

```cpp
void on_helper_start(EventLoop& loop) override
{
    const auto& conninfo = settings().pg_conninfo_helper;
    if (!conninfo.empty())
        setup_db(loop, conninfo, settings().pg_pool_min, settings().pg_pool_max);
    create_helpers(*this, loop);
}
```

**Result:** You now have the [Apostol](https://github.com/apostoldevel/apostol) build — an HTTP gateway that routes requests to PostgreSQL functions and dispatches outgoing HTTP requests.

## From Apostol to Apostol CRM

[Apostol](https://github.com/apostoldevel/apostol) + [db-platform](https://github.com/apostoldevel/db-platform) together form **Apostol CRM**[^crm] — a full-stack backend platform. This section describes the additional modules and processes.

### Adding Worker Modules

| Module | Purpose | Requirements |
|--------|---------|--------------|
| [AuthServer](https://github.com/apostoldevel/module-AuthServer) | OAuth2 authorization, JWT issuance, external providers | WITH_POSTGRESQL + WITH_SSL |
| [AppServer](https://github.com/apostoldevel/module-AppServer) | Auth-aware REST API dispatch to PostgreSQL | WITH_POSTGRESQL + WITH_SSL |
| [FileServer](https://github.com/apostoldevel/module-FileServer) | HTTP file serving with JWT authentication | WITH_POSTGRESQL + WITH_SSL |
| [WebSocketAPI](https://github.com/apostoldevel/module-WebSocketAPI) | JSON-RPC + pub/sub over WebSocket | WITH_POSTGRESQL + WITH_SSL |
| [StreamServer](https://github.com/apostoldevel/process-StreamServer) | UDP datagram processing via PG | WITH_POSTGRESQL |

Registration order in `Workers.hpp` matters (first match wins):

```cpp
static inline void create_workers(Application& app)
{
    // Auth endpoints: /oauth2/*
    if (app.module_enabled("AuthServer") && app.has_db_pool())
        app.module_manager().add_module(std::make_unique<AuthServer>(app));

    // REST API: /api/* (with auth)
    if (app.module_enabled("AppServer") && app.has_db_pool())
        app.module_manager().add_module(std::make_unique<AppServer>(app));

    // Raw HTTP-to-PG: /api/* (fallback, no auth)
    if (app.module_enabled("PGHTTP") && app.has_db_pool())
        app.module_manager().add_module(std::make_unique<PGHTTP>(app));

    // File serving: /file/*
    if (app.module_enabled("FileServer") && app.has_db_pool())
        app.module_manager().add_module(std::make_unique<FileServer>(app));

    // WebSocket: registered separately for WS upgrade handler
    // ... (see Workers.hpp in apostol-crm for full pattern)

    // Static files: /* (last — catches everything else)
    app.module_manager().add_module(std::make_unique<WebServer>(app));
}
```

### Adding PGFile Helper

[PGFile](https://github.com/apostoldevel/module-PGFile) synchronizes files between PostgreSQL and the local filesystem:

```cpp
static inline void create_helpers(Application& app, EventLoop& loop)
{
    if (app.module_enabled("PGFetch") && app.has_db_pool())
        app.module_manager().add_module(std::make_unique<PGFetch>(app, loop));
    if (app.module_enabled("PGFile") && app.has_db_pool())
        app.module_manager().add_module(std::make_unique<PGFile>(app, loop));
}
```

### Adding Background Processes

See [Creating Processes](Creating-Processes) for the full guide. Available processes:

| Process | Purpose | Requirements |
|---------|---------|--------------|
| [TaskScheduler](https://github.com/apostoldevel/process-TaskScheduler) | Cron-like job execution | WITH_POSTGRESQL |
| [ReportServer](https://github.com/apostoldevel/process-ReportServer) | LISTEN-driven report generation | WITH_POSTGRESQL |
| [MessageServer](https://github.com/apostoldevel/process-MessageServer) | SMTP/FCM/HTTP message dispatch | WITH_POSTGRESQL + WITH_SSL |
| [Replication](https://github.com/apostoldevel/process-Replication) | Master-slave data sync | WITH_POSTGRESQL |

Registration in `Processes.hpp`:

```cpp
static inline void create_processes(Application& app)
{
    if (app.module_enabled("TaskScheduler", false)
        && !app.settings().pg_conninfo_helper.empty())
        app.add_custom_process(std::make_unique<TaskScheduler>());

    if (app.module_enabled("ReportServer", false)
        && !app.settings().pg_conninfo_helper.empty())
        app.add_custom_process(std::make_unique<ReportServer>());

    if (app.module_enabled("MessageServer", false)
        && !app.settings().pg_conninfo_helper.empty())
        app.add_custom_process(std::make_unique<MessageServer>());

    if (app.module_enabled("Replication", false)
        && !app.settings().pg_conninfo_helper.empty())
        app.add_custom_process(std::make_unique<ReplicationServer>());
}
```

Wire into `main.cpp`:

```cpp
void create_custom_processes() override
{
    create_processes(*this);
}
```

### Config for Apostol CRM

Key differences from the basic Apostol config:

```json
{
  "process": { "master": true, "helper": true },
  "module": {
    "AuthServer": { "enable": true },
    "AppServer": { "enable": true },
    "FileServer": { "enable": true },
    "WebSocketAPI": { "enable": true },
    "PGFile": { "enable": true },
    "TaskScheduler": { "enable": false },
    "ReportServer": { "enable": false },
    "MessageServer": { "enable": false }
  },
  "postgres": {
    "connect": true,
    "worker": { "user": "daemon" },
    "helper": { "user": "apibot" },
    "kernel": { "user": "kernel" }
  }
}
```

Three database roles:
- **daemon** — workers (HTTP request handling)
- **apibot** — helper and custom processes (background tasks)
- **kernel** — administrative operations

## Module Composition

libapostol is designed as a module constructor. You pick the modules you need and assemble them into a build.

**Minimal (no database):** WebServer only — static file serving + healthcheck.

**HTTP gateway:** PGHTTP + WebServer + PGFetch — routes HTTP requests to PostgreSQL.

**Full backend:** All workers + helpers + processes — complete platform with auth, file serving, WebSocket, background tasks.

**Custom:** Pick any combination. Each module is a standalone repository that can be included or excluded.

All available modules are listed in the [Home](Home) page.

### Adding a Module to Your Project

1. Clone or copy the module source into `src/modules/Workers/<ModuleName>/` (or `Helpers/` or `processes/`)
2. Include its header in `Workers.hpp` / `Helpers.hpp` / `Processes.hpp`
3. Add the registration line in `create_workers()` / `create_helpers()` / `create_processes()`
4. Add the `.cpp` file to `apostol_modules` target in `CMakeLists.txt`
5. Enable in `conf/default.json`: `"module": { "ModuleName": { "enable": true } }`
6. Rebuild

See [Creating Modules](Creating-Modules) and [Creating Processes](Creating-Processes) for writing your own.

---

[^crm]: **Apostol CRM** is an abstract term, not a standalone product. It refers to any project
that uses both the [Apostol](https://github.com/apostoldevel/apostol) C++ framework and
[db-platform](https://github.com/apostoldevel/db-platform) together through purpose-built
modules and processes. Each framework can be used independently; combined, they form a
full-stack backend platform.
