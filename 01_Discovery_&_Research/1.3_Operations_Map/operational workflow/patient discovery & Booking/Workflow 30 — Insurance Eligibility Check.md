# 1. Workflow Overview

## Purpose

The Insurance Eligibility Check workflow verifies a patient's insurance coverage, policy status, benefits, network eligibility, and service coverage before healthcare services are delivered. It enables healthcare providers to confirm financial eligibility, minimize claim denials, ensure compliance with payer rules, and provide patients with accurate information regarding covered and non-covered services.

---

# 2. Business Objectives

- Verify insurance coverage.
    
- Confirm patient eligibility.
    
- Reduce claim denials.
    
- Improve revenue cycle efficiency.
    
- Ensure payer compliance.
    
- Improve patient financial transparency.
    
- Reduce billing disputes.
    
- Accelerate registration and scheduling.
    
- Support cashless treatment.
    
- Improve operational efficiency.
    

---

# 3. Workflow Trigger

The workflow begins whenever insurance verification is required before providing healthcare services.

Possible triggers include:

- Appointment booking.
    
- OPD registration.
    
- Emergency registration.
    
- Inpatient admission.
    
- Surgery scheduling.
    
- Laboratory order.
    
- Radiology request.
    
- Pharmacy dispensing.
    
- Telemedicine consultation.
    
- Home healthcare request.
    
- Pre-authorization request.
    
- Billing initiation.
    

---

# 4. Actors

## Primary Actors

- Patient
    
- Authorized Caregiver
    

---

## Hospital Actors

- Registration Officer
    
- Insurance Coordinator
    
- Billing Executive
    
- Receptionist
    
- Financial Counselor
    
- Admission Officer
    

---

## Clinical Actors

- Treating Doctor
    
- Care Coordinator
    

---

## Supporting Systems

- Insurance & Payer Management Service
    
- Hospital Information System (HIS)
    
- Billing System
    
- Appointment Management System
    
- EMR/EHR
    
- CRM
    
- Pre-Authorization Management
    
- Notification Service
    
- Analytics Platform
    

---

## External Actors

- Insurance Company
    
- Third-Party Administrator (TPA)
    
- Government Health Scheme
    
- Corporate Healthcare Program
    

---

## Administrative Actors

- Revenue Cycle Manager
    
- Hospital Administrator
    
- IT Administrator
    

---

# 5. Preconditions

- Patient identity is verified.
    
- Insurance information is available.
    
- Payer integration is operational or manual verification procedures are available.
    
- Payer rules are configured.
    
- User authentication is complete.
    

---

# 6. Inputs

## Patient Information

- UHID
    
- Patient Name
    
- Date of Birth
    
- Contact Information
    

---

## Insurance Information

- Insurance Provider
    
- Policy Number
    
- Member ID
    
- Group Number
    
- TPA Information
    
- Insurance Plan
    
- Policy Effective Date
    
- Policy Expiry Date
    

---

## Service Information

- Requested Service
    
- Department
    
- Specialty
    
- Procedure
    
- Diagnosis (if applicable)
    
- Consultation Type
    

---

## Administrative Information

- Branch
    
- Facility
    
- Corporate Account
    
- Government Scheme
    
- Referral Information
    

---

# 7. High-Level Workflow

Insurance verification initiated

↓

Retrieve insurance information

↓

Validate policy

↓

Verify patient eligibility

↓

Check service coverage

↓

Determine financial responsibility

↓

Update eligibility status

↓

Notify stakeholders

↓

Continue downstream workflow

↓

Workflow completed

---

# 8. Detailed Process Steps

### Step 1

Insurance verification is initiated through:

- Appointment booking
    
- Registration
    
- Admission
    
- Billing
    
- Pre-authorization
    
- Clinical order entry
    

---

### Step 2

The Insurance & Payer Management Service retrieves insurance details from the patient record or payer system.

---

### Step 3

The system validates:

- Policy status
    
- Member eligibility
    
- Coverage period
    
- Network participation
    
- Payer rules
    

---

### Step 4

The requested healthcare service is evaluated against the patient's insurance benefits.

Checks may include:

- Covered services
    
- Excluded services
    
- Co-payment requirements
    
- Deductibles
    
- Coverage limits
    
- Referral requirements
    
- Pre-authorization requirements
    

---

### Step 5

The system determines the financial outcome.

Possible outcomes include:

- Fully covered
    
- Partially covered
    
- Co-payment required
    
- Deductible applicable
    
- Coverage unavailable
    
- Pre-authorization required
    

---

### Step 6

Eligibility status is recorded and shared with downstream workflows.

---

### Step 7

Registration, appointment, billing, and clinical systems receive updated insurance information.

---

### Step 8

Patients and operational teams receive notifications where appropriate.

Workflow completed.

---

# 9. Decision Points

- Insurance information available?
    
- Policy active?
    
- Patient eligible?
    
- Provider in network?
    
- Requested service covered?
    
- Referral required?
    
- Pre-authorization required?
    
- Co-payment applicable?
    
- Manual verification required?
    

---

# 10. Business Rules

- Insurance eligibility must be verified before delivering covered services whenever organizational policy or payer contracts require it.
    
- Eligibility validation must consider policy status, member enrollment, network participation, and benefit rules.
    
- Coverage decisions must distinguish between covered, partially covered, and non-covered services.
    
- Services requiring referrals or pre-authorizations must not proceed until applicable requirements are satisfied, except where emergency regulations or organizational policies permit.
    
- Eligibility responses must be retained with the patient encounter for audit and billing purposes.
    
