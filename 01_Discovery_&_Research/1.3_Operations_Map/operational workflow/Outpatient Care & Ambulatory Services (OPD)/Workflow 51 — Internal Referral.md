# 1. Workflow Overview

## Purpose

The Internal Referral workflow enables authorized healthcare providers to request consultation, evaluation, or ongoing management from another clinician, specialty, or department within the same healthcare organization. It ensures referrals are clinically justified, electronically coordinated, traceable throughout their lifecycle, and seamlessly integrated into the patient's longitudinal record while promoting multidisciplinary collaboration and continuity of care.

---

# 2. Business Objectives

- Improve multidisciplinary collaboration.
    
- Ensure timely specialist consultation.
    
- Improve continuity of care.
    
- Standardize referral processes.
    
- Reduce unnecessary delays.
    
- Improve referral tracking.
    
- Optimize specialist utilization.
    
- Support coordinated treatment planning.
    
- Improve patient outcomes.
    
- Support regulatory compliance.
    

---

# 3. Workflow Trigger

The workflow begins when a clinician determines that expertise from another specialty or department within the organization is required.

Possible triggers include:

- Physician consultation.
    
- New diagnosis.
    
- Complex case management.
    
- Clinical Decision Support recommendation.
    
- Abnormal laboratory findings.
    
- Abnormal imaging findings.
    
- Procedure planning.
    
- Chronic disease management.
    
- Multidisciplinary care planning.
    

---

# 4. Actors

## Primary Actors

- Referring Physician
    
- Specialist Physician
    
- Consultant Physician
    
- Nurse Practitioner
    
- Physician Assistant
    

---

## Supporting Clinical Actors

- Referral Coordinator
    
- Care Coordinator
    
- Nurse
    
- Allied Health Professional
    

---

## Supporting Systems

- Referral Management Service
    
- EMR/EHR
    
- Scheduling Service
    
- Clinical Documentation Service
    
- Clinical Decision Support (CDS)
    
- Notification Service
    
- Patient Portal
    

---

## Administrative Actors

- Department Administrator
    
- Referral Coordinator
    
- Health Information Management (HIM)
    

---

# 5. Preconditions

- Active patient encounter exists.
    
- Patient identity has been verified.
    
- Referring clinician is authorized.
    
- Receiving specialty or department is available.
    
- Clinical information required for referral is documented.
    

---

# 6. Inputs

## Patient Information

- UHID / MRN
    
- Patient Name
    
- Age
    
- Gender
    
- Contact Information
    

---

## Encounter Information

- Encounter ID
    
- Visit Type
    
- Department
    
- Referring Clinician
    

---

## Clinical Information

- Chief Complaint
    
- Diagnoses
    
- Clinical Notes
    
- Laboratory Results
    
- Imaging Results
    
- Medications
    
- Allergies
    
- Procedures
    
- Care Plan
    

---

## Referral Information

- Receiving Department
    
- Receiving Specialty
    
- Receiving Provider (optional)
    
- Referral Type
    
- Priority
    
- Clinical Question
    
- Reason for Referral
    
- Supporting Documents
    
- Requested Timeframe
    

---

# 7. High-Level Workflow

Identify referral need

↓

Select receiving specialty

↓

Document referral reason

↓

Attach supporting clinical information

↓

Validate referral

↓

Generate referral request

↓

Notify receiving department

↓

Receiving clinician reviews referral

↓

Referral accepted, redirected, or declined

↓

Referral consultation completed

↓

Update encounter

↓

Workflow completed

---

# 8. Detailed Process Steps

### Step 1

The referring clinician determines that specialist input or services from another department are required.

---

### Step 2

The clinician selects the receiving department, specialty, or specific provider.

Examples include:

- Cardiology
    
- Neurology
    
- Orthopedics
    
- Dermatology
    
- Endocrinology
    
- Physiotherapy
    
- Dietetics
    
- Psychiatry
    

---

### Step 3

The clinician documents the referral request.

This includes:

- Clinical reason
    
- Specific consultation question
    
- Urgency
    
- Expected outcome
    
- Supporting diagnosis
    

---

### Step 4

Relevant clinical information is automatically attached.

Examples include:

- Progress notes
    
- Laboratory results
    
- Radiology reports
    
- Medication list
    
- Allergy profile
    
- Vital signs
    
- Care plans
    
- Previous consultations
    

---

### Step 5

The Referral Management Service validates the referral.

Validation includes:

- Receiving department availability
    
- Duplicate referral detection
    
- Referral completeness
    
- Required documentation
    
- Organizational routing rules
    

---

### Step 6

The referral request is electronically submitted to the receiving department.

The receiving clinician reviews the referral and may:

- Accept
    
- Redirect
    
- Request additional information
    
- Decline with documented reason
    

---

### Step 7

Once accepted, the referral is coordinated.

Activities may include:

- Appointment scheduling
    
- Queue assignment
    
- Consultation preparation
    
- Care coordination
    

---

### Step 8

The specialist completes the consultation.

The consultation outcome is documented and becomes part of the patient's longitudinal health record.

Referral status is updated.

Typical statuses include:

- Draft
    
- Submitted
    
- Under Review
    
