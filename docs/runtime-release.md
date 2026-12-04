---
sidebar_position: 5.5
---

# 离线发布与开机自启动

OpenEmber 提供通用的离线打包、版本化安装、人工回滚和 systemd 服务能力。产品工程声明运行程序、资源、launch、安装路径和硬件准备要求。本文使用四足产品作为示例；目标系统兼容性、冷启动及脱离开发环境运行需要各产品独立验收。

## 框架与产品分工

| 层次 | 职责 |
| --- | --- |
| `openember-cli` | 全局 `ember` 入口、环境选择、补全；工程命令转发给所选核心 |
| `openember` | `ember package` 实现、CMake 元数据、安装器、版本入口和 systemd 模板 |
| 产品工程 | `products/<model>/release.json`、交付 targets/资源、launch、实例准备和硬件前置服务 |

Kconfig 决定参与构建的能力，launch 决定启动拓扑，发布声明选择交付内容。包按显式 target 收集，不扫描整个 `bin` 目录猜测功能，也不另维护节点依赖图。

## 产品接入与打包

产品顶层定义完运行 targets 后接入框架导出工具；新版产品脚手架已包含接线及发布声明示例：

```cmake
include("${OPENEMBER_DIR}/cmake/OpenEmberRelease.cmake")
openember_export_release_targets()
```

配置阶段生成 `release-targets.json` 和 `build-metadata.json`。`products/<model>/release.json` 主要声明：

| 字段 | 含义 |
| --- | --- |
| `application` / `model` | 应用标识和机型 |
| `install_root` / `log_root` | 默认安装根、日志根 |
| `targets` | 已配置并构建的 CMake 可执行目标，含 `launch_manager` |
| `launch` / `resources` | 包内 launch 相对路径及需收集的文件或目录 |
| `asset_roots` | 由打包命令显式提供的外部资源根 |
| `system` | 目标系统兼容要求 |
| `required_files` | 设备实例必须具有的配置和凭据 |
| `environment` / `device_environment` | 启动环境及允许设备覆盖的键 |
| `service` | 服务名称及产品声明的前置服务 |
| `activation.prepare` | 可选的产品实例文件准备脚本 |

先构建声明的目标，再在与目标同架构的 Linux 主机执行：

```bash
ember package --product P05W_C0_HW1D0 \
  --build-dir build/aarch64/P05W_C0_HW1D0 \
  --release 0.1.0-demo.1 --output dist \
  --asset-root policy=/path/to/policy-models \
  --asset-root onnxruntime=/path/to/onnxruntime
```

上例资源根由 P05W 声明，其他产品按自身声明提供。生成 `.tar.gz` 和旁附 `.sha256`，归档内为可执行的 `activate.sh`、`install.sh` 及 `payload/`。同名归档不可覆盖；打包不隐式构建或安装。

包内保存程序、动态库、默认配置、策略/Web 等声明资源、许可证及 `manifest.json`。ELF 依赖定位版本内的 `lib`；系统加载器、libc 等仍由兼容的目标系统提供。默认剥离符号，`--keep-symbols` 可保留。

打包不调用 Git。版本、编译器、架构、Kconfig 功能及 `.config` / `config.cmake` 摘要来自构建元数据；CI 可选传入 `OPENEMBER_SOURCE_REVISION`。配置摘要不能唯一标识源码，独立发布标识和交付文件摘要仍需保留。设备凭据、标定不作为公共发布资源打包。

构建端需要 Python 3、CMake 和 `readelf` / `ldd` / `strip`，必要时需要 `patchelf`。设备端使用 `/bin/sh`、GNU coreutils、find、awk、sed 和 util-linux `flock`；服务管理使用 systemd，root 预检使用 `runuser`。设备无需 Python、Bash、jq、Git、源码或开发 CLI；首版未承诺所有 BusyBox 环境兼容。

## 设备目录

P05W 默认安装根为 `/data/quadruped`，日志根为 `/data/log`；其他产品可声明不同路径，安装时也可显式覆盖。

```text
/data/quadruped/
├── releases/<release-id>/   # 该版本的程序、库、资源与默认配置
├── current -> releases/<release-id>
├── config/                 # 此设备配置、标定与环境覆盖
└── credentials/            # 此设备凭据

/data/log/<robot_id>/<run_id>/<node>.jsonl
```

升级保留实例配置、凭据、日志和旧版本。启动时解析并固定版本目录，运行中不会经由 `current` 混读另一版本资源。日志继续复用 [Logging](./openember-logging.md) 的启动记录与轮转。

## 安装与激活

将归档和摘要复制到设备本地存储，例如 `/data/packages`，先校验再解压。示例版本须替换成实际发布标识：

```bash
cd /data/packages
sha256sum -c quadruped-P05W_C0_HW1D0-0.1.0-demo.1-aarch64.tar.gz.sha256
tar -xzf quadruped-P05W_C0_HW1D0-0.1.0-demo.1-aarch64.tar.gz
cd quadruped-P05W_C0_HW1D0-0.1.0-demo.1-aarch64
sudo ./activate.sh
```

组合入口自动安装当前包、执行产品文件准备、注册服务、以运行用户只读预检，通过后切换 `current`。默认不启动、不启用自启动。运行用户优先使用显式 `--user`，其次保留既有用户，否则采用 sudo 调用者；root 直接登录首次准备时需指定非 root 用户。P05W hook 只导入缺失的既有实机配置/凭据，也支持 `--profile DIR`；不以模板伪造标定或密钥。

`./install.sh install` 仅安装版本，输出 `Not activated` 表示尚未选择版本和启动程序，不是失败。无参数执行 `install.sh` 会提示需要子命令；希望组合处理时使用 `activate.sh`。脚本权限由打包器设置，无需自行 chmod。

