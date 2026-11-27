# 01 - Environment Setup

## Overview

This document describes the virtualization environment used to build the Windows Server and Active Directory lab.

The environment was created using Microsoft Hyper-V on a Windows 10 Pro host.

## Host Machine

| Component | Configuration |
|---|---|
| Operating System | Windows 10 Pro |
| CPU | AMD Ryzen 5 3600 |
| Memory | 16 GB RAM |
| Virtualization Platform | Hyper-V |

## Virtual Network

A Hyper-V Internal Virtual Switch named `LAB-Internal` was created to provide isolated communication between the virtual machines.

| Setting | Value |
|---|---|
| Switch Name | `LAB-Internal` |
| Switch Type | Internal |
| IP Subnet Used by Lab VMs | `192.168.50.0/24` |

The virtual machines communicate through this isolated network.

## Virtual Machines

### Domain Controller

| Setting | Value |
|---|---|
| VM Name | `WS2022-DC01` |
| Operating System | Windows Server 2022 Standard Evaluation |
| RAM | 6 GB |
| Virtual CPUs | 2 |
| Disk | 80 GB |
| IP Address | `192.168.50.10` |
| Role | Domain Controller and DNS Server |

### Windows Client

| Setting | Value |
|---|---|
| VM Name | `WIN11-CLIENT01` |
| Operating System | Windows 11 |
| Hostname | `DESKTOP-IQU6AQI` |
| IP Address | `192.168.50.20` |
| DNS Server | `192.168.50.10` |
| Domain | `test.lab` |

## Network Configuration

Both virtual machines were connected to the `LAB-Internal` virtual switch.

The Domain Controller uses the static IP address `192.168.50.10`, while the Windows client uses `192.168.50.20`.

The client uses the Domain Controller as its DNS server to resolve domain resources.

## Validation

The following checks were performed during environment setup:

- Both virtual machines were successfully started in Hyper-V.
- The Domain Controller and Windows client were connected to the internal virtual network.
- The Domain Controller's network configuration was validated.
- DNS resolution for the `test.lab` domain was successfully tested.

## Notes

This is an isolated, fictional lab environment created for learning and portfolio demonstration.

No production infrastructure or real company data is used.
