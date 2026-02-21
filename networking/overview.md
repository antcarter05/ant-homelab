# Networking Overview

## Current Network
- ISP: Cox (bulk contract)
- Medium: Coax‑only
- Gateway: ISP‑provided
- No VLAN support
- No WireGuard server support
- No DNS filtering at router level

## Limitations
- Cannot segment networks
- Cannot isolate IoT
- Cannot enforce firewall rules
- Cannot run VPN server
- Cannot run DNS filtering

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
- VLAN 50: Servers
- VLAN 60: VPN

## Planned Services
- WireGuard server
- DNS filtering
- IoT isolation
- Guest network
- Admin network

---

# Changelog
### 2026‑02‑21
- Initial documentation created
