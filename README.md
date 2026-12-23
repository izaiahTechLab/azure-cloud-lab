# azure-cloud-lab
# Azure Hybrid Identity Lab ☁️

## Overview
This project demonstrates hybrid identity administration by syncing on-premises Active Directory on Windows Server 2022 to Microsoft Entra ID with Microsoft Entra Connect Sync. The lab covers server preparation, sync account setup, configuration, troubleshooting and verification of synced users and groups.

## Environment
| Component | Details |
|---|---|
| Platform | Microsoft Entra ID (Free) |
| OS / Version | Windows Server 2022 |
| Domain / Instance | Non-routable lab domain (redacted) |

## What Was Built
- Windows Server 2022 domain controller (`DC01`) running AD DS and DNS
- Dedicated Entra ID account for the sync setup
- Entra Connect Sync from on-premises AD to Entra ID
- Pokémon faction groups synced from Active Directory

## Project Walkthrough
For a full step-by-step breakdown, see the [Project Walkthrough](https://github.com/izaiahTechLab/azure-cloud-lab/blob/main/walkthrough/WALKTHROUGH.md)

## Skills Demonstrated
- Microsoft Entra ID administration
- Active Directory to cloud synchronization
- Role assignment
- PowerShell
- Troubleshooting authentication setup errors
