# Debian 13 (Trixie) Endpoint Documentation

## Device Overview
- Model: HP 15‑ay041wm (HDD device)
- CPU: Intel i3‑6100U
- RAM: 8GB DDR3
- Storage: SATA SSD + HDD
- OS: Debian 13 (Trixie)
- Boot Mode: Multi‑boot (GRUB2)
- Kernel: 6.x (Trixie default)
- Desktop: GNOME (Wayland-capable)

## Role in Homelab
- Temporary Wazuh server
- pfSense VM host
- Tiny AI model host (llama.cpp, GPT4All, etc.)
- WireGuard server/client
- Linux hardening practice
- Bootloader management (GRUB2)
- Partition mapping and multi‑OS coordination

---

# Security Configuration

## Hardening
- SSH hardened (no password auth)
- Fail2ban enabled
- AppArmor enforced (Trixie default)
- Service minimization
- Package hygiene (unattended-upgrades optional)
- sudo locked down

## Antivirus / Integrity Tools
- ClamAV (optional)
- rkhunter (optional)
- AIDE (optional)

## Firewall
- nftables (primary)
- ufw (optional wrapper)
- WireGuard rules included

---

# Networking

## WireGuard
- Server mode supported
- Client mode supported
- Multi‑peer configuration
- Works with Windows, iOS, Android

## DNS Filtering
- Cloudflare Family (1.1.1.3)
- Quad9 (9.9.9.9)
- DNSSEC enabled
- systemd‑resolved or unbound optional

## Network Interfaces
- wlan0 (Intel 3165)
- eth0 (USB Ethernet optional)
- wg0 (WireGuard)

---

# Virtualization

## Current VMs
- pfSense VM
- Temporary Wazuh server
- Tiny AI models
- Kali VM (optional)

## Limitations
- HDD bottleneck
- 8GB RAM limit
- i3‑6100U limits VM concurrency

---

# Bootloader & Partitions

## Bootloader
- GRUB2 controlling all OS entries
- Clean Windows chainloading
- No orphaned EFI entries

## Partition Layout
- Debian root: ext4
- Debian EFI: FAT32
- Windows partitions: NTFS
- Shared data partition: NTFS

---

# Known Issues
- HDD severely limits performance
- Limited CPU for heavy workloads
- No NVMe support
- Limited virtualization capacity

---

# Future Plans
- Migrate Wazuh server to tower
- Migrate pfSense to dedicated hardware
- Use Debian as lightweight server node
- Move AI workloads to tower GPU

- ## Expanded Future Plans
- Continue Wazuh agent monitoring
- Continue WireGuard client testing
- Improve firewall rules
- Add more detailed hardening
- Add performance benchmarks
- Add screenshots to OneNote
- Add troubleshooting logs to OneNote
- Document update behavior
- Document driver behavior
- Document browser behavior
- Document network behavior


---

# Changelog
### 2026‑02‑21
- Initial documentation created
