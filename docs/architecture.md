
# Infrastructure Architecture

[Home](../README.md) · [Architecture Diagram](../diagrams/architecture.md)

## 1. Overview

FRNK HOME LAB v1.0 was designed as a self-hosted, virtualized IT infrastructure integrating Linux system administration, networking, monitoring, observability, credential management, and operational security.

The architecture followed a modular service deployment model, with individual workloads assigned to dedicated virtual machines or Linux containers according to their technical requirements.

The environment was implemented on a personal workstation and decommissioned in December 2026.

This document preserves its architectural decisions, implementation characteristics, technical constraints, and lessons learned.

## 2. Architecture Objectives

The infrastructure was designed around the following objectives:

- Separation of application workloads.
- Centralized infrastructure administration.
- Efficient allocation of computing resources.
- Predictable internal network addressing.
- Centralized DNS resolution.
- Infrastructure monitoring and observability.
- Restricted service-to-service authentication.
- Centralized credential management.
- Publicly trusted TLS certificates for internal services.
- Controlled maintenance and decommissioning procedures.

## 3. Physical Infrastructure

| Component | Specification |
| --- | --- |
| Workstation | Acer Nitro 5 AN517-52-77KZ |
| Processor | Intel Core i7-10750H |
| Physical CPU cores | 6 |
| Logical processors | 12 |
| Installed memory | 16 GB DDR4 |
| Host operating system | Windows 11 |
| Virtualization platform | VMware Workstation Pro |

The workstation provided the physical computing resources required to operate the virtualized infrastructure.

Because the laboratory shared resources with the workstation's primary operating system, resource allocation and workload isolation were important architectural considerations.

## 4. Virtualization Architecture

The virtualization architecture consisted of three execution layers.

| Layer | Component | Responsibility |
| --- | --- | --- |
| L0 | Physical workstation and Windows 11 | Physical hardware and host operating system |
| L1 | VMware Workstation Pro and Proxmox VE | Virtualized infrastructure management |
| L2 | QEMU and LXC workloads | Application and service execution |

### 4.1. Proxmox Virtual Environment

Proxmox VE provided centralized management of virtual machines, Linux containers, storage, networking, and infrastructure resources.

| Parameter | Configuration |
| --- | --- |
| Platform | Proxmox VE 9.3.1 |
| Datacenter | DC-FRNK-HOMELAB |
| Node | PMX-FRNK-01 |
| Cluster model | Single node |
| Allocated processors | 6 vCPUs |
| Allocated memory | 10 GiB |
| Virtual disk capacity | 120 GB |
| Network bridge | vmbr0 |
| Storage backend | Directory and LVM-Thin |

The cluster operated with a single voting node and maintained quorum during normal operation.

The architecture did not provide high availability, physical redundancy, or automatic workload failover.

![Datacenter Overview](../screenshots/proxmox/01-datacenter-summary.png)

![Cluster Configuration](../screenshots/proxmox/02-datacenter-cluster.png)

### 4.2. Workload Virtualization

Two workload virtualization models were implemented.

#### Linux Containers

LXC containers were selected for services that did not require an independent guest kernel.

The container model provided:

- Reduced memory overhead.
- Efficient resource utilization.
- Independent application environments.
- Simplified provisioning.
- Centralized lifecycle management.

All deployed containers were configured as unprivileged containers.

Container nesting was enabled to address compatibility requirements while retaining the host's AppArmor enforcement.

#### Virtual Machines

A dedicated QEMU virtual machine was selected for Passbolt to provide an independent guest operating system and kernel.

The virtual machine used Debian 13 with dedicated virtual storage, network interfaces, and allocated memory.

Hardware-assisted nested virtualization was unavailable under the retained Windows security configuration.

Consequently, the Passbolt virtual machine operated through QEMU software emulation using the Tiny Code Generator (TCG), with KVM acceleration disabled.

This decision preserved the workstation's security configuration at the cost of reduced virtual machine performance.

## 5. Workload Architecture

| ID | Workload | Type | Responsibility | Final Status |
| --- | --- | --- | --- | --- |
| 100 | Zabbix | LXC | Infrastructure monitoring | Operational |
| 101 | Passbolt | VM | Credential management | Operational |
| 102 | Grafana | LXC | Observability and visualization | Operational |
| 103 | AdGuard Home | LXC | Internal DNS resolution | Operational |
| 104 | LibreNMS | LXC | Network monitoring | Partial deployment |

The final status represents the environment before decommissioning.

LibreNMS was provisioned and its application dependencies were installed. However, application initialization and monitoring integration were not completed.

