---
title: UWB 观测与坐标配置
---

UWB 的距离、方位角和仰角描述目标相对测量设备的位置。OpenEmber 使用通用观测消息，产品工程负责厂商角度适配和模块安装外参。当前实现包含消息定义、YAML 校验和离线坐标转换，尚未接入真实 UWB 采集、Link 发布节点、Web UWB 页面或跟随控制。

## 测量双方与坐标系

`openember-quadruped` 的使用方式是机器人安装 **anchor**，被跟随对象携带 **tag**。观测表示 tag 相对 anchor 测量原点的距离与视线方向，不表示 tag 自身的姿态。

公共坐标采用 [ROS REP-103](https://github.com/ros-infrastructure/rep/blob/master/rep-0103.rst) 的右手坐标与 SI 单位：

| 项目 | 约定 |
| --- | --- |
| X / Y / Z | 向前 / 向左 / 向上 |
| 距离 | 米 |
| 方位角 `azimuth_rad` | 0 沿 +X，正向转向 +Y，归一到 `[-π, π)` |
| 仰角 `elevation_rad` | 0 位于 XY 平面，正值朝 +Z，范围 `[-π/2, π/2]` |

这里的仰角是球坐标的 elevation，不是绕 Y 轴的欧拉 pitch。上述约定也不意味着所有 UWB 厂商都采用相同的方向定义。

以 `r`、`a`、`e` 分别表示距离、方位角、仰角，标准化后的 anchor 坐标为：

```text
x = r * cos(e) * cos(a)
y = r * cos(e) * sin(a)
z = r * sin(e)
```

## 公共消息

包名为 `openember.msgs.sensor.v1`，定义位于 `openember-msgs/proto/openember/msgs/sensor/v1/uwb.proto`。`SensorType` 追加 `SENSOR_TYPE_UWB=6`，既有枚举编号不变。

| 字段号 | 字段 | 类型 | 含义 |
| --- | --- | --- | --- |
| 1 | `metadata` | `ObservationMetadata` | 设备、流、坐标系、序号及采样/接收时间 |
| 2 | `anchor_id` | string | anchor 标识 |
| 3 | `tag_id` | string | tag 标识 |
| 4 | `range_m` | double | 非负、有限的距离 |
| 5 | `azimuth_rad` | double | 标准化方位角 |
| 6 | `elevation_rad` | double | 标准化仰角 |
| 7–9 | `range_valid` / `azimuth_valid` / `elevation_valid` | bool | 各测量通道的独立有效性 |
| 10 | `configuration_revision` | string | 厂商坐标转换与安装配置的版本 |

消息名为 `UwbObservation`。`metadata.sensor_id` 标识本机设备，`stream_id` 稳定区分各 tag，`frame_id` 标识标准化后的 anchor 测量坐标系。双方标识可以属于不同地址空间，数值相同不自动表示异常。

三个 valid 默认均为 false。只有距离有效时仍可发布观测，但不能给缺失角度补 0 来计算三维位置；只有三个通道均有效且数值合法，才产生完整三维位置。

### 时间与原始数据

- `sample_time_monotonic_ns` 与 `sample_clock_domain` 表示原始采样时刻及对应时钟域；可选采样 UTC 为 `sample_time_unix_ns`，0 表示未知。
- `receive_time_monotonic_ns` 与 `clock_domain` 表示原始样本进入生产者的主机时间和会话。重复发布或回放不能将其刷新成当前时间。
- `header.timestamp_unix_ns` 保留发布/日志关联语义，不替代采样时间；`header.sequence` 与观测 sequence 一致。
- 多标签按生产者会话和流分别检查序号进展。跨主机不能直接相减单调时钟，消费者仍需本机超时检测。

厂商 JSON 中的 `elapsed_ms` 在未明确时间原点和时钟前，不能当成采样时间或延迟。`device_sequence` 和 `batch_sequence` 保留各自语义，不直接混用为公共 sequence。`tag_status`、协议版本、`position_source` 等留给驱动诊断；未知状态位不能直接证明测量有效。

Nanopb 的 anchor_id、tag_id、configuration_revision 各为 `max_size=64`，含结尾 NUL；元数据沿用既有字符串上限。C++ Protobuf 不自动限制这些长度或校验数值，接收端仍需检查。

## 产品 YAML

配置位于四款机型各自的 `openember-quadruped/robots/<model>/uwb.yaml`，包括 P05、P05W、P30、P30W。配置与 `device.yaml` 分开，当前 HI 尚无 UWB endpoint，后续 owner 接入时显式加载。

P05W 模板示例：

```yaml
schema_version: 1
robot_id: P05W_C0_HW1D0
uwb:
  enabled: false
  sensor_id: uwb0
  frame_id: uwb_link
  angles:
    unit: degrees
    azimuth_sign: 1
    azimuth_offset_deg: 0
    elevation_sign: 1
    elevation_offset_deg: 0
  mounting:
    body_frame_id: base_link
    translation_sensor_in_body_m: [0, 0, 0]
    rotation_sensor_to_body_wxyz: [1, 0, 0, 0]
    revision: p05w_c0_hw1d0-uwb-template-v1
```

### 第一步：厂商角度适配

```text
angle_rad = sign * input * unit_scale + offset_deg * π / 180
```

unit 支持 degrees 和 radians；sign 只能为 +1 或 -1，先乘符号再加偏移。偏移参数始终使用度，公共输出始终使用弧度。省略 angles 时，默认输入度、正向左/上、偏移为 0。

| 厂商输出约定 | 配置方法 |
| --- | --- |
| 方位角正向右 | `azimuth_sign: -1` |
| 方位零方向不同 | 用 `azimuth_offset_deg` 修正 |
| 仰角正向下 | `elevation_sign: -1` |
| 从天顶开始的极角 | `elevation_sign: -1`、`elevation_offset_deg: 90` |

### 第二步：模块安装外参

```text
p_body = R(rotation_sensor_to_body_wxyz) * p_sensor
         + translation_sensor_in_body_m
```

四元数按 w/x/y/z 排列，表示从 sensor 到 body 的主动旋转；平移是传感器原点在 body 中的位置，单位米。例如模块相对机体绕 +Z 左转 90°，四元数为 `[0.7071067811865476, 0, 0, 0.7071067811865476]`。

厂商角度定义放在 angles，实际安装放在 mounting，避免用零偏和安装旋转重复修正同一个转角。模块正反面示意图只是同一物理方向的两侧视图，不据观察面自动反号。

**anchor 原点不等于机体原点。** 平移之后，相对机体的距离和角度可能变化，不能只把 frame_id 改为 base_link，却继续沿用 anchor 球坐标。公共 UwbObservation 使用标准化后的 anchor 观测；跟随消费者使用转换后的 body 位置。

修改角度或外参时更新 revision，并在后续 owner/跟踪器接入时处理配置版本变化。默认单位外参是配置模板，不代表某款模块或实际安装已经标定。

## 实现范围与验证

`openember-quadruped/packages/quadruped_uwb` 提供配置加载和 `ProjectMeasurement`。校验覆盖型号、未知/重复字段、非有限参数、向量长度、单位四元数及 sensor/body 坐标系区分。转换返回标准化球坐标、sensor 位置和 body 位置，并分别标记有效性。

目前 enabled=false 是未来采集的默认值；离线计算不受此开关影响，改为 true 也不会启动设备。当前 YAML 未接入实机 launch，尚无串口/JSON 解析、Link UWB 发布、Web UWB Tab 或跟随控制。

2026-11-30 的本机验证结果：

- 协议 C++ / Nanopb 回归 7/7 通过，包含部分测量有效性和消息往返。
- 产品 `quadruped_uwb_coordinates` 1/1 通过，覆盖四机型配置、前/左/右/上/下、角度跨界、单位/符号/零偏、旋转和平移、缺失通道及非法数据。

这些结果不代表真实 UWB 驱动或跟随功能已验收。权威定义见 `openember-msgs` 的 `uwb.proto`、`docs/uwb-observation-contract.md`，产品实现说明见 `openember-quadruped/docs/uwb-coordinates.md`。
