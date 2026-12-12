# Windows Update Stuck or Failing? 9 Fixes That Work

Commands and config from our guide: **[Windows Update Stuck or Failing? 9 Fixes That Work](https://techbytes.cloud/windows-update-stuck-fix/)**.
The guide explains when and why to run each one. Read it before running anything on a production system.

## 5. Repair system files with DISM and SFC

```cmd
DISM /Online /Cleanup-Image /RestoreHealth
sfc /scannow
```

## 6. Reset Windows Update components

```cmd
net stop wuauserv
net stop bits
net stop cryptsvc
ren C:\Windows\SoftwareDistribution SoftwareDistribution.old
ren C:\Windows\System32\catroot2 catroot2.old
net start cryptsvc
net start bits
net start wuauserv
```

---
Source: [https://techbytes.cloud/windows-update-stuck-fix/](https://techbytes.cloud/windows-update-stuck-fix/) - TechBytes, tested IT how-tos.

New how-to videos every week: [subscribe to TechBytes on YouTube](https://www.youtube.com/@techbytes-cloud?sub_confirmation=1).
