---
title: UWB 观测与坐标配置
---

UWB 描述目标相对 anchor 的距离、方向和可选位置。机器人安装 anchor、用户携带 tag。OpenEmber 已实现通用 `IUwb`、ONE1000 V3 只读串口驱动、HI endpoint 和 Link 发布；Web 已支持只读 UWB 观测与相对位置显示；暂未实现跟随、BLE 绑定、设备设置或升级。已验证文档样例、伪串口及 ONE1000 实物串口数据，安装方向与长期稳定性仍需验收。

## 架构与扩展

```text
ONE1000 UART → ONE1000 V3 driver → IUwb → HI owner → Link UwbObservation
```

`IUwb` 不依赖 Link/Protobuf；HI 独占设备，Web 和运动消费者订阅消息。明确配置 driver、protocol 和 model，不按 USB 芯片猜协议。未来更换型号时实现 `IUwb` 并注册驱动，或向 `MakeUwbEndpoint` 注入产品驱动，无需改通用发布逻辑。

设置和升级应通过同一 owner 的独立可选能力执行，不能另外打开串口。当前这两项能力均关闭，未预先定义未经验证的厂商设置或升级 API。升级/重连后的新会话应重新建立时钟域。

## 公共坐标

公共约定为 ROS 的右手坐标：X 向前、Y 向左、Z 向上，距离米、角度弧度。方位角 0 沿 +X、正向左，范围 `[-π,π)`；仰角 0 位于 XY 平面、正向上，范围 `[-π/2,π/2]`。仰角不是欧拉 pitch，也不是 tag 姿态。

```text
p_sensor = [r*cos(e)*cos(a), r*cos(e)*sin(a), r*sin(e)]
p_body = R_sensor_to_body * p_sensor + t_sensor_in_body
```

`metadata.frame_id` 是 anchor 原点的测量坐标系。HI 应用角度正负号/零偏一次，但不执行安装外参、不把消息改名为 base_link。上层单独使用 mounting 做机体转换；平移后相对机体原点的距离和方向也会改变。

## 消息协议

`openember.msgs.sensor.v1.UwbObservation`：

| 字段 | 含义 |
| --- | --- |
| metadata | sensor/frame/stream ID、序号、采样/接收时间及各自时钟域 |
| anchor_id / tag_id | 测量双方标识；不同角色 ID 数值相同或为 0 均不自动判错；未知 anchor 留空 |
| range_m / azimuth_rad / elevation_rad | 标准化球坐标 |
| range_valid / azimuth_valid / elevation_valid | 独立有效性，缺省 false；数值 0 不等于有效 |
| position_m | 同一测量原点与 frame 的可选位置 |
| position_xy_valid / position_z_valid | XY、Z 独立有效；没有 Z 不能补造高度为 0 |
| position_source | UNSPECIFIED / SPHERICAL / DEVICE_CARTESIAN，区分推算结果和设备原生坐标 |
| configuration_revision | 角度及安装配置版本，参数变化时更新 |

原有字段 1–10 保持不变，新位置字段为 11–14。旧读端可以忽略新字段，旧消息的位置缺省无效。Nanopb 的 anchor/tag/revision 各最多 63 字节加 NUL；元数据沿用已有上限。C++ Protobuf 不自动校验数值与长度。

仅距离有效也可以发布；缺少角度不能补造三维位置。原生 XY 不会被另一次距离/角度投影覆盖，也不能在 Z 未知时任意三维旋转成 body 点。消息接收新鲜不代表定位有效。

### 时间

- 原始样本进入主机的时间写入 receive_time_monotonic_ns，clock_domain 标识生产者会话；缓存重发不能刷新它。
- 采样时间及 sample_clock_domain 只有确定其语义时才填，未知保持 0/空。header UTC 是发布/日志时间，不能替代采样时刻。
- 按会话与 stream 检查进展；跨主机不能直接相减单调时钟，消费者仍需本地超时检测。

## ONE1000 与 UT200-TD

本机型号配置 ONE1000；UT200-TD 是对端 tag。UART 使用 115200、8N1、无流控。设备必须已绑定并正在测距，可使用厂商自启动方案或外部 BLE 协商；只读驱动不会代为完成绑定/启动。59 状态心跳不能当成目标测量。

V3 帧使用 55 AA、LE16 TLV 长度和 TLV 内容的 CRC16-XMODEM（校验字段 BE16）。驱动校验 CRC、TLV 边界及有限数值，限制缓存、队列和目标数，支持拆包恢复、停止取消和断线报错，不自动重连。

- **C5**：保留距离/方位，依据厂商水平投影 `distance*sin(pitch)` 将 pitch 转换为 `elevation=90°−pitch`。缺失/无效 pitch 时不产生完整位置。C5 index 不作为 anchor ID。
- **C8**：保留设备原生 XY，不推算 elevation/Z。文档状态 0、−1 可用；−2、−3 及未知状态均无效。样例 state=1 未定义，暂不标为有效，原值出现在驱动警告中。
- 设备 send-time 毫秒及 C5 index 只用于重复/倒退过滤，不冒充采样时钟；8 位帧序号不作为测量进展证明。设备重启导致倒退时需显式重启 owner。

## 产品配置

