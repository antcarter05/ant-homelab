# Multi‑Boot Partition Diagram

```mermaid
graph TD
    Disk[1 TB HDD]
    EFI[EFI System Partition]
    Win7[Windows 7]
    Win81[Windows 8.1]
    Win10[Windows 10 LTSC 2021]
    Win11[Windows 11 LTSC 2024]
    Debian[Debian 13 Trixie]
    Swap[Swap]

    Disk --> EFI
    Disk --> Win7
    Disk --> Win81
    Disk --> Win10
    Disk --> Win11
    Disk --> Debian
    Disk --> Swap
