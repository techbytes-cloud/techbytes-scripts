# Active Directory Account Keeps Locking Out? How to Find the Cause

Commands and config from our guide: **[Active Directory Account Keeps Locking Out? How to Find the Cause](https://techbytes.cloud/account-keeps-locking-out/)**.
The guide explains when and why to run each one. Read it before running anything on a production system.

**Video walkthrough:** [watch this guide on YouTube](https://www.youtube.com/watch?v=8W0TF-vNR0M)

## Step 1: Find where the lockout happens

```powershell
Get-ADDomain | Select-Object PDCEmulator
```

```powershell
Get-WinEvent -ComputerName DC01 -FilterHashtable @{LogName='Security'; Id=4740} -MaxEvents 20 |
  Select-Object TimeCreated, @{n='User';e={$_.Properties[0].Value}}, @{n='Source';e={$_.Properties[1].Value}}
```

## Disconnected sessions

```text
query user /server:SERVER01
logoff <session id> /server:SERVER01
```

## Step 4: Check the lockout policy

```powershell
Get-ADDefaultDomainPasswordPolicy | Select-Object LockoutThreshold, LockoutDuration, LockoutObservationWindow
```

---
Source: [https://techbytes.cloud/account-keeps-locking-out/](https://techbytes.cloud/account-keeps-locking-out/) - TechBytes, tested IT how-tos.

New how-to videos every week: [subscribe to TechBytes on YouTube](https://www.youtube.com/@techbytes-cloud?sub_confirmation=1).
