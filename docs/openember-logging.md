---
sidebar_position: 8
---

# OpenEmber Logging

`components/logging` 是 OpenEmber 的进程内日志组件。C++ 主线 API 为 `openember::logging::Logger`；业务代码继续使用 `LOG_*` / `OE_LOG_*` 宏。

EmberLite 另有独立的轻量 C 实现：`ember/log.h`（builtin stderr，无 spdlog）。

## 设计要点

- **C++ 优先**：`Logger` + `LoggerConfig` 为进程内主 API，组件名保持 `logging`。
- **宏兼容**：`LOG_I` 等仍可用，底层走进程默认 `Logger`。
- **Sinks**：stdout、滚动文件、syslog、Link topic（可选）。
- **不作为 Platform 依赖**：OSAL/LPIO 不调用本组件；C ABI（`oe_log_*`）仅为遗留 C 翻译单元保留。
- **与 `services/logger` 分离**：后者是读日志文件并提供 HTTP API 的服务进程，不是本库。

## 头文件

```bash
components/logging/include/openember/logging/logger.hpp
components/logging/include/openember/logging/log.hpp      # C++ 主入口（LOG_* + Logger）
components/logging/include/openember/logging/log_c.h      # 仅 C 翻译单元
```

`openember.h` 在 C++ 下包含 `log.hpp`，在 C 下包含 `log_c.h`。请勿再使用已删除的 `core/inc/openember/log.h` / `log_c.h` / `log_wrapper.h`。

## 用法

```cpp
#include "openember/logging/log.hpp"

openember::logging::init("my_node");
LOG_I("hello %d", 42);

auto& log = openember::logging::default_logger();
log.info("structured path");

openember::logging::deinit();
```

自定义配置：

```cpp
auto cfg = openember::logging::LoggerConfig::from_build_defaults("my_node");
cfg.enable_topic = false;
cfg.log_level = "debug";
openember::logging::init(std::move(cfg));
```

Kconfig 中的 `OPENEMBER_SPDLOG_*` 仍作为 `from_build_defaults()` 的编译期默认值。

## Runtime 受管日志

launch 的 `runtime.logging` 统一配置核心日志，产品无需重复实现存储：

```yaml
runtime:
  robot_id: MY_ROBOT
  logging:
    directory: /home/robot/.local/state/openember/log
    level: info
    rotate_mb: 2
    backups: 3
```

每个节点仅通过 `Logger` / `LOG_*` 写 `<node>.jsonl`；统一接口默认仍输出终端，但不自动收集 stdout/stderr，旧 `capture_console` 配置应删除。同一进程的模块以 logger_name 区分，Web 按时间合并。文件位于 `<directory>/<robot_id>/<run_id>/`，备份按 `.1.jsonl` 等轮换；同一次整套运行内节点重启复用文件，重新启动整套程序则使用新的运行目录。示例配置每节点最多约 8 MiB。不是整机总配额，不保证断电不丢。

公共 `log/v1/LogRecord` 通过本机 Link 的 `/openember/log` 提供实时流，Header 带机器人、节点、启动会话、序号和时间；PID、truncated 使用 fields。业务线程尝试提交有界队列，队列忙或满允许丢弃，写失败和发布失败分别计数并报告。topic 不承担历史回放。

公共 `journal.hpp` 提供 `QueryLogs`，支持节点、最低等级、关键词、时间和游标。产品 Web 复用它提供认证后的历史分页与 JSONL 下载；每次最多 1000 条，默认 16 MiB/约 300 ms 扫描，达到边界返回 partial，不能当作全量日志数据库。日志仅由统一 Logger 接口产生，不支持 console 采集，也不区分 app/console 来源；文件为 `<node>.jsonl`、轮换文件为 `<node>.<序号>.jsonl`、锁为 `<node>.lock`，记录不含 origin 字段。日志线程在退出前自行释放 Link 发布器与会话，避免在主线程退出清理阶段调用中间件。异常进程退出由 launch_manager 记录 ERROR。首版不启动早期 `services/logger` 原型，不加入动态配置或云上传。

