# 02 - Active Directory and DNS Configuration

## Overview

This document describes the installation and configuration of Active Directory Domain Services (AD DS) and DNS on the Windows Server 2022 virtual machine.

The server was configured as the Domain Controller for the fictional `Northstar Solutions` lab environment.

## Server Configuration

| Setting | Value |
|---|---|
| Hostname | WS2022-DC01 |
| Operating System | Windows Server 2022 Standard Evaluation |
| Domain | test.lab |
| NetBIOS Name | TEST |
| Static IP Address | 192.168.50.10 |
| Subnet Mask | 255.255.255.0 |
| DNS Server | 192.168.50.10 |

## Active Directory Domain Services Installation

The Active Directory Domain Services role was installed using Server Manager.

After installing the role, the server was promoted to a Domain Controller by creating a new forest.

| Configuration | Value |
|---|---|
| Deployment Operation | Add a new forest |
| Root Domain Name | test.lab |
| NetBIOS Domain Name | TEST |
| Domain Controller | WS2022-DC01 |

The DNS Server role was also installed as part of the Domain Controller deployment.

## DNS Configuration

DNS was configured to support domain name resolution within the lab network.

The Domain Controller uses the static IP address `192.168.50.10`.

The Windows client was configured to use this address as its preferred DNS server.

## Validation and Testing

The following commands were executed to validate the Active Directory and DNS configuration.

### Domain Name Resolution

```powershell
Resolve-DnsName test.lab
```

The domain name successfully resolved to the Domain Controller's IP address.

### LDAP Service Record

```powershell
Resolve-DnsName -Type SRV _ldap._tcp.dc._msdcs.test.lab
```

The LDAP service record successfully returned the Domain Controller hostname and LDAP port (389).

### DNS Diagnostic

```powershell
dcdiag /test:dns
```

The DNS diagnostic test completed successfully.

## Results

- Active Directory Domain Services was installed successfully.
- The server was promoted to a Domain Controller.
- The `test.lab` domain was created.
- DNS name resolution was validated.
- LDAP service discovery was validated.
- The DNS diagnostic test passed.

## Notes

This environment is a fictional, isolated lab created for educational and portfolio purposes. No production infrastructure or real company data is used.