![Virtual Infrastructure](../screenshots/proxmox/03-datacenter-resources.png)

## 6. Resource Allocation

| Workload | vCPU | Memory | Virtual Disk |
| --- | ---: | ---: | ---: |
| Zabbix | 2 | 3 GiB | 30 GiB |
| Passbolt | 2 | 2 GiB | 20 GiB |
| Grafana | 2 | 1 GiB | 8 GiB |
| AdGuard Home | 1 | 512 MiB | 4 GiB |
| LibreNMS | 2 | 2 GiB | 20 GiB |
| **Total configured** | **9** | **8.5 GiB** | **82 GiB** |

Configured virtual CPU capacity exceeded the six vCPUs allocated to the Proxmox host.

CPU resources were shared through hypervisor scheduling rather than assigned as dedicated physical cores.

Virtual disk capacities represented logical allocations rather than actual physical storage consumption.

LibreNMS remained stopped during the final operational snapshot, reducing active resource consumption.

## 7. Storage Architecture

The storage architecture combined directory-based storage and LVM-Thin.

| Storage | Type | Responsibility |
| --- | --- | --- |
| local | Directory | ISO images, container templates, and backup archives |
| local-lvm | LVM-Thin | Virtual machine disks and container root filesystems |

LVM-Thin provided thin-provisioned storage for virtual workloads.

Storage administration included:

- Logical volume allocation.
- Thin pool utilization monitoring.
- Metadata utilization monitoring.
- Virtual disk identification.
- Snapshot management.
- Backup archive validation.

The storage architecture relied on the same underlying physical workstation and did not provide independent storage redundancy.

![Storage Configuration](../screenshots/proxmox/04-datacenter-storage.png)

## 8. Network Architecture

The infrastructure operated within a dedicated private IPv4 subnet.

| Parameter | Configuration |
| --- | --- |
| Network | 192.168.209.0/24 |
| VMware network | VMnet8 |
| Connectivity model | NAT |
| Default gateway | 192.168.209.2 |
| Proxmox bridge | vmbr0 |
| Internal DNS server | 192.168.209.24 |
| DNS namespace | arthurfranklin.net.br |

The architecture used static addressing for infrastructure services.

AdGuard Home provided centralized internal DNS resolution through local DNS rewrites and encrypted upstream DNS communication.

Windows NRPT provided conditional resolution of the laboratory namespace without replacing the workstation's physical adapter DNS configuration.

The Proxmox host and AdGuard Home retained independent system DNS resolution to avoid circular dependencies.

Additional network details are available in the [Networking Documentation](networking.md).

## 9. Application Architecture

Application workloads were separated into functional layers.

| Functional Layer | Components |
| --- | --- |
| Infrastructure management | Proxmox VE |
| Networking and DNS | AdGuard Home |
| Monitoring | Zabbix |
| Observability | Grafana |
| Credential management | Passbolt CE |
| Network monitoring | LibreNMS - partial deployment |

### 9.1. Application Dependencies

| Application | Web Layer | Database |
| --- | --- | --- |
| Zabbix | Apache | MySQL |
| Grafana | Nginx reverse proxy | SQLite |
| Passbolt | Nginx and PHP-FPM | MariaDB |
| AdGuard Home | Embedded web server | Application-managed storage |
| LibreNMS | Nginx and PHP-FPM | MariaDB |

Database services were deployed alongside their respective applications.

Dedicated database servers and distributed database architectures were outside the implemented scope.

### 9.2. Service Integration

The implemented service integrations included:

- Zabbix to Proxmox through an authenticated HTTPS API.
- Zabbix to Linux hosts through passive Agent 2 checks.
- Grafana to Zabbix through an authenticated JSON-RPC API.
- Application services to AdGuard Home for internal DNS resolution.

Passbolt provided centralized management of laboratory credentials.

An independent set of recovery credentials was maintained in Bitwarden to reduce dependency on the availability of the Passbolt instance.

See the [Service Integration Diagram](../diagrams/service-integration.md) for the logical relationship between components.

## 10. Security Architecture

Security controls were incorporated across the infrastructure and application layers.

The implemented controls included:

- Private IPv4 networking through VMware NAT.
- Unprivileged Linux containers.
- Host AppArmor enforcement.
- Dedicated service accounts.
- Restricted API permissions.
- Scoped Cloudflare API tokens.
- Publicly trusted TLS certificates.
- Centralized credential management.
- Encrypted application backups.
- Independent recovery credential storage.

Publicly trusted certificates were issued through Let's Encrypt using ACME DNS-01 validation.

This approach enabled certificate issuance without requiring public exposure of the internal application interfaces.

