# SPF, DKIM and DMARC Explained: A Step-by-Step Setup Guide

Commands and config from our guide: **[SPF, DKIM and DMARC Explained: A Step-by-Step Setup Guide](https://techbytes.cloud/spf-dkim-dmarc-setup-guide/)**.
The guide explains when and why to run each one. Read it before running anything on a production system.

**Video walkthrough:** [watch this guide on YouTube](https://www.youtube.com/watch?v=-C9XAh0AOPM)

## Step 2: Create an SPF record

```text
v=spf1 include:spf.protection.outlook.com -all
```

```text
v=spf1 include:_spf.google.com -all
```

```text
v=spf1 include:spf.protection.outlook.com include:_spf.mlsend.com -all
```

## Step 4: Add DMARC in monitoring mode

```text
v=DMARC1; p=none; rua=mailto:dmarc@yourcompany.com; fo=1
```

## Step 6: Move to enforcement

```text
v=DMARC1; p=quarantine; pct=25; rua=mailto:dmarc@yourcompany.com
```

```text
v=DMARC1; p=reject; rua=mailto:dmarc@yourcompany.com
```

## Protect domains that don't send email

```text
SPF:   v=spf1 -all
DMARC: v=DMARC1; p=reject;
```

---
Source: [https://techbytes.cloud/spf-dkim-dmarc-setup-guide/](https://techbytes.cloud/spf-dkim-dmarc-setup-guide/) - TechBytes, tested IT how-tos.

New how-to videos every week: [subscribe to TechBytes on YouTube](https://www.youtube.com/@techbytes-cloud?sub_confirmation=1).
