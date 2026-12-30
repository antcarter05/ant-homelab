# Documentation Meta

## Scope & Status
- **Repository:** `ant-homelab` (`documentation/README.md`)
- **Status:** Active index reflecting the current baseline alongside planned roadmap sections.
- **Environment Summary:** Laptop-based homelab centered on the **HP 15-fd1095cl** host (running migrated **Windows 7**, **Windows 8.1**, and **Windows 10 LTSC** VMs via Disk2VHD from the legacy **HP 15-ay041wm**), Debian/Linux hosts, and local SMB/file-sharing workflows.

## What This Folder Contains
- **OneNote documentation overview:** Notes on notebook structure and how field/troubleshooting logs tie back to GitHub.
- **Meta documentation:** Index conventions, verification standards ("Verified / Active" vs. "Planned / Roadmap"), and link rules.
- **Internal documentation structure:** Subdirectories for operational procedures and security models:
  - `runbooks/` — Day-2 maintenance, updates, recovery, and migration procedures.
  - `security/` — Backup policy, endpoint controls, threat modeling, trust boundaries, update cadence, and VLAN design.

## Verification Standard
- **Verified / Active:** Hardware, OS migrations, local file-sharing checks, and update cadences confirmed in the lab.
- **Planned / Roadmap:** Controls and infrastructure not yet verified deployed in this repository (including **Wazuh**, **Prometheus**, **Grafana**, **WireGuard**, **VLANs**, and future tower hardware).

## Related Documentation
- [OneNote Integration](./onenote.md)
- [Project Board](./project-board.md)
