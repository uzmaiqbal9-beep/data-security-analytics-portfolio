# Project 5: IT Security Alerts & Software Budget Audit (SQL+ Excel)

## Business Problem
Audited high-severity IT security alerts and software budget request across 'Cleveland' and 'Remote' offices to identify security hotspots and pending spending bottlenecks.

## Part 1: SQL Security Alert Query
```sql
SELECT office, COUNT(*) AS high_alerts
FROM security_alerts
WHERE severity = 'High'
GROUP BY office
ORDER BY high_alerts DESC,
```

## Part 2: Excel Budget KPI Formulas
```excel
Total Requested (\$): =SUM(C2:C7)
Total Pending (\$): =SUMIF(D2:D7, "Pending", C2:C7)
Remote Pending (\$): =SUMIFS(C2:C7, B2:B7, "Remote", D2:D7,"Pending")
```

## Key Findings & Recommendations
- **Remote Security & Budget Concentration:** `Remote` accounted for 2 of the 3 high-severity security alerts (`Malware` and `Phishing`) and $2,700 (90%) of the $3,000 in pending software requests.
- **Action:** Prioritize security tool approvals and phishing training for remote staff before approving non-urgent hardware spend.
