# Endpoint Security Model

## Scope & Status
- **Status:** Mixed — baseline hardening and host firewall concepts are part of active lab maintenance, while centralized **Wazuh agent** telemetry, **WireGuard** transport controls, and full **AppArmor** enforcement across all endpoints remain **Planned / Unverified** in the repository.
- **Target Endpoints:** Linux hosts (such as Debian), Windows guests/VMs (including Disk2VHD migrations of Windows 7, Windows 8.1, and Windows 10 LTSC running on the HP 15-fd1095cl host), and future homelab nodes.

## Security Controls

### 1. Hardening (Baseline — Active / Ongoing)
- Keep OS packages, cumulative updates, and hypervisor/guest tools patched on a defined cadence.
- Disable unused services, apply least-privilege accounts, and avoid automated driver pushes inside VMs.
- Protect credentials, keys, and backups with restricted file permissions and offline/encrypted storage.

### 2. Firewall (Baseline — Active / Ongoing)
- Restrict inbound and outbound network traffic to required management, SMB/file-sharing, and service ports.
- Validate host/guest reachability after OS updates, VM migrations, or interface changes.

### 3. AppArmor (Linux MAC — Partial / Verify Per Host)
- **Role:** Mandatory Access Control (MAC) restricting Linux applications to approved file paths, capabilities, and network actions via kernel-enforced profiles (typically in `/etc/apparmor.d/`).
- **Verification:** Check kernel status and loaded profiles (`aa-status` / `apparmor_status`), test new profiles in complain/learning mode before enforcing, and review audit/journal denials before changing policies.

### 4. Wazuh Agent (Planned / Future Roadmap)
- **Role:** Endpoint agent for log collection, file integrity monitoring, inventory/vulnerability checks, configuration assessment, and Active Response reporting to a Wazuh manager.
- **Current State:** Listed in target runbooks/checklists as a planned control; do not treat as verified active until enrollment, client keys, and manager connectivity are confirmed.

### 5. WireGuard (Planned / Future Roadmap)
- **Role:** Encrypted overlay/VPN tunnel for remote and inter-site endpoint connectivity once deployed.
- **Current State:** Planned control; pair with the 90-day key rotation runbook and strict private-key permissions once standing up `wg0`.

## Verification Matrix
| Control | Current State | Primary Verification Method |
| --- | --- | --- |
| Hardening | Active / Ongoing | Update logs, Event Viewer/Reliability Monitor, permission checks |
| Firewall | Active / Ongoing | Port/rule review and cross-host connectivity tests |
| AppArmor | Verify per Linux host | `aa-status` and journal/audit denial checks |
| Wazuh agent | Planned | Manager enrollment and agent state check (post-deployment) |
| WireGuard | Planned | Interface status and `wg show` handshake (post-deployment) |
