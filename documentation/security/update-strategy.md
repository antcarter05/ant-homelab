# Update Strategy

## Scope & Status
- **Repository:** `ant-homelab` (`documentation/security/update-strategy.md`)
- **Status:** Active baseline policy (aligned with current `ant-homelab` runbooks; no automated commit implied).
- **Environment:** Covers the **HP 15-fd1095cl** host (running migrated **Windows 7**, **Windows 8.1**, and **Windows 10 LTSC** virtual machines via Disk2VHD from the legacy **HP 15-ay041wm**), Debian/Linux installations, and future homelab hosts.

## Cadence by Platform

### Windows (Guests & Legacy VMs)
- **Monthly Cumulative Updates:** Apply quality/cumulative updates on a monthly cycle for supported guests (primarily **Windows 10 LTSC**).
- **Drivers & Integration Tools:** Manual updates only—avoid automated driver pushes inside VMs.
- **Legacy Guests (Windows 7 & Windows 8.1):** Keep isolated to approved local lab workflows; avoid unverified public exposure or routine online patching assumptions.

### Linux (Debian Hosts)
- **Weekly Updates:** Review and apply routine `apt` package upgrades (`apt update` / `apt upgrade`, and `full-upgrade` only after inspecting proposed removals).
- **Daily Security Patches:** Check for high-priority security advisories daily and apply according to risk, workload impact, and backup readiness.
- **Boot & Kernel Guardrails:** Avoid blind `autoremove` runs on multiboot or virtualization hosts; verify GRUB/EFI bootability and `journalctl -p err -b` after kernel changes.

## Pre-Update & Rollback Rules
1. Back up critical configs, VM exports/snapshots, and active documentation before major changes.
2. Confirm power stability and free disk space before starting updates.
3. Re-verify SMB/file-sharing connectivity and host/guest health after reboots.

## Planned / Future Enhancements
- Centralized patch compliance reporting via **Wazuh** (not yet verified deployed).
- Out-of-band / segmented management checks once **VLANs** and **WireGuard** are active.

## Related Documentation
- [Backup Strategy](./backup-strategy.md)
- [Endpoint Security Model](./endpoint-security-model.md)
- [Threat Model](./threat-model.md)
- [Trust Boundaries](./trust-boundaries.md)
- [VLAN Security Model](./vlan-security-model.md)
