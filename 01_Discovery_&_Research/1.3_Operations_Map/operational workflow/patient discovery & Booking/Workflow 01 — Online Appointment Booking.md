## 1. Workflow Overview

### Purpose

The Online Appointment Booking workflow enables patients to independently discover healthcare services, search for doctors or specialties, select an available appointment slot, provide the necessary information, complete any required payment, and receive a confirmed appointment without requiring assistance from hospital staff.

This workflow aims to reduce front-desk workload, improve patient convenience, maximize doctor schedule utilization, and provide a seamless digital entry point into the hospital ecosystem.

---

## 2. Business Objectives

- Reduce manual appointment booking.
- Improve patient accessibility.
- Enable 24×7 appointment scheduling.
- Minimize phone-based bookings.
- Reduce waiting time at reception.
- Improve doctor schedule utilization.
- Improve patient satisfaction.
- Reduce appointment errors.
- Support digital transformation initiatives.
- Increase operational efficiency.

---

## 3. Workflow Trigger

The workflow begins when a patient initiates an online request to schedule an appointment through any supported digital channel.

Possible triggers include:

- Hospital Website
- Mobile Application
- Patient Portal
- QR Code
- Google Business Profile
- WhatsApp Bot
- Chatbot
- Referral Link
- Health Aggregator Platform

---

## 4. Actors

### Primary Actor

Patient

---

### Supporting Actors

- Hospital Appointment System
- Scheduling Engine
- Notification Service
- Authentication Service
- Payment Gateway
- Doctor Calendar Service
- CRM
- Queue Management System

---

### Administrative Actors

- Receptionist
- Appointment Desk
- Hospital Administrator
- IT Administrator

---

## 5. Preconditions

Before the workflow can begin:

- Online booking service is available.
- Doctor schedules have been published.
- Appointment slots exist.
- Department information exists.
- Patient has internet access.
- Payment gateway is operational (if required).
- Notification services are operational.

---

## 6. Inputs

### Patient Information

- Full Name
- Date of Birth
- Age
- Gender
- Mobile Number
- Email Address
- Address
- Government ID (optional)
- Existing UHID (if applicable)

---

### Appointment Details

- Hospital
- Branch
- Department
- Specialty
- Doctor
- Consultation Type
- Visit Type (New / Follow-up)
- Preferred Date
- Preferred Time

---

### Clinical Information

- Chief Complaint
- Symptoms
- Previous Reports (optional)
- Referral Letter (optional)

---

### Payment Information

- Consultation Fee
- Insurance
- Corporate Coverage
- Payment Method

---

## 7. High-Level Workflow

Patient opens booking platform

↓

Searches hospital or department

↓

Selects specialty

↓

Views available doctors

↓

Selects doctor

↓

Views available dates

↓

Chooses appointment slot

↓

Logs in or registers

↓

Provides patient details

↓

Uploads required documents (optional)

↓

Reviews appointment summary

↓

Makes payment (if applicable)

↓

Appointment created

↓

Confirmation generated

↓

Notifications sent

↓

Calendar updated

↓

Workflow completed

---

## 8. Detailed Process Steps

### Step 1

Patient accesses booking platform.

System displays:

- Departments
- Specialties
- Doctors
- Services
- Search

---

### Step 2

Patient searches by:

- Doctor Name
- Specialty
- Department
- Disease
- Hospital Branch

---

### Step 3

System retrieves available doctors.

Displays:

- Profile
- Qualification
- Experience
- Consultation Fee
- Available Slots
- Languages
- Ratings (optional)

---

### Step 4

Patient selects doctor.

System retrieves schedule.

---

### Step 5

Patient selects date.

System validates:

- Availability
- Holiday
- Leave
- Slot Capacity

---

### Step 6

Patient selects appointment slot.

Slot is temporarily reserved.

---

### Step 7

Patient authenticates.

Options:

- Mobile OTP
- Email OTP
- Existing Account
- Social Login (optional)

---

### Step 8

Patient details collected.

If existing patient:

Retrieve previous records.

Otherwise:

Create new patient profile.

---

### Step 9

Optional uploads.

- Referral Letter
- Previous Reports
- Insurance Card

---

### Step 10

System calculates charges.

---

### Step 11

Payment processed (if required).

---

### Step 12

Appointment confirmed.

---

### Step 13

Confirmation sent through:

- SMS
- Email
- WhatsApp
- Push Notification

---

### Step 14

Doctor calendar updated.

Queue prepared.

Audit log created.

Workflow ends.

---

## 9. Decision Points

Examples include:

- Existing patient?
- Doctor available?
- Slot available?
- Follow-up patient?
- Payment required?
- Insurance accepted?
- Referral mandatory?
- Booking window valid?
- Duplicate appointment exists?

---

## 10. Business Rules

Examples:

- One slot cannot be double-booked.
- Slot duration depends on doctor configuration.
- Some specialties require referrals.
- Follow-up appointments may have discounted fees.
- Cancellation deadlines are configurable.
- Advance payment may be mandatory.
- Emergency bookings override normal scheduling.

---

## 11. Exception Scenarios

Patient abandons booking.

Payment fails.

Doctor becomes unavailable.

Slot booked simultaneously.

Internet disconnected.

Duplicate patient found.

Insurance invalid.

Referral rejected.

Document upload fails.

Notification delivery fails.

Calendar synchronization fails.

---

## 12. Outputs

Successful completion creates:

- Appointment Record
- Appointment ID
- Patient Record (if new)
- Calendar Entry
- Queue Entry
- Billing Record
- Audit Log
- Payment Record
- Notification History

---

## 13. Systems Involved

- Appointment Management System
- HIS
- EMR
- CRM
- Identity Service
- Payment Gateway
- Notification Service
- Calendar Service
- Analytics Platform
- Audit Service

---

## 14. Documents Generated

- Appointment Confirmation
- Receipt
- Invoice
- Appointment Token
- Calendar Entry
- Audit Record

---

## 15. Notifications

Patient:

- Booking Confirmed
- Payment Successful
- Appointment Reminder
- Reschedule Notification
- Cancellation Notification

Hospital:

- Doctor Notification
- Reception Notification
- Appointment Dashboard Update

---

## 16. KPIs

- Booking completion rate
- Appointment conversion rate
- Average booking time
- No-show rate
- Online booking adoption
- Payment success rate
- Slot utilization
- Patient satisfaction
- Cancellation rate

---

## 17. Pain Points (Current State)

- Long phone queues.
- Manual slot management.
- Duplicate patient records.
- Inconsistent doctor schedules.
- Poor visibility into availability.
- High appointment no-show rates.
- Limited digital self-service.

---

## 18. UX Opportunities

- Smart doctor recommendations.
- Intelligent slot suggestions.
- Real-time availability.
- AI-assisted symptom-based doctor selection.
- Voice-enabled booking.
- OCR for referral documents.
- Calendar integration.
- Automatic reminders.
- Self-service rescheduling.

---

## 19. Future Automation Opportunities

- Predict no-shows.
- Auto-fill patient information from previous visits.
- Dynamic slot optimization based on historical demand.
- AI chatbot for appointment booking.
- Automated waitlist promotion.
- Intelligent referral routing.
- Personalized follow-up reminders.