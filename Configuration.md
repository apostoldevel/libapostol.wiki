# Configuration

libapostol uses a single JSON file for all configuration. This page documents every configuration section, CLI flags, and environment variable support.

## Configuration File Location

The application searches for its config file at:

```
<prefix>/<app_name>.json
```

For example, if `prefix=/etc/apostol/` and the binary is named `apostol`, it looks for `/etc/apostol/apostol.json`.

During development, the config is typically at `conf/default.json` in the project root. The `configure` script sets paths so the binary finds it automatically.

### Resolution Priority

Configuration values are resolved in this order (highest priority first):

1. **CLI flags** (`-w`, `-p`, `-c`, etc.)
2. **Environment variables** (for PostgreSQL connection strings)
3. **JSON config file**
4. **Compile-time defaults** (from CMakeLists.txt `APP_*` defines)

## CLI Flags

```
Usage: <app_name> [options]

Options:
  -c, --config <file>         Configuration file path
  -p, --prefix <path>         Set installation prefix path
  -s, --signal <signal>       Send signal to running instance:
                                stop   — fast shutdown (SIGTERM)
                                quit   — graceful shutdown (SIGQUIT)
                                reload — reload config (SIGHUP)
                                reopen — reopen log files (SIGUSR1)
  -w, --workers <n>           Number of worker processes
  -d, --daemon                Run as daemon (daemonize)
  -t, --test                  Test configuration and exit
  -v, --version               Print version and exit
  -V                          Print version and configure options
  -l, --locale <locale>       Set locale (e.g. en_US.UTF-8)
  -g, --global <directives>   Set global config directives
  -h, --help                  Show help and exit
```

## Configuration Sections

### Root

```json
{
  "prefix": "/etc/myapp/",
  "locale": "en_US.UTF-8",
  "workers": 1
}
```

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| `prefix` | string | `APP_PREFIX` | Base path for all relative paths (logs, PID, config) |
| `locale` | string | `"en_US.UTF-8"` | System locale |
| `workers` | int | 1 | Number of worker processes (0 = auto-detect CPU count) |

### log

```json
{
  "log": {
    "level": "debug",
    "file": "logs/error.log",
    "access": "logs/access.log",
    "stream": "logs/stream.log",
    "postgres": "logs/postgres.log",
    "max_size": 104857600,
    "keep_rotated": 5,
    "compress": true
  }
}
```

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| `level` | string | `"notice"` | Minimum log level: `emerg`, `alert`, `crit`, `error`, `warn`, `notice`, `info`, `debug` |
| `file` | string | `"logs/error.log"` | Error log path (relative to `prefix`) |
| `access` | string | `"logs/access.log"` | HTTP access log path |
| `stream` | string | — | Stream log path (for UDP/stream modules) |
| `postgres` | string | `"logs/postgres.log"` | PostgreSQL NOTICE/WARNING log path |
| `max_size` | int | 104857600 (100 MB) | Log file rotation threshold in bytes |
| `keep_rotated` | int | 5 | Number of rotated log files to keep |
| `compress` | bool | true | Gzip-compress rotated log files |

**Log rotation:** When a log file exceeds `max_size`, it is renamed to `error.log.1` (and optionally gzipped). Older files are shifted: `.1` → `.2` → `.3` etc. Files beyond `keep_rotated` are deleted.

### daemon

```json
{
  "daemon": {
    "enabled": false,
    "pid": "logs/myapp.pid",
    "lock": "logs/myapp.lock"
  }
}
```

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| `enabled` | bool | false | Daemonize the process (detach from terminal) |
| `pid` | string | `"logs/<app_name>.pid"` | PID file path (relative to `prefix`) |
| `lock` | string | `"logs/<app_name>.lock"` | Lock file path |

### process

```json
{
  "process": {
    "master": false,
    "helper": false,
    "user": "",
    "group": "",
    "limit_nofile": 0
  }
}
```

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| `master` | bool | false | Enable master/worker process model (fork). When `false`, runs in single-process mode |
| `helper` | bool | false | Fork a dedicated helper process for background modules (PGFetch, PGFile) |
| `user` | string | `"nobody"` | Drop privileges to this user after binding ports |
| `group` | string | `"nogroup"` | Drop privileges to this group |
| `limit_nofile` | int | 0 | Set `RLIMIT_NOFILE` (max open files). 0 = don't change |

### server


