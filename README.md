# Windows Server & Active Directory Lab

A hands-on IT infrastructure lab built with Windows Server 2022, Active Directory Domain Services, DNS, Group Policy, SMB file sharing, and Hyper-V.

## Project Overview

This project simulates a small company's IT infrastructure for **Northstar Solutions**, a fictional organization with three departments: IT, Human Resources (HR), and Finance.

The main goal is to gain practical experience with Windows Server administration, centralized identity management, access control, network file sharing, and Group Policy.

The environment was built and tested using virtual machines running on Microsoft Hyper-V.

## Lab Environment

| Component | Configuration |
|---|---|
| Hypervisor | Microsoft Hyper-V |
| Domain Controller | Windows Server 2022 |
| Client VM | `WIN11-CLIENT01` |
| Client Hostname | `DESKTOP-IQU6AQI` |
| Domain Name | `test.lab` |
| Domain Controller Hostname | `WS2022-DC01` |
| Domain Controller IP | `192.168.50.10` |
| Client IP | `192.168.50.20` |
| Virtual Network | `LAB-Internal` |
| DNS Server | `192.168.50.10` |

## Active Directory Structure

The Active Directory environment was organized using Organizational Units (OUs) to separate users, computers, groups, and servers.

```text
test.lab
└── Northstar
    ├── Computers
    ├── Groups
    ├── Servers
    └── Users
        ├── IT
        │   └── Alex Morgan
        ├── HR
        │   └── Sarah Johnson
        └── Finance
            └── Michael Brown
```

## User and Group Management

Three domain user accounts were created to represent the company's departments:

| User | Department | Account |
|---|---|---|
| Alex Morgan | IT | `alex.morgan` |
| Sarah Johnson | HR | `sarah.johnson` |
| Michael Brown | Finance | `michael.brown` |

Security groups were configured following the **AGDLP (Accounts, Global Groups, Domain Local Groups, Permissions)** model.

**Global Security Groups:**
- `GG_IT_Users`
- `GG_HR_Users`
- `GG_Finance_Users`

**Domain Local Security Groups:**
- `DL_IT_Modify`
- `DL_HR_Modify`
- `DL_Finance_Modify`

Each Global Group was added to its corresponding Domain Local Group. Department-specific permissions were assigned through the Domain Local Groups.

## File Server and Access Control

A centralized folder structure was created on the Domain Controller:

```text
C:\Shared
├── IT
├── HR
└── Finance
```

Three hidden SMB network shares were configured:

| Share | Network Path |
|---|---|
| IT | `\\WS2022-DC01\IT$` |
| HR | `\\WS2022-DC01\HR$` |
| Finance | `\\WS2022-DC01\Finance$` |

NTFS and SMB permissions were configured to provide department-specific access.

The corresponding Domain Local Groups were granted Modify permissions on their department folders and Change permissions on their SMB shares.

Domain Administrators retained administrative access.

### Access Control Validation

Each user was tested using their own domain account.

| User | Authorized Share | Unauthorized Shares |
|---|---|---|
| Alex Morgan | IT | HR, Finance |
| Sarah Johnson | HR | IT, Finance |
| Michael Brown | Finance | IT, HR |

All three users successfully accessed and created folders in their authorized shares. Attempts to access other departments' shares resulted in **Access Denied**.

## Group Policy Management

A Group Policy Object named `GPO_Northstar_Drive_Mapping` was created and linked to the `Northstar` OU.

Using **Group Policy Preferences (GPP)**, network drives were configured under:

`User Configuration > Preferences > Windows Settings > Drive Maps`

Three drive mappings were configured using **Item-Level Targeting** based on security group membership.

| Security Group | Drive Letter | Network Location |
|---|---|---|
| `GG_IT_Users` | P: | `\\WS2022-DC01\IT$` |
| `GG_HR_Users` | P: | `\\WS2022-DC01\HR$` |
| `GG_Finance_Users` | P: | `\\WS2022-DC01\Finance$` |

The `Update` action and `Reconnect` option were configured for all three mappings.

### Group Policy Validation

The drive mappings were tested by logging in with each department's domain account.

Each user automatically received the correct network drive during logon.

The Group Policy application was also verified using:

```powershell
gpresult /r /scope user
```

The output confirmed that `GPO_Northstar_Drive_Mapping` was successfully applied to the domain user `michael.brown`.

## Skills Demonstrated

- Windows Server 2022 Administration
- Active Directory Domain Services (AD DS)
- DNS Configuration and Troubleshooting
- Organizational Unit (OU) Management
- User and Security Group Management
- AGDLP Access Control Model
- NTFS Permissions
- SMB File Sharing
- Group Policy Management
- Group Policy Preferences (GPP)
- Security Group Filtering and Item-Level Targeting
- Hyper-V Virtualization
- PowerShell Administration
- Troubleshooting and Access Control Validation

## Project Status

**Completed and validated:**
- Hyper-V virtual machine environment
- Windows Server 2022 domain controller
- Active Directory domain and organizational structure
- Domain users and security groups
- AGDLP group membership configuration
- Department-specific NTFS and SMB permissions
- User access control testing
- Group Policy drive mapping
- Group Policy application verification
- DNS troubleshooting and resolution
- Active Directory account troubleshooting
- Group Policy drive mapping troubleshooting

Additional infrastructure and security administration exercises will be documented as the lab evolves.

---

*This is a fictional lab environment created for hands-on learning and professional development. All users and organizational data are fictitious.*
