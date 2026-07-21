# 1. Workflow Overview

## Purpose

The Duplicate Patient Detection workflow identifies, flags, and manages potential duplicate patient records within the Master Patient Index (MPI). It uses configurable identity matching algorithms to detect records that may represent the same individual, preventing fragmented medical histories, improving patient safety, and maintaining a single trusted patient identity across the healthcare enterprise.

---

# 2. Business Objectives

- Prevent duplicate patient records.
    
- Improve patient safety.
    
- Maintain a single enterprise patient identity.
    
- Improve data quality.
    
- Reduce registration errors.
    
- Support continuity of care.
    
- Improve billing and insurance accuracy.
    
- Simplify patient record management.
    
- Reduce operational inefficiencies.
    
- Ensure regulatory compliance.
    

---

# 3. Workflow Trigger

The workflow begins whenever patient identity information is created, updated, or synchronized.

Possible triggers include:

- New patient registration.
    
- Existing patient update.
    
- Online self-registration.
    
- Mobile app registration.
    
- Emergency registration.
    
- Patient data import.
    
- External health information exchange.
    
- Insurance enrollment.
    
- National Health ID synchronization.
    
- Bulk patient migration.
    
- Periodic duplicate detection scan.
    

---

# 4. Actors

## Primary Actors

- Registration Officer
    
- Health Information Management (HIM) Officer
    

---

## Hospital Actors

- Receptionist
    
- Front Desk Executive
    
- Medical Records Department
    
- Data Quality Team
    
- Registration Supervisor
    

---

## Supporting Systems

- Enterprise Patient Identity Service
    
- Master Patient Index (MPI)
    
- Identity Resolution Engine
    
- Hospital Information System (HIS)
    
- EMR/EHR
    
- CRM
    
- Billing System
    
- Laboratory Information System (LIS)
    
- Radiology Information System (RIS)
    
- Audit Service
    

---

## Administrative Actors

- HIM Manager
    
- Compliance Officer
    
- IT Administrator
    

---

# 5. Preconditions

- Master Patient Index is operational.
    
- Identity matching algorithms are configured.
    
- Duplicate detection rules are active.
    
- User permissions are configured.
    
- Audit logging is enabled.
    

---

# 6. Inputs

## Patient Demographics

- UHID / MRN
    
- Full Name
    
- Date of Birth
    
- Gender
    
- Mobile Number
    
- Email Address
    
- Address
    
- National ID
    
- Passport Number
    
- Government Health ID
    
- Insurance ID
    

---

## Registration Information

- Registration Date
    
- Registration Facility
    
- Registration Channel
    
- Source System
    

---

## Matching Information

- Exact Match Rules
    
- Fuzzy Match Rules
    
- Phonetic Matching Rules
    
- Confidence Threshold
    
- Duplicate Detection Configuration
    

---

# 7. High-Level Workflow

Patient information received

↓

Run identity matching

↓

Calculate confidence score

↓

Potential duplicate identified

↓

Present duplicate candidates

↓

Review by authorized staff

↓

Resolve duplicate status

↓

Update Master Patient Index

↓

Workflow completed

---

# 8. Detailed Process Steps

### Step 1

Patient demographic information is received through:

- Registration
    
- Appointment booking
    
- Mobile application
    
- Patient portal
    
- External integration
    
- Data migration
    
- National Health ID synchronization
    

---

### Step 2

The Identity Resolution Engine compares the incoming record against the Master Patient Index.

Matching techniques may include:

- Exact matching.
    
- Fuzzy matching.
    
- Phonetic matching.
    
- Alias matching.
    
- Transliteration matching.
    
- Weighted demographic matching.
    

---

### Step 3

The system calculates a confidence score for each potential match.

---

### Step 4

Potential duplicate candidates are ranked according to confidence.

Possible outcomes include:

- High-confidence duplicate.
    
- Possible duplicate requiring manual review.
    
- No duplicate detected.
    

---

### Step 5

If manual review is required, an authorized HIM or registration officer compares the records.

The reviewer evaluates:

- Demographics.
    
- Contact information.
    
- Identifiers.
    
- Clinical history.
    
- Supporting documentation.
    

---

### Step 6

The duplicate investigation is completed.

Possible decisions include:

- Confirm duplicate.
    
- Reject duplicate.
    
- Escalate for further investigation.
    

---

### Step 7

If confirmed, duplicate records are linked for merge processing or managed according to organizational policy.

No clinical or administrative records are deleted automatically.

---

### Step 8

The Master Patient Index is updated, audit logs are recorded, and downstream systems are notified where appropriate.

Workflow completed.

---

