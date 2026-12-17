# Multi‑Boot Partition Diagram
## HP 15-ay041wm: Legacy Multiboot Laptop

```mermaid
flowchart TD
    HDD["HP 15-ay041wm - physical HDD"] --> BOOT["Boot management - GRUB2 / EFI"]
    BOOT --> W7["Windows 7 installation"]
    BOOT --> W81["Windows 8.1 installation"]
    BOOT --> W10["Windows 10 IoT LTSC 2021 installation"]
    BOOT --> W11["Windows 11 IoT LTSC 2024 installation"]
    BOOT --> DEB["Debian 13 Trixie installation"]
```


## HP 15-fd1095cl: Newer Laptop


```mermaid
flowchart TD
    NEW["HP 15-fd1095cl - physical laptop"]
    NEW --> W11["Windows 11 installation"]
    NEW --> DEB["Debian installation"]
    NEW --> VMHOST["Virtualization environment"]
    VMHOST --> V7["Windows 7 VM - boots and networks"]
    VMHOST --> V81["Windows 8.1 VM - boots and networks"]
    VMHOST --> V10["Windows 10 VM - boots and networks"]
```



## HP Laptop 14-dq0xxx (Intel N4100): Single-Boot UEFI


```mermaid
flowchart TD
    DRIVE["HP Laptop 14-dq0xxx - Kingston TY2964 SSD "]
    BOOT["Windows Boot Manager"]
    WIN11["Windows 11 IoT Enterprise LTSC 2024"]

    UEFI --> BOOT
    BOOT --> DRIVE
    DRIVE --> WIN11
```


## Related Documentation

- [Device / OS Mapping](device-os-mapping.md)
- [Homelab Big Picture](homelab-big-picture.md)
- [GRUB and EFI Troubleshooting](../troubleshooting/)
- [Virtualization](../virtualization/)
