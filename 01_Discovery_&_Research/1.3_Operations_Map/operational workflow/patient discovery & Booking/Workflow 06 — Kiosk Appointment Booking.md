# 1. Workflow Overview

## Purpose

The Kiosk Appointment Booking workflow enables patients to independently search for healthcare services, identify themselves, schedule appointments, register as new patients, make payments, print tokens, and receive appointment confirmations using a self-service kiosk installed within the hospital premises.

This workflow reduces front-desk congestion, shortens waiting times, improves operational efficiency, and provides patients with a convenient self-service experience.

---

# 2. Business Objectives

- Reduce reception desk workload.
- Enable self-service appointment booking.
- Minimize patient waiting time.
- Improve appointment processing speed.
- Reduce manual data entry.
- Support contactless registration and booking.
- Improve patient experience.
- Increase operational efficiency.
- Support multiple hospital branches.
- Improve queue management.

---

# 3. Workflow Trigger

The workflow begins when a patient interacts with a hospital self-service kiosk.

Possible triggers include:

- Walk-up patient uses kiosk.
- Patient scans QR code from reminder.
- Returning patient selects "Book Appointment."
- New patient chooses to register.
- Follow-up appointment booking.
- Referral appointment booking.
- Digital check-in followed by new booking.

---

# 4. Actors

## Primary Actor

- Patient

---

## Supporting Systems

- Self-Service Kiosk
- Appointment Management System
- Hospital Information System (HIS)
- Electronic Medical Record (EMR/EHR)
- Queue Management System
- Identity Verification Service
- Payment Gateway / POS Terminal
- Notification Service
- Printer Service
- QR/Barcode Scanner
- Camera / Biometric Device (if available)
- CRM
- Analytics Platform

---

## Administrative Actors

- Receptionist (for assistance)
- Hospital Administrator
- IT Administrator
- Kiosk Maintenance Team

---

# 5. Preconditions

- Kiosk is powered on and operational.
- Network connectivity is available.
- Appointment schedules are synchronized.
- Payment terminal is operational.
- Printer has paper.
- QR scanner and touchscreen are functioning.
- Patient database is accessible.

---

# 6. Inputs

## Patient Information

- UHID
- Mobile Number
- Name
- Date of Birth
- Gender
- Government ID (optional)

---

## Appointment Information

- Hospital Branch
- Department
- Specialty
- Doctor
- Visit Type
- Preferred Date
- Preferred Time

---

## Clinical Information

- Chief Complaint (optional)
- Referral Information (optional)

---

## Payment Information

- Consultation Fee
- Insurance Details
- Payment Method

---

# 7. High-Level Workflow

Patient approaches kiosk

↓

Choose language

↓

Authenticate or register

↓

Search doctor/specialty

↓

Select appointment slot

↓

Review appointment

↓

Complete payment (if required)

↓

Appointment created

↓

Print token and confirmation

↓

Receive SMS/email confirmation

↓

Workflow completed

---

# 8. Detailed Process Steps

### Step 1

The patient approaches the kiosk.

The home screen displays options such as:

- Book Appointment
- Check In
- Register New Patient
- View Upcoming Appointment
- Print Appointment Slip
- Language Selection

---

### Step 2

The patient selects a preferred language.

Examples:

- English
- Hindi
- Regional languages

---

### Step 3

The patient identifies themselves using one or more methods:

- Mobile Number
- UHID
- QR Code
- Appointment ID
- Government ID
- Biometric Authentication (if supported)

If no record is found, the patient may register as a new patient.

---

### Step 4

The patient selects:

- Hospital Branch
- Department
- Specialty
- Preferred Doctor (optional)

The kiosk retrieves available doctors and consultation slots.

---

### Step 5

The patient selects:

- Appointment Date
- Appointment Time
- Consultation Type
- Visit Type (New / Follow-up)

The selected slot is temporarily reserved.

---

### Step 6

The patient reviews the appointment summary.

If necessary, the patient may:

- Edit details
- Change doctor
- Select another slot
- Return to the previous step

---

### Step 7

If advance payment is required:

- Insert card
- Tap NFC payment
- Scan UPI QR code
- Complete digital payment

