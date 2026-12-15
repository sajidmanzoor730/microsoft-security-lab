# Microsoft Security Investigation Lab

> **Dataset disclosure:** `data/security_alerts.csv` is an illustrative portfolio/lab dataset, not a real export from a Microsoft Defender for Endpoint or Microsoft Sentinel tenant. The KPI values and case outcomes demonstrate analysis methods only and must not be presented as production incident metrics. KQL examples are templates to validate against the actual workspace schema before use.

Microsoft security investigation project focused on endpoint alert triage, Microsoft Sentinel, KQL-based investigation, and security operations analytics.

![Microsoft Security Investigation Workflow](docs/investigation-workflow.svg)

## Security Operations Dashboard

![Security Operations Investigation Dashboard](docs/security-operations-dashboard.svg)

### Investigation Summary

| KPI | Result |
|---|---:|
| Alerts investigated | 12 |
| High severity | 7 |
| Medium severity | 5 |
| Resolved | 10 |
| Investigated | 2 |
| Average MTTR | 25.3 min |
| Malware alerts | 4 |
| Phishing alerts | 2 |

## Defender for Endpoint

![Defender for Endpoint Lab Analysis](docs/defender-lab-summary.svg)

The investigation covered malware, phishing, suspicious PowerShell activity, credential-access behavior, and unusual network connections.

Analysis included:
- Alert severity and context
- Detection source
- Affected device and entity
- MITRE ATT&CK technique mapping
- Investigation status
- Response action
- Mean time to resolution

## Microsoft Sentinel & KQL

![Microsoft Sentinel KQL Analysis](docs/sentinel-kql-summary.svg)

I prepared **5+ KQL query examples** covering filtering, aggregation, severity analysis, and entity-level investigation. These are templates; validate table names, columns, permissions, and results in your own Microsoft security workspace before using them.

### Alert investigation with AlertInfo and AlertEvidence

```kql
AlertInfo
| where Timestamp > ago(30d)
| where ServiceSource == "Microsoft Defender for Endpoint"
| join AlertEvidence on AlertId
| project Timestamp, AlertId, Title, Severity,
          Category, DetectionSource, DeviceName,
          EntityType, AttackTechniques
| order by Timestamp desc
```

### High-severity alerts

```kql
AlertInfo
| where Timestamp > ago(30d)
| where Severity == "High"
| summarize AlertCount = count()
    by Category, DetectionSource
| order by AlertCount desc
```

### MTTR analysis

```kql
SecurityAlert
| summarize
    AlertCount = count(),
    AvgMTTR = avg(MTTR_Minutes)
    by Severity
| order by AvgMTTR desc
```

## Investigation Dataset

The project dataset contains alert-level investigation fields including:

- Alert ID
- Timestamp
- Alert title
- Category
- Severity
- Service source
- Detection source
- MITRE ATT&CK technique
- Device
- Entity type
- Investigation status
- Action taken
- MTTR

[View the investigation dataset](data/security_alerts.csv)

[View KPI summary](data/security_metrics.csv)

## Security & Analytics Skills

**Microsoft Security:** Defender for Endpoint, Microsoft Sentinel, Defender for Cloud, Defender for Office 365  
**Security Analytics:** Alert Triage, Incident Investigation, Prioritization, Evidence Review, MITRE ATT&CK Mapping  
**Querying:** KQL, SQL  
**Analytics:** Power BI, Python, Pandas, Excel  
**Operations:** Escalation Management, RCA, SLA/MTTR Analysis, Technical Troubleshooting

## Related Analytics Project

### Helpdesk KPI Dashboard

**3,672 raw ticket rows → 3,600 unique tickets**

Analysis includes SLA adherence, CSAT, repeat tickets, MTTR, data quality, SQL-based deduplication, Power BI, Python/Pandas, and Streamlit.

Repository: https://github.com/sajidmanzoor730/helpdesk-kpi-dashboard

## Investigation Workflow

**Alert → Triage → Investigate → Query → Analyze → Prioritize → Respond → Operational Outcome**

This project demonstrates the combination of technical troubleshooting, security investigation, KQL analysis, and operational reporting.

---

**Sajid Manzoor**  
Data Analytics | Technical Operations | Microsoft Security  
GitHub: https://github.com/sajidmanzoor730

## Investigation reproducibility

Record the query time range, relevant entity identifiers and observed evidence for each lab case. Validate KQL table and column names against the target workspace before executing templates; keep illustrative metrics separate from tenant results.

<!-- Maintenance verification guidance -->
**How to verify:** For a reproducible Sentinel lab, record the UTC start and end time and the exact entity filter with the query. Check the same filter in a slightly wider time window before interpreting a missing event; distinguish delayed ingestion from an incorrect entity filter.
