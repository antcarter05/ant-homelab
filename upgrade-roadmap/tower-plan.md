# Tower Upgrade Roadmap

## Goals
- Replace laptop‑based virtualization
- Run full SIEM (Wazuh)
- Run monitoring stack (Prometheus + Grafana)
- Run pfSense on dedicated hardware
- Run Docker containers
- Run local AI inference (7B–70B models)
- Provide stable 24/7 uptime

---

# Planned Hardware
- CPU: Ryzen 7600X3D
- RAM: 64–128GB DDR5
- Storage:
  - NVMe SSD (OS)
  - NVMe SSD (VMs)
  - SATA SSD (bulk storage)
- GPU: TBD (for AI inference)
- PSU: 80+ Gold
- Case: Airflow‑optimized mid‑tower

---

# Planned Virtual Machines
- Wazuh server
- Prometheus
- Grafana
- Windows Server
- Debian servers
- pfSense (dedicated)
- Docker containers
- AI inference node

---

# Benefits
- Full SIEM capability
- Real monitoring stack
- Multiple VMs simultaneously
- Fast indexing
- Stable 24/7 uptime
- Local AI inference
- Clean separation of workloads

---

# Migration Plan
1. Build tower hardware  
2. Install Debian or Proxmox  
3. Migrate Wazuh server  
4. Migrate pfSense  
5. Deploy monitoring stack  
6. Deploy Docker workloads  
7. Migrate AI workloads  
8. Retire laptop‑based virtualization  

---

# Changelog
### 2026‑02‑21
- Initial roadmap created
