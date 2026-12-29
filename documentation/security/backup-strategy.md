# Backup Strategy

## Scope & Status
- **Status:** Active baseline strategy (with optional/planned expansions clearly separated).
- **Environment:** Covers homelab documentation, VM images/configs (including Disk2VHD migrations of Windows 7, Windows 8.1, and Windows 10 LTSC on the HP 15-fd1095cl host), and host/guest operational states.

## Backup Tiers & Types
- **Documentation & Runbooks (OneNote):** Synced notebooks for architecture notes, troubleshooting logs, and lab checklists alongside GitHub repository history.
- **Offline / Air-Gapped Storage (USB):** Primary local protection against ransomware, accidental deletion, and hypervisor corruption.
- **Offsite / Cloud (Optional):** Encrypted remote copies for disaster recovery beyond a single physical site.

## Cadence
- **Daily (Critical Data):** Changed configuration files, scripts, active project notes, and high-value VM/app exports.
- **Weekly (Full Backups):** Full VM disk/image snapshots and complete repository/archive backups.

## Migration & VM Backup Considerations
- Preserve clean VM exports/VHDs after major OS updates or hypervisor changes (such as post-Disk2VHD validation).
- Label backups with date, host hardware (`HP 15-fd1095cl` vs. legacy `HP 15-ay041wm`), and guest OS version.

## Verification & Restore Testing
- Periodically verify archive integrity and checksums on USB media.
- Perform test restores (file-level and VM boot checks) so backups are proven recoverable before an incident.

## Planned / Future Enhancements
- Automated scheduled backup orchestration and retention pruning.
- Offsite encrypted replication tied to future tower/storage infrastructure.
