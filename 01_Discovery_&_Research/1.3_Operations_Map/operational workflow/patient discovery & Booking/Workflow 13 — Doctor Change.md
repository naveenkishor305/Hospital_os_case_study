# 1. Workflow Overview

## Purpose

The Doctor Change workflow enables patients or authorized hospital personnel to replace the healthcare provider assigned to an existing appointment while maintaining continuity of care, enforcing hospital policies, preserving appointment history, and synchronizing all dependent clinical and operational systems.

This workflow ensures that changes in clinician assignment are handled efficiently without requiring the patient to create a new appointment.

---

# 2. Business Objectives

- Enable seamless reassignment of appointments to another doctor.
- Maintain continuity of patient care.
- Minimize appointment cancellations caused by doctor unavailability.
- Improve clinician schedule utilization.
- Support patient preference changes.
- Ensure accurate clinical and operational records.
- Reduce administrative effort.
- Preserve appointment history and audit trails.
- Notify all affected stakeholders.
- Improve patient satisfaction.

---

# 3. Workflow Trigger

The workflow begins when the assigned doctor for an existing appointment needs to be changed.

Possible triggers include:

- Patient requests another doctor.
- Doctor is unavailable.
- Doctor is on leave.
- Emergency absence.
- Specialist referral.
- Change in diagnosis requiring another specialty.
- Hospital operational scheduling.
- Overbooked doctor.
- Doctor resigns or transfers.
- Insurance or corporate network restrictions.

---

# 4. Actors

## Primary Actors

- Patient
- Authorized Caregiver

---

## Hospital Actors

- Receptionist
- Appointment Desk Executive
- Call Centre Executive
- Department Coordinator
- Consulting Doctor
- Receiving Doctor
- Medical Administrator

---

## Supporting Systems

- Appointment Management System
- Doctor Scheduling System
- Hospital Information System (HIS)
- Electronic Medical Record (EMR/EHR)
- CRM
- Queue Management System
- Billing System
- Notification Service
- Referral Management System (if applicable)
- Corporate Management System (if applicable)
- Analytics Platform

---

## Administrative Actors

- Hospital Administrator
- Medical Director (if approval is required)
- IT Administrator

---

# 5. Preconditions

- A valid appointment exists.
- The appointment is eligible for doctor reassignment.
- A suitable replacement doctor is available.
- User is authorized to request the change.
- Department policies permit reassignment.
- Notification services are operational.

---

# 6. Inputs

## Appointment Information

- Appointment ID
- Current Doctor
- Appointment Date
- Appointment Time
- Department
- Consultation Type

---

## Patient Information

- UHID
- Name
- Mobile Number
- Date of Birth

---

## Doctor Change Request

- Requested Doctor
- Reason for Change
- Preferred Date (optional)
- Preferred Time (optional)

---

## Clinical Information

- Referral Details (if applicable)
- Clinical Notes
- Specialty Requirements

---

# 7. High-Level Workflow

Doctor change request received

↓

Verify patient identity

↓

Retrieve appointment

↓

Validate doctor change eligibility

↓

Search eligible replacement doctors

↓

Patient or hospital selects doctor

↓

Validate schedule availability

↓

Update appointment

↓

Synchronize dependent systems

↓

Notify stakeholders

↓

Workflow completed

---

# 8. Detailed Process Steps

### Step 1

The patient or hospital staff initiates a doctor change request through:

- Mobile App
- Website
- Call Centre
- Reception
- WhatsApp
- Internal Scheduling Dashboard

---

### Step 2

The system verifies:

- Patient identity
- Appointment ownership
- User authorization

---

### Step 3

The appointment details are retrieved.

The system displays:

- Current doctor
- Specialty
- Date and time
- Consultation mode
- Department

---

### Step 4

The system validates:

- Doctor reassignment policy
- Appointment status
- Specialty compatibility
- Referral requirements
- Insurance or corporate restrictions

---

### Step 5

The system retrieves eligible replacement doctors based on:

- Specialty
- Availability
- Location
- Consultation mode
- Credentials
- Hospital rules

---

### Step 6

The patient or scheduler selects the replacement doctor.

If the same appointment slot is unavailable, alternative time slots are suggested.

---

### Step 7

The appointment is updated with the new doctor.

The original doctor assignment is retained in the audit history.

---

### Step 8

Dependent systems are synchronized:

- Doctor schedules
- Queue management
- Billing
- EMR appointment references
- Teleconsultation meeting (if applicable)
- Home visit assignment (if applicable)

---

### Step 9

Notifications are sent to:

