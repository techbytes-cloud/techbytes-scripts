# Windows 11 Hardening Checklist for Business PCs (Endpoint Security Guide)

Commands and config from our guide: **[Windows 11 Hardening Checklist for Business PCs (Endpoint Security Guide)](https://techbytes.cloud/windows-11-hardening-checklist/)**.
The guide explains when and why to run each one. Read it before running anything on a production system.

**Video walkthrough:** [watch this guide on YouTube](https://www.youtube.com/watch?v=eYDTViiMnh4)

## 1. Secure Boot and TPM 2.0 are on

```powershell
Confirm-SecureBootUEFI
Get-Tpm | Select-Object TpmPresent, TpmReady
```

## 3. Full-disk encryption with BitLocker

```text
manage-bde -status C:
```

## 4. Users don't have local admin rights

```powershell
Get-LocalGroupMember -Group "Administrators"
```

## 8. Automatic Windows updates with deadlines

```powershell
Get-HotFix | Sort-Object InstalledOn -Descending | Select-Object -First 3
```

## 10. Microsoft Defender is on and tamper protected

```powershell
Get-MpComputerStatus | Select-Object AMServiceEnabled, RealTimeProtectionEnabled, IsTamperProtected, AntivirusSignatureLastUpdated
```

## 11. Attack surface reduction (ASR) rules

```powershell
Get-MpPreference | Select-Object -ExpandProperty AttackSurfaceReductionRules_Ids
```

## 13. Credential Guard

```powershell
Get-CimInstance -ClassName Win32_DeviceGuard -Namespace root\Microsoft\Windows\DeviceGuard | Select-Object SecurityServicesRunning
```

## 14. Windows Firewall on for all profiles

```powershell
Get-NetFirewallProfile | Format-Table Name, Enabled
```

---
Source: [https://techbytes.cloud/windows-11-hardening-checklist/](https://techbytes.cloud/windows-11-hardening-checklist/) - TechBytes, tested IT how-tos.

New how-to videos every week: [subscribe to TechBytes on YouTube](https://www.youtube.com/@techbytes-cloud?sub_confirmation=1).
