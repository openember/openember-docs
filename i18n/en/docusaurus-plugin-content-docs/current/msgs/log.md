---
sidebar_position: 6
---

# log/v1

Package: `openember.msgs.log.v1`  
Definition: `proto/openember/msgs/log/v1/log.proto`

Structured log records for cross-node aggregation and search.

## Messages

| Message | Purpose |
|---------|---------|
| `LogRecord` | One log entry (level, time, source, body, key/values) |
| `LogBatch` | A batch of log records |

## Enums

| Enum | Purpose |
|------|---------|
| `LogLevel` | DEBUG / INFO / WARN / ERROR, and similar |

The runtime uses the robot-scoped `/openember/log` topic with `LogRecord`. Header/source_node and node_name identify the node; PID and truncated are carried in fields. The old text-JSON topic is retained only for explicit compatibility subscriptions. Alert semantics live in [alerts/v1](./alerts.md); do not encode alert logic in free-text logs.

### Correlating logs with runs

Header.source_instance identifies one instance of the logging process, not the whole application. The `run_id` in fields is assigned by launch_manager for one application run and survives node restarts. `boot_id` comes from the Linux kernel boot identity and changes when the device reboots. See [Viewing logs by run](../openember-logging.md#viewing-logs-by-run) for these distinct meanings. Run completion is determined from the local run.json summary, not inferred from free text or log level. The public message remains LogRecord, with additional identifiers in extension fields; local JSONL uses schema_version 2.
