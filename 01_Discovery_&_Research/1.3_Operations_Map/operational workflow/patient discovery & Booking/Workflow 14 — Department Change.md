# 1. Workflow Overview

## Purpose

The Department Change workflow enables an existing appointment to be reassigned from one clinical department or specialty to another while maintaining continuity of care, validating clinical appropriateness, updating the assigned healthcare provider, and synchronizing all related operational, clinical, and financial records.

This workflow ensures that patients receive care from the most appropriate specialty without requiring a completely new appointment process.

---

# 2. Business Objectives

- Enable seamless transfer of appointments between departments.
- Ensure patients receive care from the appropriate specialty.
- Maintain continuity of care.
- Minimize appointment cancellations caused by incorrect specialty selection.
- Optimize department utilization.
- Preserve appointment history and audit trails.
- Automate updates across dependent systems.
- Reduce administrative effort.
- Improve patient satisfaction.
- Support multidisciplinary care pathways.

---

# 3. Workflow Trigger

The workflow begins when an existing appointment requires reassignment to another department.

Possible triggers include:

- Incorrect department selected during booking.
- Doctor recommends another specialty.
- Internal referral.
- Clinical reassessment.
- Patient requests another specialty.
- Emergency triage decision.
- Diagnostic results requiring specialist care.
- Insurance or corporate network restrictions.
- Department temporarily unavailable.
- Hospital operational restructuring.

---

# 4. Actors

## Primary Actors

- Patient
- Authorized Caregiver

---

## Hospital Actors

- Receptionist
- Appointment Desk Executive
- Department Coordinator
- Referring Doctor
- Receiving Doctor
- Medical Administrator
- Call Centre Executive

---

## Supporting Systems

- Appointment Management System
- Department Scheduling System
- Hospital Information System (HIS)
- Electronic Medical Record (EMR/EHR)
- Referral Management System
- Doctor Scheduling System
- Queue Management System
- Billing System
- CRM
- Notification Service
- Analytics Platform

---

## Administrative Actors

- Hospital Administrator
- Medical Director (if approval required)
- IT Administrator

---

# 5. Preconditions

- A valid appointment exists.
- User is authorized to request the department change.
- Target department is active.
- Appointment is eligible for modification.
- Required referral or approval is available (if applicable).
- Notification services are operational.

---

# 6. Inputs

## Appointment Information

- Appointment ID
- Current Department
- Current Doctor
- Appointment Date
- Appointment Time
- Consultation Type

---

## Patient Information

- UHID
- Name
- Mobile Number
- Date of Birth

---

## Department Change Request

- Requested Department
- Reason for Change
- Preferred Doctor (optional)
- Preferred Date & Time (optional)

---

## Clinical Information

- Diagnosis
- Symptoms
- Referral Details
- Investigation Reports
- Clinical Notes

---

# 7. High-Level Workflow

Department change request received

↓

Verify patient identity

↓

Retrieve appointment

↓

Validate department change eligibility

↓

Determine appropriate specialty

↓

Search available doctors in new department

↓

Reserve appointment slot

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

The patient or authorized hospital staff initiates a department change request through:

- Mobile App
- Website
- Reception
- Call Centre
- Internal Scheduling Dashboard
- Referral Management Module

---

### Step 2

The system verifies:

- Patient identity
- Appointment ownership
- User authorization

---

### Step 3

The existing appointment is retrieved.

The system displays:

- Current department
- Assigned doctor
- Appointment details
- Consultation mode
- Referral information
- Billing status

---

### Step 4

The system validates:

- Department change policy
- Clinical appropriateness
- Referral requirements
- Insurance or corporate coverage
- Appointment status

---

### Step 5

The system retrieves eligible doctors within the new department based on:

- Specialty
- Availability
- Consultation mode
- Credentials
- Hospital scheduling rules

---

### Step 6

The patient or scheduler selects:

- Department
- Doctor (optional)
- Available appointment slot

If the existing time slot is unavailable, suitable alternatives are presented.

---

### Step 7

The appointment is updated with:

- New department
- Assigned doctor
- Updated consultation details
- Updated billing information (if applicable)

The previous department assignment is retained in the audit history.

---

### Step 8

Dependent systems are synchronized:

- Department schedules
- Doctor schedules
- Queue management
- EMR
- Billing
- Referral records
- Teleconsultation session (if applicable)
- Home healthcare assignment (if applicable)

