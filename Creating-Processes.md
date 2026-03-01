# Creating Processes

Background processes are independent forked children that run alongside worker and helper processes. They are used for long-running tasks like job scheduling, message delivery, report generation, and data replication.

## ProcessModule vs CustomProcess

libapostol provides two base classes for background processes:

| Base Class | Use When |
|-----------|----------|
| `ProcessModule` | You need PG pool + heartbeat + simple lifecycle (most cases) |
| `CustomProcess` | You need full control: HTTP server, WebSocket client, custom infrastructure |

```
CustomProcess (abstract — full control)
│  ├─ name() → string_view
│  ├─ on_start(loop, app)       // setup timers, LISTEN, BotSession, etc.
│  ├─ heartbeat(now)            // called every 1 second
│  └─ on_stop()                 // cleanup before EventLoop destruction
│
└─ ProcessModule (abstract — business logic only)
   │  Same interface as CustomProcess
   │
   └─ Wrapped by ModuleProcess (generic CustomProcess shell)
      ├─ Handles: fork, signals, crash handler, EventLoop, PgPool
      ├─ Calls your on_start/heartbeat/on_stop
      └─ You only write business logic
```

**In most cases, use `ProcessModule`** — the generic `ModuleProcess` wrapper handles all the boilerplate (signals, crash handler, EventLoop setup, PgPool creation, heartbeat timer).

## ProcessModule Lifecycle

```
Master forks child
  └─ custom_process_run()         [Application, automatic]
       ├─ Signal unblock
       ├─ setup_crash_altstack()
       ├─ Set process title
       ├─ EventLoop creation
       ├─ Signal handlers (SIGTERM, SIGQUIT, SIGUSR1)
       ├─ PgPool setup (if pg_conninfo_helper configured)
       │
       ├─ your_module.on_start(loop, app)    ← your code
       │
       ├─ Heartbeat timer (1 second)
       │    └─ your_module.heartbeat(now)    ← your code
       │
       ├─ loop.run()                          [blocks until stop]
       │
       ├─ your_module.on_stop()              ← your code
       └─ stop_db()                           [PgPool destroyed before EventLoop]
```

## Creating a ProcessModule

### Step 1: Define the module

```cpp
// src/processes/MyProcess/MyProcess.hpp
#pragma once

#ifdef WITH_POSTGRESQL

#include "apostol/process_module.hpp"
#include "apostol/bot_session.hpp"
#include "apostol/pg.hpp"

#include <chrono>
#include <memory>
#include <string_view>

namespace apostol
{

class Application;
class EventLoop;
class Logger;

class MyProcess final : public ProcessModule
{
public:
    std::string_view name() const override { return "my-process"; }

    void on_start(EventLoop& loop, Application& app) override;
    void heartbeat(std::chrono::system_clock::time_point now) override;
    void on_stop() override;

private:
    PgPool* pool_{nullptr};
    Logger* logger_{nullptr};

    std::unique_ptr<BotSession> bot_;

    using time_point = std::chrono::system_clock::time_point;
    time_point next_check_{};
};

} // namespace apostol

#endif // WITH_POSTGRESQL
```

### Step 2: Implement the module

```cpp
// src/processes/MyProcess/MyProcess.cpp
#include "MyProcess.hpp"

#ifdef WITH_POSTGRESQL

#include "apostol/application.hpp"
#include "apostol/logger.hpp"

namespace apostol
{

void MyProcess::on_start(EventLoop& loop, Application& app)
{
    pool_   = app.has_db_pool() ? &app.db_pool() : nullptr;
    logger_ = &app.logger();

    if (!pool_) {
        logger_->error("{}: no PG pool — stopping", name());
        loop.stop();
        return;
    }

    // Setup BotSession for OAuth2 authentication
    auto host = get_host_from_config(app);  // your helper
    bot_ = std::make_unique<BotSession>(*pool_, "my-process", host);

    // Load OAuth2 credentials
    auto cred = load_credentials(app);  // your helper
    bot_->set_credentials(cred.client_id, cred.client_secret);

    // Subscribe to LISTEN channel (event-driven processing)
    pool_->listen("my_channel",
        [this](std::string_view channel, std::string_view payload) {
            logger_->debug("{}: NOTIFY {} → {}", name(), channel, payload);
            // queue work for next heartbeat
        });

    logger_->info("{}: started", name());
}

void MyProcess::heartbeat(std::chrono::system_clock::time_point now)
{
    // Refresh OAuth2 token (every 24h, retry every 10s on failure)
    bot_->refresh_if_needed();

    if (!bot_->valid())
        return;  // not authenticated yet

    // Periodic work
    if (now >= next_check_) {
        next_check_ = now + std::chrono::seconds(60);
        do_work();
    }
}

void MyProcess::on_stop()
{
    if (bot_)
        bot_->sign_out();
    logger_->info("{}: stopped", name());
}

} // namespace apostol

#endif // WITH_POSTGRESQL
```

### Step 3: Register in Processes.hpp

