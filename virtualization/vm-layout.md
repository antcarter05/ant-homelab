# Virtualization Layout

## Current VMs (Laptop‑based)

### On Debian 13 (Trixie)
- pfSense VM
- Temporary Wazuh server
- Tiny AI models (llama.cpp, GPT4All, etc.)
- Optional Kali VM

### On Windows 10 IoT LTSC 2021
- Kali VM (lightweight)

## Limitations
- Only 1–2 VMs at a time
- HDD bottleneck
- 8GB RAM limit
- i3‑6100U CPU limits concurrency
- No GPU acceleration

---

# Future Tower VM Layout

## Planned VMs
- Wazuh server (migrated from Debian Trixie)
- Prometheus
- Grafana
- Windows Server
- Debian servers
- pfSense (dedicated)
- Docker containers
- AI inference node (GPU‑backed)

## Planned Hardware
- Ryzen 7600X3D
- 64–128GB RAM
- NVMe storage
- Dedicated GPU (future)

---

# Benefits of Tower Virtualization
- Full SIEM capability
- Real monitoring stack
- Multiple VMs simultaneously
- Fast indexing
- Stable 24/7 uptime
- Local AI inference
- Debian Trixie repurposed as lightweight node instead of main hypervisor

---

# Changelog
### 2026‑02‑21
- Initial documentation created
- Updated to reference Debian 13 (Trixie) as current VM host

