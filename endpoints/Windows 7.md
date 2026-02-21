# Windows 7 Endpoint Documentation

## Device Overview
- Model: HP Notebook
- CPU: Intel i3-6100U
- RAM: 8GB
- Storage: SATA SSD + HDD
- OS: Windows 7 Ultimate SP1

## Role in Homelab
- Legacy endpoint
- Wazuh agent target
- VPN testing (SoftEther/OpenVPN)
- Hardening practice
- Bootloader + partition mapping

## Hardening Completed
- Service minimization
- Firewall tightened
- Telemetry disabled
- Browser isolation
- AppLocker/SRP (where supported)
- Local account lockdown

## Networking
- No WireGuard support
- SoftEther/OpenVPN supported
- DNS filtering tests

## Limitations
- No NVMe
- No WireGuard
- No virtualization
- Weak CPU for heavy workloads

## System Specifications
- CPU: Intel i3-6100U (2 cores / 4 threads)
- RAM: 8GB DDR3
- Storage: SATA SSD (primary), SATA HDD (secondary)
- GPU: Integrated Intel HD Graphics 520
- BIOS/UEFI: Legacy/UEFI hybrid
- Boot Mode: Multi-boot (Windows 7 / LTSC / Debian)

## Installed Security Tools
- Windows Firewall (hardened)
- Microsoft Security Essentials (legacy)
- SoftEther VPN Client
- Wazuh Agent
- Browser isolation extensions

- ## Firewall Configuration
- Inbound: Block all except:
  - RDP (local subnet only)
  - SoftEther VPN
  - ICMP (local subnet only)
- Outbound: Allow all (default)
- Logging: Enabled

## Browser Isolation
- Firefox ESR with hardened profile
- uBlock Origin
- HTTPS Everywhere
- JavaScript disabled by default
- No saved passwords
- No extensions outside security tools


## Bootloader & Partition Layout
- Bootloader: GRUB2 (Debian-controlled)
- Windows 7 partition: NTFS, primary
- LTSC partition: NTFS, primary
- Debian root: ext4
- Debian EFI: FAT32
- Shared data partition: NTFS
- Verified clean boot entries

## Known Issues & Limitations
- No WireGuard support
- No NVMe support
- Limited CPU for virtualization
- Limited RAM for heavy workloads
- Legacy OS with limited modern security features

## Homelab Role (Expanded)
- Legacy OS security testing
- VPN client testing (SoftEther/OpenVPN)
- Wazuh agent endpoint
- Hardening practice
- Bootloader and multi-OS testing
- Network behavior testing

## Future Plans
- Retain as legacy endpoint for testing
- Continue using as Wazuh agent
- Use for VPN compatibility testing
- Document differences between Win7 and modern OS behavior

## Changelog
### 2026-02-21
- Initial documentation created
- Hardening summary added
- Bootloader layout documented
- VPN configuration added
