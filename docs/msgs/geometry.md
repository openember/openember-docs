---
sidebar_position: 13
---

# geometry/v1

包名：`openember.msgs.geometry.v1`  
定义：`proto/openember/msgs/geometry/v1/geometry.proto`

通用二维/三维几何、协方差和单条坐标变换；不包含坐标树缓存或查询服务。

## 消息

| 消息 | 用途 |
|------|------|
| `Pose2D` | 平面位姿（x, y, yaw） |
| `Twist2D` | 原有二维演示速度命令（linear_x、angular_z） |
| `Vector3`、`Quaternion` | 三维向量、命名 w/x/y/z 的单位四元数 |
| `Pose3D`、`Twist3D` | 三维位置/姿态、线速度/角速度 |
| `PoseWithCovariance`、`TwistWithCovariance` | 逐通道有效性与可选完整 6×6 协方差 |
| `FrameSampleMetadata` | 来源、参考会话、父子坐标系、原始状态序号/时刻和失效期限 |
| `Transform3D`、`TransformStamped` | 刚体变换及单条动态/静态变换边 |

## 三维约定

采用 SI 单位、右手系，本体 X 前、Y 左、Z 上。父系与子系由元数据显式指定：
`p_parent = R(q) * p_child + translation_m`。四元数全零无效，单位旋转需显式设置 `w=1`。
新类型不替换旧 `sensor/v1` 中的同名类型。

位姿协方差按父系固定轴 `(x,y,z,rotation-X,rotation-Y,rotation-Z)` 排列，速度协方差按子系
`(vx,vy,vz,wx,wy,wz)` 排列，均为行优先 6×6。`covariance_valid=true` 必须携带完整 36 项、
两个通道均有效、矩阵有限对称且半正定；false 时数组为空，不能用全零矩阵表示未知。
有效通道必须携带对应子消息，缺失向量不是有效零向量。

动态变换需要状态时刻和 1–60000 ms 超时；静态变换需显式 `is_static=true`、配置版本及参考会话，
仅在消费者接受的静态配置生命周期内保留。缺失动态消息不能解释为静态或单位变换。
每个 child 仅允许一个已选择的父系和权威来源，不按最后到达者覆盖冲突来源。

完整时间、参考会话和里程计语义见 [navigation/v1](./navigation.md)，权威契约为
[`docs/odometry-contract.md`](https://github.com/openember/openember-msgs/blob/main/docs/odometry-contract.md)。

高层运动控制请使用 [motion/v1](./motion.md) 的 `PlanarVelocity` 与能力约束。示例见 [Turtle Demo](../turtle-demo.md)。
