---
title: Host monitoring and network management
sidebar_position: 24
---

OpenEmber provides host-resource monitoring and network management as optional shared system services. Products select them through build configuration and launch orchestration. Web, CLI, and whole-machine management consume their messages through Link.

| Module | Responsibility |
| --- | --- |
| host_monitor | Publish read-only host uptime, device time, CPU, memory, and system information |
| network_manager | Publish interface, address, link, and cumulative-traffic snapshots; optionally configure connections asynchronously through NetworkManager D-Bus |
| launch_manager | Manage startup, dependencies, readiness, liveness, and exit |
| alerts | Structured alert events and logging |
| system_manager | Aggregate observations and alerts; manage whole-machine state and responses under product policy |

Host monitoring reuses `openember/services/host_monitor` without depending on Web or real-time motion control. Networking runs as a separate service so scans, reconnects, and permission problems do not affect basic monitoring. The lower-level core remains responsible for communication and runtime fundamentals. Existing `components/netdev` Linux interface helpers may be reused where appropriate. Connections owned by NetworkManager are configured through that backend to avoid competing managers.

## Measurement semantics

- Home-page uptime is operating-system uptime; restarting a service does not reset it.
- Device time and timezone come from the target host, not the browser.
- CPU utilization uses differences between consecutive samples. The first sample or invalid counters produce unknown values; per-core statistics retain actual CPU IDs.
- Used memory is total memory minus MemAvailable; cache is not all counted as used.
- Collection defaults to 1 Hz. Each metric has independent validity; a read failure must not appear as a healthy 0%.

`host/v1/HostResourceSnapshot` is published on `/host/resources`. `host_id`, `boot_id`, and the service instance identify the host, OS boot, and collection-process instance respectively. Receivers use their own monotonic clock to detect arrival expiry and stalled sequences. The Web backend only subscribes, validates, and caches; it does not collect host metrics itself.

The first phase includes host monitoring and the product home page on x86_64 and ARM64. Network observation provides a read-only interface list, with optional Ethernet, Wi-Fi, and hotspot configuration. Changes require authorization, request identity, execution results, and configuration readback, distinguishing temporary application from persistence. Changes to the current management link need timeout rollback to avoid losing remote access.

The implementation design is in the `openember` repository's `docs/design/host-and-network-services.md`.

Network observations publish `/network/state` (`network/v1/NetworkStateSnapshot`). The Linux backend uses bounded rtnetlink queries as an ordinary user, without nmcli or changing interfaces and connections. Wireless interfaces are additionally classified through sysfs. Administrative enable, carrier, operational state, and addresses are separate facts; UP does not imply Internet access. Interface and address collection have separate validity, distinguishing failed collection, expired data, and an unassigned address.

With Web enabled, the quadruped product builds and launches `network_manager`; its network page obtains target-host data through Link. For an existing build, run `ember genconfig --product <model>` to resolve dependencies again, then `ember update` and build. The service does not participate in motion permission. Network configuration, Wi-Fi, and hotspot operations use Web login and system permissions, with asynchronous results and management-link rollback.

See [Network management and observation](./network-monitor.md) for the implemented capabilities. Host and network services deploy independently; the host identifier scopes the displayed data.

The lightweight change-confirmation timer lives in OpenEmber core as `openember::ConfirmedChange`. Modules supply confirmation and recovery actions; it has no thread or permission policy of its own. Networking reuses it with a NetworkManager checkpoint, which provides timeout recovery even if the process exits. This does not introduce another control lease or device-maintenance state.
