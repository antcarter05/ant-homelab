# Windows 7 Hardening Guide

## Overview
Windows 7 is legacy and no longer supported. This guide focuses on minimizing attack surface and using it safely in a homelab environment.

---

## 1. Disable Unnecessary Services
- Remote Registry
- SSDP Discovery
- UPnP
- Telnet
- Remote Assistance
- Windows Error Reporting

---

## 2. Firewall Configuration
- Block all inbound except:
  - WireGuard (optional)
  - SMB (optional, LAN only)
- Block all public network traffic
- Disable IPv6 unless required

---

## 3. Account Security
- Disable Guest account
- Enforce strong password policy
- Remove unused local accounts

---

## 4. Browser Hardening
- Use Firefox ESR
- Disable insecure ciphers
- Enable HTTPS‑only mode

---

## 5. Update Strategy
- Offline WSUS updates (optional)
- Manual patching from Microsoft Update Catalog

---

## 6. Network Hardening
- Disable SMBv1
- Disable NetBIOS
- Disable LLMNR
- Disable WPAD

---

## 7. Antivirus
- Microsoft Security Essentials (legacy)
- Weekly full scans

---

## 8. Logging
- Enable audit logging
- Forward logs to Debian Trixie (optional)

---

## 9. Virtualization Notes
- Use minimal VMs
- Avoid internet exposure

---

## 10. Future Plans
- Migrate workloads to Windows 10 LTSC or Windows 11 LTSC