> **`listen` and address families.** The listening socket is a dual-stack AF_INET6
> socket, so the four spellings of "everywhere" — `"0.0.0.0"`, `"::"`, `"*"` and the
> empty string — all bind `in6addr_any` and accept both IPv4 and IPv6. This differs
> from nginx and PostgreSQL, where `0.0.0.0` means IPv4 only; the key offers no way
> to ask for IPv4 alone.
>
> A literal address binds exactly that address. `"127.0.0.1"` is therefore IPv4
> loopback **only**: a client connecting to `[::1]` is refused, which matters when a
> local proxy is configured with `proxy_pass http://localhost:…` and the resolver
> answers `::1` first. Use `"::"` to accept both loopbacks.
>
> Host names are not resolved — `"localhost"` is rejected at startup rather than
> guessed at. An address the machine has not been given yet is accepted
> (`IP_FREEBIND`), so a DHCP lease or a tunnel that comes up after the service does
> not turn into a restart loop.

```json
{
  "server": {
    "listen": "127.0.0.1",
    "port": 4977,
    "backlog": 4096,
    "timeout": 5000,
    "root": "www"
  }
}
```

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| `listen` | string | `"0.0.0.0"` | Bind address — an IP literal, not a host name. `"0.0.0.0"`, `"::"`, `"*"` and `""` all mean every interface; anything else binds that address only. See the note below |
| `port` | int | 4977 | HTTP server port |
| `backlog` | int | 4096 | TCP listen backlog. Must match kernel `net.core.somaxconn` for full effect |
| `timeout` | int | 5000 | Connection timeout in milliseconds. 0 = no timeout |
| `root` | string | `"www"` | Document root for static file serving (relative to `prefix`) |

### cache

```json
{
  "cache": {
    "prefix": "cache/"
  }
}
```

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| `prefix` | string | `"cache/"` | Cache directory path (relative to `prefix`) |

### module

Per-module configuration. Each module reads its settings from `module.<ModuleName>`:

```json
{
  "module": {
    "heartbeat": { "enable": true },
    "WebServer": { "enable": true },
    "PGHTTP": {
      "enable": true,
      "endpoints": ["/api/*"]
    },
    "PGFetch": {
      "enable": true,
      "timeout": 30
    },
    "PGFile": { "enable": true },
    "StreamServer": {
      "enable": false,
      "port": 12228
    },
    "AuthServer": { "enable": true },
    "AppServer": { "enable": true },
    "FileServer": { "enable": true },
    "WebSocketAPI": { "enable": true },
    "TaskScheduler": { "enable": false },
    "ReportServer": { "enable": false },
    "MessageServer": {
      "enable": false,
      "max_in_flight": 10,
      "smtp": { ... },
      "fcm": { ... }
    },
    "Replication": {
      "enable": false,
      "mode": "automatic",
      "channel": "lan",
      "master": "https://master.example.com"
    }
  }
}
```

**Common fields for all modules:**

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| `enable` | bool | varies | Enable or disable the module |

Modules access their config via `app.module_config("ModuleName")`, which returns a pointer to the `module.<ModuleName>` JSON section (or `nullptr` if not present). Module-specific fields are documented in each module's README.

### postgres

```json
{
  "postgres": {
    "connect": false,
    "notice": false,
    "timeout": 10,
    "worker": {
      "host": "",
      "port": "5432",
      "dbname": "",
      "user": "daemon",
      "password": "",
      "sslmode": "disable"
    },
    "helper": {
      "user": "apibot",
      "password": ""
    },
    "kernel": {
      "user": "kernel",
      "password": ""
    },
    "pool": {
      "min": 5,
      "max": 10
    }
  }
}
```

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| `connect` | bool | false | Enable PostgreSQL connection pool. When `false`, no database connections are made |
| `notice` | bool | false | Log PostgreSQL NOTICE messages to the postgres log file |
| `timeout` | int | 5 | Connection timeout in seconds. 0 = no timeout |

**Connection roles:**

| Role | Config Key | Used By | Typical User |
|------|-----------|---------|-------|
| `worker` | `postgres.worker` | Worker processes | `daemon` |
| `helper` | `postgres.helper` | Helper process, custom processes | `apibot` |
| `kernel` | `postgres.kernel` | Administrative operations | `kernel` |

