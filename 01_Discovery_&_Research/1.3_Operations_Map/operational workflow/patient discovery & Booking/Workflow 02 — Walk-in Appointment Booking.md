# 1. Workflow Overview

## Purpose

The Walk-in Appointment Booking workflow enables patients who physically visit the hospital without a prior appointment to register, verify their identity, schedule a consultation with an available doctor, and complete all necessary administrative formalities before entering the clinical workflow.

This workflow is designed to minimize waiting time, streamline front-desk operations, ensure accurate patient registration, and efficiently allocate available consultation slots while supporting both new and returning patients.

---

# 2. Business Objectives

- Register patients quickly.
- Reduce waiting time at reception.
- Prevent duplicate patient records.
- Allocate doctors efficiently.
- Capture complete patient information.
- Collect registration and consultation fees.
- Support emergency prioritization.
- Improve front desk productivity.
- Maintain complete audit history.
- Provide a smooth patient experience.

---

# 3. Workflow Trigger

The workflow begins when a patient arrives at the hospital reception without a previously scheduled appointment and requests a consultation.

Possible scenarios include:

- First-time patient
- Returning patient
- Follow-up visit without appointment
- Referral patient
- Corporate patient
- Insurance patient
- Emergency walk-in (redirected after triage if required)

---

# 4. Actors

## Primary Actor

- Patient

---

## Front Office Actors

- Receptionist
- Front Desk Executive
- Appointment Desk Executive

---

## Supporting Systems

- Hospital Information System (HIS)
- Appointment Management System
- EMR/EHR
- Queue Management System
- Billing System
- CRM
- Identity Verification Service
- Notification Service
- Payment Gateway / POS
- Token Management System

---

## Administrative Actors

- Department Coordinator
- Hospital Administrator
- IT Administrator

---

# 5. Preconditions

Before the workflow begins:

- Reception desk is operational.
- Doctor schedules are available.
- Consultation slots are configured.
- Registration services are available.
- Billing system is operational.
- Queue management system is active.
- Identity verification services are available (if applicable).

---

# 6. Inputs

## Patient Information

- Full Name
- Mobile Number
- Date of Birth
- Age
- Gender
- Address
- Emergency Contact
- Government ID (optional)
- UHID (if existing)

---

## Visit Information

- Department
- Doctor Preference (if any)
- Visit Type
- Chief Complaint
- Referral Source
- Insurance Details
- Corporate Details

---

## Documents

- Previous Medical Records
- Referral Letter
- Insurance Card
- Identity Proof

---

## Payment Information

- Registration Fee
- Consultation Fee
- Payment Method

---

# 7. High-Level Workflow

Patient arrives

↓

Reception greets patient

↓

Determine visit type

↓

Search existing patient

↓

Create or retrieve patient profile

↓

Verify patient information

↓

Select department

↓

Assign doctor

↓

Allocate consultation slot

↓

Generate token

↓

Collect payment (if required)

↓

Issue appointment confirmation

↓

Notify doctor

↓

Patient proceeds to waiting area

↓

Workflow completed

---

# 8. Detailed Process Steps

### Step 1

Patient arrives at reception.

Reception initiates a new consultation request.

---

### Step 2

Reception determines:

- New Patient
- Existing Patient
- Follow-up Patient
- Emergency
- Referral
- Corporate
- Insurance

---

### Step 3

Search patient using:

- UHID
- Mobile Number
- Name
- Aadhaar (if used)
- Date of Birth

---

### Step 4

Decision:

Existing patient?

Yes → Retrieve profile.

No → Register new patient.

---

### Step 5

Update patient details if necessary.

Validate:

- Contact information
- Address
- Insurance
- Emergency contacts

---

### Step 6

Determine consultation requirements.

Select:

- Department
- Specialty
- Doctor
- Visit Priority

---

### Step 7

System checks:

- Doctor availability
- Consultation capacity
- Queue length
- Department workload

---

### Step 8

Assign consultation slot.

