# SysAdmin Home Lab

![Status](https://img.shields.io/badge/status-in%20progress-1f6feb)
![Platform](https://img.shields.io/badge/platform-VirtualBox-183A61)
![Focus](https://img.shields.io/badge/focus-system%20administration-2ea043)

## Overview

SysAdmin Home Lab is a small, documented infrastructure project built with VirtualBox. Its purpose is to develop and demonstrate practical system administration skills in a safe and reproducible environment.

The lab will combine a Windows domain infrastructure, an Ubuntu server, basic monitoring, and small automation scripts. Each implementation step will be documented with its purpose, configuration, validation checks, and troubleshooting notes.

## Objectives

- Build a small Windows Server domain with Active Directory Domain Services, DNS, DHCP, Group Policy, and SMB file shares.
- Join a Windows client to the domain and apply policies to selected organizational units.
- Configure an Ubuntu Server with users, groups, sudo, SSH key authentication, UFW, Nginx, and systemd-based service management.
- Publish a simple Nginx page and monitor the main infrastructure services.
- Automate repetitive administration tasks with PowerShell and Bash.
- Record decisions, commands, evidence, and lessons learned in a recruiter-readable format.

## Target Architecture

| Component | Role | Planned address |
| --- | --- | --- |
| Windows Server | Domain controller, DNS, DHCP, file server | `192.168.50.10` |
| Ubuntu Server | Linux administration, SSH, Nginx | `192.168.50.20` |
| Windows 10/11 Client | Domain-joined workstation | DHCP |
| Lab gateway | Network gateway | `192.168.50.1` |
| Lab network | Isolated virtual network | `192.168.50.0/24` |

The planned Active Directory domain is `julienlab.local`. The initial OU design is:

```text
Entreprise
├── Utilisateurs
│   ├── Informatique
│   ├── RH
│   └── Comptabilite
├── Groupes
└── Ordinateurs
```

The architecture is a target design, not a claim that every component is already deployed. The VirtualBox network design and validation checklist are documented in [`diagrams/architecture.md`](diagrams/architecture.md). The final network diagram will be added to [`diagrams/architecture.png`](diagrams/architecture.png) after the virtual network has been validated.

## Repository Structure

```text
.
├── diagrams/
├── windows-server/
│   ├── active-directory.md
│   ├── dns.md
│   ├── dhcp.md
│   ├── gpo.md
│   └── file-sharing.md
├── linux/
│   ├── ubuntu-server.md
│   ├── ssh.md
│   ├── nginx.md
│   └── firewall.md
├── monitoring/
│   └── uptime-kuma.md
├── scripts/
│   ├── powershell/
│   │   ├── create-users.ps1
│   │   └── users.csv
│   └── bash/
│       └── system-report.sh
└── screenshots/
```

## Project Roadmap

- [x] Initialize the repository structure and project documentation.
- [x] Define the VirtualBox lab network design.
- [ ] Validate the VirtualBox lab network.
- [ ] Prepare the Windows Server and Windows client virtual machines.
- [ ] Install Active Directory Domain Services and configure DNS.
- [ ] Create OUs, users, groups, GPOs, and SMB shares.
- [ ] Configure Ubuntu Server, SSH, UFW, and Nginx.
- [ ] Add monitoring and perform controlled incident tests.
- [ ] Implement and validate the PowerShell and Bash automation scripts.
- [ ] Add screenshots, the final architecture diagram, and a verification checklist.

## Documentation Standard

Each major section will document:

1. The goal and the relevant administration concepts.
2. The commands or graphical actions used and their important options.
3. Validation steps and expected results.
4. Common failure modes and a diagnostic approach.
5. Security considerations and possible interview discussion points.

## Security Scope

This project is intended for an isolated, private lab network. It must not expose the domain controller, administrative services, test credentials, or intentionally vulnerable configurations to the public Internet. Secrets and real personal data must never be committed to this repository.

## Current Status

The repository is currently at **Step 2: VirtualBox network design**. The network is marked as validated only after connectivity and DHCP checks have been performed in VirtualBox.

## License

This repository is a personal learning portfolio project. No production use is implied.
