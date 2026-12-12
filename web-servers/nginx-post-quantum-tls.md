# Nginx Post-Quantum TLS: Enable and Test X25519MLKEM768 (Ubuntu 26.04)

Commands and config from our guide: **[Nginx Post-Quantum TLS: Enable and Test X25519MLKEM768 (Ubuntu 26.04)](https://techbytes.cloud/nginx-post-quantum-tls/)**.
The guide explains when and why to run each one. Read it before running anything on a production system.

**Video walkthrough:** [watch this guide on YouTube](https://www.youtube.com/watch?v=hP1yZMjm4cQ)

## What you need

```bash
nginx -v; openssl version
```

## Step 1: Test what your server negotiates

```text
tlsgroup() { echo | openssl s_client -connect localhost:443 -brief "$@" 2>&1 | grep -E 'group|Temp'; }
tlsgroup
```

```text
Negotiated TLS1.3 group: X25519MLKEM768
```

## Step 2: Look for the line that turns it off

```nginx
grep -rn ssl_ecdh_curve /etc/nginx/
```

```nginx
ssl_ecdh_curve X25519:prime256v1;
```

```bash
sudo nginx -t && sudo systemctl reload nginx
tlsgroup
```

```text
Peer Temp Key: X25519, 253 bits
```

## Step 3: The fix

```nginx
ssl_ecdh_curve X25519MLKEM768:X25519:prime256v1;
```

```bash
sudo nginx -t && sudo systemctl reload nginx
tlsgroup
```

```text
Negotiated TLS1.3 group: X25519MLKEM768
```

## Step 4: Check that old clients still work

```text
tlsgroup -groups X25519
```

```text
Peer Temp Key: X25519, 253 bits
```

```text
tlsgroup -groups X25519MLKEM768
```

---
Source: [https://techbytes.cloud/nginx-post-quantum-tls/](https://techbytes.cloud/nginx-post-quantum-tls/) - TechBytes, tested IT how-tos.

New how-to videos every week: [subscribe to TechBytes on YouTube](https://www.youtube.com/@techbytes-cloud?sub_confirmation=1).
