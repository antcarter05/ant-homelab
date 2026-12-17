# Grafana Dashboard Plan

## Purpose

Plan a centralized monitoring view for **ant-homelab**, covering physical laptops, preserved Windows virtual machines, network health, and future security services. This is a **design document**, not evidence of an operational Grafana deployment.

## Current Environment

| Endpoint / workload | Known role | Monitoring status |
| --- | --- | --- |
| HP 15-ay041wm | Legacy HDD multiboot laptop: Windows 7, 8.1, 10 LTSC, 11 LTSC, Debian 13 | Exporters and dashboards not verified |
| HP 15-fd1095cl | Windows 11 and Debian; hosts migrated Windows 7, 8.1, 10 VMs | VM boot, connectivity, and file transfers verified; monitoring not verified |
| HP Laptop 14-dq0xxx | Intel N4100, Kingston TY2964 storage, Windows 11 IoT LTSC 2024 | LAN communication and file sharing verified; monitoring not verified |
| Debian services | Previously documented backend and security experimentation | Current service status to verify |
| Future tower | Proposed host for virtualization and monitoring | Planned |

## Proposed Dashboards

### 1. System Overview

**Goal:** A quick health summary of the physical devices and monitored guests.

- Host availability and uptime
- CPU usage and memory pressure
- Disk capacity and storage health where available
- Network connectivity and recent alerts
- Separate legacy OS and current OS views

**Priority:** High. The older HP's HDD makes storage and uptime visibility particularly useful.

### 2. Network Traffic

**Goal:** Understand connections among physical devices, virtual machines, and network services.

- Per-host network throughput
- Interface traffic and error trends
- Availability of monitored network endpoints
- VM-to-LAN connectivity indicators when appropriate telemetry exists

**Known milestone:** Windows 7, 8.1, and 10 VMs on the HP 15-fd1095cl successfully connected to the home network and exchanged files with the older HP. The HP Laptop 14-dq0xxx also communicates and transfers files with other PCs.

**Status:** Connectivity verified; dashboard and metrics collection planned.

### 3. WireGuard Sessions

**Goal:** Observe future remote-access VPN health without exposing session secrets.

- Peer connectivity state, where available
- Latest handshake age
- Traffic totals and tunnel availability
- Service health and alerts

**Status:** Planned. The original architecture described WireGuard as a future deployment, not a confirmed running server.

### 4. Wazuh Alerts

**Goal:** Summarize security-relevant events after the logging pipeline is established.

- Alert volume by severity and endpoint
- Agent availability
- Repeated authentication or configuration alerts
- Trends to review for investigation

**Status:** Planned dashboard. 
### 5. Virtual Machine Performance

**Goal:** Track the preserved Windows environments and any future tower-hosted guests.

- Guest CPU and memory usage, where collectible
- Virtual disk usage and latency
- VM uptime and performance trends
- Host resource pressure and storage capacity
- Snapshot/backup health only if suitable metrics are available

**Verified milestone:** Windows 7, Windows 8.1, and Windows 10 images migrated using Disk2VHD have all booted successfully and communicated/transferred files over the home network.

**Status:** VM operation verified; Dashboard/exporter implementation not verified.

## Proposed Implementation Phases

1. **Inventory:** Confirm which machines, OS builds, VM hypervisors, and services are currently active.
2. **Metrics strategy:** Identify supported telemetry sources and decide where to run a monitoring collector. Prometheus/Grafana were included in the future tower plan; deployment location is still open.
3. **Pilot:** Start with a small number of modern systems and verify that metrics remain accurate.
4. **Virtualization:** Add the migrated VM guests, noting that older OSes may need special handling or may lack supported collection agents.
5. **Network and security:** Add network, WireGuard, and Wazuh views only after the underlying services and data sources are functioning.
6. **Review:** Test dashboards, alert noise, retention, and recovery; record successful checks.

## Security and Privacy

- Do not publish Grafana credentials, tokens, internal IP addresses, hostnames that disclose private infrastructure, or unredacted log samples.
- Keep private dashboard URLs, exact data-source configurations, and sensitive alert details in OneNote.
- Store passwords, API tokens, and private keys in an encrypted password manager.
- Apply least-privilege access to dashboards and data sources.
- Review retention and storage usage before collecting high-volume telemetry.

## Acceptance Criteria

A dashboard is marked **deployed** only after:

- Its data source is connected and provides current readings.
- Panels display meaningful values for the expected hosts.
- Appropriate access restrictions are configured.
- At least one test validates the displayed metrics or alerts.
- Operational documentation is updated privately; public status is recorded without secrets.

## Related Documentation

- [Monitoring documentation](README.md)
- [Virtualization](../../virtualization/)
- [Networking](../../networking/)
- [Architecture Overview](../../architecture/overview.md)
- [Upgrade Roadmap](../../upgrade-roadmap/)

## Status Summary

| Area | Status |
| --- | --- |
| Grafana dashboard design | Updated plan |
| Physical endpoint dashboards | Planned |
| Network dashboard | Planned |
| WireGuard dashboard | Planned, dependent on VPN deployment |
| Wazuh dashboard | Planned, dependent on confirmed data source |
| VM dashboard | Planned; three target Windows VMs boot/network verified |

