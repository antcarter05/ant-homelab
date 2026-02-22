# Disk & Partition Troubleshooting

## Tools
- lsblk
- blkid
- fdisk
- gdisk
- gparted
- ntfsfix

---

# 1. Check Partition Table
sudo fdisk -l

---

# 2. Check Filesystems
ext4:
fsck /dev/sda(x)

---

# 3. Check UUIDs
blkid
nano /etc/fstab

---

# 4. Resize Partitions
Use `gparted` live USB.

---

# 5. Fix GPT Corruption
gdisk /dev/sda(x)

---

# 6. Fix EFI Partition
mkdir /mnt/efi
mount /dev/sda(x)/mnt/efi

---

# 7. Rebuild GRUB (if needed)
grub-install /dev/sda(x)
update-grub
