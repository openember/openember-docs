---
sidebar_position: 13.5
---

# navigation/v1

包名：`openember.msgs.navigation.v1`

定义：`proto/openember/msgs/navigation/v1/odometry.proto`

本包提供统一 `Odometry` 里程计消息，不包含估计算法、融合器、导航任务或运动控制服务。
三维类型定义在 [geometry/v1](./geometry.md)。

## Odometry

| 字段 | 含义 |
| --- | --- |
| `metadata` | `FrameSampleMetadata`：来源、参考会话、父子坐标系、状态时刻与超时 |
| `pose` | 子坐标系原点和姿态在父系中的估计，及逐通道有效性、可选协方差 |
| `twist` | 子坐标系原点处、用子系坐标轴表达的线速度与角速度，及有效性、可选协方差 |
| `status` | 未知、初始化、跟踪、降级、纯预测或丢失 |
| `configuration_revision` | 估计器配置版本；语义改变时同时更换参考会话 |

`ODOMETRY_STATUS_UNSPECIFIED` 默认未知，不表示正常跟踪。INITIALIZING/LOST 不能把历史值标记为
当前有效通道；TRACKING/DEGRADED/PREDICTING 也不自动提供缺失通道。
PREDICTING 表示没有新测量校正的状态传播，不能当作新的物理观测或运动许可。
每个 valid 标记覆盖完整三维通道，不能用零值掩盖未知轴。

## 时间与连续性

`header` 描述发布；`metadata.sequence` 和 `sample_time_*` 描述原始状态。
动态消息至少具有一个已知状态时刻：单调值非零需带 `sample_clock_domain`，UTC 未知为 0。
单调值 0 也表示未知，不能用于有效仿真零时刻。重复发布保留原始序号、状态时刻和内容，
不能借刷新 header 使旧估计重新变新。

`source_id` 是稳定来源，`reference_session` 是参考连续性的会话。发布者重启、估计器重置、
原点或坐标含义变化、时间倒退时更换会话，消费者清除该来源的历史，不跨会话连接轨迹。
会话内原始序号从 1 开始递增，已知状态时刻也需前进；乱序/重复数据不刷新进展时钟。

消费者分别以本机单调钟检查到达超时与状态进展超时，动态 `stale_after_ms` 为 1–60000。
不能直接用本机单调时间减远端单调时间。持续进展不能证明无整体延迟，也不能证明估计器物理输入仍新鲜；
绝对数据龄还需可靠的时钟映射，输入健康需估计器另行诊断。

## 来源与接入

建议主题（尚未注册运行时端点）：

```text
/odometry/<source_id>/state       navigation.v1.Odometry
/frames/<source_id>/transform    geometry.v1.TransformStamped
```

轮速、足式、视觉及融合结果分别保留来源，由产品显式选择消费来源。建议坐标链为
`map -> odom -> base_link`：odom 局部连续且允许漂移，map 的全局校正通过 map→odom 表达。
从 Odometry 导出的变换须保持相同的来源、会话、状态序号和时刻。
本契约不实现坐标树的查时刻、插值、去环或权威选择。

启用消息绑定并使用包含本扩展的 LOCAL 消息库后，OpenEmber 的 `openember::msgs_cpp` 可直接使用生成类型：

```cpp
#include "openember/msgs/navigation/v1/odometry.pb.h"
```

EmberLite 可用同一 proto 与 Nanopb options 生成 C；协方差数组最多 36 项，source/frame 字符串容量
64 字节、参考会话/时钟域/配置版本 128 字节，包含结尾 NUL。C++ 发送端也须遵守接收端容量。
消息解码不自动校验范数、协方差、超时或来源授权。

## ROS 2 对应关系与验证

父系位姿、子系速度及协方差顺序参考 ROS 2
[nav_msgs/Odometry](https://github.com/ros2/common_interfaces/blob/rolling/nav_msgs/msg/Odometry.msg)，
坐标约定参考 [REP-103](https://github.com/ros-infrastructure/rep/blob/master/rep-0103.rst) 与
[REP-105](https://github.com/ros-infrastructure/rep/blob/master/rep-0105.rst)。
本消息采用 Protobuf，不依赖 ROS 2，也不与 ROS wire 兼容。未来桥接必须显式处理时钟、参考会话和
缺失通道，不能把未知协方差导出为完美零不确定性。

完整规则与验证命令见
[`openember-msgs/docs/odometry-contract.md`](https://github.com/openember/openember-msgs/blob/main/docs/odometry-contract.md)。
消息库测试覆盖旧二维 wire 兼容、空消息、状态/发布时刻、静态变换、C++/Nanopb 双向互通与容量拒绝，
不代表已接入真实里程计或完成估计精度验收。

## 四足产品接入

`openember-quadruped` 提供可选的首版足端/轮足估计库与 `quadruped_odometry_service`，
通过 `PRODUCT_BUILD_ODOMETRY` 启用。服务消费现有 actuator/v2 逻辑关节反馈和安装转换后的 IMU，
发布 `/odometry/leg/state`，可选发布 `/frames/leg/transform`；四足接触、滑移和输入质量保留在产品消息中。

当前是平地观察模块，协方差未知，live 采用同主机接收时间近似采样时间。
不获取电机控制权，默认不进入真实运控启动拓扑；自动测试通过不等于真机精度验收。
构建、配置、回放、节点片段和后续限制见产品仓库的 `docs/leg-odometry-runtime.md`。
