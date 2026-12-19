# DNS Explained: How Domain Names Work, Record Types and DNS Security

Commands and config from our guide: **[DNS Explained: How Domain Names Work, Record Types and DNS Security](https://techbytes.cloud/dns-explained/)**.
The guide explains when and why to run each one. Read it before running anything on a production system.

**Video walkthrough:** [watch this guide on YouTube](https://www.youtube.com/watch?v=GZIGSmzh0R8)

## DNS commands

```cmd
nslookup techbytes.cloud
nslookup -type=mx techbytes.cloud
Resolve-DnsName techbytes.cloud -Type TXT
Resolve-DnsName techbytes.cloud -Server 1.1.1.1
ipconfig /displaydns
ipconfig /flushdns
```

---
Source: [https://techbytes.cloud/dns-explained/](https://techbytes.cloud/dns-explained/) - TechBytes, tested IT how-tos.

New how-to videos every week: [subscribe to TechBytes on YouTube](https://www.youtube.com/@techbytes-cloud?sub_confirmation=1).
