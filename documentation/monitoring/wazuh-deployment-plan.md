
---

# 📊 MONITORING PLANS  
Folder: `/documentation/monitoring/`

---

## 📄 **/documentation/monitoring/wazuh-deployment-plan.md**

```markdown
# Wazuh Deployment Plan

## Components
- Wazuh Manager
- Wazuh Indexer
- Wazuh Dashboard
- Agents on all endpoints

---

## Deployment (Future Tower)
- Debian or Rocky Linux
- Systemd services
- Reverse proxy (optional)

---

## Agent Coverage
- Windows 7
- Windows 8.1
- Windows 10 LTSC
- Windows 11 LTSC
- Debian Trixie

---

## Logs Collected
- Sysmon (Windows)
- journald (Linux)
- Firewall logs
- WireGuard logs
