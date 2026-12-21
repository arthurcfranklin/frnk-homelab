
# Infrastructure Architecture

[Back to README](../README.md)

## Overview

The FRNK HOME LAB v1.0 infrastructure operated on a single-node Proxmox VE cluster hosted within VMware Workstation Pro on a Windows 11 workstation.

```mermaid
flowchart TB
    subgraph HOST["Physical Workstation"]
        HW["Intel Core i7-10750H<br/>16 GB RAM"]
        WIN["Windows 11"]
        VMWARE["VMware Workstation Pro"]

        HW --> WIN
        WIN --> VMWARE

        subgraph DC["DC-FRNK-HOMELAB"]
            PVE["Proxmox VE 9.3.1<br/>PMX-FRNK-01<br/>6 vCPUs | 10 GB RAM | 120 GB Disk"]
            BRIDGE["Linux Bridge - vmbr0<br/>192.168.209.0/24"]

            PVE --> BRIDGE

            subgraph GUESTS["Virtual Infrastructure"]
                ZBX["CT 100 - Zabbix<br/>Ubuntu 24.04 LTS<br/>2 vCPU | 3 GiB RAM"]
                PBL["VM 101 - Passbolt<br/>Debian 13<br/>2 vCPU | 2 GiB RAM"]
                GRA["CT 102 - Grafana<br/>Ubuntu 24.04 LTS<br/>2 vCPU | 1 GiB RAM"]
                DNS["CT 103 - AdGuard Home<br/>Ubuntu 24.04 LTS<br/>1 vCPU | 512 MiB RAM"]
                LNM["CT 104 - LibreNMS<br/>AlmaLinux 9<br/>2 vCPU | 2 GiB RAM"]
            end

            BRIDGE --> ZBX
            BRIDGE --> PBL
            BRIDGE --> GRA
            BRIDGE --> DNS
            BRIDGE -.-> LNM

            subgraph STORAGE["Storage Architecture"]
                LOCAL["local<br/>Directory Storage"]
                LVM["local-lvm<br/>LVM-Thin"]
            end

            PVE --> LOCAL
            PVE --> LVM
        end

        VMWARE --> PVE
    end

    classDef virtualization fill:#E57000,stroke:#C45F00,color:#FFFFFF
    classDef monitoring fill:#2563EB,stroke:#1D4ED8,color:#FFFFFF
    classDef security fill:#7C3AED,stroke:#6D28D9,color:#FFFFFF
    classDef networking fill:#0891B2,stroke:#0E7490,color:#FFFFFF
    classDef infrastructure fill:#475569,stroke:#334155,color:#FFFFFF
    classDef partial fill:#64748B,stroke:#94A3B8,color:#FFFFFF,stroke-dasharray:5 5

    class PVE virtualization
    class ZBX,GRA monitoring
    class PBL security
    class DNS,BRIDGE networking
    class HW,WIN,VMWARE,LOCAL,LVM infrastructure
    class LNM partial
```

## Architecture Characteristics

- Single-node Proxmox VE cluster.
- Virtualized deployment on VMware Workstation Pro.
- Four unprivileged LXC containers.
- One QEMU virtual machine.
- Private IPv4 networking.
- Directory and LVM-Thin storage.
- Centralized monitoring and internal DNS resolution.

## Technical Limitations

Hardware-assisted nested virtualization was unavailable under the retained Windows security configuration.

The Passbolt virtual machine therefore operated using QEMU software emulation without KVM acceleration.

LibreNMS was partially deployed and remained stopped during the final operational snapshot.

The single-node architecture did not provide high availability or physical redundancy.

## Lifecycle

This diagram represents the historical FRNK HOME LAB v1.0 architecture before its controlled decommissioning in December 2026.
