
# Security & Access Management

[Home](../README.md) · [Security Architecture](../diagrams/security-architecture.md)

## Security Controls

| Control | Implementation |
| --- | --- |
| Network isolation | Private VMware NAT network |
| Container isolation | Unprivileged LXC containers |
| Mandatory access control | AppArmor |
| Remote administration | OpenSSH |
| Web encryption | HTTPS with trusted TLS certificates |
| Credential management | Passbolt CE |
| Recovery credentials | Bitwarden |
| API authentication | Dedicated service accounts and tokens |
| Backup encryption | GPG AES-256 |

## Credential Management

Passbolt CE 5.19.0 was deployed as the centralized credential management platform for laboratory services.

Credentials were organized into seven functional categories:

- Infrastructure.
- Network & DNS.
- Monitoring & Observability.
- Security.
- Automation.
- External Services.
- API Tokens & Integrations.

![Passbolt Workspace](../screenshots/passbolt/01-workspace.png)

Selected recovery credentials were maintained independently in Bitwarden to avoid complete dependency on Passbolt availability.

## API Authentication

| Integration | Access Control |
| --- | --- |
| Zabbix to Proxmox | Privilege-separated API token and custom audit role |
| Grafana to Zabbix | Dedicated service account and restricted API role |
| ACME to Cloudflare | Dedicated zone-scoped DNS API tokens |

API permissions were restricted according to each integration's operational requirements.

Token rotation and permission validation were performed during the infrastructure lifecycle.

## TLS Certificate Management

Publicly trusted TLS certificates were issued through Let's Encrypt using ACME DNS-01 validation and Cloudflare DNS.

| Service | Certificate Management |
| --- | --- |
| Proxmox VE | Native ACME |
| Zabbix | Certbot and Apache |
| Grafana | Certbot and Nginx |
| Passbolt | Certbot and Nginx |
| AdGuard Home | Certbot |

Certificate issuance did not require public exposure of internal application interfaces.

Automated renewal was configured, and renewal dry-run tests were performed. Successful unattended renewal over a complete certificate lifecycle was not established.

## Host Security

Windows virtualization-based security was retained despite its impact on nested virtualization.

The Passbolt virtual machine operated through QEMU software emulation rather than requiring the workstation's security controls to be disabled.

LXC containers remained unprivileged with host AppArmor enforcement.

## Security Limitations

- No TLS encryption for Zabbix agent communication.
- No dedicated management VLAN.
- No centralized security event monitoring.
- No independent disaster recovery infrastructure.
- Container nesting increased namespace exposure.
- No formal penetration testing or security compliance assessment.

## Security Decommissioning

| Action | Recorded Result |
| --- | --- |
| TLS certificates revoked | 5 |
| ACME accounts deactivated | 10 |
| Cloudflare API tokens revoked | 6 |
| Proxmox monitoring service account | Removed |
| Laboratory recovery credentials | Removed |
| Internal DNS configuration | Removed |

No credential values, private keys, API secrets, or recovery kits are intentionally included in the repository.

## Related Documentation

- [Networking](networking.md)
- [Monitoring](monitoring.md)
- [Backup and Recovery](backup-recovery.md)
- [Decommissioning](decommissioning.md)

---

FRNK HOME LAB v1.0.0 | Historical Infrastructure Documentation
