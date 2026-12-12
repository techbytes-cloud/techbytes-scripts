# SSL Certificates Explained: How They Work, CAs, Keys, Formats and the 47-Day Change

Commands and config from our guide: **[SSL Certificates Explained: How They Work, CAs, Keys, Formats and the 47-Day Change](https://techbytes.cloud/ssl-certificates-explained/)**.
The guide explains when and why to run each one. Read it before running anything on a production system.

**Video walkthrough:** [watch this guide on YouTube](https://www.youtube.com/watch?v=DbRG1FUmRVQ)

## The CSR

```bash
openssl req -new -newkey rsa:2048 -nodes -keyout site.key -out site.csr -subj "/CN=www.example.com"
```

## Converting between formats

```bash
# View a certificate
openssl x509 -in cert.pem -noout -text

# DER to PEM, and PEM to DER
openssl x509 -inform der -in cert.der -out cert.pem
openssl x509 -outform der -in cert.pem -out cert.der

# PFX to PEM (certificate and key separately)
openssl pkcs12 -in site.pfx -clcerts -nokeys -out cert.pem
openssl pkcs12 -in site.pfx -nocerts -nodes -out site.key

# PEM to PFX (key + certificate + chain)
openssl pkcs12 -export -out site.pfx -inkey site.key -in cert.pem -certfile chain.pem

# P7B to PEM
openssl pkcs7 -print_certs -in certs.p7b -out certs.pem
```

```bash
openssl x509 -in cert.pem -noout -pubkey | openssl sha256
openssl pkey -in site.key -pubout | openssl sha256
```

```powershell
Get-ChildItem Cert:\LocalMachine\My | Select-Object Subject, NotAfter, Thumbprint
```

---
Source: [https://techbytes.cloud/ssl-certificates-explained/](https://techbytes.cloud/ssl-certificates-explained/) - TechBytes, tested IT how-tos.

New how-to videos every week: [subscribe to TechBytes on YouTube](https://www.youtube.com/@techbytes-cloud?sub_confirmation=1).
