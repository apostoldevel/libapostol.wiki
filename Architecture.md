# Architecture

This page describes the core architectural concepts of libapostol: the event loop, process model, signal handling, module dispatch, HTTP request lifecycle, and PostgreSQL integration.

## Event Loop

The heart of libapostol is a single-threaded event loop built on three Linux primitives:

| Primitive | Purpose |
|-----------|---------|
| `epoll` | Monitors file descriptors for I/O readiness (sockets, pipes) |
| `timerfd` | Periodic and one-shot timers without signals or threads |
| `signalfd` | Receives OS signals as readable events (no async-signal-safety issues) |

```
EventLoop::run()
│
├─ epoll_wait(epoll_fd_, events, MAX_EVENTS=512, -1)
│
├─ For each ready event:
│   ├─ signalfd ready   → SignalCallback(siginfo)
│   ├─ timerfd ready    → TimerCallback(), cancel if one-shot
│   └─ socket fd ready  → IOCallback(events)  // EPOLLIN, EPOLLOUT, etc.
│
└─ Loop until stop() called
```

**Key API:**

```cpp
static constexpr TimerId kInvalidTimer = -1;

// I/O
void add_io(int fd, uint32_t events, IOCallback cb);
void modify_io(int fd, uint32_t events);
void remove_io(int fd);         // does NOT close fd

// Timers (std::chrono interval)
TimerId add_timer(std::chrono::milliseconds interval, TimerCallback cb, bool repeat = true);
void cancel_timer(TimerId id);

// Signals (blocked in process, delivered via signalfd)
void add_signal(int signum, SignalCallback cb);
void remove_signal(int signum);

void run();                     // blocks until stop()
void stop() noexcept;           // safe to call from callbacks
bool running() const noexcept;  // true while run() is executing
```

**Important:** EventLoop copies callbacks. Mutable state captured by value in a lambda will not persist across invocations. Use `std::shared_ptr` for mutable shared state.

## Process Model

libapostol supports six process roles, controlled by the JSON config:

```
                         ┌────────────────────────────────────┐
                         │           Master process           │
                         │  (signal handling, child supervision│
                         │   no HTTP, no business logic)      │
                         └──────┬──────────┬─────────┬────────┘
                                │          │         │
                    ┌───────────┘    ┌─────┘    ┌────┘
                    ▼                ▼           ▼
             ┌─────────────┐  ┌──────────┐  ┌──────────────────┐
             │  Worker (N)  │  │ Helper(1)│  │ Custom process(N)│
             │  HTTP server │  │ PGFetch  │  │ TaskScheduler    │
             │  modules     │  │ PGFile   │  │ MessageServer    │
             │  WebSocket   │  │          │  │ ReportServer     │
             └─────────────┘  └──────────┘  └──────────────────┘
```

| Role | Config | Spawned by | Purpose |
|------|--------|-----------|---------|
| `single` | `process.master=false` (default) | — | Everything in one process, no fork |
| `master` | `process.master=true` | — | Supervisor: forks children, handles signals, restarts crashed workers |
| `worker` | `workers: N` | master | HTTP/WebSocket request handling via registered modules |
| `helper` | `process.helper=true` | master | Background modules (PGFetch, PGFile) with separate event loop and PG pool |
| `custom` | `add_custom_process()` | master | Independent processes (TaskScheduler, MessageServer, etc.) |
| `signaller` | `-s stop\|quit\|reload\|reopen` | CLI | Sends signal to running instance via PID file, then exits |

**Default mode is `single`** — no forking overhead. Master mode is opt-in for production deployments.

### Lifecycle

```
main()
  └─ Application::run(argc, argv)
       ├─ parse_args()           → CLI flags (-d, -t, -c, -p, -s, -w, -v, -V, -l, -g, -h)
       ├─ init_logging()         → Logger initialization
       ├─ load_config()          → Config from JSON + env expansion
       ├─ install_crash_handler() → backtrace on SIGSEGV/SIGFPE/SIGILL/SIGBUS/SIGABRT
       ├─ create_custom_processes() → virtual hook to register custom processes
       │
       ├─ [single mode]
       │    ├─ on_start()            → user hook (once, before loop)
       │    └─ single_run()
       │         ├─ setup_crash_altstack()
       │         ├─ EventLoop + signal handlers
       │         ├─ on_worker_start(loop)  → register modules, start HTTP server
       │         └─ loop.run()
       │
       └─ [master mode]
            ├─ on_start()            → user hook (once, before forks)
            ├─ Fork helper (if process.helper=true)
            ├─ Fork custom processes
            ├─ Fork workers (N)
            ├─ master_run()          → signal loop only (no forking)
            │    └─ SIGCHLD (reap/respawn), SIGTERM/SIGQUIT (shutdown),
            │       SIGHUP (rolling restart), SIGWINCH, SIGUSR1
            │
            ├─ worker_run()           (in each worker child)
            │    ├─ setup_crash_altstack()
            │    ├─ EventLoop + signal handlers
            │    ├─ on_worker_start(loop)
            │    └─ loop.run()
            │
            ├─ helper_run()           (in helper child)
            │    ├─ setup_crash_altstack()
            │    ├─ EventLoop + signal handlers
            │    ├─ on_helper_start(loop)
            │    ├─ Heartbeat timer (1s)
            │    └─ loop.run()
            │
            └─ custom_process_run()   (in each custom process child)
                 ├─ setup_crash_altstack()
                 ├─ EventLoop + signal handlers + PgPool
                 ├─ process.on_start(loop, app)
                 ├─ Heartbeat timer (1s)
                 └─ loop.run()
```

