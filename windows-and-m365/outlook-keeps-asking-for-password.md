# Outlook Keeps Asking for Password? 10 Fixes That Work (Microsoft 365)

Commands and config from our guide: **[Outlook Keeps Asking for Password? 10 Fixes That Work (Microsoft 365)](https://techbytes.cloud/outlook-keeps-asking-for-password/)**.
The guide explains when and why to run each one. Read it before running anything on a production system.

## Fix 6: Make sure Outlook uses modern authentication

```text
Path:  HKEY_CURRENT_USER\Software\Microsoft\Exchange
Name:  AlwaysUseMSOAuthForAutoDiscover
Type:  DWORD
Value: 1
```

## Fix 7: Repair the Windows sign-in component (AAD Broker)

```powershell
Add-AppxPackage -Register "$env:windir\SystemApps\Microsoft.AAD.BrokerPlugin_cw5n1h2txyewy\Appxmanifest.xml" -DisableDevelopmentMode -ForceApplicationShutdown
```

---
Source: [https://techbytes.cloud/outlook-keeps-asking-for-password/](https://techbytes.cloud/outlook-keeps-asking-for-password/) - TechBytes, tested IT how-tos.

New how-to videos every week: [subscribe to TechBytes on YouTube](https://www.youtube.com/@techbytes-cloud?sub_confirmation=1).
