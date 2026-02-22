
---

## 📄 **/architecture/device-os-mapping.md**

```markdown
# Device / OS Mapping Diagram

```mermaid
graph TD
    HDD[HP 15‑ay041wm]
    SSD[HP N4100]

    Win7[Windows 7]
    Win81[Windows 8.1]
    Win10[Windows 10 LTSC 2021]
    Win11HDD[Windows 11 LTSC 2024 (HDD)]
    Win11SSD[Windows 11 LTSC 2024 (SSD)]
    Debian[Debian 13 Trixie]

    HDD --> Win7
    HDD --> Win81
    HDD --> Win10
    HDD --> Win11HDD
    HDD --> Debian

    SSD --> Win11SSD
