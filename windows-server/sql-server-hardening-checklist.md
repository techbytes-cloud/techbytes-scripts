# SQL Server Hardening Checklist: 20 Steps to Secure Your Database

Commands and config from our guide: **[SQL Server Hardening Checklist: 20 Steps to Secure Your Database](https://techbytes.cloud/sql-server-hardening-checklist/)**.
The guide explains when and why to run each one. Read it before running anything on a production system.

## 2. Keep SQL Server on a supported version and patched

```text
SELECT @@VERSION;
```

## 6. Disable or rename the sa account

```text
ALTER LOGIN sa DISABLE;
-- or
ALTER LOGIN sa WITH NAME = [db_breakglass_admin];
```

## 7. Enforce password policy on SQL logins

```text
SELECT name, is_policy_checked, is_expiration_checked, is_disabled
FROM sys.sql_logins;
```

## 8. Review sysadmin members

```text
SELECT p.name, p.type_desc
FROM sys.server_role_members rm
JOIN sys.server_principals p ON rm.member_principal_id = p.principal_id
WHERE rm.role_principal_id = SUSER_ID('sysadmin');
```

## 10. Remove orphaned and unused logins

```text
EXEC sp_change_users_login 'Report';
```

## 11. Disable xp_cmdshell and other risky features

```text
SELECT name, value_in_use FROM sys.configurations
WHERE name IN ('xp_cmdshell','Ole Automation Procedures','clr enabled','Ad Hoc Distributed Queries','remote admin connections');
```

---
Source: [https://techbytes.cloud/sql-server-hardening-checklist/](https://techbytes.cloud/sql-server-hardening-checklist/) - TechBytes, tested IT how-tos.

New how-to videos every week: [subscribe to TechBytes on YouTube](https://www.youtube.com/@techbytes-cloud?sub_confirmation=1).
