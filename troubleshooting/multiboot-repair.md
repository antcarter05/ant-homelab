# Multi‑Boot Repair Playbook

## Overview
Fixes issues when multiple OSes fail to appear in GRUB or chainloading breaks.

---

# 1. Detect Installed OSes
os-prober
update-grub

---

# 2. Fix Missing Windows Entry
grub-mkconfig -o /boot/grub/grub.cfg


If still missing:
efibootmgr -c -L "Windows Boot Manager" -l '\EFI\Microsoft\Boot\bootmgfw.efi


---

# 3. Fix Debian Entry
grub-install /dev/sda(x)
update-grub

---

# 4. Fix Wrong UUIDs
blkid
nano /etc/fstab

Correct UUID mismatches.

---

# 5. Fix Broken Chainloading
Add to `/etc/grub.d/40_custom`:
menuentry "Windows Boot Manager" {
insmod part_gpt
insmod fat
search --no-floppy --fs-uuid --set=root <EFI_UUID>
chainloader /EFI/Microsoft/Boot/bootmgfw.efi
}

---

# 6. Rebuild GRUB
update-grub

---

# 7. Prevention
- Never let Windows update firmware unattended
- Disable Fast Startup
- Keep EFI partition backed up


