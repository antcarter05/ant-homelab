# Homelab Architecture Overview

## Physical Devices

### HDD Device (HP 15‑ay041wm)
- Windows 7
- Windows 8.1
- Windows 10 IoT Enterprise LTSC 2021
- Windows 11 IoT Enterprise 2024 LTSC (HDD install)
- Debian 13 (Trixie)
- Multi‑boot via GRUB2

### SSD Device (HP N4100)
- Windows 11 IoT Enterprise LTSC 2024
- Single‑boot UEFI

---

# Network Architecture

## Current Network
- ISP: Cox (bulk contract)
- Medium: Coax‑only
- Gateway: ISP‑provided
- No VLANs
- No router‑level DNS filtering
- No WireGuard server

## Planned Network
- Router: TP‑Link ER605
- VLANs:
  - VLAN 10: Admin
  - VLAN 20: Trusted Devices
  - VLAN 30: IoT
  - VLAN 40: Guest
  - VLAN 50: Servers
  - VLAN 60: VPN
- WireGuard server (on Debian Trixie or tower)
- DNS filtering
- IoT isolation

---

# Virtualization Architecture

## Current (Laptop‑based)
- pfSense VM (Debian 13 Trixie)
- Temporary Wazuh server (Debian 13 Trixie)
- Tiny AI models (Debian 13 Trixie)
- Kali VM (on Windows 10 IoT LTSC 2021)

## Future (Tower‑based)
- Wazuh server
- Prometheus
- Grafana
- Windows Server
- Debian servers
- pfSense (dedicated)
- Docker containers
- AI inference node

---

# Documentation Architecture

## GitHub (Public)
- OS summaries
- Hardening guides
- Networking plans
- Virtualization layout
- Upgrade roadmap

## OneNote (Private)
- passwords
- IP addresses
- firewall rules
- VPN configs
- Wazuh keys
- WireGuard keys
- logs
- screenshots
- sensitive configs

---

# Changelog
### 2026‑02‑21
- Initial architecture overview created
- Updated to reference Debian 13 (Trixie)
