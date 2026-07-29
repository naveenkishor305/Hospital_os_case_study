# 1. Workflow Overview

## Purpose

The External Referral workflow enables authorized healthcare providers to refer patients to external healthcare organizations, specialists, diagnostic centers, or community healthcare providers for consultation, investigation, treatment, or ongoing management. It ensures referrals are clinically justified, securely exchanged, appropriately documented, traceable throughout their lifecycle, and coordinated across organizational boundaries while maintaining continuity of care and regulatory compliance.

---

# 2. Business Objectives

- Ensure continuity of care across healthcare organizations.
    
- Standardize external referral processes.
    
- Improve coordination with external providers.
    
- Reduce delays in accessing specialized care.
    
- Support secure clinical information exchange.
    
- Improve referral tracking and follow-up.
    
- Meet insurance and payer requirements.
    
- Support regulatory and privacy compliance.
    
- Reduce duplicate investigations.
    
- Improve patient outcomes.
    

---

# 3. Workflow Trigger

The workflow begins when a clinician determines that care outside the current healthcare organization is required.

Possible triggers include:

- Specialist services unavailable internally.
    
- Advanced diagnostic testing required.
    
- Specialized surgical intervention.
    
- Long-term rehabilitation.
    
- Oncology referral.
    
- Mental health referral.
    
- Home healthcare services.
    
- Community healthcare services.
    
- Insurance network requirements.
    
- Patient preference.
    

---

# 4. Actors

## Primary Actors

- Referring Physician
    
- Specialist Physician
    
- Nurse Practitioner
    
- Physician Assistant
    

---

## External Actors

- External Specialist
    
- External Hospital
    
- External Laboratory
    
- External Imaging Center
    
- Rehabilitation Center
    
- Community Healthcare Provider
    
- Home Healthcare Provider
    

---

## Supporting Clinical Actors

- Referral Coordinator
    
- Care Coordinator
    
- Case Manager
    
- Nurse
    

---

## Supporting Systems

- Referral Management Service
    
- EMR/EHR
    
- Interoperability Gateway (HL7/FHIR/HIE)
    
- Clinical Document Management Service
    
- Scheduling Service (where integrated)
    
- Insurance Management Service
    
- Clinical Decision Support (CDS)
    
- Patient Portal
    
- Notification Service
    

---

## Administrative Actors

- Referral Administrator
    
- Health Information Management (HIM)
    
- Insurance Coordinator
    

---

# 5. Preconditions

- Active patient encounter exists.
    
- Patient identity has been verified.
    
- Referring clinician is authorized.
    
- Referral destination is identified.
    
- Clinical documentation is available.
    
- Patient consent for external information sharing has been obtained where required.
    
- Applicable insurance and authorization requirements are available.
    

---

# 6. Inputs

## Patient Information

- UHID / MRN
    
- Patient Name
    
- Date of Birth
    
- Gender
    
- Contact Information
    
- Emergency Contact
    

---

## Encounter Information

- Encounter ID
    
- Referring Department
    
- Referring Clinician
    
- Visit Type
    

---

## Clinical Information

- Chief Complaint
    
- Diagnoses
    
- Clinical Notes
    
- Laboratory Results
    
- Imaging Results
    
- Medication List
    
- Allergy Profile
    
- Procedure History
    
- Care Plan
    
- Discharge Summary (if applicable)
    

---

## Referral Information

- External Organization
    
- External Provider
    
- Specialty
    
- Referral Type
    
- Priority
    
- Clinical Question
    
- Reason for Referral
    
- Supporting Documents
    
- Insurance Information
    
- Authorization Details
    

---

# 7. High-Level Workflow

Identify referral need

↓

Select external provider

↓

Document referral reason

↓

Obtain patient consent

↓

Attach clinical documentation

↓

Validate referral

↓

Complete insurance/authorization checks

↓

Generate referral package

↓

Securely transmit referral

↓

Track referral status

↓

Receive consultation outcome

↓

Update patient record

↓

Workflow completed

---

# 8. Detailed Process Steps

### Step 1

The clinician determines that external healthcare services are required because the necessary expertise, services, or facilities are unavailable internally or because referral is clinically appropriate.

---

### Step 2

The clinician selects the external healthcare organization, specialty, or provider.

Examples include:

- Tertiary care hospital
    
- Oncology center
    
- Cardiology institute
    
- Rehabilitation facility
    
- External imaging center
    
- External laboratory
    
- Mental health provider
    
- Home healthcare agency
    

---

### Step 3

The clinician documents:

- Reason for referral
    
- Clinical question
    
- Urgency
    
- Expected outcome
    
- Relevant diagnoses
    
- Required services
    

---

### Step 4

Patient consent is obtained for sharing clinical information with the external organization whenever required by law or organizational policy.

Consent status is recorded.

---

### Step 5

The Referral Management Service assembles the referral package.

The package may include:

- Referral letter
    
- Clinical summary
    
- Progress notes
    
- Medication list
    
- Allergy profile
    
- Laboratory reports
    
- Radiology reports
    
- Procedure reports
    
- Care plans
    
- Discharge summaries
    

---

### Step 6

The referral undergoes validation.

Validation includes:

- Referral completeness
    
- Required documentation
    
- Insurance authorization
    
- External provider availability
    
- Secure communication method
    
- Privacy and consent verification
    

---

### Step 7

The referral package is securely transmitted using approved interoperability mechanisms.

Examples include:

- HL7 FHIR
    
- HL7 v2
    
- Clinical Document Architecture (CDA)
    
- Health Information Exchange (HIE)
    
- Secure Direct Messaging
    
- Secure encrypted email (where permitted)
    