### Crash Handler

- `install_crash_handler(log_file)` — called once in `Application::run()` after config is loaded
- `setup_crash_altstack()` — called in each child after fork (POSIX does **not** inherit `sigaltstack` through fork)
- `set_crash_log_path(log_file)` — update log path without re-installing handlers (e.g. after SIGHUP config reload)
- On SIGSEGV/SIGFPE/SIGILL/SIGBUS/SIGABRT: logs backtrace with `dladdr()` offsets, then re-raises with `SIG_DFL` for core dump
- PIE/ASLR safe: uses `addr2line -f -C -p <offset>` for file:line resolution

## Signal Handling

All signals are blocked in the process and delivered via `signalfd` through the event loop (no async-signal-safety issues).

### Master Process

| Signal | Action |
|--------|--------|
| `SIGTERM` / `SIGINT` | Fast shutdown: send SIGTERM to all children, start kill timer (5s), SIGKILL on timeout |
| `SIGQUIT` | Graceful shutdown: send SIGQUIT to children, wait for exit |
| `SIGHUP` | Reload config, rolling restart of workers |
| `SIGWINCH` | Gracefully stop workers (keep master running) |
| `SIGUSR1` | Reopen master logs, forward SIGUSR1 to all children |
| `SIGCHLD` | Reap exited children; respawn if not shutting down; cancel kill timer if all exited |

### Worker / Helper / Custom Process

| Signal | Action |
|--------|--------|
| `SIGTERM` | Stop event loop → graceful exit |
| `SIGQUIT` | Stop event loop → graceful exit |
| `SIGUSR1` | Reopen log files (for log rotation by external tools) |

### CLI Signal Commands

```bash
./myapp -s stop      # SIGTERM → fast shutdown
./myapp -s quit      # SIGQUIT → graceful shutdown
./myapp -s reload    # SIGHUP → reload config
./myapp -s reopen    # SIGUSR1 → reopen logs
```

## Module Dispatch

Modules are the extension mechanism for handling HTTP requests. They are registered in order and dispatched linearly.

### Module Hierarchy

```
Module (base interface)
  ├─ name() → string_view          // identifier shown in logs
  ├─ enabled() → bool              // when false, excluded from dispatch and heartbeat
  ├─ execute(req, resp) → bool     // return true = handled
  ├─ heartbeat(now)                // called every 1s
  ├─ on_start() / on_stop()       // lifecycle hooks
  │
  └─ ApostolModule (CORS, method dispatch, file serving, PG utilities)
       ├─ check_location(req)      // path filter (override)
       ├─ init_methods()           // register HTTP method handlers
       ├─ CORS handling            // automatic
       ├─ reply_error(), reply_pg(), serve_file()
       │
       └─ RoutedModule (path routing + OpenAPI spec generation)
            ├─ init_routes()       // register routes with RouteBuilder
            ├─ RouteManager        // {param} extraction, wildcard, priority
            ├─ /docs               // Swagger UI (CDN)
            ├─ /docs/api.json      // OpenAPI 3.0 JSON spec
            └─ /docs/api.yaml      // OpenAPI 3.0 YAML spec
```

### Dispatch Chain

```
HttpRequest arrives
  │
  ▼
ModuleManager::execute(req, resp)
  │
  ├─ Module[0].enabled()? → Module[0].execute(req, resp) → true? STOP
  ├─ Module[1].enabled()? → Module[1].execute(req, resp) → true? STOP
  ├─ Module[2].enabled()? → Module[2].execute(req, resp) → true? STOP
  └─ ...
  └─ No module handled → 404 (if last module is WebServer, it serves static files or 404)
```

**First match wins** — module registration order matters. Typical order:

1. AuthServer (handles `/oauth2/*`)
2. AppServer (handles `/api/*` with auth)
3. PGHTTP (handles `/api/*` without auth, fallback)
4. FileServer (handles `/file/*`)
5. WebServer (handles everything else — static files, fallback 404)

### Heartbeat

Every enabled module receives a `heartbeat(now)` call once per second. Uses:

- AuthServer: refresh OAuth2 provider JWKS keys (every 30 min)
- BotSession: check token expiry (every 24h, retry every 10s on failure)
- Custom periodic checks

## HTTP Request Lifecycle

