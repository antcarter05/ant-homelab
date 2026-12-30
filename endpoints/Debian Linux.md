# Debian 13 (Trixie) Endpoint Documentation

## Scope & Status
- **Repository:** `ant-homelab` (`endpoints/Debian Linux.md`)
- **Hardware Role:** Legacy / secondary host (**HP 15-ay041wm**). Primary VM workloads (Windows 7, Windows 8.1, and Windows 10 LTSC via Disk2VHD) have been migrated to the **HP 15-fd1095cl**.
- **Verification Standard:** Clearly separates currently verified local configurations from **Planned / Target** roles (such as **Wazuh**, **WireGuard**, and **pfSense**).

## Device Overview
- **Model:** HP 15-ay041wm (Legacy / HDD-constrained device)
- **CPU:** Intel Core i3-6100U
- **RAM:** 8GB DDR3
- **Storage:** SATA SSD + HDD
- **OS:** Debian 13 (Trixie)
- **Boot Mode:** Multi-boot (GRUB2)
- **Kernel:** 6.x (Trixie default)
- **Desktop:** GNOME (Wayland-capable)

## Role in Homelab
### Active / Verified
- Linux hardening and system administration practice
- Bootloader management (GRUB2) and multi-OS coordination with Windows
- Partition mapping and recovery testing
- Secondary/legacy lab node after workload migration to the HP 15-fd1095cl

### Planned / Target Roles (Not Verified Active in Repo)
- Temporary Wazuh server / manager
- pfSense VM host
- Tiny AI model host (`llama.cpp`, GPT4All, etc.)
- WireGuard server/client endpoint

## Security Configuration
### Hardening (Baseline / Verify Per Host)
- SSH hardened (disable password auth once key-based access is confirmed)
- Fail2ban enabled (where SSH/network services are exposed)
- AppArmor enforced (Trixie default; verify with `aa-status`)
- Service minimization and package hygiene (`unattended-upgrades` optional)
- `sudo` locked down to least privilege

### Antivirus / Integrity Tools (Optional / Planned)
- ClamAV (optional)
- `rkhunter` (optional)
- AIDE (optional)

### Firewall
- `nftables` (primary)
- `ufw` (optional wrapper)
- WireGuard rules (planned / add only once `wg0` is deployed)

## Networking
### Network Interfaces
- `wlan0` (Intel 3165)
- `eth0` (USB Ethernet, optional)
- `wg0` (WireGuard — planned / future roadmap)

### DNS Filtering (Recommended / Optional)
- Cloudflare Family (`1.1.1.3`)
- Quad9 (`9.9.9.9`)
- DNSSEC enabled (`systemd-resolved` or `unbound` optional)

### WireGuard (Planned / Future Roadmap)
- Server and client modes supported once deployed
- Multi-peer configuration compatible with Windows, iOS, and Android
- Follow the 90-day key rotation runbook and `077`/`600` private-key handling

## Virtualization
### Planned / Experimental Workloads
- pfSense VM
- Temporary Wazuh server
- Tiny AI models
- Kali VM (optional)

### Limitations
- HDD bottleneck severely impacts disk I/O and boot/VM times
- 8GB RAM ceiling restricts concurrent VMs
- Intel i3-6100U limits multi-VM CPU concurrency

## Bootloader & Partitions
### Bootloader
- GRUB2 controlling all OS entries
- Clean Windows chainloading
- No orphaned EFI entries (verify after kernel updates)

### Partition Layout
- **Debian root:** `ext4`
- **Debian EFI:** `FAT32`
- **Windows partitions:** `NTFS`
- **Shared data partition:** `NTFS`

## Known Issues
- HDD severely limits overall performance
- Limited CPU for heavy or concurrent workloads
- No NVMe support
- Limited virtualization capacity compared to the primary HP 15-fd1095cl host

## Future Plans
- Migrate primary lab workloads off legacy hardware where appropriate (Wazuh server, pfSense, and AI workloads to dedicated tower/GPU hardware)
- Repurpose Debian 13 on the HP 15-ay041wm as a lightweight server/practice node
- Expand testing and documentation once deployed:
  - Wazuh agent monitoring and enrollment verification
  - WireGuard client/server testing and key rotation
  - Refined `nftables` firewall rules and deeper hardening
  - Performance benchmarks (disk, CPU, memory)
  - Screenshots and troubleshooting logs stored in OneNote
  - Documented update, driver, browser, and network behavior

## Changelog
### 2026-12-30
- Marked **HP 15-ay041wm** as legacy/secondary hardware following Disk2VHD migrations to **HP 15-fd1095cl**.
- Distinguished verified baseline hardening/boot details from planned roles (**Wazuh**, **pfSense**, **WireGuard**, and local AI).
- Cleaned up empty bullet items and normalized Markdown formatting.

### 2026-02-21
- Initial documentation created.