- Printed referral packet (fallback)
    

---

### Step 8

The referral lifecycle is tracked.

Typical statuses include:

- Draft
    
- Submitted
    
- Sent
    
- Received
    
- Accepted
    
- Appointment Scheduled
    
- Consultation Completed
    
- Report Received
    
- Closed
    
- Cancelled
    

---

### Step 9

When available, consultation findings or treatment recommendations from the external provider are incorporated into the patient's longitudinal health record.

Workflow completed.

---

# 9. Decision Points

- External referral clinically indicated?
    
- External provider identified?
    
- Patient consent obtained?
    
- Required documentation complete?
    
- Insurance authorization required?
    
- Referral successfully transmitted?
    
- External provider accepted referral?
    
- Consultation completed?
    
- External report received?
    

---

# 10. Business Rules

- Every external referral must be associated with an active patient encounter and an authorized referring clinician.
    
- The referral reason, clinical question, and supporting documentation shall be completed before transmission.
    
- Patient consent for sharing protected health information shall be obtained whenever required by applicable laws or organizational policy.
    
- Only the minimum necessary clinical information required to support the referral should be shared.
    
- External referrals requiring insurance authorization shall not proceed until required approvals are completed unless organizational emergency policies apply.
    
- Referral status shall be tracked throughout the complete referral lifecycle until the referral is closed.
    
- All referral documents, communications, and status changes shall be fully auditable.
    

---

# 11. Exception Scenarios

- External provider unavailable.
    
- Patient declines referral.
    
- Consent not obtained.
    
- Insurance authorization denied.
    
- Missing clinical documentation.
    
- Secure transmission failure.
    
- External provider rejects referral.
    
- External consultation report not returned.
    
- Referral cancelled.
    
- Emergency referral requiring expedited communication.
    

---

# 12. Outputs

Successful completion generates:

- External Referral Record
    
- Referral Letter
    
- Clinical Referral Package
    
- Referral Status Record
    
- External Consultation Record (when received)
    
- Referral Audit Log
    

---

# 13. Systems Involved

- Referral Management Service
    
- EMR/EHR
    
- Interoperability Gateway (HL7/FHIR/HIE)
    
- Clinical Document Management Service
    
- Insurance Management Service
    
- Scheduling Service (where integrated)
    
- Clinical Decision Support (CDS)
    
- Patient Portal
    
- Notification Service
    
- Audit Service
    

---

# 14. Documents Generated

- External Referral Letter
    
- Clinical Summary
    
- Referral Package
    
- Authorization Documentation
    
- External Consultation Report
    
- Referral Audit Log
    

---

# 15. Notifications

### Patient

- External Referral Created
    
- Authorization Status
    
- Appointment Information
    
- Referral Status Updates
    
- Follow-up Reminder
    

### Referring Clinician

- Referral Successfully Sent
    
- Referral Accepted
    
- Referral Rejected
    
- External Consultation Report Received
    

### Referral Coordinator

- Referral Pending
    
- Missing Documentation
    
- Authorization Required
    
- Overdue Referral Follow-up
    

### External Provider

- New Referral Package
    
- Updated Clinical Information (if applicable)
    

---

# 16. KPIs

- External Referral Completion Rate
    
- Referral Acceptance Rate
    
- Referral-to-Appointment Time
    
- Referral-to-Consultation Time
    
- Insurance Authorization Turnaround Time
    
- External Report Return Rate
    
- Referral Documentation Completeness
    
- Secure Transmission Success Rate
    
- Referral Cancellation Rate
    
- Patient Satisfaction with Referral Process
    

---

# 17. Pain Points (Current State)

- External referrals often rely on manual document exchange, leading to delays and incomplete information.
    
- Lack of interoperability between healthcare organizations results in repeated investigations and fragmented care.
    
- Insurance authorization requirements delay referrals to external providers.
    
- Patients frequently become responsible for coordinating appointments and transporting clinical documents.
    
- Referral status is often difficult to track once information leaves the organization.
    
- External consultation reports may not be returned promptly, disrupting continuity of care.
    
- Differences in documentation standards across organizations complicate clinical communication.
    

---

# 18. UX Opportunities

- Intelligent external provider search with filters for specialty, location, insurance network, services offered, and appointment availability.
    
- Automatic generation of referral letters and clinical summaries using structured data from the patient's record.
    
- One-click inclusion of relevant laboratory results, imaging reports, medications, allergies, and consultation notes.
    
- Visual referral lifecycle tracking from **Draft** through **Consultation Completed** and **Report Received**.
    
- Integrated consent capture and authorization tracking within the referral workflow.
    
- Dashboards for coordinators highlighting pending authorizations, overdue referrals, and missing consultation reports.
    
- Patient portal integration allowing patients to view referral details, appointments, required documents, and status updates.
    
- Automatic reconciliation of external consultation reports into the patient's longitudinal record.
    

---

# 19. Future Automation Opportunities

- AI-assisted recommendation of the most appropriate external provider based on specialty, outcomes, insurance network, patient location, availability, and clinical complexity.
    
- Automatic generation of concise referral summaries using ambient AI and structured clinical documentation.
    
- Intelligent selection of the minimum necessary clinical documents required for each referral type.
    
- Real-time interoperability with regional and national Health Information Exchanges to exchange referral data seamlessly.
    
- Predictive analytics identifying patients at risk of missed external appointments and initiating proactive follow-up.
    
- AI-powered tracking of outstanding external consultation reports with automated reminders to external providers.
    
- Enterprise analytics measuring referral quality, network utilization, care coordination performance, and referral outcomes.
    
- Integration with population health and care management platforms to coordinate ongoing care across multiple organizations.
    