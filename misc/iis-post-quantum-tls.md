# IIS Post-Quantum TLS on Windows Server 2025: Enable X25519MLKEM768

Commands and config from our guide: **[IIS Post-Quantum TLS on Windows Server 2025: Enable X25519MLKEM768](https://techbytes.cloud/iis-post-quantum-tls/)**.
The guide explains when and why to run each one. Read it before running anything on a production system.

**Video walkthrough:** [watch this guide on YouTube](https://www.youtube.com/watch?v=n9WV0ayzMPg)

## Step 1: Test the default from a client

```text
tlsgroup() { echo | openssl s_client -connect 172.16.0.4:443 -brief "$@" 2>&1 | grep -E 'group|Temp|errno'; }
tlsgroup
tlsgroup -groups X25519MLKEM768
```

```text
Peer Temp Key: X25519, 253 bits
write:errno=104
```

## Step 2: Look at the curve order on the server

```powershell
Get-WebBinding | Format-Table protocol,bindingInformation
Get-TlsEccCurve
```

```text
curve25519
SecP256r1MLKEM768
X25519MLKEM768
NistP256
NistP384
```

## Step 3: Enable the hybrid groups (with underscores)

```powershell
Enable-TlsEccCurve -Name X25519_MLKEM768 -Position 0
Enable-TlsEccCurve -Name SecP256r1_MLKEM768 -Position 1
Get-TlsEccCurve
```

```text
Restart-Computer -Force
```

## Step 4: Test again

```text
tlsgroup
tlsgroup -groups X25519MLKEM768
tlsgroup -groups X25519
```

```text
Negotiated TLS1.3 group: X25519MLKEM768
Negotiated TLS1.3 group: X25519MLKEM768
Peer Temp Key: X25519, 253 bits
```

## The Group Policy catch

```powershell
Get-ItemProperty "HKLM:\SOFTWARE\Policies\Microsoft\Cryptography\Configuration\SSL\00010002" -Name EccCurves
```

---
Source: [https://techbytes.cloud/iis-post-quantum-tls/](https://techbytes.cloud/iis-post-quantum-tls/) - TechBytes, tested IT how-tos.

New how-to videos every week: [subscribe to TechBytes on YouTube](https://www.youtube.com/@techbytes-cloud?sub_confirmation=1).
