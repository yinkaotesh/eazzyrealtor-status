# Maintenance

- Checks: `.upptimerc.yml` (eazzyrealtor.com and /api/health, every 5 minutes via Uptime CI).
- Token: repository secret `GH_PAT`. When it expires, monitoring stops silently; the EazzyRealtor super admin dashboard shows an amber warning. Create a new token and replace the secret.
- Alerts: each outage opens an issue assigned to yinkaotesh; GitHub emails the assignee.
