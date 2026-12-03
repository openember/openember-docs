---
title: Network management and observation
sidebar_position: 25
---

The optional core `network_manager` service provides Linux interfaces, IPv4/IPv6 addresses, link state, MAC, MTU, and 64-bit cumulative traffic. The product Web page groups Ethernet, Wi-Fi, and other interfaces using Link messages on `/network/state`; the frontend does not access devices or execute commands directly.

The default is read-only, requires no root, and changes no interfaces. Add `--manage` to integrate existing NetworkManager configuration over D-Bus; building this backend requires libglib2.0-dev. Enable `OPENEMBER_SERVICE_NETWORK_MANAGER` and include it in the product launch configuration. The quadruped Web option selects and builds this service automatically. Arguments include `--robot`, `--connect`, `--host-id`, and `--period-ms` (default 1000, range 100–10000).

Administrative enable, carrier, operational state, and addresses are displayed separately without inferring Internet reachability. The optional management backend adds SSID, connection profiles, hotspot roles, and autoconnect state; metadata expiry is checked separately. Failed collection displays unknown; offline or expired streams hide current values, and recovery or service restart uses a new snapshot. Each interface list replaces the full previous list, allowing hot-plugging. Cumulative traffic may reset when an interface is recreated or the OS reboots.

When multiple hosts share a robot namespace, Web selects its target with `--host-id`; host and network observations must use the same identity. Without an explicit selection, Web pins the first valid host until Web restarts. Observation-source checks do not replace authentication for control requests.

Configuration runs asynchronously through local Link `/network/rpc`, supporting Ethernet IPv4 DHCP/static configuration, Wi-Fi scan/connect, saved-profile autoconnect, and hotspots. Interfaces and connections are discovered rather than hardcoded as wlan0/wlan1. The frontend reuses PAM login and same-origin checks; the backend relies on the service account's NetworkManager permissions. Deployment-rule examples are in the core service's config directory.

Before modifying the active management interface, the backend creates a 90-second NetworkManager checkpoint. After success it waits 40 seconds for confirmation, then restores if unconfirmed. Logging in again with the same account allows confirmation to continue. The lightweight timer is the core's generic `ConfirmedChange`; actual network restoration remains a backend responsibility. Normal exit restores proactively; abnormal exit relies on NetworkManager's timeout. Requests with unknown outcomes are not automatically retried; the page asks the operator to verify current state.

Validation covers x86_64 and ARM64 builds, private D-Bus network/hotspot configuration, and real Link/HTTP confirmation, timeout restoration, and failure results. Deployment must also verify Wi-Fi switching, hotspot start/stop, and management-link recovery on the target device; automated tests do not replace acceptance in the target network environment.