Agent-level TLS encryption was not implemented for Zabbix monitoring traffic.

The private network was not equivalent to a fully segmented production security architecture.

Additional details are available in the [Security Documentation](security.md).

## 11. Architectural Decision Records

### ADR-001 - Virtualized Proxmox Deployment

**Decision:** Deploy Proxmox VE within VMware Workstation Pro.

**Rationale:** Reuse existing hardware while preserving the workstation's primary operating system.

**Trade-off:** Shared computing resources and limitations on nested virtualization.

### ADR-002 - Container-Based Service Deployment

**Decision:** Use LXC containers for Zabbix, Grafana, AdGuard Home, and LibreNMS.

**Rationale:** Reduce virtualization overhead and improve resource efficiency.

**Trade-off:** Shared host kernel and container-specific compatibility constraints.

### ADR-003 - Dedicated Passbolt Virtual Machine

**Decision:** Deploy Passbolt on a dedicated Debian virtual machine.

**Rationale:** Provide an independent operating system and kernel for credential management.

**Trade-off:** Higher resource consumption and software-emulation overhead.

### ADR-004 - Preserve Windows Security Controls

**Decision:** Retain Windows virtualization-based security rather than disable host security controls to enable nested KVM acceleration.

**Rationale:** Preserve the security posture of the personal workstation.

**Trade-off:** Reduced virtual machine execution performance.

### ADR-005 - Centralized Internal DNS

**Decision:** Deploy AdGuard Home as the internal DNS resolver.

**Rationale:** Provide predictable service discovery and centralized DNS management.

**Trade-off:** Dependence on a single DNS service for internal name resolution.

### ADR-006 - Publicly Trusted Internal TLS

**Decision:** Use Let's Encrypt certificates with Cloudflare DNS-01 validation.

**Rationale:** Provide trusted HTTPS connections without distributing a private certificate authority to client devices.

**Trade-off:** Dependence on external certificate issuance and DNS API access.

### ADR-007 - Centralized Monitoring and Observability

**Decision:** Integrate Zabbix and Grafana through an authenticated API.

**Rationale:** Separate infrastructure data collection from dashboard visualization.

**Trade-off:** Grafana's live monitoring integration depended on Zabbix availability.

### ADR-008 - Independent Recovery Credentials

**Decision:** Maintain selected recovery credentials outside Passbolt.

**Rationale:** Avoid complete dependency on the availability of the credential management service.

**Trade-off:** Additional credential lifecycle and synchronization requirements.

### ADR-009 - Controlled Infrastructure Retirement

**Decision:** Decommission the first-generation laboratory and preserve its technical documentation.

**Rationale:** Eliminate operational dependencies on the personal workstation and prepare for a future dedicated hardware environment.

**Trade-off:** The original environment is no longer available for live validation or additional testing.

## 12. Architectural Limitations

The first-generation infrastructure had the following limitations:

- Single physical workstation.
- Single Proxmox node.
- No high availability or automatic failover.
- No physical storage redundancy.
- No hardware-assisted nested KVM acceleration.
- Shared computing resources.
- Single internal DNS resolver.
- No dedicated management network.
- No independent disaster recovery infrastructure.
- No completed full restoration test.
- No TLS encryption for Zabbix agent communication.
- Incomplete LibreNMS deployment.

These limitations reflect the implemented laboratory scope and should not be interpreted as characteristics of a production-ready infrastructure.

## 13. Future Architecture

Future generations of FRNK HOME LAB are intended to operate on dedicated hardware.

Potential architectural improvements include:

- Bare-metal Proxmox VE deployment.
- Hardware-assisted virtualization.
- Dedicated computing and storage resources.
- Network segmentation.
- Independent backup infrastructure.
- Improved DNS resilience.
- Expanded monitoring and observability.
- Centralized logging.
- Infrastructure automation.
- Enhanced security controls.

These improvements are architectural proposals and were not implemented in version 1.0.

See the [Project Roadmap](../ROADMAP.md) for future development plans.

## 14. Related Documentation

- [Infrastructure](infrastructure.md)
- [Networking](networking.md)
- [Monitoring](monitoring.md)
- [Security](security.md)
- [Backup and Recovery](backup-recovery.md)
- [Decommissioning](decommissioning.md)

### Architecture Diagrams

- [Infrastructure Architecture](../diagrams/architecture.md)
- [Network Topology](../diagrams/network-topology.md)
- [Service Integration](../diagrams/service-integration.md)
- [Security Architecture](../diagrams/security-architecture.md)

---

FRNK HOME LAB v1.0.0 | Historical Infrastructure Documentation
