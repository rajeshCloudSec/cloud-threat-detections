# ☁️ Cloud Threat Detections

MITRE ATT&CK–aligned detection library for AWS and Azure telemetry.  
This repo includes sample Splunk correlation searches, KQL queries, dashboards, and guidance for tuning.

## Sample content
- `spl/` — Splunk SPL correlation searches (.spl)
- `kql/` — KQL detection queries for Azure Sentinel
- `dashboards/` — Markdown examples for Splunk dashboards

## Example SPL
```spl
index=aws_cloudtrail eventName=ConsoleLogin userIdentity.type=Root
| stats count by userIdentity.arn, sourceIPAddress
| where count > 1
```

## Example KQL
```kql
SigninLogs
| where RiskLevel > 0 and ConditionalAccessStatus == "failure"
| summarize count() by UserPrincipalName, IPAddress
```