```
1. TCP accept (TcpListener::accept())
   │
2. Register connection fd with EventLoop (EPOLLIN)
   │
3. On readable: HttpConnection::on_readable()
   │  ├─ TcpConnection::read() → raw bytes
   │  └─ HttpParser::feed()    → llhttp state machine
   │       └─ on complete request → HttpRequest struct
   │
4. ModuleManager::execute(req, resp)
   │
   ├─ [Synchronous response]
   │    Module fills HttpResponse → serialize() → send
   │
   ├─ [Deferred response (async PG)]
   │    Module calls exec_sql() → resp.set_deferred(true)
   │    │  PgPool dispatches query
   │    │  On PG result callback:
   │    │    Build HttpResponse → conn->send_response()
   │    └─  (connection stays open, waiting for callback)
   │
   └─ [WebSocket upgrade]
        is_ws_upgrade(req)? → ws_upgrade(conn, req) → optional<WsConnection>
        │  Send 101 Switching Protocols
        │  Return WsConnection (owns TCP fd)
        └─ Register WsConnection with EventLoop
           On message: ws_handler callback
```

### Deferred Responses (exec_sql)

The `exec_sql()` pattern enables async PostgreSQL queries without blocking the event loop:

```cpp
void handle_request(const HttpRequest& req, HttpResponse& resp) {
    exec_sql(pool, req, resp, "SELECT ...",
        [](std::shared_ptr<HttpConnection> conn, std::vector<PgResult> results) {
            HttpResponse r;
            // ... build response from PG results ...
            conn->send_response(r);
        });
    // resp is marked deferred — not sent yet
    // callback fires later when PG result is ready
}
```

`exec_sql()` captures the `HttpConnection` via `connection_ctx` (shared_ptr), marks the response as deferred, executes the SQL query on the pool, and calls the result handler when data arrives. On PG exception, it automatically sends a 500 JSON error.

## WebSocket Upgrade

```
1. Client sends HTTP Upgrade request
   │  GET / HTTP/1.1
   │  Upgrade: websocket
   │  Connection: Upgrade
   │  Sec-WebSocket-Key: ...
   │  Sec-WebSocket-Version: 13
   │
2. is_ws_upgrade(req) → true
   │
3. ws_upgrade(http_conn, req) → std::optional<WsConnection>
   │  ├─ Compute Sec-WebSocket-Accept
   │  ├─ Send 101 Switching Protocols
   │  └─ Return WsConnection (owns TCP fd) or nullopt
   │
4. Register WsConnection with EventLoop
   │
5. On message: WsParser decodes frames
   │  ├─ Text/Binary → MessageHandler callback
   │  ├─ Ping → auto Pong
   │  └─ Close → CloseHandler callback
```

## PostgreSQL Connection Pool

`PgPool` integrates libpq with the EventLoop for fully async database access.

### Pool Lifecycle

```
PgPool(loop, conninfo, min=1, max=5, pg_logger)
  │
  ├─ start()
  │    ├─ Create min_conns connections (async PQconnectStart)
  │    ├─ Register each connection fd with EventLoop
  │    └─ Poll handshake via connect_poll() until Ready
  │
  ├─ execute(sql, on_result, on_exception, quiet)
  │    ├─ Find idle connection → send_query(sql)
  │    └─ No idle? Queue the PgQuery, wait for connection
  │
  ├─ On connection readable:
  │    ├─ PQconsumeInput()
  │    ├─ collect_results() → std::vector<PgResult>
  │    ├─ Deliver to PgQuery callback (on_result or on_exception)
  │    ├─ Check pending NOTIFY messages → NotifyHandler
  │    └─ Pick next queued query or mark connection idle
  │
  ├─ listen(channel, handler) / unlisten(channel)
  │    ├─ Dedicated listener connection (never used for queries)
  │    └─ LISTEN <channel> → NotifyHandler(channel, payload)
  │
  └─ Destructor
       ├─ Must call loop.remove_io() for all connection fds
       └─ EventLoop MUST outlive PgPool (call stop_db() before loop destruction)
```

### Connection Roles

Different process types use different database users:

| Process | Config Key | Typical User | Purpose |
|---------|-----------|-------|---------|
| Worker | `postgres.worker` | `daemon` | HTTP request handling |
| Helper | `postgres.helper` | `apibot` | Background tasks (PGFetch, PGFile) |
| Custom process | `postgres.helper` | `apibot` | Background processes (TaskScheduler, etc.) |
| Kernel | `postgres.kernel` | `kernel` | Administrative operations |

### LISTEN/NOTIFY

PostgreSQL LISTEN/NOTIFY enables event-driven processing without polling:

```cpp
pool.listen("outbox", [](std::string_view channel, std::string_view payload) {
    // payload is JSON from NOTIFY
    auto j = nlohmann::json::parse(payload);
    // process event...
});
```

Used by: PGFetch (HTTP request queue), PGFile (file changes), ReportServer, MessageServer, Replication.