**Connection string fields** (under each role):

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| `conninfo` | string | `""` | Full libpq conninfo string (if set, individual fields are ignored) |
| `host` | string | `""` | PostgreSQL host |
| `port` | string/int | `"5432"` | PostgreSQL port (accepts both string and number) |
| `dbname` | string | `""` | Database name |
| `user` | string | varies | Database user |
| `password` | string | `""` | Database password |
| `sslmode` | string/bool | `"disable"` | SSL mode (`false` → `"disable"`, `true` → `"require"`) |

**Pool settings:**

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| `pool.min` | int | 1 | Minimum connections per pool (template config: 5) |
| `pool.max` | int | 5 | Maximum connections per pool (template config: 10) |

**Note:** The `helper` and `kernel` roles inherit unset fields from `worker`. Only fields that differ need to be specified.

## PostgreSQL Connection String Building

libapostol constructs PostgreSQL connection strings (`conninfo`) from the JSON config combined with environment variables. Environment variables take priority over JSON values.

### Environment Variables

**Standard PostgreSQL variables** (apply to all roles):

| Variable | JSON equivalent |
|----------|----------------|
| `PGHOST` | `postgres.<role>.host` |
| `PGHOSTADDR` | `postgres.<role>.host` (overrides `PGHOST`) |
| `PGPORT` | `postgres.<role>.port` |
| `PGDATABASE` | `postgres.<role>.dbname` |
| `PGUSER` | `postgres.<role>.user` |
| `PGPASSWORD` | `postgres.<role>.password` |
| `PGSSLMODE` | `postgres.<role>.sslmode` |

**Role-specific variables** (override standard ones for a specific role):

| Variable | Role | Field |
|----------|------|-------|
| `PGHOSTAPI` | helper | host |
| `PGPORTAPI` | helper | port |
| `PGUSERAPI` | helper | user |
| `PGPASSWORDAPI` | helper | password |
| `PGUSERKERNEL` | kernel | user |
| `PGPASSWORDKERNEL` | kernel | password |

Worker role has no role-specific env vars — use the standard `PG*` variables.

**Resolution order for each field:**

1. Role-specific env var (e.g., `PGHOSTAPI` for helper)
2. `PGHOSTADDR` (overrides `PGHOST`)
3. Standard env var (e.g., `PGHOST`)
4. JSON config value (e.g., `postgres.helper.host`)

### Example

Given this config:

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
    }
  }
}
```

The resulting conninfo for the worker pool:

```
host=localhost port=5432 dbname=mydb user=daemon password=secret sslmode=disable connect_timeout=5
```

With environment override `PGHOST=db.production.local`:

```
host=db.production.local port=5432 dbname=mydb user=daemon password=secret sslmode=disable connect_timeout=5
```

## Environment Variable Expansion in JSON

All string values in the JSON config support `${VAR_NAME}` expansion:

```json
{
  "prefix": "${APP_PREFIX}",
  "server": {
    "listen": "${LISTEN_ADDR}"
  }
}
```

Expansion happens at config load time and on `reload()` (SIGHUP).

## Hot Reload (SIGHUP)

When the master process receives SIGHUP:

1. Config file is re-read from disk
2. Environment variables are re-expanded
3. `AppSettings::populate()` updates all typed settings
4. `on_reload()` user hook is called
5. Workers are restarted with rolling restart (one at a time)

**Not all settings take effect on reload** — some (like `listen`, `port`, `backlog`) require a full restart since the listening socket is already bound.

## Complete Template Config

This is the default configuration generated by `install.sh`:

```json
{
  "prefix": "/etc/myapp/",
  "locale": "en_US.UTF-8",
  "log": {
    "level": "debug",
    "file": "logs/error.log",
    "access": "logs/access.log",
    "postgres": "logs/postgres.log"
  },
  "daemon": {
    "enabled": false,
    "pid": "logs/myapp.pid",
    "lock": "logs/myapp.lock"
  },
  "process": {
    "master": false,
    "helper": false,
    "user": "",
    "group": ""
  },
  "workers": 1,
  "server": {
    "listen": "127.0.0.1",
    "port": 4977,
    "backlog": 4096,
    "timeout": 5000,
    "root": "www"
  },
  "module": {
    "heartbeat": {
      "enable": true
    },
    "WebService": {
      "enable": true
    }
  },
  "postgres": {
    "connect": false,
    "notice": false,
    "timeout": 10,
    "worker": {
      "host": "",
      "port": "5432",
      "dbname": "",
      "user": "daemon",
      "password": "",
      "sslmode": "disable"
    },
    "pool": {
      "min": 5,
      "max": 10
    }
  }
}
```
