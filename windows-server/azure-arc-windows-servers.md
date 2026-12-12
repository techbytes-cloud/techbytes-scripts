# Azure Arc for On-Premises Windows Servers: Setup, Monitoring and Security

Commands and config from our guide: **[Azure Arc for On-Premises Windows Servers: Setup, Monitoring and Security](https://techbytes.cloud/azure-arc-windows-servers/)**.
The guide explains when and why to run each one. Read it before running anything on a production system.

## Onboarding many servers

```text
azcmagent connect --subscription-id "<subscription-id>" --resource-group "<resource-group>" --location "<region>" --service-principal-id "<app-id>" --service-principal-secret "<secret>" --tenant-id "<tenant-id>"
```

## Check the agent

```text
azcmagent show
```

## Step 2: Collect event logs with Azure Monitor

```text
Event
| where EventLog == "Security" and EventID == 4625
| summarize FailedSignIns = count() by Computer
| order by FailedSignIns desc
```

---
Source: [https://techbytes.cloud/azure-arc-windows-servers/](https://techbytes.cloud/azure-arc-windows-servers/) - TechBytes, tested IT how-tos.

New how-to videos every week: [subscribe to TechBytes on YouTube](https://www.youtube.com/@techbytes-cloud?sub_confirmation=1).
