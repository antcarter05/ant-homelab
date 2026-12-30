# Project Board

## Scope & Status
- **Repository:** `ant-homelab` (`documentation/project-board.md`)
- **Status:** Active tracker separating **Verified / Completed** homelab milestones from **In Progress** and **Planned / Roadmap** work.
- **Environment:** Laptop-based homelab centered on the **HP 15-fd1095cl** host (running migrated **Windows 7**, **Windows 8.1**, and **Windows 10 LTSC** VMs via Disk2VHD from the legacy **HP 15-ay041wm**), Debian/Linux installations, and local SMB/file-sharing workflows.

## Completed / Verified
- [x] **Hardware Transition:** Migrated primary virtualization host workload from the legacy **HP 15-ay041wm** to the **HP 15-fd1095cl**.
- [x] **VM Migrations (Disk2VHD):** Successfully migrated **Windows 7**, **Windows 8.1**, and **Windows 10 LTSC** virtual machines to the HP 15-fd1095cl host.
- [x] **Documentation Audit — Runbooks:** Updated operational runbooks (`vm-migration-runbook.md`, `windows-ltsc-update-runbook.md`, `wireguard-key-rotation-runbook.md`, `debian-update-runbook.md`) with environment context and "Verified vs. Planned" standards.
- [x] **Documentation Audit — Security:** Updated security policies and models (`backup-strategy.md`, `endpoint-security-model.md`, `threat-model.md`, `trust-boundaries.md`, `update-strategy.md`, `vlan-security-model.md`).
- [x] **Documentation Split:** Established public portfolio (GitHub) vs. private operational notebook (OneNote) workflow.

## In Progress
- [ ] **Documentation Meta Audit:** Finalize `documentation/README.md`, `documentation/onenote.md`, and `documentation/project-board.md` commits.
- [ ] **Link & Path Verification:** Verify all relative Markdown links across `documentation/`, `documentation/runbooks/`, and `documentation/security/`.
- [ ] **Debian Host Verification:** Record exact Debian release and boot arrangement on the **HP 15-fd1095cl** host.

## Planned / Future Roadmap (Not Yet Deployed)
- [ ] **Network Segmentation (VLANs):** Implement VLAN 10–60 design (Admin, Trusted, IoT, Guest, Servers, VPN) on managed switch/router hardware.
- [ ] **Remote Access (WireGuard):** Deploy `wg0` overlay tunnel and apply the 90-day key rotation runbook.
- [ ] **SIEM / Endpoint Monitoring (Wazuh):** Deploy Wazuh manager and enroll active Linux/Windows endpoints.
- [ ] **Observability (Prometheus / Grafana):** Stand up metrics collection and dashboards for host/VM health.
- [ ] **Hardware Expansion:** Transition core lab services and storage to dedicated tower/server hardware with automated offsite backups.

## Related Documentation
- [Documentation Meta](./README.md)
- [OneNote Internal Documentation](./onenote.md)
