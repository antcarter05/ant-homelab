# GRUB Rebuild Runbook

## Steps
1. Boot into Debian live USB
2. Mount root + EFI
3. Chroot
4. Run:
grub-install /dev/sda(x)
update-grub

5. Reboot
