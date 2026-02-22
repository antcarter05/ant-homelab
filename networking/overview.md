# Networking Overview

## Current Network
- ISP: Cox (bulk contract)
- Medium: Coax‑only
- Gateway: ISP‑provided
- No VLAN support
- No WireGuard server at router
- No DNS filtering at router level

## Backend Services (Host‑based)
- WireGuard server: Debian 13 (Trixie)
- DNS filtering: Host‑level (endpoints + Debian)
- Wazuh server: Temporary on Debian 13 (Trixie)

---

# Limitations
- Cannot segment networks at router
- Cannot isolate IoT at L3
- Cannot enforce firewall rules centrally
- Cannot run VPN server on gateway
- Cannot run DNS filtering on gateway

---

# Future Network Plan

## Planned Hardware
- TP‑Link ER605 router
- Managed switch (future)
- VLAN‑capable access point (future)

## Planned VLANs
- VLAN 10: Admin
- VLAN 20: Trusted Devices
- VLAN 30: IoT
- VLAN 40: Guest
- VLAN 50: Servers (Debian Trixie, tower)
- VLAN 60: VPN

## Planned Services
- WireGuard server (moved from Debian Trixie to router/tower)
- DNS filtering
- IoT isolation
- Guest network
- Admin network

---

# Changelog
### 2026‑02‑21
- Initial documentation created
- Updated to reference Debian 13 (Trixie) as current backend
