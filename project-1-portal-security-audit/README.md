# Project 1: Healthcare Portal Security & Failed Login Audit (SQL)

## Business Problem
Investigated abnormal overnight portal login activity across four hospital departments (`Billing`, `IT_Admin`, `Nursing`, `Finance`) to identify unauthorized access and high-risk accounts.

## SQL Queries Written

### 1. Isolate Off-Hours Logins from Unknown Devices
```sql
SELECT *
FROM portal_logs
WHERE device_type = 'Unknown' AND login_hour < 5;
```

### 2. Count & Rank Failed Logins by User
```sql
SELECT username, COUNT(*) AS failed_count
FROM portal_logs
WHERE login_status = 'Failed'
GROUP BY username
ORDER BY failed_count DESC;
```

## Key Findings & Recommendations
* **Compromised Account (`m_jones`, Nursing):** Detected 3 failed login attempts followed by 1 successful login at 2:00 AM from external IP `185.220.101.4` on an unrecognized device. **Action:** Force immediate password reset and lock active session.
* **Blocked Brute-Force Attempt (`k_davis`, IT_Admin):** Identified 2 repeated failed login attempts at 3:00 AM from `45.33.32.156`. **Action:** Block external IP at the firewall.
