# Homelab Architecture Overview

## Physical Devices

### HP 15-ay041wm: Older Multiboot HDD Laptop

- Windows 7
- Windows 8.1
- Windows 10 IoT Enterprise LTSC 2021
- Windows 11 IoT Enterprise LTSC 2024 (HDD installation)
- Debian 13 (Trixie)
- Multiboot via GRUB2


### HP 15-fd1095cl: Newer Laptop and VM Host

- Windows 11 installed (exact edition to record in endpoint inventory)
- Debian installed (release to verify)
- Successfully booted, network-connected virtual machines preserving the older HP's Windows 7, Windows 8.1, and Windows 10 installations


### HP Laptop 14-dq0xxx: Intel N4100 Endpoint

- Windows 11 IoT Enterprise LTSC 2024
- Kingston TY2964 storage, identified as SSD by the system; interface/form factor not independently verified
- Single-boot UEFI
- Confirmed home-network communication and file transfers with other PCs

## Network Architecture


### Planned Network

| Component | Original plan | Status in this update |
| --- | --- | --- |
| Router | TP-Link ER605 | Planned |
| VLAN 10 | Admin | Planned |
| VLAN 20 | Trusted Devices | Planned |
| VLAN 30 | IoT | Planned |
| VLAN 40 | Guest | Planned |
| VLAN 50 | Servers | Planned |
| VLAN 60 | VPN | Planned |
| WireGuard server | Debian Trixie or future tower | Planned |
| DNS filtering | Router/network-level filtering | Planned |
| IoT isolation | Segmentation policy | Planned |

See [Networking](../networking/) for diagrams, details, and verified changes.

## Virtualization Architecture

- pfSense VM (Debian 13 Trixie)
- Temporary Wazuh server (Debian 13 Trixie)
- Tiny AI models (Debian 13 Trixie)
- Kali VM (Windows 10 IoT LTSC 2021)

### Confirmed Migration Progress

| Guest | Source | Destination | Boot | LAN communication and file transfer |
| --- | --- | --- | --- | --- |
| Windows 7 | HP 15-ay041wm | HP 15-fd1095cl | Verified | Verified |
| Windows 8.1 | HP 15-ay041wm | HP 15-fd1095cl | Verified | Verified |
| Windows 10 LTSC | HP 15-ay041wm | HP 15-fd1095cl | Verified | Verified |

These guests were preserved using **Disk2VHD**.

### Future Tower-Based Environment

This includes:

- Wazuh server
- Prometheus and Grafana
- Windows Server and Debian server workloads
- Dedicated pfSense
- Docker containers
- AI inference node
- Proxmox or Debian-based virtualization host 

All items above are **target-state plans**, not claimed as deployed on a tower.

## Documentation Architecture

### GitHub: Public

- Sanitized OS and hardware summaries
- Hardening guides and reusable recovery procedures
- Networking plans, Mermaid diagrams, and VM layout
- Upgrade roadmap and verified project milestones

### OneNote: Private

- Internal IP addresses, firewall rules, configurations, diagnostics, logs, and screenshots
- Detailed incident history and operational procedures
- References to secrets stored in an **encrypted password manager**, rather than plaintext passwords, VPN private keys, or Wazuh/WireGuard keys


## Related Pages

- [Architecture README](README.md)
- [Device / OS Mapping](device-os-mapping.md)
- [Homelab Big Picture](homelab-big-picture.md)
- [Multiboot Partition Diagram](multiboot-partition-diagram.md)
- [Virtualization](../virtualization/)
- [Networking](../networking/)
- [Upgrade Roadmap](../upgrade-roadmap/)

## Change History

- Original architecture overview: **2026-02-21** (date shown in existing repository document).
- This revision: added the newer HP, corrected the HP 14-dq0xxx name/storage listing, recorded verified Disk2VHD VM and network outcomes, and separated historical deployments from future plans. 