- Manual verification procedures must be available when electronic payer verification is unavailable.
    
- All eligibility verification activities must be fully auditable.
    

---

# 11. Exception Scenarios

- Insurance policy not found.
    
- Policy expired.
    
- Patient not eligible.
    
- Service excluded from coverage.
    
- Out-of-network provider.
    
- Payer system unavailable.
    
- Invalid policy information.
    
- Manual verification required.
    
- Network timeout.
    
- Government scheme verification failure.
    

---

# 12. Outputs

Successful completion generates:

- Insurance Eligibility Result
    
- Coverage Verification Record
    
- Financial Responsibility Summary
    
- Updated Patient Insurance Status
    
- Eligibility Audit Log
    

---

# 13. Systems Involved

- Insurance & Payer Management Service
    
- Hospital Information System (HIS)
    
- Billing System
    
- Appointment Management System
    
- EMR/EHR
    
- CRM
    
- Pre-Authorization Management
    
- Notification Service
    
- Analytics Platform
    
- Audit Service
    

---

# 14. Documents Generated

- Insurance Eligibility Report
    
- Coverage Verification Record
    
- Financial Responsibility Estimate
    
- Eligibility Audit Record
    

---

# 15. Notifications

### Patient

- Insurance Eligibility Confirmation
    
- Coverage Summary
    
- Co-payment or Deductible Notification
    
- Additional Documentation Request
    

### Hospital Staff

- Insurance Verification Complete
    
- Manual Review Required
    
- Financial Counselor Notification
    
- Billing Team Alert
    
- Registration Team Update
    

### External Parties (If Applicable)

- Insurance Company
    
- Third-Party Administrator (TPA)
    
- Corporate Healthcare Coordinator
    
- Government Health Scheme Administrator
    

---

# 16. KPIs

- Eligibility Verification Turnaround Time
    
- Electronic Verification Success Rate
    
- Manual Verification Rate
    
- Claim Denial Rate Due to Eligibility Issues
    
- Coverage Verification Accuracy
    
- Registration Delay Due to Insurance Verification
    
- Percentage of Patients Verified Before Service
    
- Average Patient Financial Responsibility Identified
    
- Payer Response Time
    
- Eligibility SLA Compliance
    

---

# 17. Pain Points (Current State)

- Delays caused by manual insurance verification.
    
- Inconsistent payer rules across insurance providers and TPAs.
    
- Patients unaware of out-of-pocket expenses before treatment.
    
- Frequent claim denials due to eligibility or coverage issues.
    
- Difficulty tracking eligibility status across multiple encounters.
    
- Downtime or slow responses from external payer systems.
    
- Administrative burden from repeated eligibility checks for recurring visits.
    

---

# 18. UX Opportunities

- Unified insurance verification dashboard displaying eligibility status, policy details, coverage, and financial responsibility.
    
- Real-time eligibility indicators integrated into registration and appointment workflows.
    
- Visual explanation of covered services, exclusions, co-payments, deductibles, and pre-authorization requirements.
    
- Automatic prompts for missing insurance information or required supporting documents.
    
- One-click re-verification when policy details change or payer responses expire.
    
- Patient-facing financial estimate screen before confirming appointments or admissions.
    
- Operational dashboard tracking verification progress, payer response times, and pending manual reviews.
    
- Role-based access ensuring sensitive financial and insurance information is visible only to authorized users.
    
- Integrated communication tools for contacting payers or TPAs when manual clarification is required.
    

---

# 19. Future Automation Opportunities

- Real-time API integration with insurance companies, TPAs, and government health schemes for instant eligibility verification.
    
- AI-assisted interpretation of payer responses to identify coverage limitations and recommend next steps.
    
- Predictive identification of claims at risk of denial due to eligibility or policy issues before services are rendered.
    
- Automatic scheduling of re-verification for long treatment plans where eligibility may change over time.
    
- Intelligent routing of patients to in-network providers or covered facilities based on insurance benefits.
    
- Automated generation of patient cost estimates using contracted payer rates, deductibles, and co-payment rules.
    
- Continuous monitoring of payer eligibility rules with automatic updates to hospital configuration.
    
- Enterprise analytics identifying payer performance, eligibility trends, denial causes, and opportunities for revenue cycle optimization.
    

---

# Enterprise Design Note

**Insurance Eligibility Check should be implemented as a core capability of a centralized Insurance & Payer Management Service rather than within Appointment Management or Billing.** It provides reusable eligibility verification services to all clinical and administrative workflows that depend on insurance coverage.

The Insurance & Payer Management Service should be responsible for:

- Verifying patient insurance eligibility, policy status, and benefit coverage using configurable payer rules and electronic verification services.
    
- Determining service coverage, network participation, referral requirements, co-payments, deductibles, coverage limits, and pre-authorization requirements.
    
- Supporting both real-time electronic verification and manual verification workflows when payer integrations are unavailable.
    
- Providing verified eligibility information to Appointment Management, Registration, Admissions, Billing, Surgery Scheduling, Laboratory, Radiology, Pharmacy, Home Healthcare, and Telemedicine.
    
- Maintaining complete verification histories, audit trails, payer communications, and financial responsibility records.
    
- Delivering enterprise analytics on eligibility verification performance, payer responsiveness, claim denial trends, and revenue cycle efficiency.
    

By implementing Insurance Eligibility Check as a centralized enterprise service, the healthcare ERP establishes a consistent and reusable insurance verification capability that improves patient financial transparency, reduces claim denials, accelerates care delivery, and strengthens revenue cycle performance across the healthcare organization.