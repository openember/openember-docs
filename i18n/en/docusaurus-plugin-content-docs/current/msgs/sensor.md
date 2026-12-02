---
sidebar_position: 9
---

# sensor/v1

Package: `openember.msgs.sensor.v1`  
Definition: `proto/openember/msgs/sensor/v1/sensor.proto`

UWB observations use `uwb.proto` in the same package and share metadata from `observation.proto`.

Sensor samples and status. IMU includes a compatible field extension; use `ScalarSample` for generic scalars.

## Messages

| Message | Purpose |
|---------|---------|
| `Vector3` / `Quaternion` | 3D vector and quaternion |
| `ImuSample` | IMU sample (acceleration, angular rate, magnetometer, orientation, and so on) |
| `TemperatureSample` | Temperature sample |
| `ScalarSample` | Generic scalar: `quantity` + `value` + `unit` |
| `GnssFix` | GNSS fix |
| `SensorStatus` | Sensor availability / status |
| `UwbObservation` | Tag-relative-to-anchor range, azimuth, elevation, and independent validity |

## Enums

| Enum | Purpose |
|------|---------|
| `SensorType` | Sensor type |
| `SensorAvailability` | Availability |
| `GnssFixType` | GNSS fix type |

## Contract notes (IMU)

Full rules are in `openember-msgs` `docs/imu-contract.md`. Summary:

- Fields 1–9 stay; fields 10–19 are appended (orientation validity, frames, receive clock domain, and so on) without bumping the package version.
- Numeric zero is not the same as valid; each measurement channel has its own `*_valid` flag.
- `receive_time_monotonic_ns` is the producer receive time; republishing must not refresh it.
- Do not subtract monotonic clocks across hosts; use local timeouts and sequence progress.
- CMake capability `OPENEMBER_IMU_CONTRACT_VERSION=1` means this extension is present.

## Contract notes (UWB)

- SensorType appends `SENSOR_TYPE_UWB=6` without changing existing values.
- Public axes are X forward, Y left, Z up; units are metres and radians, with azimuth positive left and elevation positive up.
- `range_valid`, `azimuth_valid`, and `elevation_valid` are independent. Missing angles must not become zero-valued inputs to a 3D position.
- frame_id identifies the normalized anchor measurement frame. A body-relative position requires mounting rotation and translation, not a frame rename.
- Product YAML separates vendor conventions and mounting extrinsics; update configuration_revision when changing them.
- The generic interface, ONE1000 read-only acquisition, HI/Link publication, and Web observations are implemented. Following control remains unimplemented.

See [UWB observations and coordinate configuration](../uwb-coordinates.md) for fields, time semantics, YAML examples, and current implementation scope. The full contract is in `openember-msgs/docs/uwb-observation-contract.md`.
