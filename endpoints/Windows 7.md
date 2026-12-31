# Windows 7 Endpoint Documentation

## Scope & Status
- **Repository:** `ant-homelab` (`endpoints/Windows 7.md`)
- **Hardware & Migration Status:** Legacy / secondary dual-drive endpoint (**HP 15-ay041wm**). Primary VM workloads (including **Windows 7**, **Windows 8.1**, and **Windows 10 LTSC** via Disk2VHD) have been migrated to the **HP 15-fd1095cl** host.
- **Verification Standard:** Clearly separates **Active / Verified** baseline hardening and boot details from **Planned / Target** roles (such as **Wazuh** enrollment and cross-OS testing). Note that **WireGuard** is not supported natively on Windows 7.

## Device Overview (Origin Hardware)
- **Model:** Intel i3-6100U laptop (**HP 15-ay041wm** reference)
- **CPU:** Intel Core i3-6100U (2 cores / 4 threads)
- **RAM:** 8GB DDR3
- **Storage:** SATA SSD (primary), SATA HDD (secondary)
- **GPU:** Intel HD Graphics 520
- **Boot Mode:** Multi-boot (Windows 7 / LTSC / Debian via GRUB2)
- **BIOS/UEFI:** Hybrid

## Role in Homelab
### Active / Verified
- Legacy OS compatibility and containment testing
- Baseline hardening and multi-boot partition/bootloader mapping with Debian 13 (Trixie)
- Reference endpoint alongside the migrated **Disk2VHD** guest on the **HP 15-fd1095cl**

### Planned / Target Roles (Not Verified Active in Repo)
- VPN client testing (SoftEther / OpenVPN)
- Wazuh agent endpoint enrollment
- Browser isolation and network behavior testing

## Security Configuration
### Antivirus Strategy
- **Real-time protection:** Microsoft Security Essentials (MSE)
- **Signature updates:** Enabled
- **Scheduled scans:** Weekly
- **On-demand scanners:**
  - Kaspersky Virus Removal Tool (KVRT)
  - ESET Online Scanner
- **Rationale:** Lightweight, stable, and compatible with legacy OS constraints

### TLS & Protocol Hardening
- TLS 1.2 enabled system-wide
- SSL 2.0/3.0 disabled
- TLS 1.0/1.1 disabled where supported
- Weak cipher suites removed
- Internet Explorer legacy components disabled

### Network Protocol Hardening
- SMBv1 disabled
- SMB signing enforced (where supported)
- NetBIOS disabled
- LLMNR disabled
- IPv6 left enabled (for compatibility)

### Removable Media Hardening
- Autorun disabled
- AutoPlay disabled
- USB device installation restricted
- Legacy driver installation blocked

### User Account Configuration
- **Daily use account:** Standard user
- **Admin account:** Separate, password-protected
- **UAC:** Enabled (maximum level)
- **Password policy:** Strong, non-dictionary

### Windows Update Strategy
- Windows Update service: Enabled
- Monthly rollups installed up to EOL
- ESU updates applied (by design)
- No third-party update hacks used

## Browser & Network Configuration
### Browser Modernization
- **Primary browser:** Supermium (Chromium fork)
- Java/Flash/Silverlight removed
- Modern TLS support verified
- No saved passwords
- No insecure extensions

### DNS Filtering
- **Primary DNS:** Cloudflare DNS (`1.1.1.1`)
- **Secondary DNS:** Cloudflare DNS (`1.0.0.1`)
- **DNS over HTTPS:** Browser-level

### VPN Configuration
- **WireGuard:** Not supported
- **SoftEther VPN Client:** Installed (verify active state)
- **OpenVPN:** Available as fallback

## Hardening Details
### Service Hardening
Disabled or set to manual:
- Remote Registry
- SSDP Discovery
- UPnP Device Host
- Windows Error Reporting
- Remote Assistance
- Tablet PC Input Service
- Offline Files
- Windows Search
- Bluetooth Support (if unused)

### Firewall Configuration
- **Inbound:** Block all except SoftEther VPN and ICMP (local subnet only)
- **Outbound:** Allow all (default)
- **Logging:** Enabled

## Bootloader & Partition Layout
### Partition Layout
- **Windows 7:** NTFS (primary)
- **Windows LTSC:** NTFS (primary)
- **Debian root:** `ext4`
- **Debian EFI:** FAT32
- **Shared data partition:** NTFS

### Bootloader
- **GRUB2** (Debian-controlled)
- Verified clean boot entries
- No orphaned Windows loaders

## Known Issues & Limitations
- No WireGuard support
- No NVMe support
- No virtualization capability on this legacy layout
- Limited CPU for heavy or concurrent workloads
- Legacy OS with reduced modern security features (keep isolated from untrusted/public exposure)

## Future Plans
- Retain as a legacy reference/containment endpoint while keeping active VM work on the **HP 15-fd1095cl**
- Expand testing and documentation once deployed:
  - Wazuh agent monitoring and enrollment verification
  - SoftEther / OpenVPN compatibility testing (replacing WireGuard client bullets)
  - Firewall rule refinement
  - Deeper hardening notes
  - Performance benchmarks
  - Screenshots and troubleshooting logs stored in OneNote
  - Documented update, driver, browser, and network behavior

## Related Documentation
- [Debian 13 (Trixie) Endpoint](./Debian%20Linux.md)
- [Windows 10 IoT Enterprise LTSC 2021 Endpoint](./Windows%2010%20IoT%20LTSC%202021.md)
- [Windows 11 IoT Enterprise LTSC 2024 HDD Endpoint](./Windows%2011%20IoT%20Enterprise%20LTSC%202024%20HDD.md)
- [Windows 11 IoT Enterprise LTSC 2024 (Intel N4100) Endpoint](./Windows%2011%20IoT%20Enterprise%20LTSC%202024%20(Intel%20N4100).md)

## Changelog
### 2026-12-31
- Added **Scope & Status** clarifying the **HP 15-ay041wm** legacy role relative to the **HP 15-fd1095cl** primary host and Disk2VHD migrations.
- Separated verified baseline hardening/boot details from planned roles, and removed the contradictory WireGuard client item from **Future Plans**.
- Cleaned up empty bullets and duplicate entries under **Future Plans**, and added section-relative **Related Documentation**.

### 2026-02-21
- Initial documentation created.
- Hardening summary added.
- Bootloader layout documented.
- VPN configuration added.
- KVRT + ESET added to on-demand scanners.