---

### Step 9

Notifications are sent to:

- Patient
- Previous department
- New department
- Assigned doctor
- Reception
- Billing department

Workflow completed.

---

# 9. Decision Points

- Appointment exists?
- User authorized?
- Department change permitted?
- Clinical referral required?
- Target department available?
- Suitable doctor available?
- Existing appointment time available?
- Alternative time accepted?
- Insurance or corporate approval required?
- Billing changes required?

---

# 10. Business Rules

- Department changes must comply with hospital clinical governance policies.
- Certain specialties require mandatory referrals or approvals before reassignment.
- The assigned doctor must belong to the new department.
- Consultation fees and billing rules may change based on the target department.
- All clinical documentation and referrals must remain linked to the updated appointment.
- The original department assignment must be retained for audit purposes.
- Patients must be informed before the change is finalized unless emergency protocols apply.

---

# 11. Exception Scenarios

- Appointment not found.
- Unauthorized request.
- Target department unavailable.
- No eligible doctor available.
- Referral missing or invalid.
- Insurance does not cover the requested specialty.
- Corporate agreement restrictions.
- Billing recalculation failure.
- Schedule synchronization failure.
- Patient declines available alternatives.

---

# 12. Outputs

Successful completion generates:

- Updated Appointment Record
- Department Change Record
- Updated Doctor Assignment
- Updated Department Schedule
- Queue Update
- Billing Adjustment Record (if applicable)
- Notification Record
- Audit Log

---

# 13. Systems Involved

- Appointment Management System
- Department Scheduling System
- Doctor Scheduling System
- Hospital Information System (HIS)
- EMR/EHR
- Referral Management System
- Queue Management System
- Billing System
- CRM
- Notification Service
- Telemedicine Platform (if applicable)
- Home Healthcare Management System (if applicable)
- Analytics Platform
- Audit Service

---

# 14. Documents Generated

- Updated Appointment Confirmation
- Department Change Record
- Referral Update (if applicable)
- Billing Adjustment Receipt (if applicable)
- Audit Record

---

# 15. Notifications

### Patient

- Department Change Confirmation
- Updated Appointment Details
- Assigned Doctor Details
- Updated Reminder

### Hospital

- Previous Department Notification
- New Department Notification
- Assigned Doctor Notification
- Reception Dashboard Update
- Billing Department Notification

### External Parties (If Applicable)

- Corporate HR/Coordinator
- Insurance/TPA
- Referring Provider

---

# 16. KPIs

- Department Change Rate
- Average Department Reassignment Time
- Successful Department Change Rate
- Cross-Department Referral Rate
- Appointment Retention Rate
- Department Utilization Rate
- Patient Satisfaction (CSAT)
- Billing Adjustment Processing Time
- Clinical Appropriateness Rate
- Time from Referral to Specialist Appointment

---

# 17. Pain Points (Current State)

- Patients often book the wrong specialty due to limited medical knowledge.
- Manual coordination between departments causes delays.
- Referral approvals slow down department transfers.
- Billing differences create confusion.
- Poor visibility into department capacity.
- Repeated collection of patient information across departments.
- Lack of transparency regarding why the department change is required.

---

# 18. UX Opportunities

- AI-assisted symptom checker to recommend the most appropriate department before confirming a change.
- Clear comparison of departments, specialties, and available clinicians.
- Real-time visibility into appointment availability across departments.
- Guided workflow explaining why the transfer is recommended.
- Automatic transfer of relevant clinical documents to the receiving department.
- Transparent display of fee changes and insurance coverage impacts.
- Timeline view showing the patient's care journey across departments.
- One-click acceptance of recommended department changes initiated by clinicians.
- Self-service department change for eligible appointments within configurable hospital policies.
- In-app messaging between referring and receiving departments for coordinated care.

---

# 19. Future Automation Opportunities

- AI-powered specialty recommendation based on symptoms, diagnosis, laboratory results, and referral notes.
- Automatic department reassignment following approved clinical protocols.
- Predictive identification of patients who may require multidisciplinary care.
- Dynamic balancing of patient load across departments with equivalent capabilities.
- Automated validation of insurance and corporate coverage after department changes.
- Smart referral generation when specialty changes require formal clinical approval.
- Analytics to identify common misbooked specialties and improve booking guidance.
- Machine learning models that optimize department allocation based on historical outcomes and clinician expertise.