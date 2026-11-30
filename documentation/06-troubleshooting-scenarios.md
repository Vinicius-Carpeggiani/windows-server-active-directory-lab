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

The correct DNS server address was identified as `192.168.50.10`. The client was intentionally misconfigured to use `192.168.50.99`, reproducing the reported issue.

### Root Cause

The Windows 11 client was configured with an incorrect DNS server address, preventing it from resolving internal domain names.

### Resolution

- Restored the preferred DNS server to `192.168.50.10`.
- Cleared the local DNS resolver cache:

```powershell
ipconfig /flushdns
```

### Validation

- Confirmed the correct DNS server configuration using `ipconfig /all
