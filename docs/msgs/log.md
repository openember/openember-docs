---
sidebar_position: 6
---

# log/v1

包名：`openember.msgs.log.v1`  
定义：`proto/openember/msgs/log/v1/log.proto`

结构化日志记录，便于跨节点汇聚与检索。

## 消息

| 消息 | 用途 |
|------|------|
| `LogRecord` | 单条日志（级别、时间、来源、正文、键值） |
| `LogBatch` | 一批日志记录 |

## 枚举

| 枚举 | 用途 |
|------|------|
| `LogLevel` | DEBUG / INFO / WARN / ERROR 等 |

Runtime 第一版使用机器人作用域内的 `/openember/log` topic（`LogRecord`）；来源节点位于 Header/source_node 和 node_name，PID、truncated 使用 fields。旧文本 JSON topic 仅保留显式兼容订阅。告警语义见 [alerts/v1](./alerts.md)，不要把告警逻辑塞进自由文本日志。


### 日志启动关联

Header.source_instance 是日志来源进程的一次运行实例，不表示整套程序。fields 的 `run_id` 由 launch_manager 为一次整套运行统一分配，节点重启继续沿用；`boot_id` 来自 Linux 内核开机标识，设备重启后改变。三者含义见 [日志组件](../openember-logging.md#按启动查看日志)。运行结束判定来自本地 run.json 摘要，不从自由文本或日志等级猜测。公共消息格式保持 LogRecord，新增标识使用扩展 fields；本地 JSONL 使用 schema_version 2。
