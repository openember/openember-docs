---
sidebar_position: 13.5
---

# navigation/v1

Package: `openember.msgs.navigation.v1`

Definition: `proto/openember/msgs/navigation/v1/odometry.proto`

This package defines a shared `Odometry` message. It does not implement an estimator, fusion filter, navigation task, or motion-control service.
The 3D types are defined in [geometry/v1](./geometry.md).

## Odometry

| Field | Meaning |
| --- | --- |
| `metadata` | `FrameSampleMetadata`: source, reference session, parent/child frames, state instant, and timeout |
| `pose` | Child origin and orientation estimated in the parent frame, per-channel validity, and optional covariance |
| `twist` | Linear/angular velocity at the child origin, expressed in child axes, validity, and optional covariance |
| `status` | Unspecified, initializing, tracking, degraded, predicting, or lost |
| `configuration_revision` | Estimator configuration revision; semantic changes also require a new reference session |

The default `ODOMETRY_STATUS_UNSPECIFIED` is unknown, not healthy tracking. INITIALIZING/LOST must not mark historical
values as current valid channels. TRACKING/DEGRADED/PREDICTING do not supply missing channels either.
PREDICTING means state propagation without a new measurement correction; it is neither fresh physical sensing nor a motion permit.
Each valid flag covers a complete 3D channel. Do not hide unknown axes behind zeros.

## Time and continuity

The `header` describes publication; `metadata.sequence` and `sample_time_*` describe the original state.
Dynamic messages require at least one known state instant. A nonzero monotonic time requires `sample_clock_domain`;
UTC zero means unknown. Monotonic zero also means unknown and cannot represent a valid simulation time zero.
Republication retains the original sequence, state instant, and content. Refreshing a header must not make an old estimate fresh.

`source_id` identifies a stable source. `reference_session` identifies continuity of its reference.
Publisher restarts, estimator resets, changes of origin/frame meaning, and time rewinds require a new session.
Consumers clear that source's history instead of joining trajectories across sessions.
Within a session the original sequence starts at 1 and increases; known state instants also advance.
Duplicates and out-of-order samples do not refresh progress timers.

Consumers independently check arrival and state-progress timeouts using their local monotonic clock.
Dynamic `stale_after_ms` is 1–60000. Do not subtract a remote monotonic time from a local one.
Progress alone does not prove absence of an overall delay or freshness of physical estimator inputs.
Absolute age needs a reliable clock mapping; input health needs separate estimator diagnostics.

## Sources and integration

Suggested topics, with no runtime endpoints registered yet:

```text
/odometry/<source_id>/state       navigation.v1.Odometry
/frames/<source_id>/transform    geometry.v1.TransformStamped
```

Wheel, leg, visual, and fused estimates keep separate sources. Product configuration explicitly selects a source.
The suggested frame chain is `map -> odom -> base_link`: odom is locally continuous and may drift;
global map corrections are expressed through map→odom.
A transform derived from Odometry retains its source, session, state sequence, and instant.
This contract does not implement time queries, interpolation, cycle detection, or authority selection for a transform tree.

With message bindings enabled and a LOCAL protocol checkout containing this extension, OpenEmber's `openember::msgs_cpp`
provides the generated type directly:

```cpp
#include "openember/msgs/navigation/v1/odometry.pb.h"
```

EmberLite can generate C from the same proto and Nanopb options. Covariance arrays hold at most 36 entries;
source/frame strings have 64-byte capacity and reference-session/clock-domain/configuration strings have 128-byte capacity,
including the terminating NUL. C++ senders must respect receiver capacities too.
Decoding does not automatically validate norms, covariance, timeouts, or source authorization.

## ROS 2 mapping and verification

Parent-frame pose, child-frame twist, and covariance order follow ROS 2
[nav_msgs/Odometry](https://github.com/ros2/common_interfaces/blob/rolling/nav_msgs/msg/Odometry.msg).
Frame conventions follow [REP-103](https://github.com/ros-infrastructure/rep/blob/master/rep-0103.rst) and
[REP-105](https://github.com/ros-infrastructure/rep/blob/master/rep-0105.rst).
This is Protobuf, with no ROS 2 dependency or ROS wire compatibility. A future bridge must explicitly handle clocks,
reference sessions, and missing channels, and must not export unknown covariance as perfect zero uncertainty.

The full rules and verification commands are in
[`openember-msgs/docs/odometry-contract.md`](https://github.com/openember/openember-msgs/blob/main/docs/odometry-contract.md).
Protocol tests cover legacy 2D wire compatibility, empty messages, state/publication time, static transforms,
C++/Nanopb interoperability, and bounded decoder rejection. They do not verify a real estimator or its accuracy.

## Quadruped product integration

`openember-quadruped` provides an optional first foot/wheel estimator library and `quadruped_odometry_service`,
enabled with `PRODUCT_BUILD_ODOMETRY`. It consumes existing actuator/v2 logical joint feedback and installed-frame IMU data,
publishes `/odometry/leg/state`, and can publish `/frames/leg/transform`. Foot contact, slip, and input quality stay in product messages.

This is a flat-ground observation module with unknown output covariance. Live input uses same-host receive times as an explicit
sampling approximation. It does not acquire motor authority and is absent from the default real-motion launch topology.
Automated tests do not constitute physical accuracy acceptance. See `docs/leg-odometry-runtime.md` in the product repository
for build, configuration, replay, the node fragment, and remaining limitations.
