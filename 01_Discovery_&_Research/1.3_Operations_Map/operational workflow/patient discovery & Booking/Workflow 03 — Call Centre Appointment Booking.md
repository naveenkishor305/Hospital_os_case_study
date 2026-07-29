# 1. Workflow Overview

## Purpose

The Call Centre Appointment Booking workflow enables patients to schedule appointments by contacting the hospital's call center. A Call Centre Executive assists the patient by identifying their healthcare needs, verifying their identity, checking doctor availability, booking an appointment, processing payments if required, and communicating the appointment details.

This workflow ensures that patients who cannot or prefer not to use digital self-service channels can still access hospital services efficiently while maintaining accurate patient records and appointment schedules.

---

# 2. Business Objectives

- Provide an accessible appointment booking channel for all patients.
- Reduce the burden on hospital reception by handling appointments remotely.
- Improve patient satisfaction through assisted booking.
- Maintain accurate patient identity and appointment records.
- Optimize doctor schedule utilization.
- Support elderly and less tech-savvy patients.
- Enable centralized appointment management across hospital branches.
- Capture call analytics for service improvement.
- Reduce appointment errors through guided booking.
- Ensure consistent service quality across all call centre interactions.

---

# 3. Workflow Trigger

The workflow begins when a patient or authorized representative contacts the hospital call centre to request an appointment.

Possible triggers include:

- Patient calls hospital helpline.
- Patient selects "Book Appointment" in the IVR system.
- Call transferred from another department.
- Outbound follow-up appointment campaign.
- Missed call callback service.
- Referral follow-up call.

---

# 4. Actors

## Primary Actors

- Patient
- Family Member / Caregiver (if calling on behalf of the patient)

---

## Operational Actors

- Call Centre Executive
- Call Centre Supervisor

---

## Supporting Systems

- Call Centre CRM
- Telephony / IVR System
- Appointment Management System
- Hospital Information System (HIS)
- Electronic Medical Record (EMR/EHR)
- Customer Relationship Management (CRM)
- Doctor Scheduling System
- Notification Service
- Payment Gateway (for payment links)
- Analytics & Reporting Platform

---

## Administrative Actors

- Hospital Administrator
- IT Administrator

---

# 5. Preconditions

- Call centre is operational.
- Telephony system is functioning.
- Doctor schedules are available.
- Appointment management system is online.
- Patient records are accessible.
- Notification service is operational.
- Payment service is available if advance payment is required.

---

# 6. Inputs

## Caller Information

- Caller Name
- Relationship to Patient (if applicable)
- Contact Number

---

## Patient Information

- UHID (if existing)
- Full Name
- Date of Birth
- Age
- Gender
- Mobile Number
- Email Address
- Address

---

## Appointment Details

- Preferred Hospital / Branch
- Department
- Specialty
- Preferred Doctor
- Consultation Type
- Visit Type (New / Follow-up)
- Preferred Date
- Preferred Time

---

## Clinical Information

- Chief Complaint
- Symptoms (optional)
- Referral Details (if applicable)

---

## Payment Information

- Consultation Charges
- Insurance Information
- Corporate Coverage
- Preferred Payment Method

---

# 7. High-Level Workflow

Caller contacts hospital

↓

IVR routes call

↓

Call Centre Executive answers

↓

Verify patient identity

↓

Search existing patient

↓

Create or update patient profile

↓

Understand consultation requirements

↓

Search available doctors

↓

Offer available appointment slots

↓

Patient selects preferred slot

↓

Collect payment (if required)

↓

Create appointment

↓

Generate confirmation

↓

Send appointment details

↓

End call

---

# 8. Detailed Process Steps

### Step 1

Patient calls the hospital helpline.

The IVR may allow the caller to:

- Select language
- Choose appointment booking
- Enter UHID or mobile number (optional)

---

### Step 2

The call is routed to a Call Centre Executive.

The executive greets the caller and confirms the purpose of the call.

---

### Step 3

The executive verifies the patient's identity by searching using:

- Mobile Number
- UHID
- Name
- Date of Birth

If no existing record is found, a new patient profile is created.

---

### Step 4

The executive gathers consultation requirements:

- Department
- Specialty
- Preferred Doctor
- Reason for Visit
- New or Follow-up Consultation
- Preferred Date and Time

---

### Step 5

The system retrieves available doctors and appointment slots based on the patient's preferences.

---

### Step 6

The executive presents suitable appointment options to the caller.

