# 1. Workflow Overview

## Purpose

The Appointment Cancellation workflow enables patients, authorized caregivers, hospital staff, or healthcare providers to cancel an existing appointment while ensuring compliance with hospital cancellation policies, releasing reserved resources, processing refunds where applicable, updating dependent systems, and maintaining a complete audit history.

The workflow minimizes operational disruption, improves schedule utilization by making cancelled slots available for other patients, and ensures transparent communication with all stakeholders.

---

# 2. Business Objectives

- Enable secure appointment cancellation.
- Release reserved appointment slots promptly.
- Reduce unused clinician capacity.
- Enforce hospital cancellation policies.
- Automate refund and billing adjustments.
- Maintain complete audit trails.
- Notify all affected stakeholders.
- Improve patient experience through self-service cancellation.
- Support waitlist utilization.
- Improve operational efficiency.

---

# 3. Workflow Trigger

The workflow begins when an existing appointment needs to be cancelled.

Possible triggers include:

- Patient cancels the appointment.
- Doctor cancels due to unavailability.
- Hospital cancels due to operational reasons.
- Emergency closure.
- Equipment failure.
- Insurance authorization denied.
- Referral becomes invalid.
- Corporate authorization withdrawn.
- Duplicate appointment detected.
- Home visit becomes infeasible.
- Teleconsultation cannot proceed due to technical or regulatory reasons.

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
- Doctor
- Department Coordinator
- Home Care Coordinator
- Telemedicine Coordinator
- Billing Executive

---

## Supporting Systems

- Appointment Management System
- Doctor Scheduling System
- Hospital Information System (HIS)
- Electronic Medical Record (EMR/EHR)
- Queue Management System
- CRM
- Billing System
- Payment Gateway
- Notification Service
- Telemedicine Platform (if applicable)
- Home Healthcare Management System (if applicable)
- Corporate Management System (if applicable)
- Insurance Verification System (if applicable)
- Analytics Platform

---

## Administrative Actors

- Hospital Administrator
- Finance Department
- IT Administrator

---

# 5. Preconditions

- A valid appointment exists.
- User is authorized to cancel the appointment.
- Appointment is eligible for cancellation.
- Hospital cancellation policy permits cancellation.
- Notification service is operational.
- Payment and billing systems are available.

---

# 6. Inputs

## Appointment Information

- Appointment ID
- Booking Channel
- Appointment Date & Time
- Doctor
- Department
- Consultation Mode

---

## Patient Information

- UHID
- Name
- Mobile Number
- Date of Birth

---

## Cancellation Request

- Cancellation Reason
- Cancellation Initiator
- Requested Date & Time
- Supporting Documents (if applicable)

---

## Payment Information

- Payment Status
- Refund Eligibility
- Refund Method
- Outstanding Balance

---

# 7. High-Level Workflow

Cancellation request received

↓

Verify identity and authorization

↓

Retrieve appointment

↓

Validate cancellation eligibility

↓

Apply cancellation policy

↓

Cancel appointment

↓

Release reserved resources

↓

Process refund or billing adjustment

↓

Update dependent systems

↓

Notify stakeholders

↓

Workflow completed

---

# 8. Detailed Process Steps

### Step 1

The patient or authorized user initiates a cancellation request through:

- Mobile App
- Website
- Call Centre
- Reception
- WhatsApp
- Kiosk

Hospital staff may also initiate cancellation when operational circumstances require.

---

### Step 2

The system verifies:

- Patient identity
- User authorization
- Appointment ownership

---

### Step 3

The appointment record is retrieved.

The system displays:

- Appointment details
- Payment status
- Cancellation policy
- Refund eligibility

---

### Step 4

The system validates:

- Cancellation cut-off time
- Appointment status
- Doctor-specific policies
- Package or insurance rules
- Corporate agreement requirements

---

### Step 5

If cancellation is permitted, the appointment status is updated to **Cancelled**.

The cancellation reason is recorded.

---

### Step 6

The system releases all reserved resources, including:

- Appointment slot
- Doctor schedule
- Consultation room
- Equipment
- Home visit assignment
- Teleconsultation session
- Queue reservation

---

### Step 7

If applicable, the system processes:

- Full refund
- Partial refund
- Cancellation fee
- Credit balance
- Corporate billing adjustment
- Insurance adjustment

---

### Step 8

If a waitlist exists, the newly available slot may be offered to the next eligible patient according to hospital policy.

---

### Step 9

Dependent systems are synchronized:

