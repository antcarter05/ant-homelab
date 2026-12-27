# Backup Runbook

## Purpose

Document repeatable backups and recovery checks for **ant-homelab**, including the aging HP 15-ay041wm HDD, newer laptops, migrated Windows virtual machines, and documentation. 

## Frequency

| Backup | Target frequency | Scope |
| --- | --- | --- |
| Critical data backup | Daily | Changed documents, essential configuration exports, and important project files |
| Full backup | Weekly | Selected endpoint data, VM configuration and images, and documentation archives |
| Before risky maintenance | Before each change | Relevant files and boot/partition information before recovery, updates, or disk operations |
| Restore verification | Periodic and after major changes | Confirm selected backups can actually be read and restored |

## Backup Locations

- **OneNote (private):** Store backup inventories, recovery instructions, status notes, and sanitized screenshots.
- **External USB storage:** Proposed offline or disconnected copy of critical data and VM images. 
- **Cloud backup (optional):** Encrypted copy of selected files if configured; record the provider and recovery process privately.
- **GitHub:** Version-controlled public-safe documentation

## Systems and Priorities

| System | Important assets | Priority |
| --- | --- | --- |
| HP 15-ay041wm | Legacy Windows 7/8.1/10/11 and Debian data, GRUB/EFI information, personal files | Highest |
| HP 15-fd1095cl | Windows 11 and Debian files; migrated Windows 7, 8.1, 10 VM images and configurations | High |
| HP Laptop 14-dq0xxx | Windows 11 LTSC files and configuration; Kingston TY2964 storage | Standard |
| OneNote / GitHub | Private runbooks, inventories, exported notes, and repository history | High |

## Verified Preservation Milestone

Windows 7, Windows 8.1, and Windows 10 were preserved from the older HP using Disk2VHD and migrated to the newer HP. **All three VMs booted, connected to the home network, communicated with the older HP, and transferred files.**

## Backup Procedure

1. **Inventory the source.** Record the device, OS, data sets, VM images, and configuration files to protect.
2. **Assess risk.** For the failing HDD, prioritize copying irreplaceable files before additional disk-intensive operations. Avoid repeated stressful scans or unnecessary full-disk imaging attempts if the drive is deteriorating.
3. **Export configurations.** Capture relevant settings and recovery notes without exposing credentials in public files.
4. **Copy documentation.** Back up private OneNote exports and a copy of the GitHub repository where appropriate.
5. **Copy VM assets.** Preserve VM configuration files and disk images together; use a consistent or powered-off state to avoid inconsistent copies.
6. **Verify integrity.** Confirm expected files exist, compare sizes or checksums where practical, and test opening representative files.
7. **Test recovery.** Restore a sample file or isolated VM copy to confirm the backup is usable without overwriting the original.
8. **Record the outcome.** Note the date, scope, destination, result, and any failures in private operational documentation.

## Related Documentation

- [VM Migration Runbook](vm-migration-runbook.md)
- [Backup Strategy](../security/backup-strategy.md)
- [Virtualization](../../virtualization/)
- [Architecture Overview](../../architecture/overview.md)
- [Log Retention Plan](../monitoring/log-rentention-plan.md)

## Status

**Updated runbook:** Original weekly full / daily critical targets and external USB / optional cloud destinations preserved. Backup execution, independent copies, and restore-test completion remain to be recorded with evidence.
