# VPN Connected but Can't Reach the Office Server? 7 Fixes

Commands and config from our guide: **[VPN Connected but Can't Reach the Office Server? 7 Fixes](https://techbytes.cloud/vpn-connected-cant-reach-server/)**.
The guide explains when and why to run each one. Read it before running anything on a production system.

## First: gather three facts

```cmd
ipconfig /all
```

## 2. Names don't resolve, but IP addresses work

```bash
ping 10.20.0.5
nslookup fileserver
```

## 3. Split tunnelling doesn't include the server's subnet

```text
route print
```

## 4. Firewall rules don't allow VPN users to reach the server

```powershell
Test-NetConnection 10.20.0.5 -Port 445
Test-NetConnection 10.20.0.5 -Port 3389
```

## 7. MTU and fragmentation problems

```bash
ping 10.20.0.5 -f -l 1400
ping 10.20.0.5 -f -l 1300
```

---
Source: [https://techbytes.cloud/vpn-connected-cant-reach-server/](https://techbytes.cloud/vpn-connected-cant-reach-server/) - TechBytes, tested IT how-tos.

New how-to videos every week: [subscribe to TechBytes on YouTube](https://www.youtube.com/@techbytes-cloud?sub_confirmation=1).
