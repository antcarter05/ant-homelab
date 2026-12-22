# Log Retention Plan

This document defines the **proposed** log retention and rotation policy for ant-homelab. It preserves the original targets while distinguishing policy from settings that have actually been deployed and tested.

## Retention Targets

| Tier | Target | Purpose | Deployment status |
| --- | --- | --- | --- |
| Hot storage | 30 days | Recent troubleshooting, health checks, and security investigations | Policy documented; enforcement not verified |
| Cold storage | 180 days | Historical troubleshooting and trend review | Policy documented; archival process not verified |

Retention is subject to available storage, log volume, privacy requirements, and the capabilities of each collection system. These targets do not imply that all events are currently retained for those periods.

## Rotation and Export

| Source | Original plan | Implementation note |
| --- | --- | --- |
| Debian `journald` | Weekly rotation | Configure and verify journal size/time limits; journald may rotate by size rather than a fixed weekly schedule |
| Windows Event Log | Monthly export | Export selected logs to a protected archive and verify readability |
| VM guest logs | Apply the appropriate guest OS policy | Avoid duplicating sensitive logs into the public repository |
| Future Wazuh/Grafana pipeline | To be determined | Define retention after collection services are confirmed operational |

## Systems in Scope

- **HP 15-ay041wm:** Windows 7, Windows 8.1, Windows 10 LTSC, Windows 11 LTSC, and Debian 13. Prioritize preservation of recovery evidence from the aging HDD.
- **HP 15-fd1095cl:** Windows 11, Debian, and three Disk2VHD-derived Windows 7, 8.1, and 10 VMs.
- **HP Laptop 14-dq0xxx:** Windows 11 IoT Enterprise LTSC 2024 on Kingston TY2964 storage.

The three migrated VMs have successfully booted, communicated over the home network, and transferred files to the older HP. 


## Related Documentation

- [Grafana Dashboard Plan](grafana-dashboard-plan.md)
- [Architecture Overview](../../architecture/overview.md)
- [Endpoints](../../endpoints/)
- [Virtualization](../../virtualization/)
- [Documentation](../)

## Status

**Planning updated.** The original 30-day hot / 180-day cold retention targets and journald / Windows export intentions are preserved. Deployment and verification remain to be documented.