- Patient
- Previous doctor
- Newly assigned doctor
- Reception
- Department coordinator

Workflow completed.

---

# 9. Decision Points

- Appointment exists?
- User authorized?
- Doctor change permitted?
- Replacement doctor available?
- Same appointment time available?
- Alternative time accepted?
- Referral required?
- Insurance or corporate restrictions apply?
- Additional charges applicable?
- Consultation mode supported by the new doctor?

---

# 10. Business Rules

- Replacement doctors must belong to the appropriate specialty or an approved equivalent.
- Every doctor reassignment must be recorded with the reason and initiator.
- Clinical continuity must be maintained by providing the new doctor access to relevant patient records.
- Changes affecting consultation fees must trigger billing recalculation.
- Any associated referrals or authorizations must remain valid or be revalidated.
- Patients must be informed before the reassignment is finalized unless emergency policies permit otherwise.
- The original appointment record must never be overwritten.

---

# 11. Exception Scenarios

- Appointment not found.
- Unauthorized request.
- Replacement doctor unavailable.
- No matching specialty available.
- Insurance does not cover the replacement doctor.
- Corporate contract restrictions.
- Referral invalid for the new doctor.
- Billing recalculation failure.
- Synchronization failure with downstream systems.
- Patient declines all alternative doctors.

---

# 12. Outputs

Successful completion generates:

- Updated Appointment Record
- Doctor Assignment History
- Updated Schedule
- Queue Update
- Billing Adjustment Record (if applicable)
- Notification Record
- Audit Log

---

# 13. Systems Involved

- Appointment Management System
- Doctor Scheduling System
- Hospital Information System (HIS)
- EMR/EHR
- Queue Management System
- CRM
- Billing System
- Notification Service
- Referral Management System (if applicable)
- Corporate Management System (if applicable)
- Telemedicine Platform (if applicable)
- Home Healthcare Management System (if applicable)
- Analytics Platform
- Audit Service

---

# 14. Documents Generated

- Updated Appointment Confirmation
- Doctor Change Record
- Billing Adjustment Receipt (if applicable)
- Audit Record

---

# 15. Notifications

### Patient

- Doctor Change Confirmation
- Updated Appointment Details
- New Doctor Profile (optional)
- Reminder for Updated Appointment

### Hospital

- Previous Doctor Notification
- New Doctor Notification
- Reception Dashboard Update
- Department Coordinator Notification
- Billing Department Notification

### External Parties (If Applicable)

- Corporate HR/Coordinator
- Insurance/TPA
- Referring Provider

---

# 16. KPIs

- Doctor Change Rate
- Patient-Initiated Doctor Change Rate
- Hospital-Initiated Doctor Change Rate
- Average Time to Reassign Doctor
- Successful Reassignment Rate
- Schedule Utilization Rate
- Patient Satisfaction (CSAT)
- Doctor Acceptance Rate
- Appointment Retention Rate
- Billing Adjustment Processing Time

---

# 17. Pain Points (Current State)

- Limited visibility into alternative doctor availability.
- Manual coordination between departments.
- Delays in notifying patients and clinicians.
- Inconsistent reassignment policies.
- Repeated patient data entry in some systems.
- Confusion when consultation fees differ between doctors.
- Difficulty maintaining continuity of care during clinician changes.

---

# 18. UX Opportunities

- Side-by-side comparison of available doctors, including specialty, experience, languages, consultation fees, and next available slots.
- Intelligent recommendations for equivalent or higher-specialty doctors.
- One-click doctor replacement while preserving appointment details where possible.
- Real-time visibility into schedule availability.
- Transparent display of fee differences before confirmation.
- Automatic synchronization with patient calendars after the change.
- Timeline view showing original and updated doctor assignments.
- Contextual explanations when a requested doctor cannot be selected.
- Self-service doctor change with configurable hospital policy restrictions.
- Integrated messaging to inform patients of doctor changes initiated by the hospital.

---

# 19. Future Automation Opportunities

- AI-powered recommendations for the most suitable replacement doctor based on specialty, patient history, language preference, availability, and outcomes.
- Automatic reassignment when a doctor becomes unavailable unexpectedly.
- Dynamic workload balancing across clinicians.
- Predictive identification of schedules at risk of disruption due to leave or overbooking.
- Automated revalidation of insurance, corporate approvals, and referrals after doctor reassignment.
- Smart patient matching using continuity-of-care rules and previous consultation history.
- Analytics to identify departments with frequent doctor reassignments and optimize staffing.
- Automated waitlist balancing when reassignment frees or consumes appointment slots.