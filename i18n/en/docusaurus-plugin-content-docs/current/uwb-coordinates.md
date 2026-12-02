---
title: UWB observations and coordinate configuration
---

OpenEmber provides a generic `IUwb`, a read-only ONE1000 V3 UART driver, an HI endpoint and Link observations. The robot carries the anchor; the person carries the UT200-TD tag. Web supports read-only UWB observations and relative positions. Following control, BLE negotiation, device settings and upgrades are not implemented. Vendor examples, pseudo-terminals and physical ONE1000 UART output have been checked; physical axis calibration and sustained operation remain to be validated.

## Architecture

```text
ONE1000 UART → model/protocol driver → IUwb → HI owner → Link UwbObservation
```

The sensor interface has no Link/Protobuf dependency. HI owns the serial port; consumers subscribe through Link. Select driver, protocol and model explicitly. New drivers implement `IUwb` and register a factory, or products inject an implementation into `MakeUwbEndpoint`.

Configuration and firmware updates belong to separate optional capabilities executed by the same owner. Both capabilities are currently false; this version does not promise a vendor settings or upgrade API. Restarted acquisition needs a new clock domain.

## Public coordinates

Use right-handed ROS axes: X forward, Y left, Z up; metres and radians. Azimuth is zero along +X, positive towards +Y, in `[-π,π)`. Elevation is zero in the XY plane and positive up, in `[-π/2,π/2]`; it is not Euler pitch or tag attitude.

```text
p_sensor = [r*cos(e)*cos(a), r*cos(e)*sin(a), r*sin(e)]
p_body = R_sensor_to_body * p_sensor + t_sensor_in_body
```

HI applies configured angle signs/offsets once. Published `metadata.frame_id` remains at the anchor measurement origin. HI does not apply mounting extrinsics or rename the message frame to base_link. Consumers apply the mounting transform separately; translating to the body origin also changes relative range and direction. Renaming a frame without transforming coordinates is invalid.

## Message contract

`openember.msgs.sensor.v1.UwbObservation`:

| Fields | Meaning |
| --- | --- |
| metadata | Sensor/frame/stream identity, sequence, acquisition/receive times and clock domains |
| anchor_id, tag_id | Role-scoped IDs; identical numeric values or zero are legitimate; unknown anchor is empty |
| range_m, azimuth_rad, elevation_rad | Canonical spherical channels |
| range_valid, azimuth_valid, elevation_valid | Independent validity; all default false |
| position_m | Optional position at the same anchor origin and frame |
| position_xy_valid, position_z_valid | Independent XY/Z availability; missing Z does not imply height=0 |
| position_source | UNSPECIFIED / SPHERICAL / DEVICE_CARTESIAN |
| configuration_revision | Angle and mounting configuration revision |

Fields 1–10 are unchanged; position fields are additive 11–14. Older readers may ignore extensions; older observations do not gain position validity. Nanopb anchor/tag/revision strings allow 63 bytes plus NUL; metadata retains its existing bounds. C++ consumers must validate lengths and numbers.

Preserve native XY rather than recomputing it from range/azimuth. Partial spherical data cannot produce a full 3D point. XY without Z cannot generally undergo arbitrary 3D mounting rotation into a body point. Fresh transport does not prove a valid measurement.

### Time

- receive_time_monotonic_ns records the raw sample's entry into the host; clock_domain identifies the producer session. Cached replay must not refresh it.
- sample time and sample_clock_domain are filled only when their meaning is established; otherwise they stay zero/empty. Header UTC is publication/logging time, not acquisition time.
- Track progress by session and stream. Monotonic clocks on different hosts cannot be subtracted directly; consumers still need local arrival timeouts.

## ONE1000 / UT200-TD

Configure ONE1000 as the local model; UT200-TD is the remote tag. UART defaults to 115200 8N1 without flow control. The device must already be bound and ranging through its supported self-start configuration or external BLE negotiation. The driver sends no ranging, binding, configuration or upgrade commands. Host UART settings are restored on stop.

V3 uses 55 AA, LE16 TLV length and BE16 CRC16-XMODEM over TLV content. Buffers and queues are bounded. CRC, TLV boundaries and finite values are checked; reads are cancellable and disconnects are reported without automatic reconnect.

