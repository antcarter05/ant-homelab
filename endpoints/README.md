# Windows 7 Endpoint Overview

This Windows 7 endpoint serves as a legacy system within the homelab for:
- compatibility testing
- VPN client testing (SoftEther/OpenVPN)
- Wazuh agent monitoring
- browser isolation testing
- hardening practice
- multi‑OS bootloader and partition testing

Despite being a legacy OS, it has been fully hardened within the limits of the platform and is maintained as a controlled, isolated endpoint for research and documentation purposes.

## Security Model
- Real‑time AV: Microsoft Security Essentials (MSE)
- On‑demand scanners:
  - Kaspersky Virus Removal Tool (KVRT)
  - ESET Online Scanner
- Hardened firewall
- TLS 1.2 enforced
- SMBv1 disabled
- NetBIOS disabled
- Legacy protocols removed
- Browser isolation via Supermium

## Limitations
- No WireGuard support
- No NVMe support
- No virtualization capability
- Limited CPU/RAM for heavy workloads
- Legacy OS with reduced modern security features

This endpoint is maintained strictly for controlled testing and documentation.