# 9. Decision Points

- Identity match found?
    
- Confidence score exceeds threshold?
    
- Manual review required?
    
- Duplicate confirmed?
    
- Merge approval required?
    
- Regulatory restrictions apply?
    
- Downstream systems synchronized?
    
- Investigation complete?
    
- Case closed?
    

---

# 10. Business Rules

- Every new or updated patient record must be evaluated against the Master Patient Index for potential duplicates.
    
- Identity matching thresholds must be configurable by the organization.
    
- High-confidence matches may be automatically flagged but must follow organizational policies before any merge action.
    
- Potential duplicates requiring manual review must be routed to authorized HIM personnel.
    
- Duplicate detection must never delete or overwrite patient records automatically.
    
- All duplicate investigations and outcomes must be fully auditable.
    
- Identity resolution policies must comply with applicable healthcare regulations and privacy requirements.
    

---

# 11. Exception Scenarios

- MPI unavailable.
    
- Identity matching service failure.
    
- Incomplete demographic information.
    
- Conflicting patient identifiers.
    
- Multiple possible duplicate candidates.
    
- Investigation cannot determine a definitive outcome.
    
- Unauthorized user attempts duplicate resolution.
    
- Synchronization failure with downstream systems.
    
- Network interruption.
    
- Corrupted patient data.
    

---

# 12. Outputs

Successful completion generates:

- Duplicate Detection Result
    
- Duplicate Investigation Record
    
- Potential Duplicate Alert
    
- Updated MPI Status
    
- Audit Log
    

---

# 13. Systems Involved

- Enterprise Patient Identity Service
    
- Master Patient Index (MPI)
    
- Identity Resolution Engine
    
- Hospital Information System (HIS)
    
- EMR/EHR
    
- CRM
    
- Billing System
    
- LIS
    
- RIS
    
- Audit Service
    

---

# 14. Documents Generated

- Duplicate Investigation Report
    
- Duplicate Detection Record
    
- Identity Resolution Log
    
- Audit Record
    

---

# 15. Notifications

### Registration Team

- Potential Duplicate Detected
    
- Manual Review Required
    
- Duplicate Investigation Completed
    

### HIM Team

- Duplicate Investigation Assignment
    
- Merge Recommendation
    
- Investigation Escalation
    

### Hospital Operations

- Data Quality Dashboard Update
    

---

# 16. KPIs

- Duplicate Detection Rate
    
- Duplicate Prevention Rate
    
- Identity Match Accuracy
    
- False Positive Rate
    
- False Negative Rate
    
- Average Investigation Time
    
- Duplicate Resolution Time
    
- Percentage of Records Requiring Manual Review
    
- MPI Data Quality Score
    
- Duplicate Backlog Size
    

---

# 17. Pain Points (Current State)

- Duplicate records caused by spelling variations, aliases, or incomplete demographic data.
    
- Manual detection is slow and inconsistent.
    
- Fragmented clinical histories increase patient safety risks.
    
- Duplicate billing and insurance claims create financial issues.
    
- High investigation workload for HIM teams.
    
- Multiple systems create independent patient identities.
    
- Limited visibility into enterprise-wide duplicate trends.
    

---

# 18. UX Opportunities

- Real-time duplicate warnings during patient registration before record creation.
    
- Side-by-side comparison of suspected duplicate records with highlighted matching fields.
    
- Confidence score visualization with explanations of why records were flagged.
    
- Guided investigation workflow for HIM staff with standardized review checklists.
    
- Enterprise dashboard showing duplicate trends, unresolved investigations, and data quality metrics.
    
- One-click navigation from duplicate alerts to patient records (subject to role-based access control).
    
- Advanced filters for investigation queues based on confidence score, facility, registration date, or source system.
    
- Explainable AI recommendations that help reviewers understand likely duplicate relationships without making the final decision automatically.
    
- Bulk review capabilities for duplicate records generated during large data migrations.
    

---

# 19. Future Automation Opportunities

- AI-powered identity resolution using demographic data, historical interactions, biometrics, and document verification.
    
- Machine learning models that continuously improve duplicate detection accuracy based on investigator feedback.
    
- Automated monitoring of duplicate trends across all hospitals in a healthcare network.
    
- Integration with national health identity platforms for real-time identity verification.
    
- Intelligent recommendations for record merge while preserving clinical safety and governance.
    
- Cross-enterprise identity matching across affiliated hospitals and partner organizations.
    
- Continuous data quality monitoring with predictive alerts for facilities experiencing increased duplicate creation.
    
- Enterprise analytics supporting identity governance, compliance reporting, and patient safety initiatives.
    
