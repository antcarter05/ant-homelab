
---

## 📄 **/architecture/homelab-big-picture.md**

## Current Homelab

```mermaid
flowchart TD
    Internet["Internet"] --> LAN["Home gateway / network"]
    LAN --> OLD["HP 15-ay041wm - older multiboot laptop"]
    LAN --> NEW["HP 15-fd1095cl - newer laptop"]
    LAN --> N4100["HP N4100 - SSD endpoint"]

    OLD --> OLDOS["Windows 7, 8.1, 10 LTSC, 11 LTSC and Debian 13"]
    NEW --> NEWOS["Windows 11 and Debian"]
    NEW --> VM7["Windows 7 VM"]
    NEW --> VM81["Windows 8.1 VM"]
    NEW --> VM10["Windows 10 VM"]
    N4100 --> N11["Windows 11 IoT Enterprise LTSC 2024"]

    VM7 <-->|"Verified communication & file transfer"| OLD
    VM81 <-->|"Verified communication & file transfer"| OLD
    VM10 <-->|"Verified communication & file transfer"| OLD
```

## Verified Network and Virtualization Progress

- **HP N4100:** Connected to the home network, communicates with other PCs, and successfully transfers files. 
- **HP 15-fd1095cl:** Hosts Disk2VHD-based Windows 7, Windows 8.1, and Windows 10 VMs sourced from the older HP.
- **All three VMs:** Boot successfully, connect to the home network, communicate with the older HP, and transfer files. 
- **HP 15-ay041wm:** Original multiboot HDD system and source of the three preserved Windows images.



## Future Infrastructure (Planned)


```mermaid
flowchart TD
    Internet["Internet"] --> ISP["ISP gateway"]
    ISP -. "Proposed" .-> Router["Future ER605 router"]
    Router -.-> Switch["Future managed switch"]
    Switch -.-> AP["Future Wi-Fi AP"]
    Switch -.-> Tower["Future virtualization tower"]
    Switch -.-> Hosts["Homelab endpoints and workloads"]
```