产品开发启动脚本默认设为 `$HOME/.local/state/openember/log`；已安装的四足发布版本默认使用 `/data/log`，其他产品按发布声明配置。独立启动通过 `OPENEMBER_LOG_DIR` 等变量接入；不设置时保留原 spdlog sinks。完整参数、失败语义和验证说明见源码仓库 `openember/docs/components/runtime-logging.md` 及[离线发布与开机自启动](./runtime-release.md)。

## EmberLite

```c
#include "ember/log.h"

#define EMBER_LOG_TAG "hal"
ember_log_init("demo");
EMBER_LOGI("ready");
ember_log_deinit();
```

目标库：`ember_logging`（`OPENEMBER_ENABLE_LOGGING`）。


## 按启动查看日志

| 标识 | 含义 | 何时改变 |
| --- | --- | --- |
| boot_id | Linux 内核的一次开机，读取自 `/proc/sys/kernel/random/boot_id` | 设备重启 |
| run_id | OpenEmber 整套程序的一次运行，由 launch_manager 生成并传给全部节点 | 重新启动 launch_manager |
| source_instance | 某个节点日志进程的一次运行，同进程的 Logger 共用 | 节点进程重启 |

节点自动重启会改变 source_instance，仍保留原 run_id；重新启动整套程序会改变 run_id，boot_id 可以不变。PID 和日志 sequence 都不能代替这些标识。LogRecord Header.source_instance 表示节点实例，fields 中的 run_id、boot_id 分别关联整套运行和操作系统启动。

新版 JSONL 的 schema_version 为 2，目录为 `<directory>/<robot_id>/<run_id>/<node>.jsonl`。run.json 保存启动/结束时间、版本、launch 路径、管理进程身份、退出码与已观测的节点异常事件。列表按持久启动序号排序，避免设备校时改变“上一次”的顺序。

Web 的“启动记录”默认本次启动，可按开始时间选择其他启动；不提供“全部启动”或“上一次启动”前缀，再组合节点、等级、关键词和时间筛选。正常停止、管理进程已知异常退出、结束未确认分别显示；没有结束记录不能直接认定崩溃。有节点异常会单独标记，不能仅凭管理进程退出码判断所有节点是否正常。

核心提供 ListRuns、RunRecorder、QueryLogs(run_id)、ReadLogUpdates、PruneRuns 和 ExportRun，产品复用这些接口。默认保留 20 次运行、合计 256 MiB，在新运行创建时清理旧记录，跳过活动写者和导出；可通过 runtime.logging.max_runs、max_total_mb 配置。这是清理目标，当前活动运行可能暂时超过总量目标。

“下载筛选结果”仍是最多 1000 条的有限 JSONL 查询。“导出启动日志”则导出选定运行仍保留的全部节点文件、运行摘要与 export.json，格式为 tar，不受 1000 条限制。正在运行时导出文件快照；轮换删除、队列丢弃或未落盘的内容无法恢复，不能宣称日志完整。默认准备预算 15 秒、512 MiB、512 文件，超限返回错误。

历史启动与导出均从本地存储读取，不需要提前打开浏览器或保持 Link 订阅。旧平铺日志缺少共享 run_id，不推测归属；独立启动的 managed logging 程序生成独立运行记录，不自动合并多进程。

## Web 统一日志视图

日志页不再区分实时与历史：默认打开本次启动，从本地 JSONL 查询最近一页并自动接续新增内容。选择以前的启动时默认暂停；可使用“继续更新”“暂停更新”“加载更早”。节点、等级、关键词、时间和启动记录使用同一套筛选，排序统一为时间倒序，日志时间显示到毫秒。表格只显示节点名称，PID 放在悬停提示与原始记录中，创建进程时也有 PID 日志。

每页 200 条，页面最多保留 5000 条；达到上限可缩小筛选范围或导出整次启动。加载更早会暂停自动更新，选中文本时保留选区方便复制。暂停或关闭浏览器均不停止设备写日志。页面“自动更新”读取的是已落盘内容，不再依赖 Web 对 Link 日志消息的订阅时间或 200 条实时缓存。

核心增量读取使用文件位置，支持正常重命名轮换、未完成行等待及暂停后接续；旧时间戳的新增日志也会归并。文件被清理、截断或读取达到限制时提示结果可能不完整。历史查询同样有扫描预算，不能保证恢复已删除或未写盘记录；“下载筛选结果”仍最多 1000 条，整次启动 tar 导出不受页面 5000 条限制。
