
---

 
# Wazuh Deployment Plan

## Purpose and Status

This document expands the original Wazuh monitoring plan for **ant-homelab**. The intended goal is centralized security event collection across physical laptops and preserved Windows virtual machines.

## Components

| Component | Planned responsibility | Status |
| --- | --- | --- |
| Wazuh Manager | Receive and analyze endpoint events | Planned |
| Wazuh Indexer | Store and support searching security data | Planned |
| Wazuh Dashboard | Review alerts and endpoint status | Planned |
| Wazuh Agents | Collect supported endpoint security telemetry | Coverage and compatibility to verify |

## Deployment: Future Tower

The original plan proposed:

- **Operating system:** Debian or Rocky Linux
- **Service management:** systemd
- **Reverse proxy:** Optional

## Endpoint and VM Coverage

| System | Operating systems or workloads | Proposed agent coverage |
| --- | --- | --- |
| HP 15-ay041wm | Windows 7, Windows 8.1, Windows 10 LTSC, Windows 11 LTSC, Debian 13 | Review OS-specific support before deployment |
| HP 15-fd1095cl | Windows 11 and Debian | Pilot candidate |
| Windows 7 VM | Disk2VHD copy of older HP | Compatibility assessment required |
| Windows 8.1 VM | Disk2VHD copy of older HP | Compatibility assessment required |
| Windows 10 VM | Disk2VHD copy of older HP | Proposed after testing |
| HP Laptop 14-dq0xxx | Windows 11 IoT Enterprise LTSC 2024 | Proposed |
| Future tower | Debian or Rocky Linux | Proposed host monitoring |

### Verified Lab Progress

The Windows 7, Windows 8.1, and Windows 10 VMs on the newer HP have all **booted, connected to the home network, communicated with the older HP, and transferred files**. The HP Laptop 14-dq0xxx also communicates with other PCs and transfers files.

These are verified **network and virtualization outcomes**, not evidence that Wazuh agents have been installed or are sending events.

### Legacy Windows Considerations

Windows 7 and Windows 8.1 are legacy systems. Confirm compatibility with the selected Wazuh agent release and security implications before installation. If supported collection is unavailable, document an alternative monitoring approach rather than assuming agent coverage.

## Proposed Logs and Event Sources

- **Windows:** Windows Event Logs and Sysmon events where Sysmon is intentionally installed and configured.
- **Linux:** journald and selected system/service logs.
- **Network security:** Firewall events where collection is configured.
- **VPN:** WireGuard logs only if a WireGuard service is deployed and appropriate logging is enabled.


## Related Documentation

- [Grafana Dashboard Plan](grafana-dashboard-plan.md)
- [Prometheus Metrics Plan](prometheus-metrics-plan.md)
- [Log Retention Plan](log-rentention-plan.md)
- [Architecture Overview](../../architecture/overview.md)
- [Hardening](../../hardening/)
- [Virtualization](../../virtualization/)

## Status Summary

- **Original Wazuh design:** Preserved.
- **Temporary Debian Wazuh server:** Historically documented; current status unverified.
- **Future tower deployment:** Planned.
- **Agents on all endpoints:** Goal, not verified coverage.
- **Three migrated Windows VMs:** Boot and network/file-transfer validation confirmed; Wazuh monitoring not yet verified.
