# Hybrid Identity Lab: Active Directory to Microsoft Entra ID

This lab syncs an on-premises Active Directory domain on Windows Server 2022 to Microsoft Entra ID (Free tier) using Microsoft Entra Connect Sync.

> Sensitive information (emails, account names, domains, tenant and object IDs, passwords) is redacted.

## Environment

- Windows Server 2022 Datacenter Evaluation VM, running AD DS and DNS
- Domain controller named `DC01`
- A single AD forest with a non-routable lab domain
- Microsoft Entra ID tenant (Free)

## 1. Prepare the server

Renamed the server to `DC01`.

![Rename server](01-rename-server.png)

Confirmed outbound internet connectivity with `ping 8.8.8.8` (4 of 4 replies).

![Connectivity test](02-connectivity-test.png)

## 2. Record the starting state

Before syncing, the tenant had 1 user and 0 groups, and Entra Connect had never run.

![Tenant before sync](03-entra-before-sync.png)

## 3. Create a dedicated sync account

Created a cloud-only user in Entra ID for the sync setup.

![Create sync account](04-create-sync-account.png)

Assigned it the **Hybrid Identity Administrator** and **Global Administrator** roles.

![Assigned roles](05-assigned-roles.png)

## 4. Install and configure Entra Connect Sync

Ran the installer on the server. The wizard warned that the lab domain is not routable and recommended **Customize** over Express Settings.

![Express settings](06-express-settings.png)

Added the on-premises Active Directory forest.

![Add directory](07-add-directory.png)

![Directory connected](08-directory-connected.png)

## 5. Troubleshooting

**Error:** `Microsoft Entra Connect could not configure application-based authentication for this server.`

![Sync error](09-sync-error.png)

**Cause:** The VM's time was not in sync.

**Fix:** Set the time zone and clock in PowerShell to match the physical host, then checked the UTC time.

```powershell
Set-TimeZone -Id "Eastern Standard Time"
Set-Date -Date "12/13/2026 21:30"
(Get-Date).ToUniversalTime()
```

**Lesson:** Authentication depends on accurate time, so check the server clock and time zone before setting up identity services.

## 6. Successful configuration

After the time fix, configuration succeeded and the first synchronization started.

![Sync success](10-sync-success.png)

## 7. Verify the results

The Users page lists 28 users. Synced accounts show **On-premises sync: Yes**.

![Verify users](11-verify-users.png)

The Groups page lists 11 security groups, including the lab team groups.

![Verify groups](12-verify-groups.png)

## Next steps

- Remove Global Administrator from the sync account once it is no longer needed.
- Sync the domain controller to a reliable NTP source instead of setting the time by hand.
- Use OU filtering so only the intended users and groups sync.
- Enable the Active Directory Recycle Bin and configure TPM, as the wizard recommended.
- Add a verified, routable UPN suffix.
