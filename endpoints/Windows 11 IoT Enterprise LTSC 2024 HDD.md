# Windows 11 IoT Enterprise 2024 LTSC (HDD Device)

## Device Overview
- Model: HP 15‑ay041wm (HDD device)
- CPU: Intel i3‑6100U
- RAM: 8GB DDR3
- Storage: SATA HDD + SATA SSD
- OS: Windows 11 IoT Enterprise 2024 LTSC
- Boot Mode: Multi‑boot (GRUB2)
- Role: Modernized Windows endpoint on legacy hardware

## Role in Homelab
- Modern Windows endpoint for HDD device
- WireGuard client
- Wazuh agent endpoint
- Hardening practice
- Bootloader + partition mapping with Debian 13 Trixie
- Browser isolation testing

---

# Security Configuration

## Hardening
- Service minimization
- Firewall tightened
- SmartScreen enabled
- Exploit Protection enabled
- Local account lockdown

## Antivirus Strategy
- Microsoft Defender
- Cloud protection enabled
- Weekly scans

## TLS & Protocol Hardening
- TLS 1.2/1.3 enabled
- Legacy protocols disabled
- Weak cipher suites removed

---

# Networking

## VPN Configuration
- WireGuard: Supported (peer to Debian Trixie / future tower)
- SoftEther: Optional
- OpenVPN: Optional

## DNS Filtering
- Cloudflare Family (1.1.1.3)
- Quad9 (9.9.9.9)
- DoH enabled

---

# Performance Notes
- HDD bottleneck affects:
  - boot time
  - update installation
  - paging
  - application launch times
- SSD partition improves:
  - browser performance
  - Wazuh agent responsiveness
  - WireGuard stability

---

# Known Issues
- HDD severely limits performance
- Limited CPU for heavy workloads
- No NVMe support

---

# Future Plans
- Migrate to SSD‑only setup
- Continue Wazuh agent monitoring
- Continue WireGuard client testing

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
- Updated to reference Debian 13 (Trixie) in multi‑boot context
