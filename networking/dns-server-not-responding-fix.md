# DNS Server Not Responding on Windows 11: 9 Fixes That Work

Commands and config from our guide: **[DNS Server Not Responding on Windows 11: 9 Fixes That Work](https://techbytes.cloud/dns-server-not-responding-fix/)**.
The guide explains when and why to run each one. Read it before running anything on a production system.

## 3. Flush the DNS cache and renew the IP address

```cmd
ipconfig /flushdns
ipconfig /release
ipconfig /renew
```

## 5. Reset the network stack

```cmd
netsh winsock reset
netsh int ip reset
```

---
Source: [https://techbytes.cloud/dns-server-not-responding-fix/](https://techbytes.cloud/dns-server-not-responding-fix/) - TechBytes, tested IT how-tos.

New how-to videos every week: [subscribe to TechBytes on YouTube](https://www.youtube.com/@techbytes-cloud?sub_confirmation=1).
