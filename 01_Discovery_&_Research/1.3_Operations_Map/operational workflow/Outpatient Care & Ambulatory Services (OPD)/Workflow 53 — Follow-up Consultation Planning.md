# 1. Workflow Overview

## Purpose

The Follow-up Consultation Planning workflow enables clinicians to determine, document, and coordinate appropriate future clinical reviews based on the patient's diagnosis, treatment plan, clinical progress, investigation results, procedural outcomes, and ongoing care requirements. It ensures follow-up care is clinically appropriate, standardized, traceable, and integrated with appointment scheduling, patient reminders, and longitudinal care management.

---

# 2. Business Objectives

- Ensure continuity of care.
    
- Improve long-term patient outcomes.
    
- Standardize follow-up planning.
    
- Reduce missed follow-up visits.
    
- Support chronic disease management.
    
- Improve preventive care compliance.
    
- Enable proactive patient monitoring.
    
- Coordinate multidisciplinary care.
    
- Improve resource planning.
    
- Support regulatory and quality requirements.
    

---

# 3. Workflow Trigger

The workflow begins whenever a clinician determines that future clinical review is required.

Possible triggers include:

- Physician consultation.
    
- New diagnosis.
    
- Prescription issued.
    
- Laboratory order placed.
    
- Radiology order placed.
    
- Procedure ordered or completed.
    
- Chronic disease management.
    
- Post-operative review.
    
- Hospital discharge.
    
- Clinical Decision Support recommendation.
    

---

# 4. Actors

## Primary Actors

- Physician
    
- Specialist Physician
    
- Nurse Practitioner
    
- Physician Assistant
    

---

## Supporting Clinical Actors

- Nurse
    
- Care Coordinator
    
- Case Manager
    
- Referral Coordinator
    

---

## Supporting Systems

- Follow-up & Recall Management Service
    
- EMR/EHR
    
- Appointment Scheduling Service
    
- Care Plan Management Service
    
- Clinical Decision Support (CDS)
    
- Patient Portal
    
- Notification Service
    

---

## Administrative Actors

- Appointment Coordinator
    
- Scheduling Staff
    
- Health Information Management (HIM)
    

---

# 5. Preconditions

- Active clinical encounter exists.
    
- Clinical assessment has been completed.
    
- Treatment plan has been documented.
    
- Authorized clinician is available.
    
- Appointment scheduling services are available.
    

---

# 6. Inputs

## Patient Information

- UHID / MRN
    
- Patient Name
    
- Age
    
- Contact Information
    
- Communication Preferences
    

---

## Encounter Information

- Encounter ID
    
- Visit Type
    
- Department
    
- Treating Clinician
    

---

## Clinical Information

- Diagnoses
    
- Clinical Notes
    
- Laboratory Orders
    
- Laboratory Results
    
- Radiology Orders
    
- Procedure Orders
    
- Medications
    
- Care Plan
    
- Referral Status
    

---

## Follow-up Plan

- Follow-up Required
    
- Clinical Purpose
    
- Recommended Timeframe
    
- Responsible Specialty
    
- Preferred Provider
    
- Visit Type (In-person/Telemedicine)
    
- Prerequisite Activities
    
- Special Instructions
    

---

# 7. High-Level Workflow

Evaluate ongoing care needs

↓

Determine follow-up requirement

↓

Define follow-up objectives

↓

Specify timing and provider

↓

Identify prerequisite activities

↓

Document follow-up plan

↓

Initiate scheduling request (if applicable)

↓

Generate patient reminders

↓

Track follow-up status

↓

Workflow completed

---

# 8. Detailed Process Steps

### Step 1

The clinician evaluates whether additional clinical review is required based on the patient's condition, treatment response, investigations, or ongoing management needs.

---

### Step 2

The clinician determines the purpose of the follow-up.

Examples include:

- Review laboratory results
    
- Review imaging findings
    
- Assess medication effectiveness
    
- Monitor chronic disease
    
- Evaluate symptom progression
    
- Review procedure outcomes
    
- Adjust treatment
    
- Preventive health review
    

---

### Step 3

The clinician defines the recommended follow-up timeframe.

Examples include:

- Within 48 hours
    
- 1 week
    
- 2 weeks
    
- 1 month
    
- 3 months
    
- 6 months
    
- 1 year
    
- After completion of investigations
    
- As clinically indicated
    

---

### Step 4

The clinician specifies the follow-up provider and visit type.

This may include:

- Same physician
    
- Different specialist
    
- Multidisciplinary clinic
    
- Nurse-led follow-up
    
- Telemedicine consultation
    
- In-person consultation
    

---

### Step 5

The clinician identifies prerequisite activities that must occur before the follow-up visit.

Examples include:

- Complete laboratory tests
    
- Complete imaging studies
    
- Undergo procedure
    
- Medication adherence period
    
- Maintain symptom diary
    
- Home blood pressure monitoring
    
- Blood glucose log
    

---

### Step 6

The Follow-up & Recall Management Service documents the follow-up plan and, where organizational workflow requires, sends a scheduling request to the Appointment Scheduling Service.

---

### Step 7

Patient reminders and recall activities are configured according to organizational policy and patient communication preferences.

The follow-up plan enters its lifecycle.

Typical statuses include:

- Planned
    
- Scheduling Requested
    
- Scheduled
    
- Reminder Sent
    
- Completed
    
- Missed
    
- Rescheduled
    
- Cancelled
    
- Closed
    

Workflow completed.

---

# 9. Decision Points

