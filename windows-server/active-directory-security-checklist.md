# Active Directory Security Checklist for Small Businesses (20 Checks)

Commands and config from our guide: **[Active Directory Security Checklist for Small Businesses (20 Checks)](https://techbytes.cloud/active-directory-security-checklist/)**.
The guide explains when and why to run each one. Read it before running anything on a production system.

**Video walkthrough:** [watch this guide on YouTube](https://www.youtube.com/watch?v=6Phc94iwhZ4)

## 1. Keep Domain Admins small

```powershell
Get-ADGroupMember "Domain Admins" -Recursive | Select-Object Name, SamAccountName
```

## 4. Find accounts with "password never expires"

```powershell
Get-ADUser -Filter {PasswordNeverExpires -eq $true -and Enabled -eq $true} | Select-Object Name
```

## 5. Look for Kerberoastable service accounts

```powershell
Get-ADUser -Filter {ServicePrincipalName -like "*"} -Properties ServicePrincipalName | Select-Object Name, ServicePrincipalName
```

## 6. Disable stale users

```text
Search-ADAccount -AccountInactive -TimeSpan 90.00:00:00 -UsersOnly | Where-Object Enabled
```

## 7. Clean up stale computers

```text
Search-ADAccount -AccountInactive -TimeSpan 90.00:00:00 -ComputersOnly
```

## 8. Check for accounts that don't need Kerberos pre-authentication

```powershell
Get-ADUser -Filter {DoesNotRequirePreAuth -eq $true}
```

## 16. Keep the print spooler off on DCs

```powershell
Get-Service Spooler -ComputerName DC01
```

---
Source: [https://techbytes.cloud/active-directory-security-checklist/](https://techbytes.cloud/active-directory-security-checklist/) - TechBytes, tested IT how-tos.

New how-to videos every week: [subscribe to TechBytes on YouTube](https://www.youtube.com/@techbytes-cloud?sub_confirmation=1).
