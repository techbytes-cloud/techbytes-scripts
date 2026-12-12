# Windows Server 2025 Hardening Checklist: 25 Steps to Secure Your Server

Commands and config from our guide: **[Windows Server 2025 Hardening Checklist: 25 Steps to Secure Your Server](https://techbytes.cloud/windows-server-2025-hardening-checklist/)**.
The guide explains when and why to run each one. Read it before running anything on a production system.

## 1. Install only what the server needs

```powershell
Get-WindowsFeature | Where-Object Installed | Select-Object Name, DisplayName
```

## 4. Install updates monthly, within days of release

```powershell
Get-HotFix | Sort-Object InstalledOn -Descending | Select-Object -First 5
```

## 8. Keep Domain Admins small

```powershell
Get-ADGroupMember "Domain Admins" | Select-Object Name, SamAccountName
Get-ADGroupMember "Enterprise Admins" | Select-Object Name, SamAccountName
```

## 9. Manage local administrator passwords with Windows LAPS

```powershell
Update-LapsADSchema
Set-LapsADComputerSelfPermission -Identity "OU=Servers,DC=example,DC=com"
```

## 10. Disable or rename unused built-in accounts

```powershell
Get-LocalUser | Select-Object Name, Enabled, LastLogon
```

## 12. Make sure SMBv1 is off

```powershell
Get-WindowsFeature FS-SMB1
Get-SmbServerConfiguration | Select-Object EnableSMB1Protocol
```

## 13. Require SMB signing

```powershell
Get-SmbServerConfiguration | Select-Object RequireSecuritySignature
Get-SmbClientConfiguration | Select-Object RequireSecuritySignature
```

## 15. Disable services you don't use

```powershell
Stop-Service -Name Spooler
Set-Service -Name Spooler -StartupType Disabled
```

## 17. Keep Windows Defender Firewall on for all profiles

```powershell
Get-NetFirewallProfile | Format-Table Name, Enabled, DefaultInboundAction
```

## 18. Restrict RDP to management networks

```text
(Get-CimInstance -Namespace root\cimv2\terminalservices -ClassName Win32_TSGeneralSetting).UserAuthenticationRequired
```

## 20. Turn on Microsoft Defender protections

```powershell
Get-MpComputerStatus | Select-Object AMServiceEnabled, RealTimeProtectionEnabled, IsTamperProtected, AntivirusSignatureLastUpdated
```

## 21. Protect credentials in memory

```powershell
Get-CimInstance -ClassName Win32_DeviceGuard -Namespace root\Microsoft\Windows\DeviceGuard | Select-Object SecurityServicesRunning
```

## 22. Enable advanced audit policies

```text
auditpol /get /category:*
```

---
Source: [https://techbytes.cloud/windows-server-2025-hardening-checklist/](https://techbytes.cloud/windows-server-2025-hardening-checklist/) - TechBytes, tested IT how-tos.

New how-to videos every week: [subscribe to TechBytes on YouTube](https://www.youtube.com/@techbytes-cloud?sub_confirmation=1).
