---
title: Database persistence
---

# Database persistence

Implemented in `components/database`. The framework provides storage tools; products define their data and lifecycle.

## Responsibilities

| Framework | Product |
|---|---|
| SQLite connections, parameter binding, typed reads, transactions, migrations, online backup | File path, schema and migration SQL, read/write timing, validation, retention and backup policy |
| Optional Redis synchronous client, authentication, timeouts, binary arguments and structured replies | Server deployment, credentials, keys, expiry, RDB/AOF, reconnection and idempotency |
| Error categories, native codes, uncertain Redis outcome flag | Alerts, retry, degraded operation and recovery |

SQLite is enabled by default and requires no database server. Redis is disabled by default. They share error types, but deliberately do not implement an interchangeable CRUD backend: SQL transactions and schema migrations have different semantics from Redis keys and commands. This version has no ORM, connection pool, background worker, Link service or automatic business schema. The component does not depend on Node, Link, message packages or YAML.

Use SQLite for persistent business state such as cumulative distance, usage counters and operating time. Redis can optionally hold shared transient state; enabling its client does not itself make Redis data durable.

## Build and dependencies

In Kconfig's Components Layer:

```ini
CONFIG_OPENEMBER_COMPONENT_DATABASE_SQLITE=y
# CONFIG_OPENEMBER_COMPONENT_DATABASE_REDIS is not set
```

The CMake flags omit the `CONFIG_` prefix: `OPENEMBER_COMPONENT_DATABASE_SQLITE=ON` and `OPENEMBER_COMPONENT_DATABASE_REDIS=OFF`. Older `.config` files missing these symbols receive the same defaults. Products explicitly link the required target:

```cmake
target_link_libraries(my_product PRIVATE openember::database_sqlite)
# After enabling Redis: openember::database_redis
```

SQLite reuses the existing framework dependency, preferring `sqlite3-static`. Disabling the database component disables its C++ wrapper; other framework modules may still require SQLite. Redis requires hiredis >= 1.2. FETCH/VENDOR pins version 1.3.0 and verifies the archive SHA256; version, URL and digest live in `cmake/Dependencies.cmake`. The small pinned archive is included for offline builds.

When Redis and its optional source bundle are disabled, hiredis is neither fetched, extracted nor compiled. Kconfig selects `OPENEMBER_THIRD_PARTY_BUNDLE_HIREDIS` when Redis is enabled; with plain CMake its default follows the Redis component. Selecting only the bundle prepares source without compiling it. SYSTEM mode accepts `OPENEMBER_HIREDIS_ROOT`; FETCH/VENDOR accepts `OPENEMBER_HIREDIS_LOCAL_SOURCE`. Only the client is built, never a server. Installation includes the hiredis BSD license.

## SQLite integration

Header: `openember/database/sqlite.hpp`. Namespace: `openember::database`. Requires C++17.

```cpp
#include "openember/database/sqlite.hpp"
using namespace openember::database;

// Run on a dedicated product database worker; the product supplies state_path.
auto db = Sqlite::Open(state_path);
db.Migrate({{1, R"sql(
    CREATE TABLE counters (
        name TEXT PRIMARY KEY,
        value INTEGER NOT NULL CHECK(value >= 0)
    );
)sql"}});

auto tx = db.Begin(); // BEGIN IMMEDIATE by default
{
    auto write = db.Prepare(
        "INSERT INTO counters(name,value) VALUES(?,?) "
        "ON CONFLICT(name) DO UPDATE SET value=excluded.value");
    write.Bind(1, "operating_seconds").Bind(2, std::int64_t{120});
    write.Step();
}
tx.Commit();

auto read = db.Prepare("SELECT value FROM counters WHERE name=:name");
read.Bind(read.ParameterIndex(":name"), "operating_seconds");
if (read.Step()) {
    const auto seconds = read.Int64(0);
    // Pass the value to product business logic.
    (void)seconds;
}
```

A complete example is provided at `examples/database/sqlite_state.cpp`, target `database_sqlite_state`. Run it twice with the same database path: it prints `1`, then `2`. The example owns its table and update policy.

### Defaults and API contract

