# 1. Workflow Overview

## Purpose

The Follow-up Appointment Scheduling workflow enables healthcare providers and patients to schedule subsequent consultations or healthcare services that are clinically required after an initial consultation, treatment, procedure, surgery, or hospitalization.

The workflow ensures continuity of care by linking follow-up appointments to the patient's ongoing treatment plan while considering clinical recommendations, care pathways, provider availability, and patient preferences.

---

# 2. Business Objectives

- Ensure continuity of patient care.
- Improve treatment adherence.
- Reduce missed follow-up consultations.
- Support chronic disease management.
- Automate clinically recommended follow-up scheduling.
- Improve patient outcomes.
- Reduce manual scheduling effort.
- Maintain complete treatment history.
- Support multidisciplinary care plans.
- Improve clinician productivity.

---

# 3. Workflow Trigger

The workflow begins when a follow-up consultation is recommended as part of a patient's treatment plan.

Possible triggers include:

- Doctor recommends follow-up after consultation.
- Post-operative review.
- Hospital discharge plan.
- Diagnostic report review.
- Laboratory result discussion.
- Medication review.
- Chronic disease monitoring.
- Physiotherapy continuation.
- Cancer treatment cycle.
- Teleconsultation follow-up.
- Home healthcare follow-up.
- Preventive health review.

---

# 4. Actors

## Primary Actors

- Patient
- Authorized Caregiver

---

## Clinical Actors

- Consulting Doctor
- Specialist
- Nurse
- Care Coordinator
- Department Coordinator

---

## Supporting Systems

- Appointment Management System
- Hospital Information System (HIS)
- Electronic Medical Record (EMR/EHR)
- Clinical Documentation System
- Care Plan Management System
- Doctor Scheduling System
- CRM
- Notification Service
- Billing System
- Telemedicine Platform (if applicable)
- Home Healthcare Management System (if applicable)
- Analytics Platform

---

## Administrative Actors

- Receptionist
- Appointment Desk Executive
- Hospital Administrator
- IT Administrator

---

# 5. Preconditions

- An existing episode of care exists.
- The healthcare provider recommends a follow-up.
- Patient record is available.
- Doctor schedules are available.
- Care plan is active (if applicable).
- Notification services are operational.

---

# 6. Inputs

## Patient Information

- UHID
- Patient Name
- Date of Birth
- Mobile Number
- Email Address

---

## Existing Appointment Information

- Previous Appointment ID
- Consultation Date
- Treating Doctor
- Department
- Diagnosis
- Treatment Plan

---

## Follow-up Information

- Recommended Follow-up Date
- Follow-up Interval (e.g., 7 days, 1 month, 3 months)
- Consultation Mode
- Preferred Date
- Preferred Time

---

## Clinical Information

- Diagnosis
- Treatment Progress
- Medications
- Pending Investigations
- Laboratory Results
- Imaging Reports
- Procedure Notes
- Discharge Summary (if applicable)

---

# 7. High-Level Workflow

Follow-up recommended

↓

Retrieve patient treatment history

↓

Determine follow-up requirements

↓

Identify treating doctor

↓

Retrieve available appointment slots

↓

Select appointment

↓

Create linked follow-up appointment

↓

Update care plan

↓

Notify patient

↓

Workflow completed

---

# 8. Detailed Process Steps

### Step 1

During or after the consultation, the healthcare provider recommends a follow-up appointment.

The recommendation includes:

- Time interval
- Purpose
- Preferred clinician
- Required investigations before the visit

---

### Step 2

The system retrieves:

- Previous appointment
- Diagnosis
- Treatment history
- Care plan
- Pending investigations

---

### Step 3

The system determines:

- Follow-up due date
- Appropriate consultation mode
- Required specialty
- Preferred doctor

---

### Step 4

Available appointment slots are retrieved for the treating doctor.

If unavailable, hospital policy determines whether:

- another doctor from the same specialty may be selected, or
- the patient should wait for the original clinician.

---

### Step 5

The patient (or staff) selects:

- Date
- Time
- Consultation mode
- Hospital branch (if applicable)

---

### Step 6

The appointment is created and linked to:

- Previous appointment
- Care episode
- Treatment plan
- Diagnosis
- Care pathway

---

### Step 7

If investigations are required before the follow-up, the system schedules or reminds the patient to complete them before the appointment.

---

### Step 8

The patient's care plan is updated.

Clinical reminders are generated if necessary.

---

### Step 9

Notifications are sent to:

- Patient
- Treating doctor
- Care coordinator

Workflow completed.

