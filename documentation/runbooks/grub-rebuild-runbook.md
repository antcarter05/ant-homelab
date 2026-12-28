# GRUB Rebuild Runbook

**Status:** Recovery procedure documented. 

## Before Starting

- Back up important files and, if possible, the EFI System Partition (ESP).
- Boot the Debian live USB **in UEFI mode** when repairing a UEFI installation.
- Do not format, delete, or recreate partitions during a GRUB repair.
- Identify the **correct Debian root**, optional separate `/boot`, and **existing EFI System Partition** before mounting anything.

## 1. Boot a Debian Live USB

Open a terminal and check the boot mode and disks:

```bash
ls /sys/firmware/efi
lsblk -f
sudo blkid
```

If `/sys/firmware/efi` is absent, the live USB may have booted in legacy mode. Restart it in UEFI mode before continuing with a UEFI repair.

## 2. Mount Debian Root and EFI

**Replace the placeholders below with verified partitions from `lsblk -f`.** They are not commands to run unchanged.

```bash
sudo mount /dev/ROOT_PARTITION /mnt
sudo mkdir -p /mnt/boot/efi
sudo mount /dev/EFI_PARTITION /mnt/boot/efi
```

If Debian uses a separate `/boot` partition, mount it at `/mnt/boot` **before** mounting the ESP at `/mnt/boot/efi`. Encrypted or LVM installations require additional unlocking or activation steps; use the matching Debian recovery documentation.

Check the mounts:

```bash
findmnt /mnt
findmnt /mnt/boot/efi
```

## 3. Prepare and Enter Chroot

```bash
for path in /dev /dev/pts /proc /sys /run; do
    sudo mount --bind "$path" "/mnt$path"
done
sudo chroot /mnt /bin/bash
```

Inside the chroot, check the EFI mount and Debian installation before reinstalling GRUB:

```bash
findmnt /boot/efi
cat /etc/os-release
```

## 4. Reinstall GRUB and Regenerate the Menu

**UEFI systems:** With the correct Debian installation and ESP mounted, reinstall the EFI GRUB loader and regenerate its configuration:

```bash
grub-install --target=x86_64-efi --efi-directory=/boot/efi --bootloader-id=debian
update-grub
```

Do **not** blindly use `grub-install /dev/sda(x)`. The drive name and boot mode vary; `/dev/sda(x)` is not a valid generic target. On legacy BIOS systems, installation generally targets the **whole disk** (for example `/dev/sda`, not `/dev/sda1`), but that procedure is separate from this UEFI runbook.

Review any errors before rebooting. If Windows entries do not appear in the generated menu, do not assume the Windows installations have been deleted.

## 5. Exit, Unmount, and Reboot

Exit the chroot:

```bash
exit
```

Unmount in reverse order, accounting for any separate `/boot` partition:

```bash
for path in /run /sys /proc /dev/pts /dev; do
    sudo umount "/mnt$path"
done
sudo umount /mnt/boot/efi
sudo umount /mnt
sudo reboot
```

If a mount reports busy, investigate rather than forcing unmounts or rebooting mid-write.

## References

- [Debian Wiki: GrubEFIReinstall](https://wiki.debian.org/GrubEFIReinstall)
- [Debian Wiki: UEFI](https://wiki.debian.org/UEFI)
- [Debian Wiki: GrubEFIReinstallOnLUKS](https://wiki.debian.org/GrubEFIReinstallOnLUKS)

## Related Documentation

- [Architecture: Multiboot Partition Diagram](../../architecture/multiboot-partition-diagram.md)
- [Debian Update Runbook](debian-update-runbook.md)
- [Troubleshooting](../../troubleshooting/)
