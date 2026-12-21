
# Service Integration

[Back to README](../README.md)

## Overview

The laboratory integrated infrastructure monitoring, observability, internal DNS, and credential management through dedicated services and authenticated interfaces.

```mermaid
flowchart LR
    ADMIN["Administrator<br/>Browser and SSH"]

    subgraph INFRA["Virtual Infrastructure"]
        PVE["Proxmox VE"]
        PBL["Passbolt CE"]
        DNS["AdGuard Home"]
        LNM["LibreNMS<br/>Partial Deployment"]
    end

    subgraph OBS["Monitoring and Observability"]
        ZBX["Zabbix Server"]
        GRA["Grafana"]
        AGENTS["Zabbix Agent 2<br/>Proxmox, Passbolt,<br/>Grafana and AdGuard"]
    end

    subgraph DATA["Database Layer"]
        MYSQL[("MySQL")]
        MARIA[("MariaDB")]
        SQLITE[("SQLite")]
    end

    ADMIN -->|"HTTPS / SSH"| PVE
    ADMIN -->|"HTTPS"| PBL
    ADMIN -->|"HTTPS"| ZBX
    ADMIN -->|"HTTPS"| GRA
    ADMIN -->|"HTTPS"| DNS

    ZBX -->|"HTTPS API - TCP 8006"| PVE
    ZBX -->|"Passive agent checks - TCP 10050"| AGENTS
    GRA -->|"Authenticated Zabbix API"| ZBX

    ZBX --> MYSQL
    PBL --> MARIA
    GRA --> SQLITE

    GRA -->|"Internal DNS"| DNS
    PBL -->|"Internal DNS"| DNS
    ZBX -->|"Internal DNS"| DNS

    ADMIN -.->|"Planned access"| LNM

    classDef virtualization fill:#E57000,stroke:#C45F00,color:#FFFFFF
    classDef monitoring fill:#2563EB,stroke:#1D4ED8,color:#FFFFFF
    classDef security fill:#7C3AED,stroke:#6D28D9,color:#FFFFFF
    classDef networking fill:#0891B2,stroke:#0E7490,color:#FFFFFF
    classDef infrastructure fill:#475569,stroke:#334155,color:#FFFFFF
    classDef database fill:#BE185D,stroke:#9D174D,color:#FFFFFF
    classDef partial fill:#64748B,stroke:#94A3B8,color:#FFFFFF,stroke-dasharray:5 5

    class PVE virtualization
    class ZBX,GRA,AGENTS monitoring
    class PBL security
    class DNS networking
    class ADMIN infrastructure
    class MYSQL,MARIA,SQLITE database
    class LNM partial
```

## Integration Inventory

| Source | Destination | Integration |
| --- | --- | --- |
| Zabbix | Proxmox VE | Authenticated HTTPS API |
| Zabbix | Linux hosts | Passive Zabbix Agent 2 checks |
| Grafana | Zabbix | Authenticated JSON-RPC API |
| Zabbix | MySQL | Local database connection |
| Passbolt | MariaDB | Local database connection |
| Grafana | SQLite | Embedded database |
| Laboratory applications | AdGuard Home | Internal DNS resolution |

## Monitoring Data

Zabbix collected operational metrics from the deployed infrastructure.

Grafana was successfully connected to the Zabbix API. The dashboard screenshots included in this repository use synthetic telemetry to illustrate visualization capabilities.

## Integration Limitations

- Zabbix agent communication was not configured with TLS encryption.
- LibreNMS installation and monitoring integration were not completed.
- High availability and distributed monitoring were outside the implemented scope.