Generate token.

Reserve appointment.

---

### Step 9

Collect required documents.

Scan or upload if applicable.

- Referral
- Previous Reports
- Insurance Card

---

### Step 10

Generate consultation charges.

Apply:

- Corporate discounts
- Insurance eligibility
- Follow-up pricing
- Special packages

---

### Step 11

Collect payment.

Methods:

- Cash
- Card
- UPI
- Wallet
- Corporate Billing
- Insurance

---

### Step 12

Generate:

- Receipt
- Appointment Confirmation
- Token
- Queue Entry

---

### Step 13

Notify:

- Doctor
- Department Dashboard
- Queue Display System

---

### Step 14

Patient proceeds to waiting area.

Workflow completed.

---

# 9. Decision Points

- Is the patient new or existing?
- Is the visit an emergency?
- Is the preferred doctor available?
- Does the patient have insurance?
- Is corporate billing applicable?
- Is payment mandatory before consultation?
- Is a referral required?
- Is the patient eligible for follow-up consultation pricing?

---

# 10. Business Rules

- Every patient must have a unique UHID.
- Duplicate records are not permitted.
- Emergency patients bypass standard scheduling when authorized.
- Follow-up visits must be validated against previous consultations.
- Consultation slots cannot exceed configured limits unless overridden.
- Doctor assignment follows hospital scheduling policies.
- Registration charges vary by hospital policy.

---

# 11. Exception Scenarios

- Patient refuses registration.
- Duplicate patient record detected.
- Doctor unavailable.
- Department closed.
- Slot capacity exceeded.
- Payment failure.
- Insurance rejected.
- Referral invalid.
- Incorrect patient details.
- Identity mismatch.
- System outage.
- Queue management failure.

---

# 12. Outputs

- Patient Registration Record
- Appointment Record
- Consultation Slot
- Queue Token
- Billing Record
- Receipt
- Audit Log
- Patient Visit Record
- Notification Record

---

# 13. Systems Involved

- HIS
- Appointment Management System
- EMR/EHR
- Billing System
- Queue Management System
- CRM
- Notification Service
- POS / Payment Gateway
- Analytics Platform
- Identity Management System

---

# 14. Documents Generated

- Registration Form
- Appointment Confirmation
- Queue Token
- Consultation Slip
- Receipt
- Invoice
- Audit Record

---

# 15. Notifications

### Patient

- Token Generated
- Queue Updates
- Delay Notifications
- Consultation Reminder (if delayed)

### Hospital

- Doctor Notification
- Reception Dashboard Update
- Queue Display Update
- Billing Dashboard Update

---

# 16. KPIs

- Average registration time
- Average appointment allocation time
- Front desk processing time
- Queue waiting time
- Walk-in patient volume
- Duplicate record rate
- Registration accuracy
- Payment collection success
- Patient satisfaction score

---

# 17. Pain Points (Current State)

- Long queues at reception.
- Repeated manual data entry.
- Difficulty locating existing patient records.
- Overbooked doctors.
- Manual token handling.
- Paper-based registration forms.
- Delays due to payment processing.
- Poor communication between reception and departments.

---

# 18. UX Opportunities

- One-click patient search.
- Smart duplicate detection.
- Auto-fill returning patient information.
- QR code check-in for returning patients.
- AI-assisted doctor recommendations based on symptoms.
- Real-time queue visualization.
- Digital document scanning at reception.
- Tablet-based self-registration.
- Multi-language registration interface.
- Reception dashboard with live doctor availability.

---

# 19. Future Automation Opportunities

- OCR for identity documents and referral letters.
- Facial recognition for returning patients (where legally permissible).
- AI-assisted symptom triage to recommend departments.
- Automatic doctor assignment based on workload and specialty.
- Dynamic queue optimization.
- Voice-assisted receptionist interface.
- Predictive waiting time estimation.
- Automatic insurance eligibility verification.
- Self-service kiosk registration.
- Mobile pre-registration before reaching the reception.