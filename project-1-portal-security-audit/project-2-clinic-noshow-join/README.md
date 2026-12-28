# Project 2: Healthcare Clinic No-Show Analysis (`INNER JOIN`)

## Business Problem
Combined separate patient demographics (`patients`) and scheduling (`appointments`) tables to identify missed appointments (`No_Show`) across clinic departments and insurance types.

## SQL Query Written
```sql
SELECT patients.patient_name, patients.insurance_type, appointments.clinic_dept, appointments.appt_status
FROM patients
INNER JOIN appointments ON patients.patient_id = appointments.patient_id
WHERE appointments.appt_status = 'No_Show';
```

## Key Findings
* **Joined Multi-Table Data:** Connected `patients` and `appointments` on the shared `patient_id` key to link scheduling status with patient insurance coverage.
* **No-Show Bottlenecks:** Identified missed appointments in `Primary_Care` (`David Kim`, Private) and `Neurology` (`Elena Cruz`, Medicaid), enabling targeted reminder outreach.