---

# 9. Decision Points

- Follow-up clinically required?
- Original doctor available?
- Alternative doctor acceptable?
- Investigations required before follow-up?
- Consultation mode appropriate?
- Insurance authorization required?
- Corporate approval required?
- Patient accepts recommended schedule?
- Follow-up within recommended clinical timeframe?

---

# 10. Business Rules

- Every follow-up appointment must reference the originating episode of care.
- Follow-up intervals should follow clinical guidelines unless overridden by an authorized clinician.
- The treating doctor should be prioritized for continuity of care whenever possible.
- Required investigations should be completed before the follow-up visit when clinically indicated.
- Follow-up appointments must remain linked to the patient's treatment plan and care pathway.
- Clinical reminders should be generated for overdue follow-up appointments.
- All modifications must be recorded in the audit trail.

---

# 11. Exception Scenarios

- Treating doctor unavailable.
- Patient declines follow-up.
- Recommended interval exceeded.
- Required investigation not completed.
- Insurance authorization denied.
- Corporate approval pending.
- Care plan closed.
- Appointment slot unavailable.
- Patient relocates to another branch.
- System synchronization failure.

---

# 12. Outputs

Successful completion generates:

- Follow-up Appointment Record
- Linked Care Episode Record
- Updated Care Plan
- Clinical Reminder
- Notification Record
- Audit Log

---

# 13. Systems Involved

- Appointment Management System
- Doctor Scheduling System
- Hospital Information System (HIS)
- EMR/EHR
- Clinical Documentation System
- Care Plan Management System
- CRM
- Billing System
- Notification Service
- Telemedicine Platform (if applicable)
- Home Healthcare Management System (if applicable)
- Analytics Platform
- Audit Service

---

# 14. Documents Generated

- Follow-up Appointment Confirmation
- Updated Care Plan
- Follow-up Recommendation Record
- Investigation Reminder (if applicable)
- Audit Record

---

# 15. Notifications

### Patient

- Follow-up Appointment Confirmation
- Appointment Reminder
- Investigation Reminder
- Medication Reminder (if applicable)
- Care Plan Update
- Reschedule Notification
- Cancellation Notification

### Hospital

- Doctor Notification
- Care Coordinator Notification
- Reception Dashboard Update
- Department Dashboard Update

### External Parties (If Applicable)

- Referring Provider
- Home Healthcare Team
- Corporate Health Coordinator
- Insurance/TPA (where authorization is required)

---

# 16. KPIs

- Follow-up Compliance Rate
- Follow-up No-show Rate
- Average Time to Follow-up
- Care Plan Completion Rate
- Continuity of Care Rate
- Readmission Rate (where applicable)
- Chronic Disease Follow-up Compliance
- Patient Satisfaction (CSAT)
- Clinician Utilization
- Overdue Follow-up Rate

---

# 17. Pain Points (Current State)

- Patients forget to schedule recommended follow-up visits.
- Follow-up appointments are disconnected from the original episode of care.
- Manual tracking of follow-up requirements.
- Poor coordination between consultations and required investigations.
- Limited visibility into overdue follow-ups.
- Patients may be scheduled with different clinicians, reducing continuity of care.
- Multiple systems require duplicate updates.

---

# 18. UX Opportunities

- One-click follow-up scheduling directly from the clinician's consultation screen.
- Automatic display of recommended follow-up intervals based on diagnosis and treatment protocols.
- Timeline view showing previous visits, current treatment, and upcoming follow-ups.
- Integrated checklist of investigations or tests to complete before the follow-up.
- Smart reminders for upcoming appointments and overdue follow-ups.
- Self-service rescheduling while preserving the link to the care episode.
- Care plan dashboard showing treatment milestones and pending actions.
- Personalized patient education content related to the follow-up condition.
- Consistent experience across web, mobile app, call centre, and reception.

---

# 19. Future Automation Opportunities

- AI-generated follow-up recommendations based on diagnosis, treatment guidelines, and patient risk factors.
- Predictive identification of patients at risk of missing follow-up appointments.
- Automatic scheduling of recurring follow-ups for chronic disease management.
- AI-assisted prioritization of patients requiring earlier review based on laboratory results or remote monitoring data.
- Automated reminders triggered by incomplete investigations or medication non-adherence.
- Integration with wearable devices and remote patient monitoring systems to adjust follow-up frequency dynamically.
- Population health analytics to identify gaps in follow-up compliance across specialties.
- Intelligent workload balancing to distribute follow-up appointments among clinicians while preserving continuity of care.