The kiosk verifies payment status.

---

### Step 8

The appointment is confirmed.

The system generates:

- Appointment ID
- Queue Token
- Confirmation Number
- Digital Queue Entry

---

### Step 9

The kiosk prints:

- Appointment Slip
- Queue Token
- Payment Receipt (if applicable)

Digital copies are also sent via:

- SMS
- Email
- Mobile App (if linked)

---

### Step 10

The patient proceeds to the designated waiting area or exits the hospital.

Workflow completed.

---

# 9. Decision Points

- Existing patient or new patient?
- Authentication successful?
- Preferred doctor available?
- Slot available?
- Payment required?
- Payment successful?
- Printer operational?
- QR code valid?
- Biometric authentication successful?
- Insurance accepted?

---

# 10. Business Rules

- Patients must authenticate before accessing personal records.
- Appointment slots are allocated in real time.
- Double booking is not permitted.
- Payment confirmation is required before final confirmation when advance payment is mandatory.
- Printed tokens must include a unique identifier.
- Kiosk sessions automatically expire after a period of inactivity.
- Personally identifiable information must not remain visible after session completion.

---

# 11. Exception Scenarios

- Kiosk loses network connectivity.
- Touchscreen becomes unresponsive.
- Printer out of paper.
- QR scanner malfunction.
- Payment terminal failure.
- Authentication failure.
- Appointment slot becomes unavailable during booking.
- Patient abandons the session.
- Power outage.
- Duplicate patient record detected.

---

# 12. Outputs

Successful completion generates:

- Appointment Record
- Appointment ID
- Queue Token
- Printed Appointment Slip
- Payment Record (if applicable)
- Audit Log
- Notification Record
- Queue Entry

---

# 13. Systems Involved

- Self-Service Kiosk Software
- Appointment Management System
- Hospital Information System (HIS)
- EMR/EHR
- Queue Management System
- Identity Verification Service
- Payment Gateway / POS
- Notification Service
- Printer Service
- QR Scanner Service
- CRM
- Analytics Platform
- Audit Service

---

# 14. Documents Generated

- Appointment Confirmation
- Queue Token
- Appointment Slip
- Payment Receipt
- Audit Record

---

# 15. Notifications

### Patient

- SMS Appointment Confirmation
- Email Confirmation
- Mobile App Notification (if available)
- Payment Confirmation
- Appointment Reminder

### Hospital

- Reception Dashboard Update
- Doctor Notification
- Queue Management Update
- Kiosk Usage Analytics

---

# 16. KPIs

- Kiosk Usage Rate
- Self-Service Adoption Rate
- Average Booking Time
- Average Session Duration
- Successful Booking Rate
- Payment Success Rate
- Hardware Uptime
- Queue Reduction
- Printer Availability
- Patient Satisfaction

---

# 17. Pain Points (Current State)

- Patients unfamiliar with kiosk interfaces.
- Hardware failures disrupting service.
- Long queues when kiosks are limited.
- Accessibility challenges for elderly or disabled patients.
- Difficulty entering information using touchscreens.
- Printer or payment device failures requiring staff assistance.
- Limited multilingual support.

---

# 18. UX Opportunities

- Large, touch-friendly interface with high-contrast visuals.
- Guided step-by-step booking wizard.
- Multilingual interface with voice guidance.
- Accessibility features for visually impaired and wheelchair users.
- QR code scanning for instant patient identification.
- Real-time doctor availability and wait time display.
- Contactless payment options.
- Animated progress indicators and clear error messages.
- "Need Help?" option to summon reception staff.
- Resume interrupted sessions using mobile number or QR code.

---

# 19. Future Automation Opportunities

- Facial recognition for returning patients (where legally permitted).
- AI-powered assistance for specialty selection based on symptoms.
- Dynamic doctor recommendations based on wait times and availability.
- Predictive queue balancing across departments.
- Remote monitoring and health diagnostics of kiosk hardware.
- Automatic software updates and self-healing mechanisms.
- Integration with national digital health IDs for instant patient lookup.
- Digital token delivery to the patient's mobile device to reduce paper usage.
- Voice-controlled kiosk interaction for improved accessibility.