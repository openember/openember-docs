---
title: UWB observations and coordinate configuration
---

UWB range, azimuth, and elevation describe a target relative to a measuring device. OpenEmber defines a public observation contract; the product adapts vendor angles and mounting extrinsics. Current support includes message definitions, YAML validation, and offline coordinate conversion. Real acquisition, a Link publisher, a Web UWB page, and following control are not implemented yet.

## Roles and frames

In `openember-quadruped`, the robot carries the **anchor** and the person being followed carries the **tag**. Measurements locate the tag relative to the anchor origin; the angles describe the line of sight, not the tag's attitude.

Public conventions follow the right-handed axes and SI units of [ROS REP-103](https://github.com/ros-infrastructure/rep/blob/master/rep-0103.rst):

| Quantity | Convention |
| --- | --- |
| X / Y / Z | Forward / left / up |
| Range | Metres |
| `azimuth_rad` | Zero along +X, positive towards +Y, normalized to `[-π, π)` |
| `elevation_rad` | Zero in the XY plane, positive towards +Z, within `[-π/2, π/2]` |

Elevation is a spherical-coordinate angle, not Euler pitch about Y. These are public conventions, not an assumption that all vendors use the same native axes.

For range `r`, azimuth `a`, and elevation `e`:

```text
x = r * cos(e) * cos(a)
y = r * cos(e) * sin(a)
z = r * sin(e)
```

## Public message

`openember.msgs.sensor.v1.UwbObservation` is defined in `openember-msgs/proto/openember/msgs/sensor/v1/uwb.proto`. SensorType appends `SENSOR_TYPE_UWB=6` without changing existing values.

| Number | Field | Type | Meaning |
| --- | --- | --- | --- |
| 1 | `metadata` | `ObservationMetadata` | Device, stream, frame, sequence, acquisition/receive times |
| 2 | `anchor_id` | string | Anchor identifier |
| 3 | `tag_id` | string | Tag identifier |
| 4 | `range_m` | double | Finite, nonnegative range |
| 5 | `azimuth_rad` | double | Normalized azimuth |
| 6 | `elevation_rad` | double | Normalized elevation |
| 7–9 | `range_valid` / `azimuth_valid` / `elevation_valid` | bool | Independent channel validity |
| 10 | `configuration_revision` | string | Revision of angle-convention and mounting configuration |

metadata.sensor_id identifies the local device, stream_id stably distinguishes tags, and frame_id identifies the normalized anchor measurement frame. Role identifiers may belong to different address spaces; identical values do not automatically indicate an error.

All valid flags default to false. Range-only observations are allowed, but missing angles must not become zero-valued inputs to a 3D position. A complete position requires all three channels to be valid with legal values.

### Time and native data

- sample_time_monotonic_ns and sample_clock_domain identify original acquisition time and its clock domain. Optional acquisition UTC uses sample_time_unix_ns; zero means unknown.
- receive_time_monotonic_ns and clock_domain identify original host receive time and the producer session. Republishing or replay must not refresh that time.
- header.timestamp_unix_ns retains publication/log-correlation semantics, not acquisition time. Header and observation sequence values must agree.
- Track sequence progress per producer session and stream. Do not subtract monotonic clocks from different hosts; use consumer-local timeout detection.

A vendor JSON elapsed_ms is not acquisition time or latency until its origin and clock are defined. device_sequence and batch_sequence retain separate meanings and must not be mixed into the public sequence counter. Vendor status bits, protocol versions, and position_source belong in driver diagnostics; unknown status bits do not prove validity.

Nanopb bounds anchor_id, tag_id, and configuration_revision to max_size=64, including the trailing NUL. Existing metadata limits apply. C++ Protobuf does not automatically enforce string or numeric constraints.

## Product YAML

The P05, P05W, P30, and P30W profiles provide `openember-quadruped/robots/<model>/uwb.yaml`. It is separate from device.yaml because the current HI has no UWB endpoint; a future owner must load it explicitly.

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

### Step 1: Adapt vendor angles

```text
angle_rad = sign * input * unit_scale + offset_deg * π / 180
```

The unit is degrees or radians. Signs must be +1 or -1 and apply before offsets. Offsets always use degrees; public output always uses radians. Omitting angles defaults to degree input, positive left/up, and zero offsets.

| Native convention | Configuration |
| --- | --- |
| Azimuth positive right | `azimuth_sign: -1` |
| Different azimuth zero | Set `azimuth_offset_deg` |
| Elevation positive down | `elevation_sign: -1` |
| Polar angle from zenith | `elevation_sign: -1`, `elevation_offset_deg: 90` |

### Step 2: Apply mounting extrinsics

```text
p_body = R(rotation_sensor_to_body_wxyz) * p_sensor
         + translation_sensor_in_body_m
```

The quaternion uses w/x/y/z order and actively rotates sensor coordinates into body coordinates. Translation is the sensor origin expressed in the body frame, in metres. A sensor rotated 90° left about +Z relative to the body uses `[0.7071067811865476, 0, 0, 0.7071067811865476]`.

Vendor conventions belong in angles; physical installation belongs in mounting. Do not correct the same physical rotation with both an azimuth offset and mounting rotation. Front/back module diagrams show the same physical directions from opposite sides, not a reason to change signs based on viewing side.

**The anchor origin is not the body origin.** Translation can change body-relative range and direction. Changing frame_id to base_link without transforming the data is incorrect. Public UwbObservation retains the normalized anchor observation; following consumers use the transformed body position.

## Implementation and verification

packages/quadruped_uwb provides strict YAML loading, robot identity checks, angle normalization, spherical-coordinate conversion, and mounting transforms. It rejects unknown fields, duplicate keys, nonfinite parameters, incorrect array lengths, nonunit quaternions, and identical sensor/body frame identifiers. ProjectMeasurement returns normalized observations, sensor positions, and body positions with validity flags.

enabled=false is the default for future acquisition. Offline calculations still work; setting it to true currently starts no device. The YAML is not part of real-hardware launch. Serial/JSON parsing, Link UWB publishing, a Web UWB tab, and following control remain future work.

Local verification on 2026-11-30:

- C++ / Nanopb protocol regression: 7/7 passed, including partial validity and wire round trips.
- Product quadruped_uwb_coordinates: 1/1 passed, covering four profiles, cardinal directions, angle wrapping, units/signs/offsets, rotation/translation, missing channels, and invalid data.

These checks do not qualify a real UWB driver or following behavior. Authoritative sources remain openember-msgs uwb.proto and docs/uwb-observation-contract.md, plus openember-quadruped/docs/uwb-coordinates.md for product implementation details.
