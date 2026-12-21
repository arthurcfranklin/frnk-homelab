
# Changelog

All notable changes to FRNK HOME LAB are documented in this file.

The versioning scheme follows Semantic Versioning (SemVer).

## [1.0.0] - 2026-12-21

### Infrastructure

- Deployed Proxmox VE 9.3.1 on VMware Workstation Pro.
- Established the DC-FRNK-HOMELAB single-node cluster.
- Provisioned four LXC containers and one QEMU virtual machine.
- Implemented directory and LVM-Thin storage.

### Networking

- Configured private IPv4 networking and static addressing.
- Deployed AdGuard Home for centralized DNS resolution.
- Implemented internal DNS rewrites and DNS-over-HTTPS.
- Configured Windows NRPT for conditional DNS resolution.

### Monitoring

- Deployed Zabbix Server and Zabbix Agent 2.
- Integrated Proxmox monitoring through an authenticated API.
- Integrated Grafana with the Zabbix API.
- Developed three infrastructure visualization dashboards.
- Partially deployed LibreNMS.

### Security

- Deployed Passbolt Community Edition.
- Implemented dedicated service accounts and restricted API tokens.
- Configured trusted TLS certificates using ACME DNS-01.
- Preserved Windows security controls.
- Implemented encrypted application backups.

### Maintenance

- Resolved virtual CPU compatibility issues.
- Improved virtual storage identification.
- Remediated Linux container logging restrictions.
- Applied operating system and kernel updates.
- Validated backup archive integrity.

### Documentation

- Added bilingual README files (EN-US and PT-BR).
- Added four Mermaid architecture diagrams.
- Added seven technical documentation files.
- Preserved twenty reviewed infrastructure screenshots.

### Lifecycle

- Decommissioned the first-generation infrastructure.
- Revoked five TLS certificates and six Cloudflare API tokens.
- Deactivated ten ACME accounts.
- Removed virtual workloads, backups, and laboratory credentials.
- Removed laboratory-specific workstation network configurations.

Version 1.0.0 represents the final documented state of the first-generation FRNK HOME LAB infrastructure.
