
# Networking & DNS

[Home](../README.md) · [Network Topology](../diagrams/network-topology.md)

## Network Configuration

The infrastructure operated within a private IPv4 network using VMware NAT and a Proxmox Linux bridge.

| Parameter | Configuration |
| --- | --- |
| Network | 192.168.209.0/24 |
| VMware network | VMnet8 |
| Host adapter | 192.168.209.1 |
| Default gateway | 192.168.209.2 |
| Internal DNS | 192.168.209.24 |
| Proxmox bridge | vmbr0 |
| DNS namespace | arthurfranklin.net.br |

## IP Address Management

| Host | IPv4 Address | Assignment |
| --- | --- | --- |
| PMX-FRNK-01 | 192.168.209.20 | Static |
| ZABBIX.FRNK | 192.168.209.21 | Static |
| PASSBOLT.FRNK | 192.168.209.22 | Static |
| GRAFANA.FRNK | 192.168.209.23 | Static |
| DNS.FRNK | 192.168.209.24 | Static |
| LIBRENMS.FRNK | 192.168.209.25 | Static |

## Internal DNS

AdGuard Home provided centralized DNS resolution through local DNS rewrites.

| DNS Record | IPv4 Address |
| --- | --- |
| proxmox.arthurfranklin.net.br | 192.168.209.20 |
| pmx-frnk-01.arthurfranklin.net.br | 192.168.209.20 |
| zabbix.arthurfranklin.net.br | 192.168.209.21 |
| passbolt.arthurfranklin.net.br | 192.168.209.22 |
| grafana.arthurfranklin.net.br | 192.168.209.23 |
| dns.arthurfranklin.net.br | 192.168.209.24 |
| librenms.arthurfranklin.net.br | 192.168.209.25 |

![Internal DNS Records](../screenshots/adguard/02-dns-rewrites.png)

### Upstream DNS

| Parameter | Configuration |
| --- | --- |
| Provider | Cloudflare |
| Protocol | DNS-over-HTTPS |
| Endpoint | https://cloudflare-dns.com/dns-query |
| Bootstrap DNS | 1.1.1.1, 1.0.0.1 |
| Upstream mode | Load balancing |

The Proxmox host and AdGuard Home retained independent system DNS resolution through the VMware gateway to prevent circular dependencies.

## Windows DNS Integration

Windows Name Resolution Policy Table (NRPT) was configured to direct queries for the laboratory namespace to AdGuard Home.

This approach preserved the DNS configuration of the physical network adapters and avoided individual hosts file entries.

## Service Ports

| Service | Port | Protocol |
| --- | --- | --- |
| OpenSSH | 22 | TCP |
| AdGuard Home DNS | 53 | TCP/UDP |
| HTTP | 80 | TCP |
| HTTPS | 443 | TCP |
| Proxmox Web UI and API | 8006 | TCP |
| Zabbix Agent 2 | 10050 | TCP |
| Zabbix Server | 10051 | TCP |
| Grafana Backend | 3000 | TCP - loopback |

LibreNMS HTTPS deployment was not completed.

## Connectivity Validation

Network validation included:

- ICMP connectivity tests.
- TCP port availability checks.
- DNS resolution through internal FQDNs.
- HTTPS certificate validation.
- SSH connectivity.
- API endpoint accessibility.
- DNS persistence after system reboot.

## Limitations

- Single private IPv4 subnet.
- Single internal DNS resolver.
- No VLAN segmentation.
- No redundant gateway or DNS infrastructure.

## Decommissioning

Laboratory-specific NRPT rules and VMware virtual network adapters were removed.

VMware NAT and DHCP services were disabled, and normal workstation internet connectivity was verified.

## Related Documentation

- [Architecture](architecture.md)
- [Security](security.md)
- [Decommissioning](decommissioning.md)

---

FRNK HOME LAB v1.0.0 | Historical Infrastructure Documentation
