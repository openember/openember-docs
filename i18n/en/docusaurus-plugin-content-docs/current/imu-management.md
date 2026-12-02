---
title: IMU acquisition and device management
---

OpenEmber separates IMU acquisition, configuration, and calibration. `IImu` provides samples and lifecycle, `IImuConfiguration` declares supported parameters and RAM/Flash capabilities, and `IImuCalibration` provides specific calibration operations. Products assemble drivers through the standard Hardware Interface IMU endpoint rather than rebuilding the messaging layer for each model.

## One device owner

With `OPENEMBER_COMPONENT_IMU_LINK` enabled, `openember::imu_link` wraps the single driver instance in `ManagedImu` for the existing `MakeImuEndpoint`. Acquisition, parameter queries, writes, reconnects, and baud-rate probing all run on the same acquisition thread. Web and other clients submit messages instead of opening the serial port. HI continues to own lifecycle and sample publication. The protocol is `sensor/v1/imu.proto` in `openember-msgs`; the service endpoint is `/sensors/imu/<sensor_id>/rpc` within the robot's Link namespace.

Configuration is optional. Frequency, baud rate, output fields, calibration, and persistence follow advertised capabilities; unsupported operations must be rejected. Product YAML still owns device connection and mounting parameters. Changing device runtime settings does not automatically update deployment files.

## Use and maintenance are exclusive

Authenticated roles are `observe`, `use`, and `maintenance`, each with its own key. A use lease reserves the IMU for consumers such as motion control, preventing configuration or reconnect while held. A maintenance lease prevents new consumers from acquiring use. Products supply a bounded `maintenance_check` callback for prerequisites, such as continuously fresh confirmation that motors are physically disabled. Missing or invalid confirmation returns a rejection reason. Products must ensure that every action owner obtains an IMU use lease before requesting motor permission.

Use leases last 2 seconds and require renewal. Maintenance leases last 30 seconds; an executing command retains device exclusivity until it finishes. Network requests carry the service session, a unique request ID, and a server-monotonic deadline no more than 3 seconds away. The service caches recent results: the same ID and identical request returns the original result; conflicting content is rejected. If a response is lost, query the original request result rather than automatically resending a device command.

The current transport accepts only local loopback Link locators. AES-256-GCM binds requests and responses to the robot, endpoint, direction, and source identity. Credential files must belong to the current user and deny group/other access; 0600 is recommended. Creation does not overwrite existing files. Logs record source, operation, request ID, and result, never keys.

## Observation times and coordinate frames

Management state includes raw samples, mounting-transformed samples, the owner session, and host clock identity. Motion consumers can establish a binding from an authenticated snapshot, but must preserve original receive times, sequences, and acquisition clock domains while checking freshness and host-clock consistency. Public telemetry arrival time does not prove acquisition time, and receiving a topic alone cannot authorize real motor control.

On device read failure, the owner keeps the management interface available for an explicit reconnect. It does not replay old samples or mark them fresh again. Observations during maintenance are not usable control input. Product policy may record events or stop, but must not hide expiry by changing timestamps.

## RAM, Flash, and operation results

Each write explicitly selects RAM or Flash. RAM applies temporarily; Flash requests device persistence. Per-field results include `applied`, `rejected`, `unconfirmed`, and device explanations. ACK or current-value readback proves acceptance or the current running value, not power-cycle persistence. UI must display application results separately from persistence evidence. An `unconfirmed` calibration or one with only an ACK must not appear completed.

Baud-rate probing changes only the host connection settings and performs queries, then restores the deployment baud rate. Reconnect also uses that baud rate. Device-specific drivers handle rate switching, verification, and failure confirmation for baud-rate writes over the exclusive connection. The generic layer does not guess protocols, update YAML automatically, or overwrite unknown execution outcomes through retries.

Static zeroing, magnetic calibration, and other operations advertise their own capabilities and conditions. A generic success result must not hide differing device behavior. When a device reports only acceptance, preserve that state; completion requires protocol-defined evidence.
