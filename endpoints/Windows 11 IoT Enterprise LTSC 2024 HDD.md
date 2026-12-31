# Windows 11 IoT Enterprise 2024 LTSC (HDD Device) Endpoint Documentation

## Scope & Status
- **Repository:** `ant-homelab` (`endpoints/Windows 11 IoT Enterprise LTSC 2024 HDD.md`)
- **Hardware & Migration Status:** Legacy / secondary dual-drive host (**HP 15-ay041wm**). Primary VM workloads (Windows 7, Windows 8.1, and Windows 10 LTSC via Disk2VHD) have been migrated to the **HP 15-fd1095cl** host.
- **Verification Standard:** Clearly separates **Active / Verified** baseline details from **Planned / Target** roles (**Wazuh**, **WireGuard**, and browser isolation testing).

## Device Overview
- **Model:** HP 15-ay041wm (Legacy / HDD-constrained device)
- **CPU:** Intel Core i3-6100U
- **RAM:** 8GB DDR3
- **Storage:** SATA HDD + SATA SSD
- **OS:** Windows 11 IoT Enterprise LTSC 2024
- **Boot Mode:** Multi-boot (GRUB2 alongside Debian 13 Trixie)
- **Role:** Modernized Windows endpoint on legacy hardware

## Role in Homelab
### Active / Verified
- Windows hardening and baseline security practice
- Bootloader and partition mapping coordination with Debian 13 (Trixie)
- Secondary/legacy reference endpoint alongside the primary **HP 15-fd1095cl** host

### Planned / Target Roles (Not Verified Active in Repo)
- WireGuard client endpoint (peer to Debian 13 Trixie or future tower)
- Wazuh agent endpoint
- Browser isolation testing

## Security Configuration
### Hardening (Baseline)
- Service minimization
- Windows Defender Firewall tightened
- SmartScreen enabled
- Exploit Protection enabled
- Local account lockdown (least privilege)

### Antivirus Strategy
- Microsoft Defender
- Cloud protection enabled
- Weekly scheduled scans

### TLS & Protocol Hardening
- TLS 1.2 / 1.3 enabled
- Legacy protocols disabled
- Weak cipher suites removed

## Networking
### VPN Configuration (Planned / Optional)
- **WireGuard:** Supported (planned peer to Debian 13 Trixie or future tower; follow 90-day key rotation once deployed)
- **SoftEther:** Optional
- **OpenVPN:** Optional

### DNS Filtering (Recommended / Optional)
- Cloudflare Family (`1.1.1.3`)
- Quad9 (`9.9.9.9`)
- DNS over HTTPS (DoH) enabled

## Performance Notes
- **HDD Bottleneck:** Affects boot time, update installation, paging, and application launch times.
- **SSD Partition Impact (Expected / Target):** Improves browser responsiveness, Wazuh agent stability, and WireGuard tunnel overhead once deployed.

## Known Issues
- HDD severely limits overall performance
- Limited CPU for heavy or concurrent workloads
- No NVMe support on this hardware

## Future Plans
- Consolidate or migrate remaining active testing to SSD-backed hardware where appropriate
- Expand testing and documentation once deployed:
  - Wazuh agent enrollment and monitoring verification
  - WireGuard client testing and firewall rule refinement
  - Browser isolation testing
  - Performance benchmarks
  - Screenshots and troubleshooting logs stored in OneNote
  - Documented update, driver, browser, and network behavior

## Related Documentation
- [Debian 13 (Trixie) Endpoint](./Debian%20Linux.md)
- [Windows 10 IoT Enterprise LTSC 2021 Endpoint](./Windows%2010%20IoT%20LTSC%202021.md)
- [Windows 11 IoT Enterprise LTSC 2024 (Intel N4100) Endpoint](./Windows%2011%20IoT%20Enterprise%20LTSC%202024%20(Intel%20N4100).md)

## Changelog
### 2026-12-31
- Added **Scope & Status** clarifying the **HP 15-ay041wm** legacy role relative to the **HP 15-fd1095cl** primary host.
- Separated verified baseline hardening/boot details from planned roles (**Wazuh**, **WireGuard**, and browser isolation).
- Removed empty bullets and duplicate items under **Future Plans**, and added section-relative **Related Documentation**.

### 2026-02-21
- Initial documentation created.
- Updated to reference Debian 13 (Trixie) in multi-boot context.
