# Windows LTSC Update Runbook

## Frequency
- Monthly cumulative updates
- Manual driver updates only

---

## Steps
1. Open Windows Update
2. Install cumulative update
3. Reboot
4. Verify:
   - Defender
   - WireGuard
   - Wazuh agent
   - Network connectivity

---

## Post‑Update Checks
- Event Viewer → System
- Event Viewer → Application
- Reliability Monitor

