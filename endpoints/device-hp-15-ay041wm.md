# Device Profile — HP 15‑ay041wm (HDD Device)

## Overview
Primary multi‑boot device used for OS testing, documentation, and homelab experimentation.

---

## Hardware Specifications
- CPU: Intel Pentium N3710
- RAM: 8 GB DDR3L
- Storage: 1 TB HDD
- GPU: Intel HD Graphics
- Wi‑Fi: Realtek RTL8723BE
- BIOS: InsydeH2O UEFI

---

## Installed Operating Systems
- Windows 7
- Windows 8.1
- Windows 10 IoT Enterprise LTSC 2021
- Windows 11 IoT Enterprise LTSC 2024
- Debian 13 (Trixie)

---

## Boot Configuration
- GRUB2 as primary bootloader
- EFI partition shared across OSes
- Windows Boot Manager chainloaded
- Fast Startup disabled

---

## Known Hardware Quirks
- Wi‑Fi card unstable under Linux
- HDD bottlenecks virtualization
- BIOS sometimes resets EFI entries
- Slow boot times due to HDD

---

## Use Cases
- OS testing
- Hardening documentation
- Multi‑boot experiments
- Network testing
- WireGuard client
- Wazuh agent testing

---

## Future Plans
- Replace HDD with SSD (optional)
- Migrate workloads to tower
- Use device as endpoint only