- Follow-up clinically required?
    
- Appropriate timeframe determined?
    
- Preferred provider identified?
    
- Prerequisite investigations required?
    
- Scheduling request generated?
    
- Appointment scheduled?
    
- Patient reminder configured?
    
- Follow-up completed?
    

---

# 10. Business Rules

- Every follow-up plan must be associated with an active clinical encounter and an authorized clinician.
    
- The clinical purpose and recommended timeframe shall be documented before the follow-up plan is finalized.
    
- Follow-up timing should align with evidence-based clinical guidelines and organizational protocols where applicable.
    
- Required prerequisite investigations, procedures, or monitoring activities shall be documented before scheduling the follow-up visit.
    
- Clinical follow-up planning and operational appointment scheduling shall remain separate but integrated workflows.
    
- Follow-up status shall be tracked throughout its complete lifecycle until completion, cancellation, or closure.
    
- All follow-up plans, modifications, reminders, and status changes must be fully auditable.
    

---

# 11. Exception Scenarios

- Patient declines follow-up.
    
- Follow-up no longer clinically required.
    
- Scheduling unavailable.
    
- Required investigations not completed.
    
- Patient misses the appointment.
    
- Provider unavailable.
    
- Follow-up converted to telemedicine.
    
- Emergency visit supersedes planned follow-up.
    
- Patient transfers care to another organization.
    

---

# 12. Outputs

Successful completion generates:

- Follow-up Consultation Plan
    
- Scheduling Request
    
- Follow-up Status Record
    
- Patient Recall Record
    
- Follow-up Audit Log
    

---

# 13. Systems Involved

- Follow-up & Recall Management Service
    
- Appointment Scheduling Service
    
- EMR/EHR
    
- Care Plan Management Service
    
- Clinical Decision Support (CDS)
    
- Patient Portal
    
- Notification Service
    
- Audit Service
    

---

# 14. Documents Generated

- Follow-up Consultation Plan
    
- Follow-up Instructions
    
- Scheduling Request
    
- Recall Record
    
- Follow-up Audit Log
    

---

# 15. Notifications

### Patient

- Follow-up Recommended
    
- Appointment Scheduling Request
    
- Appointment Reminder
    
- Pre-visit Preparation Instructions
    
- Missed Follow-up Reminder
    

### Treating Clinician

- Follow-up Scheduled
    
- Missed Follow-up Alert
    
- Follow-up Completed
    
- Follow-up Overdue
    

### Scheduling Team

- New Scheduling Request
    
- Rescheduling Required
    
- High-Priority Follow-up
    

### Care Coordinator

- High-Risk Patient Follow-up
    
- Overdue Recall
    
- Chronic Disease Monitoring Reminder
    

---

# 16. KPIs

- Follow-up Planning Completion Rate
    
- Follow-up Appointment Scheduling Rate
    
- Follow-up Attendance Rate
    
- Missed Follow-up Rate
    
- Average Time to Follow-up
    
- Recall Effectiveness Rate
    
- Chronic Disease Follow-up Compliance
    
- Preventive Care Follow-up Compliance
    
- Follow-up Rescheduling Rate
    
- Patient Satisfaction with Follow-up Coordination
    

---

# 17. Pain Points (Current State)

- Clinically recommended follow-ups are often not translated into scheduled appointments.
    
- Patients may forget recommended follow-up visits without structured reminder systems.
    
- Required laboratory tests or imaging may not be completed before the follow-up, resulting in unproductive consultations.
    
- Follow-up recommendations are inconsistently documented, making longitudinal tracking difficult.
    
- Limited visibility into overdue or missed follow-up appointments affects continuity of care.
    
- Manual coordination between clinicians, schedulers, and patients creates unnecessary administrative burden.
    
- High-risk patients may not receive timely recall or escalation.
    

---

# 18. UX Opportunities

- Smart follow-up templates based on diagnosis, clinical guidelines, procedures, and specialty.
    
- One-click generation of scheduling requests directly from the consultation workflow while keeping scheduling as a separate operational process.
    
- Dynamic checklists showing prerequisite activities that must be completed before the follow-up visit.
    
- Visual follow-up timeline displaying planned, scheduled, completed, missed, and overdue reviews.
    
- Integration with patient portals for self-scheduling, confirmations, reminders, and pre-visit instructions.
    
- Color-coded indicators highlighting high-priority or overdue follow-up plans.
    
- Dashboards for clinicians and care coordinators showing upcoming, pending, and missed follow-ups.
    
- Automatic synchronization of completed laboratory, imaging, or procedure results into the follow-up preparation view.
    

---

# 19. Future Automation Opportunities

- AI-assisted follow-up recommendations based on diagnosis, treatment response, clinical guidelines, risk scores, and longitudinal patient history.
    
- Predictive models identifying patients at high risk of missing follow-up appointments and triggering proactive outreach.
    
- Dynamic adjustment of follow-up intervals based on incoming laboratory results, remote patient monitoring data, wearable devices, and patient-reported outcomes.
    
- Intelligent recall management automatically generating reminders and escalating overdue follow-ups according to organizational policies.
    
- AI-generated pre-visit summaries highlighting changes since the previous encounter to support clinician preparation.
    
- Population health analytics identifying patients overdue for chronic disease reviews, preventive screenings, or surveillance programs.
    
- Automated coordination of prerequisite investigations before follow-up appointments.
    
- Integration with remote monitoring platforms to convert routine in-person follow-ups into telemedicine visits when clinically appropriate.
    
