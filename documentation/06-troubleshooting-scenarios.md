# Troubleshooting Scenarios

## Overview

This document records three hands-on troubleshooting scenarios performed in a Windows Server 2022 Active Directory lab environment.

The exercises simulate common IT Support incidents involving DNS resolution, Active Directory account management, and Group Policy configuration.

Each scenario follows a structured troubleshooting approach:

1. Identify the reported issue.
2. Investigate the affected configuration.
3. Determine the root cause.
4. Apply the appropriate resolution.
5. Validate that the issue has been resolved.

---

## INC-001 — DNS Resolution Failure

**Priority:** Medium  
**Status:** Resolved  
**Affected User:** Alex Morgan  
**Affected Device:** DESKTOP-IQU6AQI  
**Environment:** Windows 11 / Active Directory Domain (`test.lab`)

### Issue Description

The user reported being unable to access internal network resources using server hostnames.

### Investigation

The client's network configuration was inspected using:

```powershell
ipconfig /all
```

DNS resolution was tested using:

```powershell
Resolve-DnsName WS2022-DC01.test.lab
Resolve-DnsName test.lab
```

The client was intentionally configured with an incorrect DNS server address (`192.168.50.99`) to simulate the incident. DNS queries failed until the correct server address (`192.168.50.10`) was restored.

### Root Cause

The Windows 11 client was configured with an incorrect DNS server address, preventing it from resolving internal domain names.

### Resolution

- Restored the preferred DNS server to `192.168.50.10`.
- Cleared the local DNS resolver cache:

```powershell
ipconfig /flushdns
```

### Validation

- Confirmed the correct DNS server configuration using `ipconfig /all`.
- Successfully resolved `WS2022-DC01.test.lab` and `test.lab`.
- Verified SMB connectivity using:

```powershell
Test-NetConnection WS2022-DC01.test.lab -Port 445
```

The test returned:

```text
TcpTestSucceeded : True
```

**Result:** Internal DNS resolution and SMB connectivity successfully restored.

---

## INC-002 — Disabled Active Directory Account

**Priority:** Medium  
**Status:** Resolved  
**Affected User:** Sarah Johnson  
**Department:** HR  
**Environment:** Windows 11 / Active Directory Domain (`test.lab`)

### Issue Description

The user was unable to sign in to the corporate workstation. Windows displayed the following message:

> Your account has been disabled, please contact the administrator.

### Investigation

The user's account was located in Active Directory Users and Computers.

The account properties were inspected under the **Account** tab.

The `Account is disabled` option was found to be enabled.

### Root Cause

The Active Directory user account had been disabled.

### Resolution

Re-enabled the account by clearing the `Account is disabled` option in Active Directory Users and Computers.

No changes were made to the user's password or group memberships.

### Validation

Successfully authenticated as:

```text
TEST\sarah.johnson
```

The user was able to sign in to the Windows 11 client after the account was re-enabled.

**Result:** User authentication successfully restored.

---

## INC-003 — Group Policy Drive Mapping Failure

**Priority:** Medium  
**Status:** Resolved  
**Affected User:** Alex Morgan  
**Department:** IT  
**Environment:** Windows 11 / Active Directory Domain (`test.lab`)

### Issue Description

The user reported that the mapped network drive `P:` (Northstar - IT) was missing from File Explorer.

### Investigation

The Group Policy Management Console was used to inspect:

`GPO_Northstar_Drive_Mapping`

The drive mapping configuration was located under:

`User Configuration > Preferences > Windows Settings > Drive Maps`

The following commands were used during troubleshooting:

```powershell
gpupdate /force
gpresult /r /scope user
net use
```

The investigation confirmed that:

- The GPO was successfully applied to the user.
- Alex Morgan belonged to `GG_IT_Users`.
- The IT drive mapping was incorrectly targeted to `TEST\GG_HR_Users`.

### Root Cause

The Item-level targeting condition for the IT drive mapping referenced the wrong security group.

The intended group was:

```text
TEST\GG_IT_Users
```

However, the configuration referenced:

```text
TEST\GG_HR_Users
```

### Resolution

Corrected the Item-level targeting condition in the IT drive mapping preference, changing the security group to `TEST\GG_IT_Users`.

The existing HR and Finance drive mappings were left unchanged.

### Validation

After correcting the configuration, the following command was executed:

```powershell
gpupdate /force
```

The `net use` command confirmed that the network drive was successfully mapped:

```text
Status       Local     Remote
OK           P:        \\WS2022-DC01\IT$
```

The Northstar - IT drive also reappeared in File Explorer.

**Result:** The IT network drive mapping was successfully restored.

---

## Troubleshooting Skills Practiced

| Area | Tools and Concepts |
|---|---|
| DNS Troubleshooting | `ipconfig`, `Resolve-DnsName`, DNS configuration |
| Network Connectivity | `Test-NetConnection`, TCP port 445, SMB |
| Active Directory | User account status, account re-enablement, authentication |
| Group Policy | GPMC, Group Policy Preferences, Item-level targeting |
| Policy Diagnostics | `gpupdate`, `gpresult` |
| Network Drives | `net use`, SMB mapped drives |

## Conclusion

These exercises provided practical experience diagnosing and resolving common Windows IT support incidents.

The scenarios covered DNS misconfiguration, disabled Active Directory accounts, and incorrect Group Policy drive mapping conditions.

Each incident was resolved through configuration inspection, targeted remediation, and post-resolution validation.
