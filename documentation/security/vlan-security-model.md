# VLAN Security Model

## Scope & Status
- **Repository:** `ant-homelab` (`documentation/security/vlan-security-model.md`)
- **Deployment Status:** **Planned / Target Architecture** (not yet verified deployed or enforced in the active homelab).
- **Current Baseline:** Active lab work centers on the **HP 15-fd1095cl** host (with migrated **Windows 7**, **Windows 8.1**, and **Windows 10 LTSC** VMs from the legacy **HP 15-ay041wm**), Debian/Linux hosts, and local SMB/file-sharing workflows on the existing home network.

## VLAN Definitions
| VLAN ID | Segment | Purpose / Trust Intent |
| --- | --- | --- |
| **10** | Admin | Dedicated management plane for hypervisors, routers/switches, and consoles |
| **20** | Trusted | Personal laptops, workstations, and verified daily-driver endpoints |
| **30** | IoT | Smart-home devices and appliances with restricted network access |
| **40** | Guest | External/visitor devices limited to internet access |
| **50** | Servers | Lab compute hosts, VMs, file shares, and future tower infrastructure |
| **60** | VPN | Remote-access overlay boundary (planned WireGuard peers) |

## Isolation & Routing Rules
- **IoT cannot reach LAN:** Block initiated traffic from VLAN 30 into VLAN 10, VLAN 20, or VLAN 50.
- **Guest cannot reach LAN:** Block initiated traffic from VLAN 40 into internal lab or management segments.
- **Admin can reach all:** Permit administrative/management reachability from VLAN 10 across segments only where required for maintenance, logging, and auditing.
- **Server & VPN Controls:** Restrict VLAN 50 exposure to required service/SMB ports; require explicit firewall rules for VLAN 60 peers rather than broad L2/L3 access.

## Pre-Deployment Notes
- Confirm 802.1Q trunking, DHCP scopes, DNS behavior, and inter-VLAN firewall rules on managed switch/router hardware before migrating active VMs or SMB shares.
- Re-test VM-to-host reachability and file transfers after any segment cutover.

## Related Documentation
- [Backup Strategy](./backup-strategy.md)
- [Endpoint Security Model](./endpoint-security-model.md)
- [Threat Model](./threat-model.md)
- [Trust Boundaries](./trust-boundaries.md)
- [Update Strategy](./update-strategy.md)
