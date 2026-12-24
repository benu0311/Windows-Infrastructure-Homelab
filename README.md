# Windows Infrastructure Homelab

A hands-on systems administration project documenting the design, deployment, configuration, and troubleshooting of a small Windows domain environment using Oracle VirtualBox, Windows Server 2019, and Windows 11.

The goal is to build practical skills in Windows Server administration, Active Directory, DNS, DHCP, identity and access management, and infrastructure troubleshooting.

> **Project status:** In progress. This repository records work already performed in the lab. Future topics will be added only after they are studied, implemented, and verified.

## Project objectives

- Build and maintain an isolated virtual lab for enterprise infrastructure practice.
- Deploy Windows Server and configure core network services.
- Promote a server to an Active Directory Domain Services (AD DS) Domain Controller.
- Join and manage Windows client computers in a domain.
- Configure DHCP and validate client network configuration.
- Organize directory objects using Organizational Units, user accounts, and security groups.
- Develop troubleshooting, documentation, and verification habits.
- Progress toward repeatable administration through PowerShell when it becomes part of the learning sequence.

## Lab environment

| Component | Current configuration |
|---|---|
| Hypervisor | Oracle VirtualBox 7.2.14 |
| Server operating system | Windows Server 2019 |
| Server hostname | `WIN-R43QGAF7OHS` |
| Server IPv4 address | `192.168.10.10` (static) |
| Active Directory domain | `My1stdomain.local` |
| Client operating system | Windows 11 Pro |
| Client hostname | `CLIENT01` |
| Virtual networking | VirtualBox Host-Only networking |
| DHCP scope | `192.168.10.0/24` |
| DHCP allocation range | `192.168.10.100–192.168.10.199` |
| DHCP exclusion | `192.168.10.100` |
| Observed client lease | `192.168.10.102` |
| DNS server supplied to clients | `192.168.10.10` |

These values describe a private learning environment, not a production deployment.

### Logical lab topology

```mermaid
flowchart TB
    HOST["Windows Host"]
    VBOX["VirtualBox Host-Only Network"]
    DC["Windows Server 2019<br/>WIN-R43QGAF7OHS<br/>192.168.10.10"]
    SERVICES["AD DS / DNS / DHCP"]
    CLIENT["Windows 11 Pro<br/>CLIENT01<br/>DHCP client"]
    HOST --- VBOX
    VBOX --- DC
    VBOX --- CLIENT
    DC --- SERVICES
```

This is a logical view. The VirtualBox host adapter address and guest subnet must be checked together before treating this as a final interface-level network diagram.

## Documented progress

| Stage | Work documented | Status |
|---|---|---|
| 01. Lab foundation | Virtual machines and isolated virtual networking | Completed; configuration review noted |
| 02. Active Directory Domain Services | Server identity, static addressing, AD DS, domain controller promotion | Completed |
| 03. Windows client integration | CLIENT01 setup, DNS configuration, domain join and troubleshooting | Completed |
| 04. DHCP deployment | DHCP authorization, scope, exclusion, options and client lease | Completed |
| 05. Active Directory administration | OUs, user account, security group and membership | Initial exercises completed; verification ongoing |

## Repository structure

- **01-Lab-Foundation/** — Virtualization, VM roles, and network setup.
- **02-Active-Directory-Domain-Services/** — Server preparation, AD DS installation, and domain controller promotion.
- **03-Windows-Client-Integration/** — Windows 11 client setup, DNS, domain joining, and troubleshooting.
- **04-DHCP-Deployment/** — DHCP authorization, scope configuration, options, and lease validation.
- **05-Active-Directory-Administration/** — Organizational Units, user accounts, security groups, and object protection.
- **Evidence/** — Selected screenshots and diagrams that support documented configurations.
- **Scripts/** — Original administrative scripts added and tested during later stages.

## Documentation approach

Each practical milestone aims to include:

1. **Objective** — What the task is intended to achieve.
2. **Environment** — Relevant server, client, network, and software details.
3. **Implementation** — What was configured and why.
4. **Verification** — Commands, console checks, or observed results used to validate the work.
5. **Troubleshooting** — Symptoms, investigation, root cause where established, and resolution.
6. **Evidence** — Relevant screenshots, diagrams, or sanitized command output.
7. **Reflection** — What was learned and what would be checked in a production environment.

## Tools and technologies

- Oracle VirtualBox
- Windows Server 2019
- Windows 11 Pro
- Active Directory Domain Services (AD DS)
- Domain Name System (DNS)
- Dynamic Host Configuration Protocol (DHCP)
- Windows administrative consoles and command-line utilities
- Git and GitHub

## Project integrity and security

- This is a learning homelab, not a claim of production deployment or enterprise-scale experience.
- Progress labels reflect work actually performed; planned topics are not marked complete.
- Screenshots and command output will be reviewed and sanitized before publication.
- No passwords, private keys, tokens, real user data, employer information, or confidential configurations belong in this repository.
- Only original notes, diagrams, scripts, and evidence created for this project will be published. Vendor course content will not be copied.
- Future scripts will be reviewed and tested in the lab before being described as verified.

## Learn with VM

This repository accompanies the **Learn with VM** learning series. LinkedIn posts share selected milestones; this repository provides deeper technical notes and evidence behind the work.

**Author:** [Abenezer Ephrem](https://www.linkedin.com/in/abenezer-ephrem-6144b3290/)