```cpp
// src/processes/Processes.hpp
#pragma once

#include "apostol/application.hpp"

#ifdef WITH_POSTGRESQL
#include "MyProcess/MyProcess.hpp"
#endif

namespace apostol
{

static inline void create_processes(Application& app)
{
#ifdef WITH_POSTGRESQL
    if (app.module_enabled("MyProcess", false)
        && !app.settings().pg_conninfo_helper.empty())
        app.add_custom_process(std::make_unique<MyProcess>());
#endif
    (void)app;
}

} // namespace apostol
```

**Key details:**

- `module_enabled("MyProcess", false)` — processes are **disabled by default** (second argument)
- `pg_conninfo_helper` must be non-empty — processes use the helper PG connection
- `add_custom_process(unique_ptr<ProcessModule>)` — automatically wraps in `ModuleProcess`

### Step 4: Wire into main.cpp

```cpp
class MyApp final : public Application
{
protected:
    void create_custom_processes() override
    {
        create_processes(*this);
    }
    // ...
};
```

### Step 5: Enable in config

```json
{
  "process": {
    "master": true
  },
  "module": {
    "MyProcess": {
      "enable": true
    }
  },
  "postgres": {
    "connect": true,
    "helper": {
      "user": "apibot",
      "password": "secret"
    }
  }
}
```

**Important:** Processes require `process.master=true` (they are forked by master). In single mode, custom processes are not spawned.

## BotSession Pattern

Most background processes authenticate as a service account (`apibot`) using OAuth2 `client_credentials` grant. `BotSession` manages this automatically:

```cpp
// In on_start():
bot_ = std::make_unique<BotSession>(pool, "my-process", host);
bot_->set_credentials(client_id, client_secret);

// In heartbeat():
bot_->refresh_if_needed();
// - First call: authenticates via PG (daemon.token)
// - Every 24h: re-authenticates
// - On failure: retries every 10s
// - bot_->valid() returns true when authenticated
// - bot_->session() returns the session string for SQL authorization

// Authorize SQL session before queries:
pool_->execute(
    fmt::format("SELECT api.authorize('{}')", bot_->session()),
    [this](std::vector<PgResult> results) {
        // now execute queries as apibot
    });
```

## LISTEN/NOTIFY Pattern

Event-driven processing without polling:

```cpp
// In on_start():
pool_->listen("outbox", [this](std::string_view channel, std::string_view payload) {
    // payload is the NOTIFY string (typically JSON or UUID)
    auto j = nlohmann::json::parse(payload);
    auto id = j["id"].get<std::string>();
    pending_items_.push(id);
    // items processed on next heartbeat
});

// In heartbeat():
while (!pending_items_.empty()) {
    auto id = pending_items_.front();
    pending_items_.pop();
    process_item(id);
}
```

**Common LISTEN channels in db-platform:**

| Channel | Listener | Fires When |
|---------|----------|------------|
| `file` | PGFile | `db.file` row inserted/updated/deleted |
| `outbox` | MessageServer | Message enters `prepared` state |
| `report` | ReportServer | Report ready for generation |
| `replication_cmd` | Replication | Operator command (sync/pause/resume) |

## Typical Process Patterns

### Job Poller (TaskScheduler pattern)

```
heartbeat (1s):
  ├─ bot.refresh_if_needed()
  └─ if authenticated:
       ├─ api.authorize(session)
       ├─ SELECT * FROM api.job('enabled')
       └─ for each job:
            ├─ api.execute_object_action(id, 'execute')
            ├─ Execute SQL body
            ├─ Success → action 'done' or 'complete'
            └─ Failure → action 'fail' + error label
```

### NOTIFY-Driven (MessageServer pattern)

```
on_start:
  └─ pool.listen("outbox", handler)

heartbeat (60s):
  ├─ bot.refresh_if_needed()
  ├─ Process pending NOTIFY items
  └─ Poll api.outbox('prepared') as fallback

NOTIFY handler:
  └─ Queue item ID for next heartbeat
```

### Replication (sync pattern)

```
heartbeat (1s):
  ├─ Refresh remote OAuth2 token (via FetchClient)
  ├─ Drain WAL slot → replication.outbox
  └─ if interval elapsed:
       ├─ Fetch outbox batch
       ├─ POST to master /replication/sync
       ├─ Apply response batch locally
       └─ Acknowledge watermarks
```

## Real-World Examples

These processes are available as standalone repositories in [apostoldevel](https://github.com/apostoldevel):

| Process | Description | Requirements |
|---------|-------------|--------------|
| [TaskScheduler](https://github.com/apostoldevel/process-TaskScheduler) | Cron-like job execution from `db.job` queue | WITH_POSTGRESQL |
| [ReportServer](https://github.com/apostoldevel/process-ReportServer) | LISTEN-driven report generation | WITH_POSTGRESQL |
| [MessageServer](https://github.com/apostoldevel/process-MessageServer) | SMTP/FCM/HTTP message dispatch from outbox | WITH_POSTGRESQL + WITH_SSL |
| [Replication](https://github.com/apostoldevel/process-Replication) | Master-slave data sync over HTTP | WITH_POSTGRESQL |
