
# Network Topology

[Back to README](../README.md)

## Overview

The laboratory operated within a private IPv4 network using VMware NAT, a Proxmox Linux bridge, and centralized internal DNS resolution.

```mermaid
flowchart TB
    INTERNET(("Internet"))
    UPLINK["Physical Network<br/>Windows Host Connectivity"]
    WIN["Windows 11 Workstation"]
    HOSTNIC["VMware Host Adapter<br/>192.168.209.1"]
    NAT["VMware NAT Gateway<br/>192.168.209.2"]

    INTERNET --- UPLINK
    UPLINK --- WIN
    WIN --- HOSTNIC
    UPLINK --- NAT

    subgraph VMNET["VMnet8 - 192.168.209.0/24"]
        PVE["PMX-FRNK-01<br/>192.168.209.20"]
        BRIDGE["vmbr0<br/>Linux Bridge"]

        ZBX["Zabbix<br/>192.168.209.21"]
        PBL["Passbolt<br/>192.168.209.22"]
        GRA["Grafana<br/>192.168.209.23"]
        DNS["AdGuard Home<br/>192.168.209.24"]
        LNM["LibreNMS<br/>192.168.209.25"]

        PVE --- BRIDGE
        BRIDGE --- ZBX
        BRIDGE --- PBL
        BRIDGE --- GRA
        BRIDGE --- DNS
        BRIDGE -.- LNM
    end

    HOSTNIC --- BRIDGE
    NAT --- BRIDGE

    NRPT["Windows NRPT<br/>arthurfranklin.net.br"]
    DOH["Cloudflare DNS<br/>DNS-over-HTTPS"]

    WIN --> NRPT
    NRPT -->|"Conditional DNS"| DNS
    DNS -->|"Encrypted upstream DNS"| DOH

    classDef virtualization fill:#E57000,stroke:#C45F00,color:#FFFFFF
    classDef monitoring fill:#2563EB,stroke:#1D4ED8,color:#FFFFFF
    classDef security fill:#7C3AED,stroke:#6D28D9,color:#FFFFFF
    classDef networking fill:#0891B2,stroke:#0E7490,color:#FFFFFF
    classDef infrastructure fill:#475569,stroke:#334155,color:#FFFFFF
    classDef partial fill:#64748B,stroke:#94A3B8,color:#FFFFFF,stroke-dasharray:5 5

    class PVE virtualization
    class ZBX,GRA monitoring
    class PBL security
    class BRIDGE,DNS,NAT,HOSTNIC,NRPT,DOH networking
    class INTERNET,UPLINK,WIN infrastructure
    class LNM partial
```

## Network Configuration

| Parameter | Value |
| --- | --- |
| Network | 192.168.209.0/24 |
| Subnet Mask | 255.255.255.0 |
| VMware network | VMnet8 |
| Network Mode | NAT |
| Host Interface | 192.168.209.1 |
| Default Gateway | 192.168.209.2 |
| Internal DNS | 192.168.209.24 |
| Proxmox bridge | vmbr0 |
| DNS Namespace | arthurfranklin.net.br |

## Internal DNS Records

| Fully Qualified Domain Name | IPv4 Address |
| --- | --- |
| proxmox.arthurfranklin.net.br | 192.168.209.20 |
| pmx-frnk-01.arthurfranklin.net.br | 192.168.209.20 |
| zabbix.arthurfranklin.net.br | 192.168.209.21 |
| passbolt.arthurfranklin.net.br | 192.168.209.22 |
| grafana.arthurfranklin.net.br | 192.168.209.23 |
| dns.arthurfranklin.net.br | 192.168.209.24 |
| librenms.arthurfranklin.net.br | 192.168.209.25 |

## DNS Resolution

Windows NRPT directed queries for the laboratory namespace to AdGuard Home without replacing the DNS configuration of the physical network adapters.

AdGuard Home resolved internal service names through DNS rewrites and forwarded external queries using DNS-over-HTTPS.

The Proxmox host and AdGuard Home retained independent system DNS resolution through the VMware gateway to avoid circular DNS dependencies.

## Lifecycle

All laboratory-specific virtual network adapters and Windows NRPT rules were removed during decommissioning.