四机型均提供 `openember-quadruped/robots/<model>/uwb.yaml`，默认关闭，不自动加入现有实机 launch。HI 与产品离线外参工具共用该配置，旧 `uwb:` 格式仍由离线工具兼容。

```yaml
# Optional read-only UWB HI owner. Enable only after serial path and axes are verified.
schema_version: 1
robot_id: P05_C0_HW1D0
devices:
  uwb0:
    type: uwb
    driver: one1000
    protocol: one1000-v3
    model: ONE1000
    enabled: false
    mode: readonly
    frame_id: uwb_link
    topic: /sensors/uwb/uwb0/observation
    # Mock generation rate; real event-driven samples keep the device rate.
    publish_rate_hz: 20
    connection:
      device: /dev/uwb_anchor
      baud_rate: 115200
      rx_poll_wait_ms: 5
    angles:
      unit: degrees
      # normalized = sign * input_in_radians + offset_deg * pi / 180
      azimuth_sign: 1
      azimuth_offset_deg: 0
      elevation_sign: 1
      elevation_offset_deg: 0
    mounting:
      body_frame_id: base_link
      translation_sensor_in_body_m: [0, 0, 0]
      rotation_sensor_to_body_wxyz: [1, 0, 0, 0]
      revision: p05_c0_hw1d0-uwb-template-v1
```

驱动先将协议单位/极角语义标准化；HI 随后应用 `angle_rad=sign*canonical_angle_rad+offset_deg*π/180`。因此 ONE1000 默认 elevation_sign=1、offset=0，不要再次做 90°−pitch。angles.unit 描述原始协议单位，ONE1000 只能为 degrees，不会对已标准化的样本二次转换。

mounting 使用单位四元数 w/x/y/z，表示 sensor 到 body 主动旋转；translation 是传感器原点在 body 中的位置。HI 校验这些参数并标记 revision，消费者才应用外参。不要用角度零偏和 mounting 重复修正同一个安装转角。

## 构建与运行

产品 menuconfig 启用 `PRODUCT_BUILD_REAL_UWB`，重新生成配置并构建。它选择核心 ONE1000 驱动和 HI UWB endpoint，依赖 sensor、LPIO、Link、messages、YAML 和 HI 服务。开发时使用包含 UWB contract capability 2 的 openember-msgs。

确认实物测距状态、串口路径、前/左/上方向后，修改配置并更新 revision、enabled。从产品根目录显式运行：

```bash
"$OPENEMBER_REAL_BIN_DIR/openember_hardware_interface" --config robots/P05_C0_HW1D0/uwb.yaml
```

默认 topic 为 `/sensors/uwb/uwb0/observation`。真实采集随设备事件速率发布，publish_rate_hz 仅控制 mock 生成；不伪造定频样本、不输出运动命令。同一个串口只能有一个 owner。

## 验证与资料

离线测试覆盖文档 C5/C8/59 样例、CRC/TLV/拆包/噪声恢复、无效 pitch、未知状态、串口独占/恢复设置/取消/断线、时间进展与回绕、UART→HI→Link、旧字段兼容及 Nanopb XY 往返；产品测试覆盖四机型配置和安装坐标。另已验证 ONE1000 实物串口采集；安装方向、绑定行为、固件差异和长稳仍需进一步验收。

实现依据用户提供的《ONE1000_AOA定位和雷达_串口协议 V3.3 261020》《ONE1000极坐标换算到XY坐标 V0.1 20260114》，并对照 GeekUWB `one1000-v3` 实现及离线样例。没有复制或修改厂商资料、GeekUWB 代码。

## Web 只读预览

“传感器 → UWB”显示距离、方位/仰角、相对 XYZ、目标列表和 XY 示意。消息通过 Link 进入 Web，网页不会打开串口。各目标独立记录序号与会话，重复或已退出会话不刷新有效期；超过 1 秒未更新时隐藏目标点，缺失或无效字段显示“—”。浅色与深色主题共用控制台颜色变量。

P05W 的 `products/P05W_C0_HW1D0/uwb-preview.launch.yaml` 只启动 UWB HI、主机监测和 Web。准备好实际串口及启用的配置，再从产品根目录运行：

```bash
source scripts/rk3588-env.sh P05W_C0_HW1D0
export OPENEMBER_REAL_BIN_DIR="$PWD/build/aarch64/P05W_C0_HW1D0/bin"
export OPENEMBER_UWB_CONFIG=/tmp/openember-uwb-preview/device.yaml
"$OPENEMBER_REAL_BIN_DIR/launch_manager" --launch products/P05W_C0_HW1D0/uwb-preview.launch.yaml --pid-file /tmp/openember-uwb-preview.pid
```

访问 `http://<设备IP>:18090/#uwb` 并用设备账户登录。示例 /tmp 路径不是持久部署配置，需提前准备。正式运行前先停止预览，释放串口和 Web 端口：

```bash
"$OPENEMBER_REAL_BIN_DIR/launch_manager" stop --pid-file /tmp/openember-uwb-preview.pid
```

Web 默认订阅 `/sensors/uwb/uwb0/observation`，可用 `--uwb-topic` 修改；HI 可用 `--connect` 指定统一 Link 路由，并支持 launch_manager 就绪通知。预览不启动 CAN、PMU、遥控或电机控制。
