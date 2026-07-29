# 1. Workflow Overview

## Purpose

The OPD Discharge / Visit Closure workflow formally concludes an outpatient encounter after all clinical, administrative, financial, and patient communication activities have been completed. It ensures the patient leaves with complete instructions, required documents, prescriptions, referrals, follow-up plans, and access to ongoing care while officially closing the outpatient episode within the healthcare organization.

---

# 2. Business Objectives

- Officially close the outpatient visit.
    
- Ensure safe patient transition from the healthcare facility.
    
- Deliver complete visit documentation.
    
- Improve continuity of care.
    
- Ensure patients understand post-visit instructions.
    
- Support financial and administrative completion.
    
- Maintain medico-legal compliance.
    
- Improve patient experience.
    
- Enable downstream reporting and analytics.
    
- Preserve a complete longitudinal health record.
    

---

# 3. Workflow Trigger

The workflow begins after the outpatient encounter has been clinically completed and is ready for administrative closure.

Typical triggers include:

- OPD Visit Completion finalized.
    
- Clinical documentation signed.
    
- Required prescriptions completed.
    
- Orders finalized.
    
- Follow-up plan documented.
    
- Billing completed or deferred according to organizational policy.
    

---

# 4. Actors

## Primary Actors

- Physician
    
- Nurse
    
- Front Desk / Registration Staff
    

---

## Supporting Clinical Actors

- Pharmacist
    
- Care Coordinator
    
- Referral Coordinator
    
- Patient Educator
    

---

## Supporting Systems

- Encounter Management Service
    
- EMR/EHR
    
- Billing Service
    
- Pharmacy Information System
    
- Patient Education Management Service
    
- Follow-up & Recall Management Service
    
- Referral Management Service
    
- Patient Portal
    
- Notification Service
    

---

## Administrative Actors

- Billing Officer
    
- Medical Records Officer
    
- Health Information Management (HIM)
    

---

# 5. Preconditions

- OPD Visit Completion has been completed.
    
- Clinical documentation is finalized.
    
- Encounter status is **Completed**.
    
- Patient identity has been verified.
    
- Required discharge documents are available.
    

---

# 6. Inputs

## Patient Information

- UHID / MRN
    
- Patient Name
    
- Contact Information
    
- Communication Preferences
    

---

## Encounter Information

- Encounter ID
    
- Visit Type
    
- Department
    
- Treating Clinician
    
- Visit Summary
    

---

## Clinical Information

- Diagnoses
    
- Prescriptions
    
- Laboratory Orders
    
- Radiology Orders
    
- Procedure Orders
    
- Referrals
    
- Patient Education
    
- Follow-up Plan
    

---

## Administrative Information

- Billing Status
    
- Payment Status
    
- Insurance Information
    
- Visit Completion Status
    

---

# 7. High-Level Workflow

Verify encounter completion

↓

Prepare discharge package

↓

Review instructions with patient

↓

Deliver prescriptions and orders

↓

Provide follow-up instructions

↓

Complete administrative requirements

↓

Update encounter status

↓

Close OPD visit

↓

Patient exits facility

↓

Workflow completed

---

# 8. Detailed Process Steps

### Step 1

The Encounter Management Service verifies that the outpatient encounter has been clinically completed and all mandatory activities have been finalized.

---

### Step 2

A comprehensive outpatient visit package is prepared.

This may include:

- Visit summary
    
- Diagnoses
    
- Medication list
    
- Prescriptions
    
- Laboratory requisitions
    
- Radiology requisitions
    
- Procedure requests
    
- Referral documents
    
- Patient education materials
    
- Follow-up instructions
    
- Medical certificates (if applicable)
    

---

### Step 3

A clinician or designated staff member reviews the visit outcome with the patient.

Discussion may include:

- Diagnosis
    
- Treatment provided
    
- Medication instructions
    
- Warning signs
    
- Lifestyle recommendations
    
- Follow-up requirements
    
- Emergency contact instructions
    

---

### Step 4

Required documents are provided through one or more delivery channels.

Examples include:

- Printed documents
    
- Patient portal
    
- Mobile application
    
- Email
    
- Secure messaging
    

---

### Step 5

Administrative activities are completed.

Examples include:

- Payment verification
    
- Insurance confirmation
    
- Visit summary distribution
    
- Patient acknowledgment (where applicable)
    

---

### Step 6

The Encounter Management Service changes the visit status to **Closed**.

Typical encounter lifecycle becomes:

- Scheduled
    
- Checked-In
    
- In Consultation
    
- Completed
    
- Closed
    
- Archived
    

---

### Step 7

The patient's outpatient episode is officially closed.

All longitudinal clinical information remains available for future encounters.

Workflow completed.

---

# 9. Decision Points

- Clinical encounter completed?
    
- All required documents generated?
    
- Prescriptions issued?
    
- Follow-up instructions available?
    
- Billing requirements satisfied?
    
- Patient education completed?
    
- Administrative activities completed?
    
- Visit eligible for closure?
    

---

# 10. Business Rules

- OPD visits shall not be administratively closed until the clinical encounter has been completed.
    
- Patients shall receive all clinically required prescriptions, referrals, investigation requests, education materials, and follow-up instructions before leaving the facility.
    
- Visit summaries shall be generated from finalized clinical documentation and made available through approved delivery channels.
    
- Administrative closure shall update the encounter lifecycle without modifying finalized clinical documentation.
    
- Patients shall retain access to discharge documents through the patient portal whenever organizational policy supports digital access.
    
- Visit closure shall trigger downstream processes such as patient notifications, satisfaction surveys, and quality reporting where applicable.
    
- All visit closure activities and document deliveries shall be fully auditable.
    

---

# 11. Exception Scenarios

