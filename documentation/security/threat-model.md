# Threat Model

## Scope & Status
- **Repository:** `ant-homelab` (`documentation/security/threat-model.md`)
- **Environment:** Laptop-based homelab centered on the **HP 15-fd1095cl** host (running migrated virtual machines for **Windows 7**, **Windows 8.1**, and **Windows 10 LTSC** via Disk2VHD from the legacy **HP 15-ay041wm**), Debian/Linux tooling, and local file-sharing workflows.
- **Verification Standard:** Clearly distinguishes currently active/verified controls from planned roadmap items (**VLAN isolation**, **Wazuh** monitoring, **WireGuard** encryption, Prometheus/Grafana, and future tower infrastructure).

## Threat Analysis

| Threat | Impact | Primary Exposure Points | Current Status |
| --- | --- | --- | --- |
| **Malware** | Credential theft, ransomware, VM/host compromise | Legacy Windows VMs (7, 8.1, 10 LTSC), SMB shares, downloaded ISOs/tools | Active risk (requires ongoing patching & isolation) |
| **Misconfiguration** | Service exposure, broken routing, lockouts | Hypervisor networking, firewall rules, key/file permissions | Active risk (mitigated via runbooks & review) |
| **Network intrusion** | Lateral movement, unauthorized file access | Home LAN segments, exposed management/SMB ports | Active risk (full segmentation pending) |
| **Data loss** | Lost VMs, docs, or configs | Disk failure, accidental overwrite, botched migration | Active risk (baseline backups in place) |
| **Bootloader corruption** | Unbootable OS or hypervisor | GRUB/EFI updates, kernel upgrades, disk cloning | Active risk (GRUB rebuild runbook available) |

## Mitigations & Deployment Status

### Active / Baseline Mitigations
- **Hardening:** Manual/controlled driver updates, least-privilege access, restricted permissions on sensitive files, and OS update cadences (including Windows 10 LTSC monthly cumulative checks).
- **Backups:** Multi-tier strategy using OneNote notes, offline USB storage, and optional encrypted cloud copies (daily critical / weekly full cadence), paired with VM exports after Disk2VHD migrations.
- **Recovery Runbooks:** Documented procedures for VM migration, backup/restore, Debian updates, and GRUB/EFI recovery.

### Planned / Roadmap Mitigations (Not Yet Verified Deployed)
- **VLAN isolation:** Network segmentation separating management, guest VMs, file shares, and untrusted devices.
- **Wazuh monitoring:** Centralized SIEM/XDR agent telemetry, file integrity monitoring, and alerting.
- **WireGuard encryption:** Encrypted overlay/VPN transport with 90-day key rotation and `077`/`600` key handling.

## Residual Risk Notes
- Legacy operating systems (Windows 7 and Windows 8.1) should remain offline or strictly local-lab-scoped with minimal exposed services.
- Re-evaluate this threat model whenever new network segments, remote tunnels, or agents are actually deployed.
