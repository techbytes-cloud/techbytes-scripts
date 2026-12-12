# Windows Update Failed? How to Fix Install Errors (0x800f0922, 0x800f0989 and More)

Commands and config from our guide: **[Windows Update Failed? How to Fix Install Errors (0x800f0922, 0x800f0989 and More)](https://techbytes.cloud/windows-update-install-errors-fix/)**.
The guide explains when and why to run each one. Read it before running anything on a production system.

## Fix 3: Reset the update cache

```cmd
net stop wuauserv
net stop bits
ren C:\Windows\SoftwareDistribution SoftwareDistribution.old
net start bits
net start wuauserv
```

## Fix 4: Repair Windows system files

```cmd
DISM /Online /Cleanup-Image /RestoreHealth
sfc /scannow
```

## Fix 7: Uninstall a problem update

```text
wusa /uninstall /kb:5132043
```

---
Source: [https://techbytes.cloud/windows-update-install-errors-fix/](https://techbytes.cloud/windows-update-install-errors-fix/) - TechBytes, tested IT how-tos.

New how-to videos every week: [subscribe to TechBytes on YouTube](https://www.youtube.com/@techbytes-cloud?sub_confirmation=1).
