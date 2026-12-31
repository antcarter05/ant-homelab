# Windows 8.1 Pro Endpoint Documentation

## Scope & Status
- **Repository:** `ant-homelab` (`endpoints/Windows 8.1.md`)
- **Hardware & Migration Status:** Legacy / secondary dual-drive endpoint (**HP 15-ay041wm**). Primary VM workloads (Windows 7, Windows 8.1, and Windows 10 LTSC via Disk2VHD) have been migrated to the **HP 15-fd1095cl** host.
- **Verification Standard:** Clearly separates **Active / Verified** baseline details from **Planned / Target** roles (**Wazuh**, **WireGuard**, and cross-OS testing). Note that Windows 8.1 is end-of-life (EOL) and should remain isolated from untrusted or public exposure.

## Device Overview (Origin Hardware)
- **Model:** HP 15-ay041wm (Legacy / HDD-constrained device)
- **CPU:** Intel Core i3-6100U
- **RAM:** 8GB DDR3
- **Storage:** SATA HDD + SATA SSD
- **OS:** Windows 8.1 Pro
- **Boot Mode:** Multi-boot (GRUB2 alongside Debian 13 Trixie)
- **Role:** Legacy / reference Windows endpoint (migrated VM copy on **HP 15-fd1095cl**)

## Role in Homelab
### Active / Verified
- Legacy OS UI/workflow and compatibility testing
- Bootloader and partition mapping coordination with Debian 13 (Trixie)
- Reference endpoint alongside the migrated **Disk2VHD** guest on the **HP 15-fd1095cl**

### Planned / Target Roles (Not Verified Active in Repo)
- WireGuard client endpoint
- Wazuh agent endpoint enrollment
- Hardening and browser/PWA testing under segmented lab rules

## Security Configuration
### Hardening (Baseline)
- Service minimization
- Windows Defender Firewall tightened
- SmartScreen enabled
- Local account lockdown (least privilege)

### Antivirus Strategy
- **Real-time protection:** Microsoft Security Essentials (MSE) / built-in Windows Defender baseline (signature updates enabled)
- **On-demand scanners:**
  - Kaspersky Virus Removal Tool (KVRT)
  - ESET Online Scanner

### TLS & Protocol Hardening
- TLS 1.2 enabled system-wide
- SSL 2.0/3.0 disabled
- Weak cipher suites removed

## Networking
### VPN Configuration (Planned / Optional)
- **WireGuard:** Supported (planned; follow 90-day key rotation once deployed)
- **SoftEther:** Optional
- **OpenVPN:** Optional

### DNS Filtering (Recommended / Optional)
- Cloudflare Family (`1.1.1.3`)
- Quad9 (`9.9.9.9`)
- DNS over HTTPS (DoH, browser-level)

## Browser Configuration
- **Primary browser:** Supermium (Chromium fork)
- **PWAs (planned/documented):** YouTube, Reddit, Discord, ChatGPT
- No saved passwords
- No insecure extensions

## Known Issues
- Windows Store is non-functional (EOL)
- Some modern apps require Windows 10+ APIs
- **HDD Bottleneck:** Severely impacts disk I/O on the legacy HP 15-ay041wm
- **CPU Ceiling:** Intel i3-6100U limits heavy or concurrent workloads

## Future Plans
- Retain as a legacy/containment reference endpoint while keeping active VM work on the **HP 15-fd1095cl**
- Expand testing and documentation once deployed:
  - Wazuh agent monitoring and enrollment verification
  - WireGuard client testing and firewall rule refinement
  - Deeper hardening notes
  - Performance benchmarks
  - Screenshots and troubleshooting logs stored in OneNote
  - Documented update, driver, browser, and network behavior

## Related Documentation
- [Debian 13 (Trixie) Endpoint](./Debian%20Linux.md)
- [Windows 7 Endpoint](./Windows%207.md)
- [Windows 10 IoT Enterprise LTSC 2021 Endpoint](./Windows%2010%20IoT%20LTSC%202021.md)
- [Windows 11 IoT Enterprise LTSC 2024 HDD Endpoint](./Windows%2011%20IoT%20Enterprise%20LTSC%202024%20HDD.md)
- [Windows 11 IoT Enterprise LTSC 2024 (Intel N4100) Endpoint](./Windows%2011%20IoT%20Enterprise%20LTSC%202024%20(Intel%20N4100).md)

## Changelog
### 2026-12-31
- Added **Scope & Status** clarifying the **HP 15-ay041wm** legacy role relative to the **HP 15-fd1095cl** primary host and Disk2VHD migrations.
- Separated verified baseline details from planned roles (**Wazuh**, **WireGuard**, and PWA/browser testing).
- Removed empty bullets and duplicate entries under **Future Plans**, and added section-relative **Related Documentation**.

### 2026-02-21
- Initial documentation created.
