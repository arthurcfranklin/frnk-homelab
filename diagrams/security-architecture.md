
# Security Architecture

[Back to README](../README.md)

## Overview

The security architecture combined private networking, centralized credential management, restricted API permissions, and publicly trusted TLS certificates.

```mermaid
flowchart TB
    ADMIN["Administrator"]

    subgraph ACCESS["Administrative Access"]
        SSH["OpenSSH"]
        HTTPS["HTTPS Management Interfaces"]
    end

    subgraph CREDENTIALS["Credential Management"]
        PBL["Passbolt CE<br/>Laboratory Credentials"]
        BW["Bitwarden<br/>Independent Recovery Credentials"]
    end

    subgraph AUTH["API Authentication"]
        ZBX["Zabbix Server"]
        GRA["Grafana"]
        PVE["Proxmox VE"]
        PVEACL["Restricted Proxmox ACL"]
        ZBXROLE["Restricted Zabbix API Role"]
    end

    subgraph TLS["Certificate Lifecycle"]
        NATIVE["Proxmox Native ACME"]
        CERTBOT["Certbot"]
        CF["Cloudflare DNS<br/>Scoped API Tokens"]
        LE["Let's Encrypt"]
        CERT["Trusted TLS Certificates"]
    end

    subgraph SERVICES["Protected Web Interfaces"]
        ZWEB["Zabbix"]
        GWEB["Grafana"]
        PWEB["Passbolt"]
        DWEB["AdGuard Home"]
        PVEWEB["Proxmox VE"]
    end

    ADMIN --> SSH
    ADMIN --> HTTPS
    ADMIN --> PBL
    ADMIN --> BW

    ZBX -->|"API token"| PVEACL
    PVEACL --> PVE
    GRA -->|"API token"| ZBXROLE
    ZBXROLE --> ZBX

    NATIVE -->|"DNS-01 challenge"| CF
    CERTBOT -->|"DNS-01 challenge"| CF

    NATIVE -->|"ACME request"| LE
    CERTBOT -->|"ACME request"| LE
    LE --> CERT

    CERT --> ZWEB
    CERT --> GWEB
    CERT --> PWEB
    CERT --> DWEB
    CERT --> PVEWEB

    HTTPS --> ZWEB
    HTTPS --> GWEB
    HTTPS --> PWEB
    HTTPS --> DWEB
    HTTPS --> PVEWEB

    classDef virtualization fill:#E57000,stroke:#C45F00,color:#FFFFFF
    classDef monitoring fill:#2563EB,stroke:#1D4ED8,color:#FFFFFF
    classDef security fill:#7C3AED,stroke:#6D28D9,color:#FFFFFF
    classDef networking fill:#0891B2,stroke:#0E7490,color:#FFFFFF
    classDef infrastructure fill:#475569,stroke:#334155,color:#FFFFFF

    class PVE,PVEWEB virtualization
    class ZBX,GRA,ZWEB,GWEB monitoring
    class PBL,BW,PVEACL,ZBXROLE,NATIVE,CERTBOT,LE,CERT,PWEB,SSH,HTTPS security
    class CF,DWEB networking
    class ADMIN infrastructure
```

## Implemented Security Controls

| Control | Implementation |
| --- | --- |
| Network isolation | Private VMware NAT network |
| Web encryption | HTTPS with publicly trusted TLS certificates |
| Certificate validation | ACME DNS-01 |
| DNS API permissions | Dedicated zone-scoped Cloudflare tokens |
| Infrastructure API access | Restricted Proxmox audit permissions |
| Monitoring API access | Restricted Zabbix API role |
| Credential management | Passbolt Community Edition |
| Recovery credentials | Independent Bitwarden vault entries |
| Container isolation | Unprivileged LXC containers |
| Backup protection | Encrypted application backup archives |

## Security Limitations

The laboratory was designed for controlled personal infrastructure experimentation rather than production deployment.

Agent-level TLS encryption, physical redundancy, and independent disaster recovery infrastructure were not implemented.

## Decommissioning

The security decommissioning process included:

- Revocation of five TLS certificates.
- Deactivation of ten ACME accounts.
- Revocation of six Cloudflare API tokens.
- Removal of laboratory-specific service credentials.
- Removal of internal DNS configurations.
- Deletion of virtual infrastructure and associated backups.

No credential values, private keys, recovery kits, or API secrets are published in this repository.
