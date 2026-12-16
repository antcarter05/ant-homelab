
---

## 📄 **/architecture/device-os-mapping.md**

    OLD["HP 15-ay041wm - older HDD laptop"]
    N4100["HP N4100 - SSD endpoint"]
    NEW["HP 15-fd1095cl - newer HP laptop"]

    OLD7["Windows 7 - original"]
    OLD81["Windows 8.1 - original"]
    OLD10["Windows 10 IoT LTSC 2021 - original"]
    OLD11["Windows 11 IoT LTSC 2024 - original"]
    OLDDEB["Debian 13 Trixie - original"]

    N11["Windows 11 IoT LTSC 2024"]
    NEW11["Windows 11 - newer HP"]
    NEWDEB["Debian - installed on newer HP"]
    VM7["Windows 7 VM - boot/network/file transfer verified"]
    VM81["Windows 8.1 VM - boot/network/file transfer verified"]
    VM10["Windows 10 VM - boot/network/file transfer verified"]

    OLD --> OLD7
    OLD --> OLD81
    OLD --> OLD10
    OLD --> OLD11
    OLD --> OLDDEB
    N4100 --> N11
    NEW --> NEW11
    NEW --> NEWDEB
    NEW --> VM7
    NEW --> VM81
    NEW --> VM10

    OLD7 -. "Disk2VHD migration" .-> VM7
    OLD81 -. "Disk2VHD migration" .-> VM81
    OLD10 -. "Disk2VHD migration" .-> VM10
```

## Physical Devices

- **HP 15-ay041wm:** Original multiboot HDD laptop. The original inventory records Windows 7, Windows 8.1, Windows 10 IoT Enterprise LTSC 2021, Windows 11 IoT Enterprise LTSC 2024, and Debian 13 (Trixie).
- **HP 15-fd1095cl:** Newer Windows 11 laptop with Debian installed. Hosts Disk2VHD-derived Windows 7, Windows 8.1, and Windows 10 virtual machines. Exact Debian version and Windows 11 edition to verify in the endpoint inventory.
- **HP N4100:** Original repository inventory lists Windows 11 IoT Enterprise LTSC 2024 on an SSD with single-boot UEFI. 

## Verified VM Migration and Networking Results

| Virtual machine on HP 15-fd1095cl | Origin | Boots | Home-network communication | File transfers with older HP |
| --- | --- | --- | --- | --- |
| Windows 7 | HP 15-ay041wm via Disk2VHD | Verified | Verified | Verified |
| Windows 8.1 | HP 15-ay041wm via Disk2VHD | Verified | Verified | Verified |
| Windows 10 | HP 15-ay041wm via Disk2VHD | Verified | Verified | Verified |

**Validation scope:** This confirms boot, connectivity, and file transfer for all three VMs.

## Diagram Key

- **Solid arrows:** An OS or VM associated with a physical computer.
- **Dotted arrows:** Migration lineage from the source installation to the virtual machine.


See [Virtualization](../virtualization/), [Networking](../networking/), and [Endpoints](../endpoints/) for related documentation.
