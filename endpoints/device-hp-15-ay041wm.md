# Device Profile — HP 15-ay041wm (HDD Device)

## Scope & Status
- **Repository:** `ant-homelab` (`endpoints/hp-15-ay041wm.md`)
- **Hardware & Migration Status:** Legacy / secondary multi-boot host. Primary VM workloads (Windows 7, Windows 8.1, and Windows 10 LTSC via Disk2VHD) have been migrated to the primary **HP 15-fd1095cl** host.
- **Verification Standard:** Separates **Active / Verified** baseline specifications and quirks from **Planned / Target** roles (**Wazuh**, **WireGuard**, and tower migration). Note a hardware-spec discrepancy across earlier endpoint docs: this profile lists an **Intel Pentium N3710** and **1 TB HDD**, whereas several `endpoints/` files previously referenced an Intel i3-6100U and dual-drive layout—verify against OneNote/BIOS notes before committing.

## Overview
Legacy multi-boot laptop used for OS compatibility testing, bootloader/EFI experimentation, hardening notes, and homelab reference alongside the **HP 15-fd1095cl**.

## Hardware Specifications
- **Model:** HP 15-ay041wm (HDD device)
- **CPU:** Intel Pentium N3710 *(verify vs. prior i3-6100U notes in sibling docs)*
- **RAM:** 8 GB DDR3L
- **Storage:** 1 TB HDD
- **GPU:** Intel HD Graphics (integrated)
- **Wi-Fi:** Realtek RTL8723BE
- **Firmware / BIOS:** InsydeH2O UEFI

## Installed Operating Systems
- Windows 7
- Windows 8.1
- Windows 10 IoT Enterprise LTSC 2021
- Windows 11 IoT Enterprise LTSC 2024
- Debian 13 (Trixie)

## Boot Configuration
- **Primary Bootloader:** GRUB2
- **EFI Partition:** Shared across OSes
- **Chainloading:** Windows Boot Manager chainloaded from GRUB2
- **Fast Startup:** Disabled (reduces NTFS/filesystem lock conflicts during dual-boot transitions)

## Known Hardware Quirks
- **Wi-Fi Instability (Linux):** Realtek RTL8723BE can drop or behave inconsistently under Linux; prefer Ethernet or USB adapters for critical transfers.
- **Storage Bottleneck:** 1 TB HDD severely limits virtualization, patching, and boot throughput.
- **EFI Entry Resets:** InsydeH2O UEFI can occasionally drop or reset NVRAM boot entries; keep recovery media and OneNote `efibootmgr` notes handy.
- **Slow Boot Times:** Mechanical disk latency affects cold starts and multi-OS switching.

## Use Cases
### Active / Verified
- OS compatibility and multi-boot experimentation
- Hardening documentation and bootloader/EFI reference
- Secondary/legacy endpoint alongside the **HP 15-fd1095cl**

### Planned / Target (Not Verified Active in Repo)
- Network testing and segmented lab validation
- WireGuard client endpoint (follow 90-day key rotation once deployed)
- Wazuh agent enrollment and monitoring

## Future Plans
- Replace the 1 TB HDD with an SSD (optional, if retaining for local testing)
- Migrate heavy workloads and centralized services to dedicated tower hardware
- Repurpose this device as a lightweight endpoint or containment reference only

## Related Documentation
- [Debian 13 (Trixie) Endpoint](./Debian%20Linux.md)
- [Windows 7 Endpoint](./Windows%207.md)
- [Windows 8.1 Endpoint](./Windows%208.1.md)
- [Windows 10 IoT Enterprise LTSC 2021 Endpoint](./Windows%2010%20IoT%20LTSC%202021.md)
- [Windows 11 IoT Enterprise LTSC 2024 HDD Endpoint](./Windows%2011%20IoT%20Enterprise%20LTSC%202024%20HDD.md)
- [Windows 11 IoT Enterprise LTSC 2024 (Intel N4100) Endpoint](./Windows%2011%20IoT%20Enterprise%20LTSC%202024%20(Intel%20N4100).md)

## Changelog
### 2026-12-31
- Added **Scope & Status** aligning the HP 15-ay041wm with Disk2VHD migrations to the **HP 15-fd1095cl** host.
- Flagged the CPU/storage discrepancy (**Pentium N3710 / 1 TB HDD** vs. earlier **i3-6100U** references in sibling docs) for verification.
- Separated verified roles from planned **Wazuh** and **WireGuard** items, and added relative **Related Documentation** links.
