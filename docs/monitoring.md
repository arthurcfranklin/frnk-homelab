
# Monitoring & Observability

[Home](../README.md) · [Service Integration](../diagrams/service-integration.md)

## Technology Stack

| Component | Version | Responsibility |
| --- | --- | --- |
| Zabbix Server | 7.0.32 LTS | Monitoring and alerting |
| Zabbix Agent 2 | 7.0.32 | System metrics collection |
| Grafana | 13.4.0 | Data visualization |
| Grafana Zabbix Plugin | 6.13.0 | Zabbix API integration |

## Zabbix

Zabbix provided centralized infrastructure monitoring through passive agent checks and authenticated Proxmox API requests.

### Monitored Hosts

| Host | Monitoring Method |
| --- | --- |
| Zabbix server | Agent 2 |
| PMX-FRNK-01 | Agent 2 and Proxmox API |
| PASSBOLT.FRNK | Agent 2 |
| GRAFANA.FRNK | Agent 2 |
| DNS.FRNK | Agent 2 |

### Monitoring Scope

- CPU utilization and system load.
- Memory and swap utilization.
- Filesystem capacity.
- Network traffic.
- Hypervisor availability.
- Cluster quorum.
- Virtual machine and container states.
- Infrastructure events and alerts.

### Recorded Metrics

| Metric | Value |
| --- | ---: |
| Monitored hosts | 5 |
| Configured items | 635 |
| Configured triggers | 279 |
| Host groups | 8 |

![Monitored Hosts](../screenshots/zabbix/01-monitoring-hosts.png)

![Infrastructure Problems](../screenshots/zabbix/02-monitoring-problems.png)

![Proxmox Host Dashboard](../screenshots/zabbix/06-proxmox-host-dashboard.png)

## Proxmox API Integration

Zabbix monitored Proxmox through the Proxmox VE by HTTP template.

Authentication used a dedicated service account and a privilege-separated API token.

The custom monitoring role included the following permissions:

- Sys.Audit
- Datastore.Audit
- VM.Audit

API communication used HTTPS over TCP port 8006.

## Grafana

Grafana provided the visualization layer and was integrated with Zabbix through an authenticated JSON-RPC API.

| Parameter | Configuration |
| --- | --- |
| Data source | ZABBIX.FRNK |
| Authentication | API token |
| Database | SQLite |
| Backend | 127.0.0.1:3000 |
| Reverse proxy | Nginx |
| External access | HTTPS |
| Direct database connection | Disabled |

### Infrastructure Overview

![Infrastructure Overview](../screenshots/grafana/01-infrastructure-overview.png)

### Servers & Resources

![Servers and Resources](../screenshots/grafana/02-servers-and-resources.png)

### Network & Services

![Network and Services](../screenshots/grafana/03-network-and-services.png)

The dashboard screenshots use synthetic telemetry representing a controlled seven-day scenario. They illustrate visualization capabilities and do not represent measured historical availability or performance.

## Operational Validation

- Zabbix Agent 2 connectivity.
- Linux system metric collection.
- Proxmox API authentication.
- Grafana data source connectivity.
- Infrastructure event detection.
- HTTPS certificate validation.

## Limitations

- Zabbix agent communication was not encrypted.
- Distributed monitoring and high availability were not implemented.
- Application-specific monitoring remained limited.
- LibreNMS deployment and integration were not completed.
- Long-term performance and availability were not established.

## Related Documentation

- [Infrastructure](infrastructure.md)
- [Networking](networking.md)
- [Security](security.md)

---

FRNK HOME LAB v1.0.0 | Historical Infrastructure Documentation
