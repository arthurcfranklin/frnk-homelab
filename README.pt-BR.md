# **FRNK** Homelab

### Infraestrutura & Operações de TI

Virtualização · Redes · Monitoramento · Observabilidade · Segurança


![Version](https://img.shields.io/badge/version-1.0.0-blue?style=flat)
![Status](https://img.shields.io/badge/status-Descontinuado-lightgrey?style=flat)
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


[English (US)](README.md) | **Português (Brasil)**

</div>

---


## Visão Geral

O FRNK HOME LAB foi um projeto de infraestrutura autogerenciada, desenvolvido para aprimorar competências práticas em virtualização, administração Linux, redes, monitoramento, gestão de acessos e operações de infraestrutura. Sua primeira geração operou em uma estação de trabalho pessoal e foi descontinuada em dezembro de 2026. Este repositório preserva sua arquitetura, decisões de implementação e evidências operacionais.

## Arquitetura da Infraestrutura

[![FRNK HOME LAB — arquitetura da infraestrutura](diagrams/infrastructure-overview.svg)](diagrams/infrastructure-overview.svg)

*Arquitetura histórica da versão 1.0.0. O LibreNMS foi implantado parcialmente, conforme indicado pela borda tracejada.*

Diagramas detalhados: [Arquitetura](diagrams/architecture.md) · [Topologia de rede](diagrams/network-topology.md) · [Segurança](diagrams/security-architecture.md) · [Integração de serviços](diagrams/service-integration.md).

## Objetivos

- Provisionar e administrar máquinas virtuais e contêineres Linux.
- Implementar DNS centralizado, monitoramento e gestão de credenciais.
- Integrar serviços utilizando credenciais de API com permissões restritas e certificados TLS confiáveis.
- Validar procedimentos de manutenção, integridade de backups e desativação controlada.

## Tecnologias Utilizadas

| Camada | Tecnologias |
| --- | --- |
| Host físico | Acer Nitro 5, Intel Core i7-10750H, 16 GB DDR4, Windows 11 |
| Virtualização | VMware Workstation Pro, Proxmox VE 9.3.1, LXC, QEMU |
| Sistemas operacionais | Ubuntu Server 24.04 LTS, Debian 13, AlmaLinux 9 |
| Monitoramento | Zabbix 7.0.32 LTS, Grafana 13.4.0, LibreNMS (parcial) |
| Segurança | Passbolt CE 5.19.0, Bitwarden, AppArmor, OpenSSH |
| Redes | VMware NAT, Linux bridge, AdGuard Home, Windows NRPT |
| Web e TLS | Apache, Nginx, Let's Encrypt, Certbot, Cloudflare DNS |
| Bancos de dados | MySQL, MariaDB, SQLite |
| Armazenamento e backup | LVM-Thin, armazenamento em diretório, vzdump, Zstandard, GPG |

## Inventário da Infraestrutura

| ID | Serviço | IPv4 | vCPU | RAM | Disco |
| --- | --- | --- | ---: | ---: | ---: |
| — | Host Proxmox | 192.168.209.20 | 6 | 10 GiB | 120 GB |
| CT 100 | Zabbix | 192.168.209.21 | 2 | 3 GiB | 30 GiB |
| VM 101 | Passbolt | 192.168.209.22 | 2 | 2 GiB | 20 GiB |
| CT 102 | Grafana | 192.168.209.23 | 2 | 1 GiB | 8 GiB |
| CT 103 | AdGuard Home | 192.168.209.24 | 1 | 512 MiB | 4 GiB |
| CT 104 | LibreNMS (parcial) | 192.168.209.25 | 2 | 2 GiB | 20 GiB |

Os recursos atribuídos aos convidados representam limites configurados, não consumo simultâneo. O cluster de nó único utilizou contêineres não privilegiados e uma VM Passbolt executada por emulação de software QEMU, pois o KVM aninhado estava indisponível com a configuração de segurança do Windows preservada.

## Proxmox VE

O cluster de nó único `DC-FRNK-HOMELAB` hospedou os serviços Linux utilizando armazenamento em diretório e LVM-Thin.

![Resumo do datacenter](screenshots/proxmox/01-datacenter-summary.png)

![Cluster](screenshots/proxmox/02-datacenter-cluster.png)

<details>
<summary>Capturas adicionais do hipervisor</summary>

![Recursos do datacenter](screenshots/proxmox/03-datacenter-resources.png)
![Armazenamento do datacenter](screenshots/proxmox/04-datacenter-storage.png)
![Resumo do nó](screenshots/proxmox/05-node-summary.png)
![VM Passbolt](screenshots/proxmox/06-passbolt-vm.png)
![Contêiner Grafana](screenshots/proxmox/07-grafana-container.png)
![Contêiner AdGuard](screenshots/proxmox/08-adguard-container.png)

</details>

## Monitoramento e Observabilidade

O Zabbix coletou métricas de sistema por meio de verificações passivas do Agent 2 e requisições à API do Proxmox. O Grafana foi integrado ao Zabbix utilizando uma conta de API com permissões restritas.

| Configuração registrada no Zabbix | Quantidade |
| --- | ---: |
| Hosts monitorados | 5 |
| Itens configurados | 635 |
| Triggers configuradas | 279 |
| Grupos de hosts | 8 |

![Hosts monitorados](screenshots/zabbix/01-monitoring-hosts.png)
![Dashboard de monitoramento do Proxmox](screenshots/zabbix/06-proxmox-host-dashboard.png)

<details>
<summary>Capturas adicionais do Zabbix</summary>

![Problemas](screenshots/zabbix/02-monitoring-problems.png)
![Dados recentes](screenshots/zabbix/03-monitoring-latest-data.png)
![Hosts de coleta de dados](screenshots/zabbix/04-data-collection-hosts.png)
![Grupos de hosts](screenshots/zabbix/05-host-groups.png)

</details>

### Dashboards do Grafana

> **Nota sobre a telemetria:** os três dashboards a seguir utilizam dados sintéticos em um cenário controlado de sete dias. Os valores de disponibilidade, desempenho e tráfego são ilustrativos, não medições históricas reais. A integração com a API do Zabbix foi efetivamente implementada e validada separadamente.

![Visão geral da infraestrutura](screenshots/grafana/01-infrastructure-overview.png)
![Servidores e recursos](screenshots/grafana/02-servers-and-resources.png)
![Rede e serviços](screenshots/grafana/03-network-and-services.png)

## Redes e DNS

O laboratório utilizou a sub-rede privada `192.168.209.0/24`, o gateway NAT `192.168.209.2` e a bridge `vmbr0` do Proxmox. O AdGuard Home forneceu reescritas DNS internas para `arthurfranklin.net.br` e resolução upstream via DNS-over-HTTPS. O Windows NRPT direcionou as consultas do domínio do laboratório ao resolvedor interno, sem alterar as configurações DNS dos adaptadores físicos.

![Dashboard do AdGuard](screenshots/adguard/01-dashboard.png)
![Reescritas DNS](screenshots/adguard/02-dns-rewrites.png)

## Segurança e Gestão de acessos

O Passbolt centralizou a gestão das credenciais do laboratório. Credenciais de recuperação selecionadas foram armazenadas separadamente no Bitwarden. Contas de API dedicadas, tokens DNS com escopo restrito e validação ACME DNS-01 permitiram integrações com acesso limitado e HTTPS confiável, sem exposição pública dos endpoints internos das aplicações.

![Workspace do Passbolt](screenshots/passbolt/01-workspace.png)

O tráfego dos agentes Zabbix permaneceu sem criptografia. O ambiente não implementou VLANs de gerenciamento, alta disponibilidade ou testes formais de intrusão.

## Backup e Recuperação

Os backups de infraestrutura utilizaram vzdump e Zstandard. Os arquivos de backup do Passbolt incluíram exportações do banco de dados e das configurações, criptografadas com GPG AES-256. A integridade dos arquivos, os checksums e a descriptografia foram validados; uma restauração completa e uma estratégia independente de recuperação de desastres não foram estabelecidas.

## Desafios de Engenharia

| Desafio | Solução |
| --- | --- |
| Virtualização aninhada indisponível | Preservação da segurança do Windows e uso de QEMU TCG para o Passbolt |
| Compatibilidade de CPU do convidado | Seleção do perfil de CPU compatível x86-64-v2 |
| Restrições de logging em LXC | Coleta de logs baseada no journal, mantendo o AppArmor |
| HTTPS interno confiável | Implementação da validação de certificados DNS-01 |
| Recuperação do serviço de credenciais | Manutenção de credenciais de recuperação independentes e arquivos criptografados |

## Ciclo de vida e Desativação

A versão 1.0.0 está descontinuada. Cinco certificados TLS foram revogados, dez contas ACME foram desativadas e seis tokens de API da Cloudflare foram revogados. Os ambientes virtuais, backups identificados, credenciais do laboratório e configurações de rede da estação de trabalho foram removidos. Essas verificações administrativas não comprovam eliminação forense dos dados. Futuras implantações estão previstas para hardware dedicado.

## Documentação técnica

| Documento | Escopo |
| --- | --- |
| [Arquitetura](docs/architecture.md) | Decisões de projeto e arquitetura do sistema |
| [Infraestrutura](docs/infrastructure.md) | Provisionamento do host e dos serviços |
| [Redes](docs/networking.md) | Endereçamento, DNS e conectividade |
| [Monitoramento](docs/monitoring.md) | Integrações do Zabbix e Grafana |
| [Segurança](docs/security.md) | Controles de acesso e ciclo de vida dos certificados |
| [Backup e recuperação](docs/backup-recovery.md) | Métodos de backup e validação |
| [Desativação](docs/decommissioning.md) | Encerramento, limpeza e limitações |

A documentação técnica complementar está disponível em inglês.

[Changelog](CHANGELOG.md) · [Roadmap](ROADMAP.md)

---

Desenvolvido por **Arthur Franklin** · [English](README.md) · [Licença MIT](LICENSE)
