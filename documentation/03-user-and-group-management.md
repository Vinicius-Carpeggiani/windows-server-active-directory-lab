# 03 - User and Group Management

## Overview

This document describes the Organizational Unit (OU) structure, domain user accounts, and security groups configured in the Northstar Solutions lab environment.

The objective was to organize domain resources and implement role-based access management using the AGDLP model.

## Organizational Unit Structure

The following OU structure was created under the `Northstar` OU:

```text
Northstar
├── Computers
│   └── DESKTOP-IQU6AQI
├── Groups
│   ├── GG_IT_Users
│   ├── GG_HR_Users
│   ├── GG_Finance_Users
│   ├── DL_IT_Modify
│   ├── DL_HR_Modify
│   └── DL_Finance_Modify
├── Servers
└── Users
    ├── IT
    ├── HR
    └── Finance
```

## Domain User Accounts

Three fictional domain user accounts were created and organized by department.

| User | Username | Department |
|---|---|---|
| Alex Morgan | alex.morgan | IT |
| Sarah Johnson | sarah.johnson | HR |
| Michael Brown | michael.brown | Finance |

## Security Groups

Two types of security groups were created for each department.

### Global Security Groups

Global groups were used to organize user accounts by department.

| Group | Purpose |
|---|---|
| GG_IT_Users | IT department users |
| GG_HR_Users | HR department users |
| GG_Finance_Users | Finance department users |

### Domain Local Security Groups

Domain Local groups were created to receive permissions on department resources.

| Group | Purpose |
|---|---|
| DL_IT_Modify | Modify access to IT resources |
| DL_HR_Modify | Modify access to HR resources |
| DL_Finance_Modify | Modify access to Finance resources |

## AGDLP Implementation

The AGDLP model was implemented to separate user accounts from resource permissions.

AGDLP stands for:

- **A — Accounts:** Individual domain user accounts.
- **G — Global Groups:** Groups that organize users by department.
- **DL — Domain Local Groups:** Groups that receive permissions on resources.
- **P — Permissions:** Access rights assigned to resources.

The group membership structure was configured as follows:

| User Account | Global Group | Domain Local Group |
|---|---|---|
| alex.morgan | GG_IT_Users | DL_IT_Modify |
| sarah.johnson | GG_HR_Users | DL_HR_Modify |
| michael.brown | GG_Finance_Users | DL_Finance_Modify |

Each Global Security Group was added as a member of its corresponding Domain Local Security Group.

Permissions were assigned to the Domain Local groups rather than directly to individual user accounts.

## Results

- Organizational Units were created to organize domain resources.
- Three fictional domain user accounts were created.
- Six security groups were configured.
- Users were assigned to their respective Global Security Groups.
- Global groups were nested into corresponding Domain Local groups.
- The AGDLP structure was implemented.

## Notes

This configuration demonstrates centralized user management and a scalable approach to permission assignment in Active Directory.

All accounts and organizational data are fictional and belong exclusively to this educational lab environment.
