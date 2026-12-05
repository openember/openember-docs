---
sidebar_position: 13
---

# geometry/v1

Package: `openember.msgs.geometry.v1`  
Definition: `proto/openember/msgs/geometry/v1/geometry.proto`

Shared 2D/3D geometry, covariance, and individual frame transforms. This package does not implement a transform-tree cache or query service.

## Messages

| Message | Purpose |
|---------|---------|
| `Pose2D` | Planar pose (x, y, yaw) |
| `Twist2D` | Existing planar demo velocity command (linear_x, angular_z) |
| `Vector3`, `Quaternion` | 3D vector and unit quaternion with named w/x/y/z fields |
| `Pose3D`, `Twist3D` | 3D position/orientation and linear/angular velocity |
| `PoseWithCovariance`, `TwistWithCovariance` | Per-channel validity and optional complete 6×6 covariance |
| `FrameSampleMetadata` | Source, reference session, parent/child frames, original state sequence/time, and expiry |
| `Transform3D`, `TransformStamped` | Rigid transform and one dynamic/static frame edge |

## 3D conventions

Use SI units and right-handed frames, with body X forward, Y left, Z up. Metadata explicitly identifies parent and child frames:
`p_parent = R(q) * p_child + translation_m`. An all-zero quaternion is invalid; identity requires an explicit `w=1`.
The new types do not replace the existing namesakes in `sensor/v1`.

Pose covariance uses fixed parent axes `(x,y,z,rotation-X,rotation-Y,rotation-Z)`; twist covariance uses child axes
`(vx,vy,vz,wx,wy,wz)`. Both are row-major 6×6. `covariance_valid=true` requires all 36 entries, both channels valid,
and a finite, symmetric, positive semidefinite matrix. False requires an empty array. An all-zero matrix must not mean unknown.
Valid channels require their corresponding submessages; a missing vector is not a valid zero vector.

Dynamic transforms require a state instant and a 1–60000 ms timeout. Static transforms require explicit `is_static=true`,
a configuration revision, and a reference session; retain them only within an explicitly accepted static-configuration lifecycle.
Missing dynamic data must not become static or identity. Each child has one selected parent and authority;
conflicts must not be resolved by last arrival.

See [navigation/v1](./navigation.md) for time, reference-session, and odometry semantics. The authoritative contract is
[`docs/odometry-contract.md`](https://github.com/openember/openember-msgs/blob/main/docs/odometry-contract.md).

For high-level motion control, use [motion/v1](./motion.md) `PlanarVelocity` and capability limits. See also [Turtle Demo](../turtle-demo.md).
