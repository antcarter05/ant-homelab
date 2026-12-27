# Debian Update Runbook

## Purpose

Maintain Debian installations in **ant-homelab** with a repeatable, low-risk update and verification process. 

## Scope

- **HP 15-ay041wm:** Debian 13 (Trixie), multiboot with Windows through GRUB2.
- **HP 15-fd1095cl:** Debian installed; verify its exact release and boot arrangement before applying changes.
- **Future Debian hosts:** Apply this runbook after recording their role and service dependencies.

## Frequency (Targets)

- **Weekly:** Review and apply routine package updates.
- **Daily:** Check for important security updates and apply them according to risk and availability.
- **Before major changes:** Create and verify appropriate backups.


## Before Updating

1. Confirm which Debian installation you are using and whether important workloads are running.
2. Back up critical files and relevant configuration.
3. Check available storage and make sure power is reliable.
4. Note current kernel and package status:

```bash
cat /etc/os-release
uname -r
df -h
sudo apt update
apt list --upgradable
```

## Update Procedure

Review the proposed package changes before accepting them. For routine maintenance, a normal upgrade may be sufficient; a full upgrade can add or remove packages to resolve dependencies, so inspect its proposed actions carefully.

```bash
sudo apt update
sudo apt upgrade
```

When a full upgrade is appropriate:

```bash
sudo apt full-upgrade
```

Only after reviewing the removal list, clean up unneeded packages and cached package files:

```bash
sudo apt autoremove
sudo apt clean
```

**Important:** Do not run `autoremove` blindly on a multiboot or virtualization host. Read the proposed removal list, especially for kernel, firmware, network, and hypervisor-related packages.

## Kernel and Reboot Checks

Check the running kernel:

```bash
uname -r
```

If a kernel update was installed, plan a reboot and confirm the expected kernel is running afterward. On the HP 15-ay041wm, verify GRUB and the ability to reach the intended operating systems after boot-related changes.

## Error Logs

After updating or rebooting, inspect high-priority errors:

```bash
journalctl -p err -b
systemctl --failed
```

Investigate new failures rather than assuming every existing log entry was caused by the update.

Useful service checks:

```bash
systemctl status bluetooth
systemctl status wg-quick@wg0
systemctl status wazuh-agent
```

## Recording Results

If the system fails to boot or a critical service breaks, stop further package removal and consult the existing GRUB/EFI recovery and Debian troubleshooting notes. Use verified backups before attempting destructive recovery steps.

## Related Documentation

- [Backup Runbook](backup-runbook.md)
- [Architecture Overview](../../architecture/overview.md)
- [Troubleshooting](../../troubleshooting/)
- [Debian Endpoint](../../endpoints/)

## Status

**Runbook updated.** Weekly update and daily security-review targets are retained.
