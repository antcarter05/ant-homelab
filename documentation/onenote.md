# OneNote Internal Documentation

## Scope & Status
- **Repository:** `ant-homelab` (`documentation/onenote.md`)
- **Status:** Active documentation workflow separating public portfolio artifacts (GitHub) from private operational details (OneNote).
- **Environment:** Supports the current laptop-based homelab centered on the **HP 15-fd1095cl** host (running migrated **Windows 7**, **Windows 8.1**, and **Windows 10 LTSC** VMs via Disk2VHD from the legacy **HP 15-ay041wm**), Debian/Linux installations, and future homelab expansions.

## Notebook Overview
- **Name:** Homelab Internal Documentation
- **Location:** OneDrive (Microsoft Account)
- **Purpose:** Private sysadmin runbook and sensitive configuration vault

## What OneNote Stores (Private / Internal)
### Active / Ongoing
- IP addresses and local network maps
- Firewall rules and port notes
- Bootloader logs (GRUB/EFI troubleshooting) and partition UUIDs
- Troubleshooting logs, screenshots, and device-specific quirks (HP 15-ay041wm vs. HP 15-fd1095cl)
- Update notes and ESU/Premium Assurance notes
- VM internal notes and Disk2VHD migration records
- Router details and sensitive configuration snapshots

### Security Handling Note & Planned Items
- **Credentials & Passwords:** Avoid storing plaintext passwords or raw private keys in general notes—use a dedicated password manager where possible, keeping only non-secret references or recovery pointers in OneNote.
- **Planned / Future Roadmap (Store Private Details Once Deployed):**
  - VPN configurations and WireGuard keys
  - Wazuh agent keys and manager enrollment notes

## What GitHub Stores (Public Portfolio)
- Public documentation and repository index
- OS summaries and hardware lifecycle context
- Architecture overviews and virtualization layouts (including Disk2VHD migration outcomes)
- Operational runbooks and hardening guides
- Networking plans, security models, and upgrade roadmaps
- Non-sensitive configuration examples and templates

## Why This Split Exists
- **GitHub** serves as a clean, public technical portfolio demonstrating structure, methodology, and verified progress.
- **OneNote** serves as the private operational notebook for internal details that should never be committed publicly.
- This separation mirrors standard enterprise documentation workflows.

## Related Documentation
- [Documentation Meta](./README.md)
- [Project Board](./project-board.md)

