
---

## 📄 **/architecture/homelab-big-picture.md**

```markdown
# Homelab Big Picture Diagram

```mermaid
graph TD
    Internet
    Gateway[ISP Gateway]
    Router[Future ER605]
    Switch[Managed Switch]
    AP[WiFi AP]

    HDD[HP 15‑ay041wm]
    SSD[HP N4100]
    Debian[Debian Trixie]
    Tower[Future Tower]

    Internet --> Gateway --> Router --> Switch --> AP
    Switch --> HDD
    Switch --> SSD
    Switch --> Debian
    Switch --> Tower
