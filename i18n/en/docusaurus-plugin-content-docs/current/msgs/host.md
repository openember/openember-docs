---
sidebar_position: 14
---

# host/v1

Package: `openember.msgs.host.v1`  
Definition: `proto/openember/msgs/host/v1/host.proto`

Host resource observation snapshots for monitoring and diagnostics.

## Messages

| Message | Purpose |
|---------|---------|
| `CpuStats` | CPU utilization and related stats |
| `MemoryStats` | Memory statistics |
| `DiskUsage` | Disk usage |
| `HostResourceSnapshot` | Aggregated snapshot (including load) |

In OpenEmber, `services/host_monitor` publishes to logical topic `/host/resources` (Link / robot namespace adds the real prefix).

The snapshot includes host identity, OS boot identity, service instance, source monotonic sample time, online state, stale_after_ms, and validity for individual metrics. New pages show unknown when older messages lack validity fields. CPU core_ids correspond one-to-one with core_usage_ratio/core_usage_valid and preserve actual CPU numbering. Device time and timezone come from the target host; OS uptime is distinct from service runtime.

The first CPU sample, stalled counters, or a topology change do not display as 0%. Used memory is MemTotal minus MemAvailable, with fallback estimates explicitly identified. Receivers check arrival age and sequence progress using their local monotonic clock. Resource messages are observations and do not grant device-control permission. See [Host monitoring and network management](../host-and-network-services.md).
