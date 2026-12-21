# **FRNK** Homelab

### Infrastructure & IT Operations

Virtualization · Networking · Monitoring · Observability · Security


![Version](https://img.shields.io/badge/version-1.0.0-blue?style=flat)
![Status](https://img.shields.io/badge/status-Decommissioned-lightgrey?style=flat)
[![License: MIT](https://img.shields.io/badge/license-MIT-green?style=flat)](LICENSE)

![Proxmox VE](https://img.shields.io/badge/Proxmox_VE-E57000?style=flat&logo=proxmox&logoColor=white)
![VMware](https://img.shields.io/badge/VMware-607078?style=flat&logo=vmware&logoColor=white)
![Windows 11](https://img.shields.io/badge/Windows_11-0078D4?style=flat)
![Ubuntu](https://img.shields.io/badge/Ubuntu-E95420?style=flat&logo=ubuntu&logoColor=white)
![Debian](https://img.shields.io/badge/Debian-A81D33?style=flat&logo=debian&logoColor=white)
![AlmaLinux](https://img.shields.io/badge/AlmaLinux-1D6DAB?style=flat&logo=almalinux&logoColor=white)

![Zabbix](https://img.shields.io/badge/Zabbix-D40000?style=flat)
![Grafana](https://img.shields.io/badge/Grafana-F46800?style=flat&logo=grafana&logoColor=white)
![Passbolt](https://img.shields.io/badge/Passbolt-585CE5?style=flat&logo=passbolt&logoColor=white)
![AdGuard Home](https://img.shields.io/badge/AdGuard_Home-68BC71?style=flat&logo=adguard&logoColor=white)
![LibreNMS](https://img.shields.io/badge/LibreNMS-lightgrey?style=flat)

![Cloudflare](https://img.shields.io/badge/Cloudflare-F38020?style=flat&logo=cloudflare&logoColor=white)
![Let's Encrypt](https://img.shields.io/badge/Let's_Encrypt-003A70?style=flat&logo=letsencrypt&logoColor=white)
![NGINX](https://img.shields.io/badge/NGINX-009639?style=flat&logo=nginx&logoColor=white)
![Apache](https://img.shields.io/badge/Apache-D22128?style=flat&logo=apache&logoColor=white)

![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat&logo=mysql&logoColor=white)
![MariaDB](https://img.shields.io/badge/MariaDB-003545?style=flat&logo=mariadb&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat&logo=sqlite&logoColor=white)
![PHP](https://img.shields.io/badge/PHP-777BB4?style=flat&logo=php&logoColor=white)
![OpenSSH](https://img.shields.io/badge/OpenSSH-333333?style=flat)


**English (US)** | [Português (Brasil)](README.pt-BR.md)

</div>

---

## Overview

FRNK HOME LAB was a self-hosted infrastructure project designed to develop practical skills in virtualization, Linux administration, networking, monitoring, access management and infrastructure operations. Its first generation ran on a personal workstation and was decommissioned in December 2026. This repository preserves its architecture, implementation decisions and operational evidence.

## Infrastructure Architecture

[![FRNK HOME LAB — infrastructure architecture](diagrams/infrastructure-overview.svg)](diagrams/infrastructure-overview.svg)

*Historical architecture of version 1.0.0. LibreNMS was partially deployed; the dashed border identifies that workload.*

Detailed diagrams: [Architecture](diagrams/architecture.md) · [Network topology](diagrams/network-topology.md) · [Security](diagrams/security-architecture.md) · [Service integration](diagrams/service-integration.md).

## Objectives

- Provision and administer Linux virtual machines and containers.
- Implement centralized DNS, monitoring and credential management.
- Integrate services using restricted API credentials and trusted TLS certificates.
- Validate maintenance, backup integrity and controlled decommissioning procedures.

## Technology Stack

| Layer | Technologies |
| --- | --- |
| Physical host | Acer Nitro 5, Intel Core i7-10750H, 16 GB DDR4, Windows 11 |
| Virtualization | VMware Workstation Pro, Proxmox VE 9.3.1, LXC, QEMU |
| Operating systems | Ubuntu Server 24.04 LTS, Debian 13, AlmaLinux 9 |
| Monitoring | Zabbix 7.0.32 LTS, Grafana 13.4.0, LibreNMS (partial) |
| Security | Passbolt CE 5.19.0, Bitwarden, AppArmor, OpenSSH |
| Networking | VMware NAT, Linux bridge, AdGuard Home, Windows NRPT |
| Web and TLS | Apache, Nginx, Let's Encrypt, Certbot, Cloudflare DNS |
| Databases | MySQL, MariaDB, SQLite |
| Storage and backup | LVM-Thin, directory storage, vzdump, Zstandard, GPG |

## Infrastructure Inventory

| ID | Workload | IPv4 | vCPU | RAM | Disk |
| --- | --- | --- | ---: | ---: | ---: |
| — | Proxmox host | 192.168.209.20 | 6 | 10 GiB | 120 GB |
| CT 100 | Zabbix | 192.168.209.21 | 2 | 3 GiB | 30 GiB |
| VM 101 | Passbolt | 192.168.209.22 | 2 | 2 GiB | 20 GiB |
| CT 102 | Grafana | 192.168.209.23 | 2 | 1 GiB | 8 GiB |
| CT 103 | AdGuard Home | 192.168.209.24 | 1 | 512 MiB | 4 GiB |
| CT 104 | LibreNMS (partial) | 192.168.209.25 | 2 | 2 GiB | 20 GiB |

Guest allocations are configured limits, not simultaneous resource consumption. The single-node cluster used unprivileged containers and a Passbolt VM running under QEMU software emulation because nested KVM was unavailable with the retained Windows security configuration.

## Proxmox VE

The single-node cluster `DC-FRNK-HOMELAB` hosted the Linux workloads using directory storage and LVM-Thin.

![Datacenter summary](screenshots/proxmox/01-datacenter-summary.png)

![Cluster](screenshots/proxmox/02-datacenter-cluster.png)

<details>
<summary>Additional hypervisor screenshots</summary>

![Datacenter resources](screenshots/proxmox/03-datacenter-resources.png)
![Datacenter storage](screenshots/proxmox/04-datacenter-storage.png)
![Node summary](screenshots/proxmox/05-node-summary.png)
![Passbolt VM](screenshots/proxmox/06-passbolt-vm.png)
![Grafana container](screenshots/proxmox/07-grafana-container.png)
![AdGuard container](screenshots/proxmox/08-adguard-container.png)

</details>

## Monitoring & Observability

Zabbix collected system metrics through passive Agent 2 checks and Proxmox API requests. Grafana was connected to Zabbix through a restricted API account.

| Recorded Zabbix configuration | Count |
| --- | ---: |
| Monitored hosts | 5 |
| Configured items | 635 |
| Configured triggers | 279 |
| Host groups | 8 |

![Monitored hosts](screenshots/zabbix/01-monitoring-hosts.png)
![Proxmox monitoring dashboard](screenshots/zabbix/06-proxmox-host-dashboard.png)

<details>
<summary>Additional Zabbix screenshots</summary>

![Problems](screenshots/zabbix/02-monitoring-problems.png)
![Latest data](screenshots/zabbix/03-monitoring-latest-data.png)
![Data collection hosts](screenshots/zabbix/04-data-collection-hosts.png)
![Host groups](screenshots/zabbix/05-host-groups.png)

</details>

### Grafana Dashboards

> **Telemetry disclosure:** The following three dashboards use synthetic data for a controlled seven-day scenario. Their availability, performance and traffic values are illustrative, not measured historical telemetry. The Zabbix API integration itself was implemented and validated separately.

![Infrastructure overview](screenshots/grafana/01-infrastructure-overview.png)
![Servers and resources](screenshots/grafana/02-servers-and-resources.png)
![Network and services](screenshots/grafana/03-network-and-services.png)

## Networking & DNS

The laboratory used the private subnet `192.168.209.0/24` NAT gateway `192.168.209.2` and Proxmox bridge `vmbr0`. AdGuard Home provided internal DNS rewrites for `arthurfranklin.net.br` and DNS-over-HTTPS upstream resolution. Windows NRPT directed laboratory-domain queries to the internal resolver without changing the physical adapter DNS settings.

![AdGuard dashboard](screenshots/adguard/01-dashboard.png)
![DNS rewrites](screenshots/adguard/02-dns-rewrites.png)

## Security & Access Management

Passbolt provided centralized laboratory credential management. Selected recovery credentials were stored separately in Bitwarden. Dedicated API accounts, scoped DNS tokens and ACME DNS-01 validation enabled restricted integrations and trusted HTTPS without exposing internal application endpoints publicly.

![Passbolt workspace](screenshots/passbolt/01-workspace.png)

Zabbix agent traffic remained unencrypted. The environment did not implement management VLANs, high availability or formal penetration testing.

## Backup & Recovery

Infrastructure backups used vzdump and Zstandard. Passbolt application archives included database and configuration exports encrypted with GPG AES-256. Archive integrity, checksums and decryption were validated; a complete restoration and independent disaster recovery strategy were not established.

## Engineering Challenges

| Challenge | Resolution |
| --- | --- |
| Nested virtualization unavailable | Retained Windows security and used QEMU TCG for Passbolt |
| Guest CPU compatibility | Selected a compatible x86-64-v2 CPU profile |
| LXC logging restrictions | Used journal-based log collection while retaining AppArmor |
| Internal trusted HTTPS | Implemented DNS-01 certificate validation |
| Credential service recovery | Maintained independent recovery credentials and encrypted archives |

## Lifecycle & Decommissioning

Version 1.0.0 is decommissioned. Five TLS certificates were revoked, ten ACME accounts deactivated and six Cloudflare API tokens revoked. Virtual workloads, identified backups, laboratory credentials and workstation network configurations were removed. These administrative checks do not establish forensic erasure. Future deployments are planned for dedicated hardware.

## Technical Documentation

| Document | Scope |
| --- | --- |
| [Architecture](docs/architecture.md) | Design decisions and system architecture |
| [Infrastructure](docs/infrastructure.md) | Host and workload provisioning |
| [Networking](docs/networking.md) | Addressing, DNS and connectivity |
| [Monitoring](docs/monitoring.md) | Zabbix and Grafana integrations |
| [Security](docs/security.md) | Access controls and certificate lifecycle |
| [Backup & Recovery](docs/backup-recovery.md) | Backup methods and validation |
| [Decommissioning](docs/decommissioning.md) | Shutdown, cleanup and limitations |

[Changelog](CHANGELOG.md) · [Roadmap](ROADMAP.md)

---

Developed by **Arthur Franklin** · [Português](README.pt-BR.md) · [MIT License](LICENSE)