- `Sqlite::Open` defaults to Create mode and creates parent directories. Existing and ReadOnly create neither directories nor the database. Use ordinary file paths; the wrapper provides no SQLite URI configuration. The framework selects no default directory or permissions.
- Defaults: `journal=Delete`, `synchronous=Full`, `foreign_keys=true`, `busy_timeout_ms=1000`. Wal and Normal are explicit alternatives. ReadOnly does not change journal/synchronous settings. Requested settings are checked on open and failures throw; `:memory:` uses SQLite's memory journal when Delete is requested.
- Delete avoids WAL file management for small single-writer workloads. Choose Wal for concurrent readers/writers when needed. Full/Normal durability depends on journal mode, filesystem and storage hardware; see [SQLite synchronous policies](https://www.sqlite.org/pragma.html#pragma_synchronous).
- `Prepare` accepts exactly one statement, rejecting an appended second statement. `Execute` expects no result rows. Use `ExecuteScript` for fixed, trusted multiple-statement SQL; it does not implicitly start a transaction. Bind business values instead of interpolating SQL.
- Parameter indices start at 1; column indices at 0. Bind NULL, signed 64-bit integers, in-range uint64, finite doubles, text and blobs. Text/binary data supports NUL and distinguishes empty values from NULL. uint64 above INT64_MAX is rejected.
- `Step()` returns true for a current row and false when finished. After completion or failure, call `Reset()` before reuse. Reset clears bindings by default; `Reset(false)` retains them. Typed getters require a current row and check types. Integers may be read as double; float-to-integer truncation is rejected. Text/blob getters return owned copies.
- `Begin` supports Deferred, Immediate and Exclusive, with no nested transactions. An uncommitted Transaction rolls back on destruction. Failed commits leave the transaction available for handling or rollback. Direct SQL BEGIN/COMMIT/ROLLBACK/SAVEPOINT is rejected; use transaction objects.
- Each connection, its statements and transactions belong to the thread that opened the connection, including destruction. Moving does not transfer thread ownership; cross-thread calls throw Misuse. Open/use the connection inside a dedicated product worker, rather than submitting the same connection to arbitrary thread-pool workers. A Statement may safely outlive its Sqlite handle but must still be used/destroyed on the same thread.

### Migrations and upgrades

`Migrate` takes the **complete** migration list, consecutively numbered from 1. It applies pending entries in one Immediate transaction, recording the schema in SQLite `PRAGMA user_version`. Repeated calls do not reapply entries; an SQL failure rolls back all pending changes. Downgrades are rejected when the database version is newer than the supplied list. The wrapper owns `user_version` and rejects direct writes. All tables in one database share this migration sequence.

Keep released migrations unchanged and append new versions. A/B system upgrades still share persistent data: older software must understand the newer schema, or the product must provide a tested data restore procedure. The framework never clears, recreates or downgrades a database to make old software start.

### Data directories, writes and backup

Keep persistent state outside versioned release directories and replaceable system images, for example `/data/<product>/state/app.db`. Product installation sets ownership and permissions; files are created with the runtime user's permissions. Use a local filesystem that supports reliable locking and synchronization.

Disk IO, lock waits and synchronous commits must stay outside real-time control threads and message reception callbacks. The product decides checkpoint intervals, batching and final writes on shutdown, and states how much recent data may be lost on abrupt power failure. Cumulative distance additionally requires product logic for valid sources, drift suppression, estimator resets and monotonic accumulation; the database only stores accepted state.

`source.BackupTo(destination)` uses SQLite's online backup API. The product explicitly opens the destination, which will be overwritten. The wrapper rejects the same database and active transactions. Its timeout controls the retry loop budget, not a hard real-time deadline covering IO and SQLite busy handlers. The product chooses backup paths, retention and recovery. Do not copy only the `.db` file while the database is active, especially in WAL mode; see the [SQLite Online Backup API](https://www.sqlite.org/backup.html).

## Optional Redis

```cpp
#include "openember/database/redis.hpp"
using namespace openember::database;
RedisOptions options;
options.unix_socket = socket_path; // Or host/port, default 127.0.0.1:6379.
options.username = configured_user;
options.password = configured_secret;
auto redis = Redis::Connect(options);
redis.Command({"SET", "product:status", "ready", "EX", "60"});
auto result = redis.Command({"GET", "product:status"});
if (result.type == RedisReply::Type::String) {
    // Read result.text. Nil means absent; an empty value remains String.
}
```

- Synchronous RESP2 over TCP/Unix socket, AUTH, SELECT and binary-safe argv. Connection and command timeouts default to 1000 ms each. Products supply endpoints/credentials; there is no automatic server, reconnect or retry. DNS resolution is not strictly bounded by connect timeout; use an IP or Unix socket for predictable behavior.
- `RedisReply` supports Nil/String/Status/Integer/Array/Error, with int64 integers. Top-level server errors throw `ErrorCode::Server`. Each EXEC element retains its Error reply and must be checked. A Redis transaction or script error does not imply SQL-style rollback.
- Lost connections, timeouts, protocol errors and unavailable conversion results close the connection. `OutcomeUnknown()` means a command may already have executed. Do not blindly retry non-idempotent writes such as INCR; reconnect and reconcile, or use a product idempotency identifier.
- Defaults limit command argument bytes to 1 MiB and reply conversion to 4 MiB, 4096 nodes and 32 nesting levels; options are configurable. Hiredis limits array element count while parsing. Other reply limits are checked after decoding and are **not a hard bound on total receive memory**. Connect only to trusted services and bound query size.
- One owning thread per connection. No TLS, RESP3, Pub/Sub, MONITOR, replication streams, Cluster/Sentinel or async API in this version; mode-switching commands are rejected. Products provide a protected network channel where encryption is required.
- Redis durability depends on external server RDB/AOF, fsync and persistent volumes; see [Redis persistence](https://redis.io/docs/latest/operate/oss_and_stack/management/persistence/). A successful client Command adds no server-side flush guarantee.

## Errors and verification

Catch `openember::database::Error`. `Code()` distinguishes Busy, Constraint, ReadOnly, Corrupt, Io, Connection, Timeout, Server, Limit and other categories. `NativeCode()` exposes the native code. Exception text omits SQL, bound values, passwords and Redis server error payloads; do not add those to product logs. A corrupt database is reported without deleting the original file.

Standalone tests require no framework service:

```sh
cmake -S components/database/test -B build/database-test
cmake --build build/database-test --parallel 2
ctest --test-dir build/database-test --output-on-failure
```

Add `-DOPENEMBER_COMPONENT_DATABASE_REDIS=ON` for Redis tests. A real-server test runs only with `-DOPENEMBER_DATABASE_TEST_REDIS_SERVER=/path/to/redis-server`; it launches a temporary Unix-socket instance without touching system services. SQLite standalone tests use system development libraries by default; `OPENEMBER_DATABASE_TEST_SQLITE_SOURCE` selects an amalgamation source tree to test the bundled version.

Coverage includes binding/types, statement state, transaction rollback, atomic migrations/version conflicts, contention, read-only operation, backup, corruption, thread/lifetime handling, process-crash recovery, example cross-process reads, Kconfig export, and Redis disconnect/timeout/protocol limits/authentication/EXEC/AOF restart recovery.
