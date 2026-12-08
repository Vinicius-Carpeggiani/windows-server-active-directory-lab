# IT Infrastructure & Help Desk Lab

A hands-on IT infrastructure and Help Desk portfolio built using Microsoft Hyper-V, Windows Server 2022, Windows 11, Ubuntu Server, Active Directory, and osTicket.

## Project Overview

This portfolio documents the implementation and administration of a fictional company's IT environment, **Northstar Solutions**.

The lab was designed to develop practical skills in Windows Server administration, centralized identity management, network services, access control, Linux server administration, and IT Help Desk operations.

The environment includes a Windows domain infrastructure and a Linux-based ticketing system, with simulated incidents used to practice technical troubleshooting and support workflows.

## Lab Environment

The virtual environment was built using Microsoft Hyper-V on a Windows 10 Pro host.

| Component | Configuration |
|---|---|
| Host Operating System | Windows 10 Pro |
| CPU | AMD Ryzen 5 3600 |
| Memory | 16 GB RAM |
| Hypervisor | Microsoft Hyper-V |
| Windows Server | Windows Server 2022 Standard Evaluation |
| Windows Client | Windows 11 |
| Linux Server | Ubuntu Server 24.04.5 LTS |
| Domain Controller | `WS2022-DC01` |
| Windows Client Hostname | `DESKTOP-IQU6AQI` |
| Linux Server Hostname | `linux-helpdesk01` |
| Active Directory Domain | `test.lab` |
| Virtual Network | `LAB-Internal` |

## Project 1 – Windows Server & Active Directory

Implemented a Windows domain environment simulating a small company's IT infrastructure.

### Infrastructure and Services

- Installed and configured Windows Server 2022.
- Deployed Active Directory Domain Services (AD DS).
- Configured DNS for internal domain name resolution.
- Created and organized Organizational Units (OUs).
- Joined a Windows 11 workstation to the domain.

### User and Access Management

- Created domain user accounts for IT, HR, and Finance.
- Configured Global and Domain Local Security Groups.
- Implemented the AGDLP access control model.
- Created department-specific SMB network shares.
- Configured NTFS and SMB permissions.
- Validated authorized and unauthorized resource access.

### Group Policy Management

- Created and linked Group Policy Objects (GPOs).
- Configured Group Policy Preferences for network drive mapping.
- Implemented security group-based Item-Level Targeting.
- Validated policy application and drive mapping using PowerShell.

## Project 2 – Linux Server & osTicket Help Desk

Deployed a Linux-based Help Desk ticketing system to simulate an IT support environment.

### Server Installation and Configuration

- Installed Ubuntu Server 24.04.5 LTS.
- Configured SSH remote administration.
- Installed and configured Apache.
- Installed PHP and required extensions.
- Installed and configured MariaDB.
- Deployed osTicket 1.18.4.
- Applied basic installation security and configuration steps.

### osTicket Configuration and Ticket Management

- Configured the IT Support department and administrator agent.
- Created Help Topics for common IT support requests.
- Configured ticket priorities and SLA plans.
- Implemented automatic ticket assignment.
- Created, classified, investigated, and resolved simulated support tickets.
- Documented investigations using internal notes.
- Communicated resolutions to requesters.

## Troubleshooting and Incident Management

Performed simulated troubleshooting exercises across the Windows infrastructure and Help Desk environment.

| Incident | Area | Issue |
|---|---|---|
| INC-001 | DNS | Incorrect DNS server configuration |
| INC-002 | Active Directory | Disabled domain user account |
| INC-003 | Group Policy | Incorrect drive mapping security group targeting |
| Ticket 823920 | osTicket | DNS resolution failure |
| Disabled Account | osTicket | Disabled Active Directory account |
| Ticket 512705 | osTicket | Network drive reconnection failure |

The exercises followed a structured troubleshooting process involving issue identification, investigation, root cause analysis, corrective action, and validation.

## Technical Documentation

Detailed implementation steps, configurations, and validation results are available in the [`documentation`](documentation/README.md) directory.

| Document | Description |
|---|---|
| 01 - Environment Setup | Hyper-V configuration, virtual machines, and network setup |
| 02 - Active Directory | Domain Controller, DNS, and Organizational Unit structure |
| 03 - User and Group Management | Domain accounts, security groups, and AGDLP implementation |
| 04 - File Server Permissions | SMB shares, NTFS permissions, and access control validation |
| 05 - Group Policy Drive Mapping | GPO configuration and automatic network drive mapping |
| 06 - Troubleshooting Scenarios | Windows infrastructure troubleshooting exercises |
| 07 - osTicket Ticket Management | Help Desk configuration, ticket lifecycle, and incident resolution |

## Skills Demonstrated

- Windows Server 2022 Administration
- Active Directory Domain Services (AD DS)
- DNS Configuration and Troubleshooting
- Organizational Unit and User Management
- Security Groups and AGDLP
- NTFS Permissions and SMB File Sharing
- Group Policy Management (GPO)
- Group Policy Preferences and Item-Level Targeting
- Hyper-V Virtualization
- Ubuntu Server Administration
- Linux Command-Line Administration
- SSH Remote Access
- Apache Web Server
- PHP and MariaDB
- osTicket Configuration and Ticket Management
- Incident Classification and Prioritization
- Technical Documentation
- Troubleshooting and Problem Resolution

## Project Status

**Completed:**
- Windows Server and Active Directory infrastructure.
- Domain user and security group management.
- Department-specific file sharing and access control.
- Group Policy drive mapping.
- Windows infrastructure troubleshooting scenarios.
- Ubuntu Server and osTicket deployment.
- Help Desk configuration and three simulated ticket lifecycles.
- Technical documentation of implementation and troubleshooting activities.

Additional infrastructure, security, and monitoring exercises may be added as the portfolio evolves.

---

*This portfolio represents a fictional lab environment created for hands-on learning and professional development. All users, departments, and organizational data are fictitious. No production infrastructure is involved.*
