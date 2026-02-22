# Windows 7 Endpoint Documentation

## Device Overview
- Model: Intel i3‑6100U laptop
- CPU: Intel i3‑6100U (2 cores / 4 threads)
- RAM: 8GB DDR3
- Storage: SATA SSD (primary), SATA HDD (secondary)
- GPU: Intel HD Graphics 520
- Boot Mode: Multi‑boot (Windows 7 / LTSC / Debian)
- BIOS/UEFI: Hybrid

## Role in Homelab
- Legacy OS compatibility testing
- VPN client testing (SoftEther/OpenVPN)
- Wazuh agent endpoint
- Browser isolation testing
- Hardening practice
- Bootloader + partition mapping
- Network behavior testing

---

# Security Configuration

## Antivirus Strategy
- Real‑time protection: Microsoft Security Essentials (MSE)
- Signature updates: Enabled
- Scheduled scans: Weekly
- On‑demand scanners:
  - **Kaspersky Virus Removal Tool (KVRT)**
  - **ESET Online Scanner**
- Rationale: Lightweight, stable, compatible with legacy OS

## TLS & Protocol Hardening
- TLS 1.2 enabled system‑wide
- SSL 2.0/3.0 disabled
- TLS 1.0/1.1 disabled where supported
- Weak cipher suites removed
- Internet Explorer legacy components disabled

## Network Protocol Hardening
- SMBv1 disabled
- SMB signing enforced (where supported)
- NetBIOS disabled
- LLMNR disabled
- IPv6 left enabled (for compatibility)

## Removable Media Hardening
- Autorun disabled
- AutoPlay disabled
- USB device installation restricted
- Legacy driver installation blocked

## User Account Configuration
- Daily use account: Standard user
- Admin account: Separate, password‑protected
- UAC: Enabled (max level)
- Password policy: Strong, non‑dictionary

## Windows Update Strategy
- Windows Update service: Enabled
- Monthly rollups installed up to EOL
- ESU updates applied (by design)
- No third‑party update hacks used

---

# Browser & Network Configuration

## Browser Modernization
- Primary browser: Supermium (Chromium fork)
- Java/Flash/Silverlight removed
- Modern TLS support verified
- No saved passwords
- No insecure extensions

## DNS Filtering
- Primary DNS: Cloudflare DNS (1.1.1.1)
- Secondary DNS: Cloudflare DNS (1.0.0.1)
- DNS over HTTPS: Browser‑level

## VPN Configuration
- WireGuard: **Not supported**
- SoftEther VPN Client: Installed
- OpenVPN: Available as fallback

---

# Hardening Details

## Service Hardening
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

## Firewall Configuration
- Inbound: Block all except:
  - SoftEther VPN
  - ICMP (local subnet only)
- Outbound: Allow all (default)
- Logging: Enabled

---

# Bootloader & Partition Layout

## Partition Layout
- Windows 7: NTFS (primary)
- Windows LTSC: NTFS (primary)
- Debian root: ext4
- Debian EFI: FAT32
- Shared data partition: NTFS

## Bootloader
- GRUB2 (Debian‑controlled)
- Verified clean boot entries
- No orphaned Windows loaders

---

# Known Issues & Limitations
- No WireGuard support
- No NVMe support
- No virtualization capability
- Limited CPU for heavy workloads
- Legacy OS with reduced modern security features

---

# Future Plans
- Retain as legacy endpoint for testing
- Continue using as Wazuh agent
- Continue VPN compatibility testing
- Document differences between Win7 and modern OS behavior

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
- Hardening summary added
- Bootloader layout documented
- VPN configuration added
- KVRT + ESET added to on‑demand scanners