- Accepted
    
- Redirected
    
- Additional Information Requested
    
- Scheduled
    
- Consultation Completed
    
- Closed
    
- Cancelled
    

Workflow completed.

---

# 9. Decision Points

- Referral clinically indicated?
    
- Receiving specialty available?
    
- Duplicate referral detected?
    
- Required documentation complete?
    
- Referral accepted?
    
- Additional information required?
    
- Referral redirected?
    
- Consultation completed?
    

---

# 10. Business Rules

- Every internal referral must be associated with an active patient encounter and an authorized referring clinician.
    
- The referral reason and specific clinical question shall be documented before submission.
    
- Relevant clinical information shall accompany the referral automatically whenever available.
    
- Receiving clinicians may accept, redirect, request additional information, or decline referrals according to organizational policy.
    
- Referral priority levels shall follow standardized organizational definitions (e.g., Routine, Urgent, STAT).
    
- Referral status changes shall be tracked throughout the complete referral lifecycle.
    
- All referral activities, communications, and clinical decisions shall be fully auditable.
    

---

# 11. Exception Scenarios

- Receiving specialty unavailable.
    
- Duplicate referral detected.
    
- Required documentation missing.
    
- Referral declined.
    
- Referral redirected to another specialty.
    
- Additional information requested.
    
- Scheduling unavailable.
    
- Communication failure.
    
- Referral cancelled.
    
- Emergency referral bypasses standard workflow according to organizational policy.
    

---

# 12. Outputs

Successful completion generates:

- Internal Referral Record
    
- Referral Request
    
- Consultation Assignment
    
- Referral Status Record
    
- Referral Audit Log
    

---

# 13. Systems Involved

- Referral Management Service
    
- EMR/EHR
    
- Scheduling Service
    
- Clinical Documentation Service
    
- Clinical Decision Support (CDS)
    
- Notification Service
    
- Patient Portal
    
- Audit Service
    

---

# 14. Documents Generated

- Internal Referral
    
- Consultation Request
    
- Referral Summary
    
- Specialist Consultation Note
    
- Referral Audit Log
    

---

# 15. Notifications

### Receiving Clinician

- New Referral Request
    
- Urgent Referral Alert
    
- Additional Information Available
    

### Referring Clinician

- Referral Accepted
    
- Referral Redirected
    
- Referral Declined
    
- Consultation Completed
    

### Patient

- Referral Created
    
- Appointment Scheduled
    
- Referral Status Update
    
- Consultation Reminder
    

### Referral Coordinator

- Pending Referral Review
    
- Overdue Referral
    
- Escalation Required
    

---

# 16. KPIs

- Referral Completion Rate
    
- Referral Acceptance Rate
    
- Average Referral Response Time
    
- Referral-to-Consultation Time
    
- Urgent Referral Turnaround Time
    
- Referral Redirection Rate
    
- Referral Cancellation Rate
    
- Specialist Utilization Rate
    
- Referral Documentation Completeness
    
- Patient Satisfaction with Referral Process
    

---

# 17. Pain Points (Current State)

- Referral requests often lack sufficient clinical context, requiring repeated communication between departments.
    
- Patients experience delays due to manual coordination and limited visibility into referral status.
    
- Duplicate referrals increase specialist workload and create unnecessary appointments.
    
- Inconsistent referral documentation results in incomplete clinical information for receiving providers.
    
- Limited integration between referral, scheduling, and clinical documentation systems causes fragmented workflows.
    
- Urgent referrals may not be appropriately prioritized, affecting patient care timelines.
    
- Tracking referral outcomes across multiple departments is often difficult without centralized management.
    

---

# 18. UX Opportunities

- Intelligent specialty recommendations based on diagnoses, symptoms, and organizational referral pathways.
    
- Dynamic referral forms that adapt to the selected specialty and automatically request only relevant information.
    
- Automatic attachment of recent laboratory results, imaging reports, medications, allergies, and consultation notes.
    
- Visual referral timeline showing the complete lifecycle from **Submitted** to **Consultation Completed**.
    
- One-click communication between referring and receiving clinicians for clarification without leaving the workflow.
    
- Integrated scheduling suggestions displaying the earliest available specialist appointments.
    
- Dashboards for clinicians and coordinators highlighting pending, overdue, and urgent referrals.
    
- Patient portal integration allowing patients to track referral status and upcoming specialist appointments.
    

---

# 19. Future Automation Opportunities

- AI-assisted specialty recommendations based on clinical presentation, diagnoses, laboratory findings, imaging results, and organizational referral guidelines.
    
- Intelligent routing to the most appropriate specialist using expertise, availability, workload, and location.
    
- Predictive prioritization of referrals according to patient acuity and clinical risk.
    
- Automatic identification of missing clinical information before referral submission.
    
- AI-generated referral summaries that extract key clinical findings from the patient's longitudinal record.
    
- Enterprise analytics monitoring referral quality, turnaround times, specialist demand, and multidisciplinary care performance.
    
- Integration with multidisciplinary team (MDT) workflows to automatically initiate case discussions for complex patients.
    
- Predictive care coordination identifying patients likely to require future specialty referrals based on disease progression.
    