- C5: range/azimuth plus optional pitch. The documented horizontal projection is `distance*sin(pitch)`, so the driver converts `elevation=90°−pitch`. Missing/invalid pitch never becomes zero elevation. C5 index is not assumed to be an anchor ID.
- C8: preserve native XY; no elevation/Z is fabricated. Documented states 0 and −1 are usable; −2, −3 and unknown states are invalid. The example's undocumented state=1 remains invalid and is included in the driver warning.
- 59: running-state notification only, never a target measurement.
- Device send-time milliseconds and C5 index filter duplicates/regression, not acquisition timing. Envelope sequence is not freshness proof. Counter wrap is supported; a device reset/regression requires an explicit owner restart.

## Product configuration

Four product profiles provide `robots/<model>/uwb.yaml`, disabled by default and not automatically added to real launch. HI and the offline calibration helper share this standard devices schema. The helper also accepts legacy `uwb:` files.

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

The driver normalizes wire units and pitch semantics before HI applies `sign*canonical_angle_rad+offset_deg*π/180`. ONE1000 therefore uses elevation_sign=1 and offset=0 by default. Its angles.unit must be degrees; it describes wire input, not an extra conversion of an SI sample.

Mounting uses a unit w/x/y/z quaternion for active sensor-to-body rotation, and the sensor origin in body coordinates in metres. Avoid correcting the same installation angle in both angle offset and mounting. Do not feed an HI-normalized sample through the offline raw-angle conversion again.

## Build and run

Enable product `PRODUCT_BUILD_REAL_UWB` in menuconfig, regenerate configuration and build. It selects the driver and endpoint with sensor, LPIO, Link, messages, YAML and HI dependencies. Use openember-msgs with UWB contract capability 2.

After verifying ranging, the actual serial path and forward/left/up signs, update revision and enable the YAML device. Explicitly run from the product root:

```bash
"$OPENEMBER_REAL_BIN_DIR/openember_hardware_interface" --config robots/P05_C0_HW1D0/uwb.yaml
```

Default topic: `/sensors/uwb/uwb0/observation`. Real samples follow device event rate; publish_rate_hz controls mock generation only. One serial owner at a time. No motion commands are produced.

## Validation and references

Offline tests cover vendor C5/C8/59 fixtures, CRC/TLV/fragment/noise recovery, invalid pitch/state, exclusive UART ownership/settings restoration/cancellation/disconnect, time progress/wrap, UART→HI→Link, legacy field compatibility, Nanopb XY roundtrip and four product coordinate profiles. Physical ONE1000 UART acquisition has also been checked. Axis calibration, binding behavior, firmware differences, and sustained operation still need further validation.

Implementation uses the supplied ONE1000 serial protocol V3.3 (261020), polar-to-XY guide V0.1 (20260114), and cross-checks GeekUWB's one1000-v3 parser and fixtures. Vendor files and GeekUWB sources were neither copied nor modified.

## Read-only Web preview

The Sensors → UWB tab displays range, azimuth/elevation, optional XYZ, target records and an XY diagram. Web receives Link observations and never opens the UART. Each target has independent sequence/session tracking; replay and retired sessions do not refresh expiry. After one second without an update, points disappear and values become “—”. Both themes use the shared palette.

`products/P05W_C0_HW1D0/uwb-preview.launch.yaml` launches only UWB HI, host monitoring and Web. Prepare an enabled device configuration with the actual UART first, then run from the product root:

```bash
source scripts/rk3588-env.sh P05W_C0_HW1D0
export OPENEMBER_REAL_BIN_DIR="$PWD/build/aarch64/P05W_C0_HW1D0/bin"
export OPENEMBER_UWB_CONFIG=/tmp/openember-uwb-preview/device.yaml
"$OPENEMBER_REAL_BIN_DIR/launch_manager" --launch products/P05W_C0_HW1D0/uwb-preview.launch.yaml --pid-file /tmp/openember-uwb-preview.pid
```

Visit `http://<device-IP>:18090/#uwb` and log in with the device account. The example /tmp file is not persistent deployment configuration and must be prepared first. Stop the preview before starting the normal runtime:

```bash
"$OPENEMBER_REAL_BIN_DIR/launch_manager" stop --pid-file /tmp/openember-uwb-preview.pid
```

Web defaults to `/sensors/uwb/uwb0/observation`; override with `--uwb-topic`. HI accepts `--connect` and sends a launch_manager readiness notification. This preview does not start CAN, PMU, gamepad or motor control nodes.
