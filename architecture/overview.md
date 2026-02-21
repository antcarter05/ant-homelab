# Homelab Architecture Overview

## Devices
- Laptop 1: Windows 7 / LTSC / Debian (Intel i3-6100U)
- Laptop 2: Windows 10 / Debian (Intel N4120)
- Mobile: iPhone SE2
- Router: ISP-provided coax-only gateway
- Storage: SATA SSD + HDD

## Constraints
- No NVMe support on laptops
- Limited CPU/RAM
- Coax-only apartment (no fiber)
- No VLAN-capable router yet
- No dedicated server hardware

## Goals
- Multi-OS environment
- Endpoint hardening
- Lightweight virtualization
- VPN testing
- Documentation
- Upgrade roadmap

## Current Capabilities
- Windows 7/10/11/LTSC
- Debian
- Multi-boot
- Hardening
- Partition mapping
- Bootloader recovery
- WireGuard (except Win7)
- SoftEther/OpenVPN (Win7)

