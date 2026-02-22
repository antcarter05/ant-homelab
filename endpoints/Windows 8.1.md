# Windows 8.1 Endpoint Documentation

## Device Overview
- Model: HP 15‑ay041wm (HDD device)
- CPU: Intel i3‑6100U
- RAM: 8GB DDR3
- Storage: SATA HDD + SATA SSD
- OS: Windows 8.1 Pro
- Boot Mode: Multi‑boot (GRUB2)
- Role: Daily driver OS

## Role in Homelab
- Fastest UI and workflow environment
- Supermium browser host
- PWA host (YouTube, Reddit, Discord)
- WireGuard client
- Wazuh agent endpoint
- Hardening practice
- Bootloader + partition mapping

---

# Security Configuration

## Hardening
- Service minimization
- Firewall tightened
- SmartScreen enabled
- Local account lockdown

## Antivirus Strategy
- Microsoft Security Essentials (MSE)
- Signature updates enabled
- On‑demand scanners:
  - Kaspersky Virus Removal Tool (KVRT)
  - ESET Online Scanner

## TLS & Protocol Hardening
- TLS 1.2 enabled system‑wide
- SSL 2.0/3.0 disabled
- Weak cipher suites removed

---

# Networking

## VPN Configuration
- WireGuard: Supported
- SoftEther: Optional
- OpenVPN: Optional

## DNS Filtering
- Cloudflare Family (1.1.1.3)
- Quad9 (9.9.9.9)
- DoH enabled (browser‑level)

---

# Browser Configuration
- Supermium (Chromium fork)
- PWAs installed:
  - YouTube
  - Reddit
  - Discord
  - ChatGPT
- No saved passwords
- No insecure extensions

---

# Known Issues
- Windows Store is non‑functional (EOL)
- Some modern apps require Windows 10+ APIs
- HDD bottleneck
- Limited CPU for heavy workloads

---

# Future Plans
- Continue as daily driver until tower upgrade
- Maintain as legacy‑friendly endpoint
- Continue Wazuh agent monitoring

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