- Doctor schedule
- Queue management
- Billing
- Calendar integrations
- CRM
- Telemedicine platform
- Home healthcare scheduling

---

### Step 10

Notifications are sent to all relevant stakeholders.

Workflow completed.

---

# 9. Decision Points

- Appointment exists?
- User authorized?
- Cancellation permitted?
- Cut-off period exceeded?
- Refund applicable?
- Cancellation fee applicable?
- Insurance or corporate adjustment required?
- Waitlist available?
- Doctor-initiated or patient-initiated cancellation?
- Resources successfully released?

---

# 10. Business Rules

- Only authorized users may cancel appointments.
- Cancellation policies vary by appointment type and department.
- Cancellation fees and refunds must follow hospital policy.
- Cancelled appointments cannot be restored directly; a new booking or rescheduling process must be used.
- Reserved resources must be released immediately.
- Every cancellation must be recorded with its initiator and reason.
- All affected systems must be synchronized after cancellation.

---

# 11. Exception Scenarios

- Appointment not found.
- Unauthorized cancellation request.
- Cancellation window has expired.
- Payment gateway unavailable for refunds.
- Insurance adjustment fails.
- Corporate approval required before cancellation.
- System synchronization failure.
- Waitlist promotion fails.
- Patient abandons cancellation process.
- Duplicate cancellation request.

---

# 12. Outputs

Successful completion generates:

- Cancelled Appointment Record
- Cancellation Audit Record
- Refund or Billing Adjustment Record (if applicable)
- Updated Doctor Schedule
- Released Queue Slot
- Notification Record
- Waitlist Promotion Record (if applicable)

---

# 13. Systems Involved

- Appointment Management System
- Doctor Scheduling System
- Hospital Information System (HIS)
- EMR/EHR
- Queue Management System
- CRM
- Billing System
- Payment Gateway
- Notification Service
- Telemedicine Platform (if applicable)
- Home Healthcare Management System (if applicable)
- Corporate Management System (if applicable)
- Insurance Verification System (if applicable)
- Analytics Platform
- Audit Service

---

# 14. Documents Generated

- Appointment Cancellation Confirmation
- Refund Receipt (if applicable)
- Billing Adjustment Record
- Cancellation Audit Record

---

# 15. Notifications

### Patient

- Cancellation Confirmation
- Refund Status
- Billing Adjustment Notification
- Cancellation Receipt
- Alternative Booking Suggestion (optional)

### Hospital

- Doctor Notification
- Reception Dashboard Update
- Department Coordinator Notification
- Billing Department Notification
- Queue Management Update

### External Parties (If Applicable)

- Corporate HR/Coordinator
- Insurance/TPA
- Referring Provider
- Home Healthcare Team

---

# 16. KPIs

- Cancellation Rate
- Patient-Initiated Cancellation Rate
- Hospital-Initiated Cancellation Rate
- Average Cancellation Processing Time
- Refund Processing Time
- Waitlist Fill Rate
- Released Slot Utilization Rate
- Cancellation Fee Collection Rate
- Patient Satisfaction (CSAT)
- No-show Reduction Rate

---

# 17. Pain Points (Current State)

- Complex cancellation procedures.
- Delayed refund processing.
- Inconsistent cancellation policies across departments.
- Poor visibility into refund status.
- Released appointment slots remain unused.
- Manual updates across multiple systems.
- Inadequate communication to doctors and patients.

---

# 18. UX Opportunities

- One-tap self-service cancellation.
- Clear display of cancellation policy and refund implications before confirmation.
- Transparent refund tracking with estimated processing times.
- Capture structured cancellation reasons to support operational analytics.
- Offer nearby alternative appointment slots before final cancellation.
- Immediate release of cancelled slots to eligible waitlisted patients.
- Automatic calendar updates and reminder removal.
- Accessible cancellation flow with minimal steps.
- In-app support when policy restrictions prevent cancellation.
- Post-cancellation feedback survey to identify service improvement opportunities.

---

# 19. Future Automation Opportunities

- AI-powered prediction of cancellation risk with proactive reminders.
- Automatic waitlist promotion when appointments are cancelled.
- Intelligent refund processing based on configurable policies.
- Dynamic schedule optimization to fill cancelled slots.
- Automated reallocation of rooms, clinicians, and equipment.
- Analytics to identify departments with unusually high cancellation rates.
- Personalized retention offers (e.g., suggested alternative dates) for patients likely to cancel.
- Automated notifications to referring providers, insurers, or corporate partners when required.
- Machine learning models to forecast cancellation patterns and optimize appointment capacity.