# Prometheus Metrics Plan

## Purpose

Plan system and virtual-machine monitoring for **ant-homelab** using Prometheus metrics and the proposed Grafana dashboards. This document describes intended monitoring coverage, **not a verified Prometheus deployment**.

## Metrics

| Category | Proposed measurements | Purpose |
| --- | --- | --- |
| CPU | Utilization, load, and saturation indicators | Identify overloaded hosts and guests |
| RAM | Used/available memory and pressure | Detect memory constraints |
| Disk | Capacity, free space, I/O activity, and available health indicators | Protect storage and detect bottlenecks |
| Network | Interface traffic, errors, and availability | Monitor physical endpoints and VM connectivity |
| VM performance | Guest resource usage, uptime, and host capacity | Track migrated and future virtual machines |

## Systems to Monitor

| System | Environment | Current evidence | Monitoring status |
| --- | --- | --- | --- |
| HP 15-ay041wm | Windows 7, 8.1, 10 LTSC, 11 LTSC, Debian 13 | Multiboot system; aging HDD requires preservation priority | Planned |
| HP 15-fd1095cl | Windows 11, Debian | Hosts three Disk2VHD-derived Windows VMs | Planned |
| Windows 7 VM | Virtualized copy from older HP | Boot, LAN communication, and file transfer verified | Planned |
| Windows 8.1 VM | Virtualized copy from older HP | Boot, LAN communication, and file transfer verified | Planned |
| Windows 10 VM | Virtualized copy from older HP | Boot, LAN communication, and file transfer verified | Planned |
| HP Laptop 14-dq0xxx | Windows 11 IoT Enterprise LTSC 2024, Kingston TY2964 storage | Home-network communication and file transfers verified | Planned |
| Future tower | Proxmox or Debian considered | Future infrastructure | Planned |


## Exporters

### node_exporter

**Proposed use:** Linux host metrics, including Debian systems and a future Linux-based tower.

- CPU and memory
- Filesystem capacity
- Disk and network activity
- Host availability

### windows_exporter

**Proposed use:** Windows host and guest metrics where the exporter is compatible and supportable.

- CPU and memory
- Disk and network counters
- Windows service and system indicators as appropriate

**Legacy OS caution:** Windows 7 and Windows 8.1 compatibility must be checked before selecting an exporter version. Do not assume the latest exporter supports these older guests.

### WireGuard Exporter

**Proposed use:** VPN session and interface metrics if a WireGuard server is deployed.

- Tunnel/peer availability where measurable
- Handshake age
- Transferred traffic

**Status:** Dependent on future WireGuard deployment.

## Proposed Monitoring Architecture

```mermaid
flowchart TD
    Linux["Debian / future Linux hosts"] --> NE["node_exporter - planned"]
    Windows["Supported Windows hosts and VMs"] --> WE["windows_exporter - planned"]
    VPN["Future WireGuard server"] --> WGE["WireGuard exporter - planned"]
    NE --> PROM["Prometheus - planned"]
    WE --> PROM
    WGE --> PROM
    PROM --> GRAF["Grafana dashboards - planned"]
```

This is a **target-state diagram**, not a representation of currently deployed services.

## Related Documentation

- [Grafana Dashboard Plan](grafana-dashboard-plan.md)
- [Log Retention Plan](log-rentention-plan.md)
- [Architecture Overview](../../architecture/overview.md)
- [Virtualization](../../virtualization/)
- [Networking](../../networking/)

## Status

**Planning updated:** The original five metric categories and three exporter types are retained. No exporter, Prometheus server, or Grafana deployment is marked verified without a successful test.
