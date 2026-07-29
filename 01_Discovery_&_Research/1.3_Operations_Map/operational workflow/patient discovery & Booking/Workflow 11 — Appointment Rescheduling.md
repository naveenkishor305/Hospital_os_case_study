# 1. Workflow Overview

## Purpose

The Appointment Rescheduling workflow enables patients, authorized caregivers, hospital staff, or healthcare providers to modify the date, time, doctor, location, or consultation mode of an existing appointment while ensuring compliance with hospital policies, clinician availability, and operational constraints.

The workflow preserves appointment history, updates all dependent systems, and notifies relevant stakeholders to maintain continuity of care and efficient resource utilization.

---

# 2. Business Objectives

- Enable flexible appointment modifications.
- Reduce appointment cancellations and no-shows.
- Optimize clinician schedule utilization.
- Maintain continuity of patient care.
- Enforce hospital rescheduling policies.
- Automatically update dependent operational systems.
- Improve patient satisfaction.
- Maintain complete audit trails.
- Reduce manual administrative effort.
- Ensure accurate billing and reporting.

---

# 3. Workflow Trigger

The workflow begins when an existing appointment requires modification.

Possible triggers include:

- Patient requests a new time.
- Doctor becomes unavailable.
- Hospital reschedules due to operational reasons.
- Emergency schedule changes.
- Equipment or room unavailability.
- Patient illness or travel constraints.
- Weather or public emergency.
- Corporate or insurance authorization delay.
- Referral update.
- Home visit route optimization.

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

---

## Supporting Systems

- Appointment Management System
- Doctor Scheduling System
- Hospital Information System (HIS)
- Electronic Medical Record (EMR/EHR)
- Queue Management System
- CRM
- Notification Service
- Billing System
- Payment Gateway
- Telemedicine Platform (if applicable)
- Home Healthcare Management System (if applicable)
- Analytics Platform

---

## Administrative Actors

- Hospital Administrator
- IT Administrator

---

# 5. Preconditions

- A valid appointment exists.
- Appointment is eligible for rescheduling.
- New appointment slots are available.
- Hospital rescheduling policy permits changes.
- User is authorized to modify the appointment.
- Notification services are operational.

---

# 6. Inputs

## Appointment Information

- Appointment ID
- Booking Channel
- Current Date & Time
- Current Doctor
- Current Location
- Consultation Mode

---

## Patient Information

- UHID
- Mobile Number
- Name
- Date of Birth

---

## Rescheduling Request

- New Preferred Date
- New Preferred Time
- New Doctor (optional)
- New Location (optional)
- Consultation Mode Change (optional)
- Reason for Rescheduling

---

## Payment Information

- Existing Payment Status
- Additional Charges (if any)
- Refund Eligibility (if applicable)

---

# 7. High-Level Workflow

Reschedule request received

↓

Verify patient identity

↓

Retrieve existing appointment

↓

Validate rescheduling eligibility

↓

Search available appointment slots

↓

Patient selects new slot

↓

Apply hospital policies

↓

Update appointment

↓

Synchronize dependent systems

↓

Send confirmations

↓

Workflow completed

---

# 8. Detailed Process Steps

### Step 1

The patient or authorized user initiates a rescheduling request through:

- Mobile App
- Website
- Call Centre
- Reception
- WhatsApp
- Kiosk

---

### Step 2

The system verifies identity using:

- Login credentials
- OTP
- Appointment ID
- UHID

---

### Step 3

The existing appointment is retrieved.

The system displays:

- Current doctor
- Date
- Time
- Department
- Location
- Consultation type
- Payment status

---

### Step 4

The system validates whether rescheduling is permitted by checking:

- Cut-off time
- Maximum allowed reschedules
- Appointment status
- Doctor-specific rules
- Package or insurance restrictions

---

### Step 5

Available appointment slots are retrieved based on:

- Existing doctor
- Alternative doctors
- Patient preferences
- Department availability
- Consultation mode

---

### Step 6

The patient selects a new appointment slot.

If applicable, the patient may also change:

- Doctor
- Branch
- Consultation mode (Physical ↔ Teleconsultation, where permitted)

---

### Step 7

The system applies business rules, including:

- Additional fees
- Refund adjustments
- Insurance validation
- Corporate authorization updates
- Referral validity

---

