# Advanced-Active-directory-and-endpoint-security
Advanced Windows security infrastructure using Active Directory, DNS, Group Policy, endpoint security, application control, software deployment, and domain controller redundancy.

## Project Overview

A hands-on Windows security infrastructure project focused on centralized identity management, Active Directory Domain Services (AD DS), DNS, organizational structure, Group Policy, endpoint security, application control, centralized software deployment, and domain-controller redundancy.

The lab is built on Virtualization using Windows Server 2022 and Windows 11.

## Architecture


                         MYLAB.LOCAL
                    Active Directory Forest
                              |
                +-------------+-------------+
                |                           |
        DC01 / 10.10.10.99          DC02 / 10.10.10.100
        Windows Server 2022          Windows Server 2022
        AD DS + DNS + GC             AD DS + DNS + GC
                |                           |
                +------ AD Replication -----+
                              |
                       10.10.10.0/24
                              |
                       CLIENT01
                      10.10.10.44
                       Windows 11
```

## Current Implementation

- Windows Server 2022 Domain Controller
- Active Directory domain: `mylab.local`
- DNS with forward lookup zone
- Static addressing for domain infrastructure
- Windows 11 domain client
- Organizational Units:
  - CyberSec
  - IT
  - HR
  - Finance
- Domain user management
- Domain controller redundancy with a second DC
- Active Directory replication and DNS redundancy testing

## Security Objectives

1. Centralize identity and access management.
2. Apply least-privilege principles.
3. Centrally manage Windows endpoints through Group Policy.
4. Control unauthorized application execution.
5. Deploy approved software centrally.
6. Harden Windows endpoints and domain infrastructure.
7. Monitor and audit security-relevant events.
8. Improve resilience through multiple domain controllers and DNS redundancy.

## Planned / Next Phases

- Validate DC01/DC02 replication
- Complete DNS redundancy and health checks
- Design production-style OU and GPO hierarchy
- Configure software deployment through GPO
- Implement application control using AppLocker
- Configure endpoint hardening policies
- Configure Windows auditing and security event collection
- Perform vulnerability assessment and remediation
- Document security testing and evidence
- Integrate endpoint/security logs with the SIEM project where appropriate

## Technology Stack

- Virtualizaton
- Windows Server 2022
- Windows 11
- Active Directory Domain Services
- DNS
- Group Policy
- AppLocker
- Windows Defender Firewall
- Windows Security Auditing
- PowerShell

## IP Plan

| System | IP |
|---|---|
| DC01 | 10.10.10.99 |
| DC02 | 10.10.10.100 |
| CLIENT01 | 10.10.10.44 |
| Network | 10.10.10.0/24 |

> Keep IP addresses and credentials out of public repositories if this lab is connected to a real network. Replace sensitive values before publishing.

## Repository Structure

```text
advanced-active-directory-endpoint-security/
├── README.md
├── docs/
│   └── implementation-plan.md
├── images/
│   └── architecture.png
└── scripts/
    └── README.md
```

## Author

ENG MOHAMOUD AWARE

Cybersecurity Engineering Project

## License

For educational use. 
