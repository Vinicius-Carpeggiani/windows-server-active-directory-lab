# 05 - Group Policy Drive Mapping

## Overview

This document describes the implementation of a Group Policy Object (GPO) to automatically map department-specific network drives for domain users.

The configuration was implemented using Group Policy Preferences and Item-Level Targeting.

## Group Policy Object

A GPO named `GPO_Northstar_Drive_Mapping` was created and linked to the `Northstar` Organizational Unit.

The policy was configured under:

```text
User Configuration
└── Preferences
    └── Windows Settings
        └── Drive Maps
```

## Drive Mapping Configuration

Three mapped drive preference items were configured.

| Department | Drive Letter | Network Location | Display Label |
|---|---|---|---|
| IT | P: | `\\WS2022-DC01\IT$` | Northstar - IT |
| HR | P: | `\\WS2022-DC01\HR$` | Northstar - HR |
| Finance | P: | `\\WS2022-DC01\Finance$` | Northstar - Finance |

The drive mapping action was set to `Update`, and the `Reconnect` option was enabled.

## Item-Level Targeting

Item-Level Targeting was enabled to ensure that each user receives only the drive mapping associated with their department.

The following security groups were used as targeting conditions:

| Drive Mapping | Target Security Group |
|---|---|
| Northstar - IT | TEST\GG_IT_Users |
| Northstar - HR | TEST\GG_HR_Users |
| Northstar - Finance | TEST\GG_Finance_Users |

This allows a single GPO to deliver different drive mappings based on the user's security group membership.

## Validation

The configuration was tested by signing in to the Windows 11 domain client with each department account.

| User | Expected Drive | Result |
|---|---|---|
| Alex Morgan | P: - Northstar - IT | Successful |
| Sarah Johnson | P: - Northstar - HR | Successful |
| Michael Brown | P: - Northstar - Finance | Successful |

Each user received the correct department-specific network drive after signing in.

The Group Policy application was also checked using:

```powershell
gpresult /r /scope user
```

The output for Michael Brown confirmed that `GPO_Northstar_Drive_Mapping` was applied successfully.

## Results

- A centralized GPO was created and linked to the Northstar OU.
- Three drive mappings were configured using Group Policy Preferences.
- Item-Level Targeting was configured using Active Directory security groups.
- Each department user received the correct network drive.
- GPO application was verified using `gpresult`.

## Notes

This configuration demonstrates centralized desktop management through Group Policy and conditional resource assignment based on security group membership.

All users, departments, and infrastructure in this project are fictional and belong exclusively to this educational lab environment.