Alternative doctors or time slots may be suggested if the preferred option is unavailable.

---

### Step 7

The caller confirms the preferred appointment slot.

The system temporarily reserves the slot.

---

### Step 8

If advance payment is required:

- Generate payment request.
- Send secure payment link via SMS, email, or WhatsApp.
- Confirm payment status.

If payment is not required, proceed directly to confirmation.

---

### Step 9

The appointment is created.

The system generates:

- Appointment ID
- Confirmation Number
- Queue Reference (if applicable)

---

### Step 10

The patient receives appointment confirmation through:

- SMS
- Email
- WhatsApp
- Voice confirmation during the call

---

### Step 11

The executive summarizes:

- Doctor
- Department
- Date
- Time
- Hospital Location
- Documents to bring
- Arrival time
- Cancellation policy

The call is closed.

---

# 9. Decision Points

- Existing patient or new patient?
- Preferred doctor available?
- Alternative doctor accepted?
- Advance payment required?
- Payment successful?
- Referral required?
- Follow-up consultation eligible?
- Insurance accepted?
- Appointment within booking window?

---

# 10. Business Rules

- Patient identity must be verified before booking.
- Appointment slots are allocated on a first-available basis unless overridden.
- Double booking is not permitted.
- Advance payment requirements depend on hospital policy.
- Follow-up consultations may have different pricing.
- Calls should be logged for quality assurance and auditing.
- Sensitive patient information should only be disclosed after identity verification.

---

# 11. Exception Scenarios

- Call disconnected before completion.
- Patient cannot be identified.
- Duplicate patient record detected.
- No appointment slots available.
- Preferred doctor unavailable.
- Payment failure.
- Telephony system outage.
- Network interruption.
- Patient changes requirements during the call.
- Notification delivery failure.

---

# 12. Outputs

Successful completion generates:

- Appointment Record
- Appointment ID
- Updated Patient Record (if applicable)
- Call Log
- CRM Interaction Record
- Audit Log
- Notification Record
- Payment Record (if applicable)

---

# 13. Systems Involved

- Telephony / IVR System
- Call Centre CRM
- Appointment Management System
- Hospital Information System (HIS)
- EMR/EHR
- Doctor Scheduling System
- Notification Service
- Payment Gateway
- Analytics Platform
- Audit Service

---

# 14. Documents Generated

- Appointment Confirmation
- Payment Receipt (if applicable)
- Call Record / Interaction Log
- Audit Record

---

# 15. Notifications

### Patient

- Appointment Confirmation
- Payment Link (if applicable)
- Payment Confirmation
- Appointment Reminder
- Reschedule Notification
- Cancellation Notification

### Hospital

- Doctor Notification
- Appointment Dashboard Update
- CRM Activity Update
- Call Centre Performance Dashboard Update

---

# 16. KPIs

- Average Call Handling Time (AHT)
- First Call Resolution (FCR)
- Call Abandonment Rate
- Appointment Conversion Rate
- Booking Accuracy
- Customer Satisfaction (CSAT)
- Call Wait Time
- Payment Completion Rate
- Agent Productivity
- Repeat Call Rate

---

# 17. Pain Points (Current State)

- Long call waiting times during peak hours.
- Manual search for patient records.
- Limited visibility into real-time doctor availability.
- Miscommunication leading to incorrect bookings.
- Patients forgetting appointment details.
- Inefficient handling of rescheduling and cancellations.
- Lack of integration between telephony and hospital systems.

---

# 18. UX Opportunities

- CTI (Computer Telephony Integration) with automatic patient lookup.
- Unified agent dashboard displaying patient history, doctor schedules, and booking tools.
- AI-assisted conversation prompts for agents.
- Real-time doctor and slot recommendations.
- One-click payment link generation.
- Automated call summaries stored in the CRM.
- Voice-to-text transcription for call notes.
- Intelligent routing based on patient language or specialty requested.
- Integrated knowledge base for common patient questions.
- Post-call satisfaction survey automation.

---

# 19. Future Automation Opportunities

- AI voice assistant for routine appointment booking.
- Automatic speech recognition (ASR) to capture patient details.
- Natural language processing (NLP) to identify patient intent.
- AI-driven call routing based on urgency and specialty.
- Predictive callbacks for missed or abandoned calls.
- Automated follow-up appointment scheduling after consultations.
- AI quality monitoring of recorded calls.
- Personalized appointment recommendations based on patient history.
- Real-time multilingual translation for patient interactions.