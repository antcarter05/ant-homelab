# Windows 10 LTSC Update Runbook

## Environment Context
- **Target System:** Windows 10 Enterprise LTSC
- **Deployment State:** Migrated via Disk2VHD from the HP 15-ay041wm and running as a virtual machine on the HP 15-fd1095cl host.

## Frequency
- **OS & Security Patches:** Monthly cumulative updates (Patch Tuesday cycle)
- **Drivers & Integration Tools:** Manual updates only (avoid automated driver pushes inside the VM)

## Pre-Update Preparation
1. Verify all active work is saved and no file transfers are in progress.
2. Create a VM snapshot or checkpoint on the HP 15-fd1095cl host before applying major cumulative updates.

## Update Steps
1. Open **Settings → Update & Security → Windows Update**.
2. Check for updates and install available cumulative and security updates.
3. Reboot the VM cleanly and confirm it returns to the desktop without boot or virtual disk errors.

## Post-Update Verification (Current Baseline)
1. **Windows Security / Defender:** Confirm real-time protection and definitions are active.
2. **Network Connectivity:** Verify the VM receives an IP address and can reach the local gateway and home network.
3. **File Sharing & Host Communication:** Confirm SMB shares and local network file transfers between the VM, host, and other lab systems function normally.
4. **System Logs & Stability:**
   - **Event Viewer → Windows Logs → System:** Check for new critical errors, disk warnings, or service failures.
   - **Event Viewer → Windows Logs → Application:** Check for recurring application crashes.
   - **Reliability Monitor:** Verify there are no unexpected stability drops post-reboot.

## Planned / Conditional Checks (Future Roadmap)
*Enable these checks once the corresponding monitoring and remote-access agents are deployed in the homelab:*
- [ ] **Wazuh Agent:** Confirm the Wazuh service is running and reporting telemetry to the SIEM manager.
- [ ] **WireGuard:** Verify tunnel interface status and handshake connectivity (if configured on this guest).
