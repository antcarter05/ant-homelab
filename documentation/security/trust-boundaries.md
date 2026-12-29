# Trust Boundaries

## Scope & Status
- **Repository:** `ant-homelab` (`documentation/security/trust-boundaries.md`)
- **Deployment Status:** **Planned / Target Architecture** for VLAN-segmented zones and VPN boundaries. The verified active environment currently runs on the home LAN centered on the **HP 15-fd1095cl** host (with migrated **Windows 7**, **Windows 8.1**, and **Windows 10 LTSC** VMs from the legacy **HP 15-ay041wm** and local SMB/file-sharing connectivity), without full multi-VLAN enforcement verified in this repository.

## Zones & Trust Levels
- **Admin VLAN (Highest Trust):** Dedicated management plane for hypervisors, network gear, and administrative consoles; isolated from general client traffic.
- **Trusted Devices (High Trust):** Personal workstations, laptops, and verified endpoints used for day-to-day work and lab administration.
- **Servers / Lab Hosts (Controlled Trust):** Current and future compute nodes (such as the HP 15-fd1095cl host, VM guests, and future tower infrastructure) exposed only on required ports.
- **VPN (Conditional / Authenticated Trust):** Remote-access boundary (planned WireGuard overlay); must authenticate explicitly before reaching internal resources.
- **Guest (Untrusted):** External/visitor devices with internet-only access and no access to internal zones.
- **IoT (Untrusted / Restricted):** Smart-home and appliance endpoints isolated from management and file-sharing planes.

## Boundary Rules
- **No Lateral Movement:** Segment zones so compromise of one VM, client, or host cannot freely pivot across the lab.
- **Strict Firewalling:** Default-deny or explicit allow-lists between zones; permit only required management, SMB, or service ports.
- **No IoT → Admin Access:** Block all initiated connections from IoT (and Guest) zones into the Admin VLAN or hypervisor management interfaces.
- **Legacy VM Containment:** Keep migrated legacy guests (Windows 7, Windows 8.1, and Windows 10 LTSC) strictly scoped to approved local lab workflows with minimal exposure.

## Verification Checklist (Post-Deployment)
- [ ] Confirm VLAN IDs, DHCP scopes, and inter-VLAN firewall rules are active on router/switch hardware.
- [ ] Test reachability matrix (verify expected allows and expected blocks, including IoT → Admin).
- [ ] Verify VPN peers land in the intended boundary and follow key-rotation policies.

## Related Documentation
- [Endpoint Security Model](./endpoint-security-model.md)
- [Threat Model](./threat-model.md)
- [Backup Strategy](./backup-strategy.md)
- [Debian Update Runbook](../runbooks/debian-update-runbook.md)
- [VM Migration Runbook](../runbooks/vm-migration-runbook.md)
- [Windows 10 LTSC Update Runbook](../runbooks/windows-ltsc-update-runbook.md)
- [WireGuard Key Rotation Runbook](../runbooks/wireguard-key-rotation-runbook.md)
- [Documentation Index](../README.md)
