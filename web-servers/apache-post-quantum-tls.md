# Apache Post-Quantum TLS: Enable and Test X25519MLKEM768 (Ubuntu 26.04)

Commands and config from our guide: **[Apache Post-Quantum TLS: Enable and Test X25519MLKEM768 (Ubuntu 26.04)](https://techbytes.cloud/apache-post-quantum-tls/)**.
The guide explains when and why to run each one. Read it before running anything on a production system.

**Video walkthrough:** [watch this guide on YouTube](https://www.youtube.com/watch?v=YoPhajTkehE)

## What you need

```bash
apache2 -v | head -1; openssl version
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

```apache
grep -rn SSLOpenSSLConfCmd /etc/apache2/
```

```apache
echo 'SSLOpenSSLConfCmd Groups X25519:prime256v1' | sudo tee /etc/apache2/conf-available/pqc.conf
sudo a2enconf -q pqc
sudo apachectl configtest && sudo systemctl reload apache2
tlsgroup
```

```text
Peer Temp Key: X25519, 253 bits
```

## Step 3: The fix

```apache
echo 'SSLOpenSSLConfCmd Groups X25519MLKEM768:X25519:prime256v1' | sudo tee /etc/apache2/conf-available/pqc.conf
sudo apachectl configtest && sudo systemctl reload apache2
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
Source: [https://techbytes.cloud/apache-post-quantum-tls/](https://techbytes.cloud/apache-post-quantum-tls/) - TechBytes, tested IT how-tos.

New how-to videos every week: [subscribe to TechBytes on YouTube](https://www.youtube.com/@techbytes-cloud?sub_confirmation=1).
