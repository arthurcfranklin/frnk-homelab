
# Backup & Recovery

[Home](../README.md) · [Infrastructure](infrastructure.md)

## Backup Strategy

The laboratory implemented infrastructure-level and application-level backups to reduce operational risks during maintenance, configuration changes, and service migrations.

## Infrastructure Backups

Proxmox vzdump was used to create compressed backups of virtual machines and Linux containers.

| Workload | Backup Method | Compression |
| --- | --- | --- |
| Zabbix | LXC backup | Zstandard |
| Passbolt | QEMU VM backup | Zstandard |
| Grafana | LXC backup | Zstandard |
| AdGuard Home | LXC backup | Zstandard |

VMware snapshots were also created before significant hypervisor maintenance and configuration changes.

Snapshots were used as temporary rollback points rather than independent backups.

## Application Backups

Passbolt application backups were created before and after the internal domain migration.

The backup scope included:

- MariaDB database exports.
- Application configuration files.
- GPG and JWT key material.
- Nginx and PHP configuration.
- Network and system configuration.
- TLS certificate configuration in the post-migration backup.

Application backup archives were encrypted using GPG with AES-256 and protected by a dedicated passphrase.

## Integrity Verification

| Validation | Method |
| --- | --- |
| File integrity | SHA-256 checksums |
| Compressed archives | Zstandard and Gzip integrity tests |
| Virtual machine backups | VMA verification |
| Encrypted archives | Decryption and archive inspection |
| File transfers | Source and destination checksum comparison |

Backup integrity checks were completed successfully for the validated archives.

## Recovery Strategy

Selected Passbolt recovery credentials were maintained independently in Bitwarden.

Application-level credential recovery was successfully performed during the internal domain migration.

However, a complete infrastructure restoration from backup was not performed.

## Limitations

- Backups remained on the same physical workstation.
- No independent backup server.
- No off-site backup strategy.
- No automated retention policy.
- No validated RPO or RTO.
- No complete disaster recovery exercise.
- No completed 3-2-1 backup strategy.

## Decommissioning

Infrastructure backups, application archives, snapshots, and laboratory recovery credentials were removed during the controlled decommissioning process.

No backup archives, database exports, encryption keys, or recovery kits are intentionally included in this repository.

## Related Documentation

- [Infrastructure](infrastructure.md)
- [Security](security.md)
- [Decommissioning](decommissioning.md)

---

FRNK HOME LAB v1.0.0 | Historical Infrastructure Documentation
