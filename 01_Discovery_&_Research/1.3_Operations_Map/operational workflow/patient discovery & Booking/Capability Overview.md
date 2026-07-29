
# Patient Discovery & Booking

## Overview

Patient Discovery & Booking is the first interaction between a patient and the hospital. It includes all processes through which a patient searches for services, selects a doctor or department, schedules an appointment, receives confirmation, and prepares for their visit. These workflows ensure that appointments are efficiently allocated while balancing doctor availability, hospital resources, patient preferences, and operational constraints.

This capability directly influences patient satisfaction, waiting times, resource utilization, and the overall efficiency of outpatient services.

---

# Objectives

The capability aims to:

* Enable patients to easily discover hospital services and healthcare providers.
* Support multiple appointment booking channels.
* Optimize doctor schedules and appointment slots.
* Minimize scheduling conflicts and no-shows.
* Reduce administrative effort at the front desk.
* Improve patient convenience through digital self-service.
* Maintain accurate appointment and availability records.
* Support future automation and intelligent scheduling.

---

# Primary Stakeholders

### Internal

* Receptionist
* Front Desk Executive
* Call Centre Executive
* Appointment Desk
* Doctor
* Department Coordinator
* Hospital Administrator
* IT Administrator

### External

* Patient
* Family Member / Caregiver
* Corporate Coordinator
* Insurance Coordinator
* Referring Doctor

---

# Systems Involved

* Appointment Management System
* Hospital Information System (HIS)
* Electronic Medical Record (EMR/EHR)
* Patient Portal
* Mobile Application
* CRM
* Notification Service
* Calendar & Scheduling Service
* Payment Gateway
* Identity Verification Service
* Queue Management System
* Analytics Platform

---

# Inputs

Typical information required:

### Patient Information

* Name
* Age
* Gender
* Mobile Number
* Email
* Address
* UHID (if existing)
* Government ID (if required)

### Appointment Information

* Hospital
* Branch
* Department
* Specialty
* Doctor
* Consultation Type
* Visit Type
* Preferred Date
* Preferred Time
* Follow-up/New Consultation

### Payment Information

* Consultation Fee
* Corporate Coverage
* Insurance
* Payment Method

---

# Outputs

The capability may generate:

* Appointment Record
* Appointment ID
* Token Number
* Calendar Reservation
* Patient Notification
* Doctor Schedule Update
* Queue Entry
* Billing Record (if prepaid)
* Audit Log
* Appointment Analytics

---

# Business Rules

Examples include:

* Doctors can only be booked during available slots.
* Double booking is prevented unless explicitly allowed.
* Follow-up appointments may receive priority.
* Emergency cases can override existing schedules.
* Appointment cancellation policies depend on hospital rules.
* Certain specialties require referrals before booking.
* Online booking may require advance payment.
* Time slots may be configurable by department.

---

# Pain Points in Current Systems

* Multiple appointment channels are disconnected.
* Manual slot management.
* Duplicate patient records.
* High no-show rates.
* Poor visibility into doctor availability.
* Long waiting times.
* Manual follow-up reminders.
* Limited self-service capabilities.
* Inefficient rescheduling process.

---

# Opportunities

Potential improvements include:

* Unified appointment platform.
* Intelligent slot recommendations.
* Automated reminders.
* AI-assisted appointment scheduling.
* Waitlist automation.
* Self-service rescheduling.
* OCR for referral documents.
* Real-time doctor availability.
* Calendar synchronization.
* Predictive no-show detection.

---

# Workflow Inventory

This capability includes the following workflows:

### Appointment Creation

1. Online Appointment Booking
2. Walk-in Appointment Booking
3. Call Centre Appointment Booking
4. WhatsApp Appointment Booking
5. Mobile App Appointment Booking
6. Kiosk Appointment Booking
7. Referral Appointment Booking
8. Corporate Appointment Booking
9. Teleconsultation Booking
10. Home Visit Booking

---

### Appointment Modification

11. Appointment Rescheduling
12. Appointment Cancellation
13. Doctor Change
14. Department Change
15. Follow-up Appointment Scheduling

---

### Schedule Management

16. Doctor Availability Management
17. Slot Creation
18. Slot Blocking
19. Holiday Configuration
20. Leave Synchronization
21. Emergency Slot Allocation

---

### Queue Optimization

22. Waitlist Management
23. Auto Slot Reallocation
24. Priority Appointment Handling
25. VIP Appointment Scheduling
26. Emergency Override

---

### Validation

27. Existing Patient Search
28. Duplicate Patient Detection
29. Referral Validation
30. Insurance Eligibility Check

---

# Related Modules

This capability interacts with:

* Patient Registration
* Queue Management
* Billing
* CRM
* Doctor Management
* EMR
* Notifications
* Analytics
* Finance
* Insurance

---

# Future AI Opportunities

Potential AI features include:

* Predictive appointment scheduling.
* Dynamic slot optimization.
* No-show prediction.
* Automatic doctor recommendations.
* Referral document OCR.
* Voice-based appointment booking.
* Intelligent chatbot assistance.
* Personalized appointment suggestions.

---

