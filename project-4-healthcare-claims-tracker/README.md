# Project 4: Healthcare Claims & Denials Tracker (Excel)

## Business Problem
Analyzed raw insurance claim exports across three departments (`Cardiology`, `Nursing`, `Billing`) to measure total billed revenue, denied claim dollars, and department-level denial bottlenecks.

## Excel Formulas Written
```excel
Total Billed (\$): =SUM(D2:D9)
Total Denied (\$): =SUMIF(E2:E9, "Denied", D2:D9)
Denial Rate (%):  =H3/H2
Cardiology Denied: =SUMIFS(D2:D9, B2:B9, "Cardiology", E2:E9, "Denied")
```

## Key Findings & Recommendations
- **Overall Denial Rate (52.87%):** Out of $8,700 billed across 8 claims, $4,600 was denied.
- **Top Denial Bottleneck (`Cardiology`):** Cardiology accounted for $2,500 (over half of all denied dollars), followed by `Nursing` ($1,150) and `Billing` ($950).
- **Action:** Audit Cardiology private-insurance coding workflows first to recover the largest share of denied revenue.
