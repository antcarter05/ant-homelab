# Windows 8.1 Hardening Guide

## Overview
Windows 8.1 is semi‑legacy but still functional for homelab testing.

---

## 1. Disable Unnecessary Services
- Remote Registry
- UPnP
- SSDP Discovery
- Xbox services
- HomeGroup services

---

## 2. Firewall Configuration
- Block all inbound
- Allow WireGuard only if needed
- Disable IPv6 unless required

---

## 3. Account Security
- Disable Guest
- Enforce password policy
- Disable Microsoft account sign‑in

---

## 4. Browser Hardening
- Firefox ESR recommended
- Enable HTTPS‑only mode
- Disable insecure TLS versions

---

## 5. Update Strategy
- Manual updates from Microsoft Catalog
- Monthly patching

---

## 6. Network Hardening
- Disable SMBv1
- Disable LLMNR
- Disable NetBIOS
- Disable WPAD

---

## 7. Antivirus
- Windows Defender (built‑in)
- Cloud protection enabled

---

## 8. Logging
- Enable audit logging
- Forward logs to Debian Trixie (optional)

---

## 9. Virtualization Notes
- Limited performance on HDD
- Use lightweight VMs only

---

## 10. Future Plans
- Migrate to Windows 10 LTSC or Windows 11 LTSC