- Patient leaves before formal closure.
    
- Billing remains pending under approved organizational policies.
    
- Visit summary generation fails.
    
- Patient declines printed documents.
    
- Patient portal unavailable.
    
- Prescription transmission failure.
    
- Administrative system outage.
    
- Patient requires immediate admission to inpatient care instead of discharge.
    
- Encounter reopened after closure due to documentation amendment.
    

---

# 12. Outputs

Successful completion generates:

- Closed OPD Encounter
    
- OPD Visit Summary
    
- Patient Discharge Package
    
- Visit Closure Record
    
- Visit Closure Audit Log
    

---

# 13. Systems Involved

- Encounter Management Service
    
- EMR/EHR
    
- Billing Service
    
- Pharmacy Information System
    
- Patient Education Management Service
    
- Referral Management Service
    
- Follow-up & Recall Management Service
    
- Patient Portal
    
- Notification Service
    
- Audit Service
    

---

# 14. Documents Generated

- OPD Visit Summary
    
- Prescription Summary
    
- Investigation Requisitions
    
- Referral Documents
    
- Follow-up Instructions
    
- Medical Certificate (if applicable)
    
- Visit Closure Record
    
- Visit Closure Audit Log
    

---

# 15. Notifications

### Patient

- Visit Successfully Closed
    
- Visit Summary Available
    
- Prescription Ready
    
- Follow-up Reminder Scheduled
    
- Patient Portal Updated
    

### Pharmacy

- Prescription Available for Dispensing
    

### Billing Department

- Visit Closed
    
- Billing Finalized
    

### Care Coordinator

- Follow-up Plan Activated
    
- Referral Monitoring Initiated
    

---

# 16. KPIs

- OPD Visit Closure Rate
    
- Average Visit Closure Time
    
- Same-Day Visit Closure Rate
    
- Patient Document Delivery Rate
    
- Digital Visit Summary Utilization
    
- Follow-up Instruction Delivery Rate
    
- Patient Satisfaction with Visit Closure
    
- Administrative Closure Accuracy
    
- Visit Reopening Rate
    
- Patient Portal Document Access Rate
    

---

# 17. Pain Points (Current State)

- Patients may leave without fully understanding medications, follow-up plans, or warning signs.
    
- Visit summaries are sometimes delayed or incomplete due to unfinished documentation.
    
- Clinical and administrative closure processes are often disconnected, causing confusion for staff.
    
- Printed documents may be misplaced, while digital access is not consistently available.
    
- Manual coordination between billing, pharmacy, and registration delays patient departure.
    
- Patients frequently need to revisit the hospital to collect missing documents or corrected prescriptions.
    
- Lack of standardized closure checklists results in inconsistent patient handoffs.
    

---

# 18. UX Opportunities

- A **Visit Closure Dashboard** that provides staff with a single view of all remaining tasks before patient departure.
    
- Automatically generated patient-friendly visit summaries using finalized clinical documentation.
    
- One-click digital delivery of prescriptions, referrals, education materials, and follow-up instructions to the patient portal or mobile application.
    
- Interactive discharge checklist confirming completion of medications, investigations, referrals, billing, and education.
    
- QR codes allowing patients to quickly access digital copies of visit documents.
    
- Real-time status indicators showing readiness for discharge across pharmacy, billing, and registration.
    
- Multilingual patient instructions tailored to literacy and accessibility needs.
    
- Automated patient satisfaction survey delivery immediately after visit closure.
    

---

# 19. Future Automation Opportunities

- AI-generated patient-friendly visit summaries that translate clinical terminology into understandable language.
    
- Personalized post-visit care plans delivered through the patient portal with interactive reminders and educational content.
    
- Intelligent discharge readiness assessment that verifies completion of all clinical and administrative requirements.
    
- Automated coordination between pharmacy, billing, laboratory, and scheduling to minimize patient waiting time before departure.
    
- Conversational AI assistants available after the visit to answer common post-consultation questions.
    
- Predictive analytics identifying patients at high risk of non-adherence or readmission and triggering proactive outreach.
    
- Integration with remote patient monitoring and wearable devices to support post-visit follow-up.
    
- Enterprise dashboards monitoring visit closure efficiency, patient experience, and continuity-of-care outcomes.
    

---

# Enterprise Design Note

**OPD Discharge / Visit Closure should be implemented as the final stage of the Encounter Management Service rather than as part of Billing or Clinical Documentation.** While OPD Visit Completion finalizes the clinical encounter, Visit Closure governs the administrative conclusion of the outpatient episode and ensures the patient receives all required documentation, instructions, and care coordination before leaving the organization.

The Encounter Management Service should be responsible for:

- Managing the final administrative closure of outpatient encounters after successful clinical completion.
    
- Coordinating the generation and distribution of visit summaries, prescriptions, investigation requests, referral documents, patient education materials, and follow-up instructions.
    
- Integrating with Billing, Pharmacy, Referral Management, Follow-up & Recall Management, Patient Education, and Patient Portal services to ensure a complete and seamless patient departure process.
    
- Supporting both physical and digital delivery of post-visit documentation while maintaining complete audit trails and delivery records.
    
- Triggering downstream workflows such as patient notifications, satisfaction surveys, quality reporting, and longitudinal care coordination.
    
- Maintaining encounter lifecycle governance, version history, audit logs, and interoperability across enterprise clinical and administrative systems.
    

By implementing OPD Discharge / Visit Closure as the final administrative stage of the Encounter Management Service, the healthcare ERP ensures that every outpatient episode concludes in a standardized, patient-centered, and fully traceable manner, improving continuity of care, patient experience, operational efficiency, and organizational compliance while creating a seamless transition from the healthcare facility to ongoing self-management and future care.