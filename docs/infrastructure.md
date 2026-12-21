
# Infrastructure

[Home](../README.md) · [Architecture](architecture.md)

## Overview

FRNK HOME LAB v1.0 operated on a single-node Proxmox VE cluster hosted within VMware Workstation Pro on Windows 11.

## Hypervisor

| Parameter | Configuration |
| --- | --- |
| Platform | Proxmox VE 9.3.1 |
| Kernel | 7.0.14-35-pve |
| Datacenter | DC-FRNK-HOMELAB |
| Node | PMX-FRNK-01 |
| CPU | 6 vCPUs |
| Memory | 10 GiB |
| Virtual disk | 120 GB |
| BIOS | Legacy BIOS |
| Cluster | Single node |
| Network bridge | vmbr0 |

![Node Overview](../screenshots/proxmox/05-node-summary.png)

## Virtual Infrastructure

| ID | Service | Type | OS | vCPU | RAM | Disk |
| --- | --- | --- | --- | ---: | ---: | ---: |
| 100 | Zabbix | LXC | Ubuntu 24.04 LTS | 2 | 3 GiB | 30 GiB |
| 101 | Passbolt | VM | Debian 13 | 2 | 2 GiB | 20 GiB |
| 102 | Grafana | LXC | Ubuntu 24.04 LTS | 2 | 1 GiB | 8 GiB |
| 103 | AdGuard Home | LXC | Ubuntu 24.04 LTS | 1 | 512 MiB | 4 GiB |
| 104 | LibreNMS | LXC | AlmaLinux 9 | 2 | 2 GiB | 20 GiB |

LibreNMS remained partially deployed and was stopped during the final operational snapshot.

## Container Configuration

All four LXC containers shared the following configuration:

- Unprivileged execution.
- Nesting enabled.
- Host AppArmor enforcement.
- LVM-Thin root filesystem.
- Static IPv4 addressing.
- Network interface attached to vmbr0.
- Proxmox network interface firewall enabled.

Nesting was enabled to address compatibility requirements, with an associated increase in namespace exposure.

## Passbolt Virtual Machine

| Parameter | Configuration |
| --- | --- |
| Operating system | Debian 13 |
| CPU model | x86-64-v2 |
| Machine type | i440fx |
| BIOS | SeaBIOS |
| Memory | 2048 MiB |
| Ballooning | Disabled |
| SCSI controller | VirtIO SCSI Single |
| Disk discard | Enabled |
| I/O thread | Enabled |
| Network adapter | VirtIO |
| QEMU Guest Agent | Enabled |
| KVM acceleration | Disabled |
| Execution engine | QEMU TCG |

![Passbolt Virtual Machine](../screenshots/proxmox/06-passbolt-vm.png)

Hardware-assisted nested virtualization was unavailable under the retained Windows security configuration. Software emulation was used instead of disabling host security controls.

## Storage

| Storage | Type | Content |
| --- | --- | --- |
| local | Directory | ISO images, templates, and backups |
| local-lvm | LVM-Thin | VM disks and container filesystems |

The LVM-Thin pool recorded approximately 19% data utilization and 2% metadata utilization before decommissioning.

Storage maintenance included virtual disk identifier validation, thin pool monitoring, and backup archive integrity checks.

## Service Versions

| Service | Version |
| --- | --- |
| Proxmox VE | 9.3.1 |
| Zabbix | 7.0.32 LTS |
| Grafana | 13.4.0 |
| Passbolt CE | 5.19.0 |
| AdGuard Home | 1.0.2 |
| LibreNMS | 26.12.0 - partial deployment |

## Troubleshooting and Remediation

| Issue | Resolution |
| --- | --- |
| Nested KVM unavailable | QEMU software emulation |
| Guest cryptographic instruction errors | Changed CPU model to x86-64-v2 |
| Virtual disk identification warnings | Enabled VMware disk UUID exposure and adjusted udev configuration |
| LVM-Thin discard behavior | Configured nopassdown |
| LXC logging restrictions | Migrated rsyslog ingestion to imjournal |
| Container compatibility warnings | Enabled nesting |
| Outdated system packages | Applied operating system and kernel updates |

Following the CPU model change, the Passbolt guest completed cryptographic tests without reproducing the previous kernel errors.

Two unexpected hypervisor interruptions were observed during the project. Their root cause was not conclusively established.

## Operational Validation

Validation procedures included:

- System service status checks.
- CPU, memory, and storage monitoring.
- Kernel and system log inspection.
- Network connectivity tests.
- Application health checks.
- API connectivity validation.
- Backup archive integrity verification.

## Limitations

- Single physical host and hypervisor node.
- No hardware-assisted nested KVM acceleration.
- No physical storage redundancy.
- No automatic workload failover.
- Incomplete LibreNMS deployment.

## Related Documentation

- [Architecture](architecture.md)
- [Networking](networking.md)
- [Monitoring](monitoring.md)
- [Backup and Recovery](backup-recovery.md)

---

FRNK HOME LAB v1.0.0 | Historical Infrastructure Documentation
