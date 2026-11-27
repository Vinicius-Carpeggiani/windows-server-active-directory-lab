# 04 - File Server and Access Control

## Overview

This document describes the file server configuration and access control implementation in the Northstar Solutions lab environment.

Department-specific shared folders were created to demonstrate centralized file storage and role-based access management.

## Folder Structure

The shared folder structure was created on the Domain Controller:

```text
C:\Shared
├── Finance
├── HR
└── IT
```

## SMB Share Configuration

Three hidden SMB shares were configured for department-specific access.

| Department | Share Name | Network Path |
|---|---|---|
| IT | IT$ | `\\WS2022-DC01\IT$` |
| HR | HR$ | `\\WS2022-DC01\HR$` |
| Finance | Finance$ | `\\WS2022-DC01\Finance$` |

The `$` suffix makes the shares hidden from normal network browsing. Users who have the appropriate permissions can still access them using their UNC paths.

## NTFS Permissions

NTFS permissions were configured on each department folder.

| Folder | Authorized Group | Permission |
|---|---|---|
| IT | DL_IT_Modify | Modify |
| HR | DL_HR_Modify | Modify |
| Finance | DL_Finance_Modify | Modify |

The SYSTEM and local Administrators accounts retained Full Control.

The permissions were assigned to Domain Local groups instead of individual user accounts, following the AGDLP model.

## SMB Share Permissions

Share permissions were configured separately from NTFS permissions.

| Share | Authorized Group | Permission |
|---|---|---|
| IT$ | DL_IT_Modify | Change |
| HR$ | DL_HR_Modify | Change |
| Finance$ | DL_Finance_Modify | Change |

The Domain Admins group was granted Full Control on all three shares.

Effective network access is determined by the most restrictive combination of SMB share permissions and NTFS permissions.

## Access Control Validation

Access was tested by signing in to the Windows 11 client with each department user account.

| User | IT$ | HR$ | Finance$ |
|---|---|---|---|
| Alex Morgan (IT) | Allowed | Denied | Denied |
| Sarah Johnson (HR) | Denied | Allowed | Denied |
| Michael Brown (Finance) | Denied | Denied | Allowed |

Each user successfully accessed their own department share and was denied access to the other departments' shares.

Test files were also created inside the authorized folders:

- `Alex_Test`
- `Sarah_Test`
- `Michael_Test`

All access control tests completed successfully.

## Results

- Three department-specific folders were created.
- Three hidden SMB shares were configured.
- NTFS permissions were assigned through Domain Local Security Groups.
- SMB share permissions were configured.
- Access restrictions were validated using three different domain accounts.
- Unauthorized cross-department access was denied.

## Notes

This lab demonstrates the use of NTFS and SMB permissions together with Active Directory security groups to implement department-based access control.

All users and company data are fictional and used exclusively for educational purposes.
