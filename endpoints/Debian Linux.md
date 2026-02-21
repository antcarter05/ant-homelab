# Debian Endpoint Documentation

## Device Overview
- Model: HP 15‑ay041wm (HDD device)
- CPU: Intel i3‑6100U
- RAM: 8GB
- Storage: SATA SSD + HDD
- OS: Debian 12
- Boot Mode: Multi‑boot (GRUB2)

## Role in Homelab
- Wazuh server
- pfSense VM host
- Tiny AI model host
- WireGuard server/client
- Linux hardening practice
- Bootloader management

---

# Security Configuration

## Hardening
- SSH hardened
- Password authentication disabled
- Fail2ban enabled
- AppArmor profiles enforced
- Service minimization
- Package hygiene

## Firewall
- nftables (primary)
- ufw (optional)
- WireGuard rules

---

# Networking

## WireGuard
- Server mode supported
- Client mode supported
- Multi‑peer configuration

## DNS Filtering
- Cloudflare Family
- Quad9
- DNSSEC enabled

---

# Virtualization
- pfSense VM
- Kali VM (optional)
- Tiny AI models (llama.cpp, etc.)

---

# Bootloader & Partitions
- GRUB2 controlling all OS entries
- ext4 root
- FAT32 EFI
- NTFS shared partition

---

# Known Issues
- Limited CPU for heavy workloads
- No NVMe support
- Limited virtualization capacity

---

# Future Plans
- Migrate Wazuh server to tower
- Migrate pfSense to dedicated hardware
- Use Debian as lightweight server node

---

# Changelog
### 2026‑02‑21
- Initial documentation created
