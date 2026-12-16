# Architecture Documentation

This folder contains high-level documentation for:
- physical devices
- OS layout
- network architecture
- virtualization architecture
- documentation architecture


| Document | Purpose |
| --- | --- |
| [Overview](overview.md) | High-level architecture and major components |
| [Homelab Big Picture](homelab-big-picture.md) | Goals, roles, current environment, and planned evolution |
| [Device and OS Mapping](device-os-mapping.md) | Which operating systems belong to each physical endpoint |
| [Multiboot Partition Diagram](multiboot-partition-diagram.md) | GRUB2, UEFI/EFI relationships, and documented partition layout |

Related directories: [Endpoints](../endpoints/), [Networking](../networking/), [Virtualization](../virtualization/), [Hardening](../hardening/), [Troubleshooting](../troubleshooting/), [Upgrade Roadmap](../upgrade-roadmap/), and [Documentation](../documentation/).

## Recorded Physical Systems

### HP 15-ay041wm: Multiboot HDD Endpoint

The established inventory records:

- Windows 7 - Legacy
- Windows 8.1 - Legacy
- Windows 10 IoT Enterprise LTSC 2021
- Windows 11 IoT Enterprise LTSC 2024
- Debian 13 (Trixie)
- GRUB2 multiboot


### HP 15-fd1095cl: Newer Laptop Endpoint

The established inventory records:

- Windows 7 (Vmware)- Legacy
- Windows 8.1 (Vmware)- Legacy
- Windows 10 IoT Enterprise LTSC 2021 (Vmware)
- Windows 11 IoT Enterprise LTSC 2024
- Debian 13 (Trixie)
-Dual boot between Windows\Linux

### HP Intel N4100: SSD Endpoint

The established inventory records:

- Windows 11 IoT Enterprise LTSC 2024
- Single-boot UEFI


## Architecture Layers

1. **Physical computing:** The older HP 15-ay041wm, newer HP 15-fd1095cl, and documented HP N4100 endpoint, with a future tower under consideration.
2. **Operating systems and boot:** Multiple Windows installations and Debian, with GRUB2/UEFI maintenance on the multiboot machine.
3. **Networking:** Local connectivity and Windows SMB troubleshooting; VLANs, WireGuard, and DNS filtering remain roadmap items unless separately verified as deployed.
4. **Virtualization:** Windows installations converted over from the older HP-15ay041wm onto the HP-15fdcl1095 using disk2vhd. Includes Windows 10 IoT Enterprise LTSC, Windows 8.1, & Windows 7.
5. **Security and operations:** OS-specific hardening, backups, monitoring plans, troubleshooting runbooks, and separate public/private documentation.

###  Architectural Work Investigated

- Windows 7 registry/boot recovery, including RegBack and CLASSPNP.SYS investigation.
- Windows 8.1 recovery, installation issues, BSOD diagnostics, and EFI/GRUB repairs.
- Windows Update servicing and Explorer troubleshooting on newer Windows installations.
- Windows SMB sharing and authentication between lab devices.
- Disk2VHD-based preservation and VHDX-to-VMDK conversion for legacy Windows environments; record each capture, conversion, boot test, and validation separately.

