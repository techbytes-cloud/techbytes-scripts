# Connected but No Internet? How to Find and Fix DNS Problems (Windows & Mac)

Commands and config from our guide: **[Connected but No Internet? How to Find and Fix DNS Problems (Windows & Mac)](https://techbytes.cloud/connected-but-no-internet-dns-fix/)**.
The guide explains when and why to run each one. Read it before running anything on a production system.

## Step 2: Prove it's DNS in two commands

```bash
ping 8.8.8.8
```

```cmd
nslookup google.com
```

## 1. Check which DNS server you're using

```cmd
ipconfig /all
```

## 2. Flush the DNS cache

```cmd
ipconfig /flushdns
```

## 3. Renew your IP address

```cmd
ipconfig /release
ipconfig /renew
```

## 4. Test with a public DNS server

```text
Resolve-DnsName google.com -Server 1.1.1.1
```

## 6. Reset the network stack

```cmd
netsh winsock reset
netsh int ip reset
```

## 1. Flush the DNS cache

```bash
sudo dscacheutil -flushcache; sudo killall -HUP mDNSResponder
```

---
Source: [https://techbytes.cloud/connected-but-no-internet-dns-fix/](https://techbytes.cloud/connected-but-no-internet-dns-fix/) - TechBytes, tested IT how-tos.

New how-to videos every week: [subscribe to TechBytes on YouTube](https://www.youtube.com/@techbytes-cloud?sub_confirmation=1).
