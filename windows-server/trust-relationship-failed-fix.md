# "The Trust Relationship Between This Workstation and the Primary Domain Failed": How to Fix It

Commands and config from our guide: **["The Trust Relationship Between This Workstation and the Primary Domain Failed": How to Fix It](https://techbytes.cloud/trust-relationship-failed-fix/)**.
The guide explains when and why to run each one. Read it before running anything on a production system.

**Video walkthrough:** [watch this guide on YouTube](https://www.youtube.com/watch?v=vTi4dwGqLfs)

## Fix 1: Reset the machine password with PowerShell (no rejoin)

```powershell
Test-ComputerSecureChannel -Verbose
```

```powershell
Test-ComputerSecureChannel -Repair -Credential (Get-Credential)
```

```powershell
Reset-ComputerMachinePassword -Server DC01 -Credential (Get-Credential)
```

## Fix 2: Use netdom

```text
netdom resetpwd /server:DC01 /userd:CORP\itadmin /passwordd:*
```

## Fix 3: Rejoin the domain (last resort)

```powershell
Add-Computer -DomainName corp.example.com -Credential (Get-Credential) -Restart
```

---
Source: [https://techbytes.cloud/trust-relationship-failed-fix/](https://techbytes.cloud/trust-relationship-failed-fix/) - TechBytes, tested IT how-tos.

New how-to videos every week: [subscribe to TechBytes on YouTube](https://www.youtube.com/@techbytes-cloud?sub_confirmation=1).
