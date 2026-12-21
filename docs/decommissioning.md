
# Infrastructure Decommissioning

[Home](../README.md) · [Security](security.md)

## Overview

FRNK HOME LAB v1.0 was decommissioned in December 2026 following the decision to discontinue laboratory operations on the personal workstation and reserve future deployments for dedicated hardware.

The decommissioning process focused on credential revocation, infrastructure removal, network cleanup, and preservation of technical documentation.

## Security Cleanup

| Action | Result |
| --- | --- |
| TLS certificate revocation | 5 certificates revoked |
| ACME account deactivation | 10 accounts deactivated |
| Cloudflare API token revocation | 6 tokens revoked |
| Proxmox monitoring API token | Removed |
| Proxmox monitoring service account | Removed |
| Certificate renewal services | Disabled |
| Laboratory recovery credentials | Removed |

The internal Grafana integration token was not separately revoked before the Zabbix environment was deleted.

## Infrastructure Removal

- Shutdown of virtual machines and containers.
- Removal of the Proxmox virtual environment.
- Removal of virtual disks and snapshots.
- Removal of infrastructure and application backups.
- Removal of local laboratory directories.
- Removal of synchronized laboratory files from cloud storage.

## Network Cleanup

| Component | Final State |
| --- | --- |
| VMware virtual network adapters | Removed |
| VMware NAT Service | Stopped and disabled |
| VMware DHCP Service | Stopped and disabled |
| VMware Bridge Protocol | Disabled on physical adapters |
| Laboratory NRPT rule | Removed |
| Laboratory public DNS records | Removed |
| Windows DNS cache | Cleared |

VMware Workstation Pro remained installed without additional virtual network interfaces.

## Credential and Client Cleanup

Laboratory-specific data was removed from the following applications:

- Bitwarden.
- Termius.
- OpenSSH known hosts.
- Browser history and extensions.

Personal and corporate credentials were preserved.

## Post-Decommissioning Validation

The following checks were performed:

- Absence of VMware virtual network adapters.
- Absence of running virtual machine processes.
- Removal of identified laboratory directories.
- Verification of disabled VMware network services.
- Verification of physical adapter bindings.
- Public DNS resolution.
- External HTTPS connectivity.
- Persistence of network cleanup after workstation reboot.

## Preserved Assets

The following assets were retained:

- Personal domain registration and DNS zone.
- Personal accounts and unrelated credentials.
- Windows security configuration.
- VMware Workstation Pro installation.
- Reviewed infrastructure screenshots.
- Technical documentation and architecture diagrams.

## Validation Limitations

The decommissioning process used administrative removal and targeted verification procedures.

Forensic data erasure, independent verification of cloud-side deletion, and exhaustive historical log removal were outside the validated scope.

## Final Status

| Parameter | Status |
| --- | --- |
| Infrastructure lifecycle | Decommissioned |
| Operational services | Discontinued |
| Project version | 1.0.0 |
| Decommissioning date | December 2026 |
| Documentation | Preserved |
| Future deployment | Dedicated hardware |

## Related Documentation

- [Architecture](architecture.md)
- [Security](security.md)
- [Backup and Recovery](backup-recovery.md)
- [Roadmap](../ROADMAP.md)

---

FRNK HOME LAB v1.0.0 | Historical Infrastructure Documentation