| 操作 | 版本选择与启动行为 |
| --- | --- |
| `sudo ./install.sh install` | 安装候选，不改变 `current`，不启动 |
| `sudo ./install.sh activate <release-id>` | 选择已安装版本，不启动 |
| `sudo ./activate.sh` | 安装、准备实例、注册服务、预检并选择本包，默认不启动 |
| `sudo systemctl start openember-quadruped.service` | 启动 `current` 指向的版本，不自动选择最新包；已运行时不替换进程 |
| `sudo systemctl enable openember-quadruped.service` | 设置开机启用，不切换版本，也不立即启动 |

安装、激活和服务配置修改持有运行锁，程序仍运行时会被拒绝。升级前先按产品流程坐下或承托、失能并正常停止旧软件；框架不代替产品完成硬件准备。失败时不切换到候选版本，但可能保留候选目录、导入文件或 unit，首版不提供完整事务回滚。

安装器显示枚举、文件校验和复制进度。直接从 NFS 执行仍依赖该挂载；网络中断时 hard NFS 的文件操作可能等待，进度提示无法修复网络或内核问题。

## 切换已安装版本

先按产品流程落地或承托、失能并正常停止旧实例。systemd 实例用 `sudo systemctl stop openember-quadruped.service`，等待停止完成；独立 tmux/开发目录实例应在原终端正常停止，仅停止 systemd 不会结束这些实例。

下例假设 `0.1.0-demo.2` 已安装；若尚未安装，先在该包的解压目录执行 `sudo ./install.sh install`。将包名、发布编号及 `<runtime-user>` 替换为目标版本和安装时配置的非 root 运行账号，然后逐步执行，遇到错误时停止后续步骤：

```bash
cd /data/packages/quadruped-P05W_C0_HW1D0-0.1.0-demo.2-aarch64
sudo -u <runtime-user> /data/quadruped/releases/0.1.0-demo.2/openember-runtime.sh --root /data/quadruped --check
sudo ./install.sh --root /data/quadruped activate 0.1.0-demo.2
readlink -f /data/quadruped/current
sudo systemctl start openember-quadruped.service
systemctl status openember-quadruped.service --no-pager
```

`current` 应指向目标 release。还可通过 systemd 的 `MainPID` 核对运行进程的实际可执行文件路径；若产品 Web 提供发布版本，应与目标编号一致。只安装而未激活时，start 仍会启动旧版本，刷新浏览器不能更新旧后端。

已启用的自启动设置保持不变，下次开机使用新选择的版本。若服务声明或实例准备步骤发生变化，停机后用 `sudo ./activate.sh` 重新准备，再显式启动。切回旧版本使用相同的停止、预检、activate、start 流程；确认旧程序兼容保留的实例数据。

## 启动与开机启用

确认现场允许启动后，在包目录中选择：

| 命令 | 结果 |
| --- | --- |
| `sudo ./activate.sh` | 安装并激活，不启动、不启用开机启动 |
| `sudo ./activate.sh --enable` | 安装并激活，启用下次开机启动，不立即启动 |
| `sudo ./activate.sh --start` | 安装并激活，立即启动，不改变既有开机启用状态 |
| `sudo ./activate.sh --start --enable` | 安装并激活，立即启动并启用开机启动 |

服务已安装且正在运行、只想调整自启动时，直接使用 systemd，不必再次执行组合安装：

```bash
sudo systemctl enable openember-quadruped.service
systemctl is-enabled openember-quadruped.service
sudo systemctl start openember-quadruped.service
systemctl status openember-quadruped.service
journalctl -u openember-quadruped.service -b
```

`enable` 不立即启动，`start` 不保证开机自动启动。`enabled` 证明已配置开机启用；真实重启后是否正常运行仍需冷启动验收。组合激活若因运行锁失败，后续 `--enable` 也没有执行。

systemd 监督整套服务，`launch_manager` 管理节点依赖、就绪与停止顺序；产品声明 CAN/风扇等前置服务。正常停止使用 `sudo systemctl stop openember-quadruped.service`；模板先通知 supervisor，允许产品支撑保持及人工收尾，停止可能等待操作者。

开机和服务重启只恢复软件服务，不恢复运动控制权、使能或旧动作。服务就绪、控制权就绪和允许使能分别判断：服务可处理请求，不代表异步执行器授权已完成；确认失能且反馈新鲜时允许等待底层就绪，未就绪时拒绝使能，恢复后仍需明确操作。设备自检与 `active` 也不能替代运动许可。

## 预检与人工回滚

以下命令中的 `<runtime-user>` 替换为安装时配置的非 root 运行账号。只读检查不创建节点、router、PID 或启动记录，不访问硬件，也不证明可以运动：

```bash
sudo -u <runtime-user> /data/quadruped/current/openember-runtime.sh \
  --root /data/quadruped --check
```

人工回滚需先按产品流程正常停止，在可信包的解压目录选择已安装且兼容设备配置的旧版本：

```bash
sudo ./install.sh --root /data/quadruped activate <previous-release-id>
sudo -u <runtime-user> /data/quadruped/current/openember-runtime.sh --root /data/quadruped --check
sudo systemctl start openember-quadruped.service
```

回滚不恢复设备配置或日志；不能假设旧程序一定兼容升级后的实例数据。首版不包含 OTA、自动健康回滚、自动标定迁移、系统镜像或固件升级。SHA-256 校验用于完整性检查，不是发布签名。

发布声明的完整格式及工具限制见核心 [tools/release/README.md](https://github.com/openember/openember/blob/main/tools/release/README.md)；四足产品的实例准备说明见产品 [release-and-autostart.md](https://github.com/openember/openember-quadruped/blob/main/docs/release-and-autostart.md)。