### Step 8

The appointment is updated.

The previous appointment details are retained in the audit history.

---

### Step 9

Dependent systems are synchronized, including:

- Doctor schedule
- Queue management
- Billing
- Calendar events
- Telemedicine session (if applicable)
- Home visit schedule (if applicable)

---

### Step 10

Notifications are sent to all relevant stakeholders.

Workflow completed.

---

# 9. Decision Points

- Appointment exists?
- User authorized?
- Appointment eligible for rescheduling?
- Cut-off time exceeded?
- Maximum reschedules reached?
- Preferred slot available?
- Alternative doctor accepted?
- Additional payment required?
- Insurance or corporate authorization still valid?
- Consultation mode change permitted?

---

# 10. Business Rules

- Rescheduling is allowed only within the hospital's defined policy window.
- Certain appointment types (e.g., surgery, procedures) may have different rescheduling rules.
- Every reschedule creates an audit trail; original appointment data is never overwritten.
- Payment adjustments must follow hospital refund and billing policies.
- Related authorizations, referrals, and approvals must remain valid or be revalidated.
- Queue positions and clinician schedules must be updated immediately after confirmation.
- All affected parties must be notified of the change.

---

# 11. Exception Scenarios

- Appointment not found.
- Unauthorized reschedule request.
- Cut-off period exceeded.
- No suitable slots available.
- Doctor unavailable.
- Referral expired.
- Insurance authorization invalid.
- Corporate approval pending.
- Payment adjustment fails.
- Synchronization failure with downstream systems.
- Patient abandons the rescheduling process.

---

# 12. Outputs

Successful completion generates:

- Updated Appointment Record
- Appointment History Record
- Audit Log
- Updated Doctor Schedule
- Updated Queue Entry
- Notification Record
- Payment Adjustment Record (if applicable)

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
- Analytics Platform
- Audit Service

---

# 14. Documents Generated

- Updated Appointment Confirmation
- Appointment Change History
- Payment Adjustment Receipt (if applicable)
- Audit Record

---

# 15. Notifications

### Patient

- Reschedule Confirmation
- Updated Appointment Details
- Payment Adjustment Notification
- Calendar Update
- Reminder for New Appointment

### Hospital

- Doctor Notification
- Reception Dashboard Update
- Department Coordinator Notification
- Billing Notification
- Queue Management Update

### External Parties (If Applicable)

- Corporate HR/Coordinator
- Insurance/TPA
- Referring Provider
- Home Healthcare Team

---

# 16. KPIs

- Reschedule Rate
- Average Rescheduling Time
- Successful Reschedule Rate
- Rescheduled Appointment Attendance Rate
- No-show Rate After Rescheduling
- Schedule Utilization Rate
- Doctor Schedule Disruption Rate
- Patient Satisfaction (CSAT)
- Average Time to Next Available Slot
- Payment Adjustment Processing Time

---

# 17. Pain Points (Current State)

- Patients struggle to find alternative slots.
- Manual coordination across departments.
- Inconsistent rescheduling policies.
- Delayed updates to doctor schedules.
- Missed notifications causing confusion.
- Payment refund and adjustment delays.
- Lack of visibility into appointment history.

---

# 18. UX Opportunities

- Interactive calendar showing real-time slot availability.
- One-tap rescheduling with suggested alternative times.
- AI-powered recommendations for the earliest or most suitable appointments.
- Clear display of any rescheduling fees or policy implications before confirmation.
- Timeline view showing original and updated appointments.
- Automatic synchronization with personal calendars.
- Self-service rescheduling across all supported booking channels.
- Contextual notifications explaining changes and next steps.
- Accessibility features for elderly and visually impaired users.
- In-app support for contacting the hospital if no suitable slots are available.

---

# 19. Future Automation Opportunities

- AI-powered prediction of likely reschedule requests based on patient behavior.
- Automatic rescheduling when a doctor cancels or becomes unavailable.
- Intelligent waitlist management to fill newly available slots.
- Predictive scheduling that recommends the best appointment based on clinician availability, patient preferences, and historical attendance.
- Automated revalidation of insurance, corporate approvals, and referrals after rescheduling.
- Dynamic workload balancing across doctors and locations.
- Real-time analytics to identify departments with high reschedule rates.
- Personalized reminder timing based on patient engagement patterns.