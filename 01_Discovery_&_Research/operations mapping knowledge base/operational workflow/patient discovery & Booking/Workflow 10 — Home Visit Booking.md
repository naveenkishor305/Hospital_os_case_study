# 1. Workflow Overview

## Purpose

The Home Visit Booking workflow enables patients to schedule healthcare services at their residence, workplace, or another approved location. The workflow verifies service availability, validates the service location, assigns an appropriate healthcare professional, schedules the visit, coordinates travel logistics, and manages post-visit documentation.

This workflow supports convenient access to healthcare while enabling hospitals to efficiently manage mobile healthcare teams and home-based services.

---

# 2. Business Objectives

- Provide healthcare services outside hospital premises.
- Improve accessibility for elderly, disabled, and homebound patients.
- Reduce unnecessary hospital visits.
- Optimize utilization of mobile healthcare staff.
- Improve scheduling and route efficiency.
- Support chronic disease and post-discharge care.
- Maintain complete clinical documentation.
- Improve patient satisfaction.
- Reduce administrative coordination.
- Enable scalable home healthcare operations.

---

# 3. Workflow Trigger

The workflow begins when a patient requests an in-person healthcare service at a non-hospital location.

Possible triggers include:

- Patient books a home consultation.
- Doctor recommends home follow-up.
- Hospital discharge care plan.
- Home nursing request.
- Elderly care services.
- Physiotherapy at home.
- Diagnostic sample collection.
- Vaccination at home.
- Palliative care request.
- Corporate on-site healthcare request.

---

# 4. Actors

## Primary Actor

- Patient

---

## Clinical Actors

- Doctor
- Nurse
- Physiotherapist
- Phlebotomist
- Home Healthcare Professional
- Home Care Coordinator

---

## Supporting Systems

- Home Healthcare Management System
- Appointment Management System
- Hospital Information System (HIS)
- Electronic Medical Record (EMR/EHR)
- Workforce Scheduling System
- Route Optimization Service
- GPS & Maps Service
- CRM
- Notification Service
- Billing System
- Payment Gateway
- Inventory Management System
- Analytics Platform

---

## Administrative Actors

- Dispatch Coordinator
- Hospital Administrator
- Fleet Coordinator (if applicable)
- IT Administrator

---

# 5. Preconditions

- Home healthcare services are available.
- Patient location falls within the service area.
- Qualified healthcare professional is available.
- Required medical equipment is available.
- Scheduling and routing systems are operational.
- Notification services are active.
- Billing rules are configured.

---

# 6. Inputs

## Patient Information

- UHID
- Full Name
- Date of Birth
- Gender
- Mobile Number
- Email Address

---

## Service Location

- Full Address
- GPS Coordinates (optional)
- Landmark
- Floor / Apartment Details
- Contact Person
- Alternate Contact Number

---

## Service Request

- Service Type
- Specialty
- Preferred Date
- Preferred Time
- Urgency Level
- Preferred Healthcare Professional (optional)

---

## Clinical Information

- Chief Complaint
- Diagnosis
- Current Medications
- Allergies
- Medical History
- Referral Letter (if applicable)

---

## Payment Information

- Consultation Fee
- Insurance Details
- Corporate Coverage
- Preferred Payment Method

---

# 7. High-Level Workflow

Patient requests home visit

↓

Verify patient identity

↓

Validate service location

↓

Confirm service availability

↓

Assign healthcare professional

↓

Optimize travel schedule

↓

Confirm appointment

↓

Notify patient and care provider

↓

Healthcare professional performs visit

↓

Complete visit documentation

↓

Workflow completed

---

# 8. Detailed Process Steps

### Step 1

The patient requests a home visit through:

- Mobile App
- Website
- Call Centre
- WhatsApp
- Reception

---

### Step 2

The system verifies the patient's identity using:

- UHID
- Mobile Number
- OTP
- Login Credentials

If the patient is new, a patient profile is created.

---

### Step 3

The patient's address is validated to ensure it falls within the hospital's service coverage area.

The system verifies:

- Distance
- Travel time
- Service zone
- Accessibility

---

### Step 4

The patient selects:

- Required healthcare service
- Preferred date and time
- Preferred clinician (if allowed)

The system checks service eligibility and availability.

---

### Step 5

The scheduling engine assigns the most appropriate healthcare professional based on:

- Specialty
- Skills
- Availability
- Distance from patient
- Existing route and workload

---

### Step 6

If required, medical equipment and supplies are reserved, such as:

- Diagnostic kits
- Vaccines
- Medical devices
- Sample collection materials
- Personal protective equipment (PPE)

---

### Step 7

The appointment is confirmed.

The system generates:

- Appointment ID
- Home Visit ID
- Assigned Healthcare Professional
- Estimated Arrival Time

---

### Step 8

Notifications are sent to:

- Patient
- Assigned healthcare professional
- Dispatch coordinator

Navigation details and visit instructions are shared with the clinician.

---

### Step 9

The healthcare professional travels to the patient's location, completes the consultation or service, and records clinical findings in the EMR.

---

### Step 10

The visit is marked as completed.

Billing, documentation, and follow-up tasks are finalized.

Workflow completed.

---

# 9. Decision Points

- Existing patient or new patient?
- Service area supported?
- Required service available?
- Healthcare professional available?
- Equipment available?
- Payment required?
- Insurance approved?
- Emergency requiring hospital referral?
- Patient requests rescheduling?
- Home visit successfully completed?

---

# 10. Business Rules

- Home visits are available only within defined service areas.
- Clinicians must possess the required qualifications for the requested service.
- Equipment required for the visit must be reserved before departure.
- Travel schedules should minimize delays and optimize routes.
- Patient location details must be verified before dispatch.
- Clinical documentation must be completed before closing the visit.
- Emergency cases identified during the visit must follow escalation protocols.

---

# 11. Exception Scenarios

- Address outside the service area.
- Healthcare professional unavailable.
- Traffic or travel delays.
- Patient unavailable at the scheduled time.
- Incorrect or incomplete address.
- Equipment unavailable.
- Payment failure.
- Unsafe visit location.
- Emergency requiring ambulance or hospital admission.
- Appointment cancelled during transit.

---

# 12. Outputs

Successful completion generates:

- Home Visit Record
- Appointment Record
- Visit Completion Record
- Clinical Documentation
- Billing Record
- Notification Record
- Audit Log
- Travel Record

---

# 13. Systems Involved

- Home Healthcare Management System
- Appointment Management System
- Hospital Information System (HIS)
- EMR/EHR
- Workforce Scheduling System
- Route Optimization Service
- GPS & Maps Service
- CRM
- Notification Service
- Billing System
- Inventory Management System
- Payment Gateway
- Analytics Platform
- Audit Service

---

# 14. Documents Generated

- Home Visit Confirmation
- Visit Schedule
- Clinical Visit Report
- Nursing Notes (if applicable)
- Payment Receipt
- Audit Record

---

# 15. Notifications

### Patient

- Home Visit Confirmation
- Assigned Healthcare Professional Details
- Estimated Arrival Time
- Arrival Notification
- Delay Notification
- Visit Completion Confirmation
- Follow-up Reminder

### Hospital

- Dispatch Notification
- Clinician Assignment Notification
- Appointment Dashboard Update
- Billing Department Notification

### Healthcare Professional

- New Assignment Notification
- Patient Details
- Navigation Instructions
- Equipment Checklist
- Schedule Updates

---

# 16. KPIs

- Home Visit Booking Volume
- Average Dispatch Time
- On-Time Arrival Rate
- Average Travel Time
- Visit Completion Rate
- Clinician Utilization
- Route Efficiency
- Patient Satisfaction (CSAT)
- First Visit Resolution Rate
- Follow-up Compliance Rate

---

# 17. Pain Points (Current State)

- Manual scheduling of field staff.
- Inefficient travel routes causing delays.
- Last-minute appointment cancellations.
- Difficulty locating patient addresses.
- Limited visibility into clinician location and status.
- Poor coordination of medical equipment and supplies.
- Inconsistent communication between dispatchers and clinicians.

---

# 18. UX Opportunities

- Interactive map for selecting and validating service locations.
- Real-time clinician tracking with estimated arrival time.
- Smart address autocomplete and GPS validation.
- Appointment timeline showing booking, dispatch, travel, and arrival stages.
- In-app messaging between patient and healthcare professional.
- Digital checklist for clinicians before departure.
- One-tap rescheduling or cancellation within policy limits.
- Notifications for delays and route changes.
- Photo upload for location verification (optional and consent-based).
- Offline support for clinicians in low-connectivity areas.

---

# 19. Future Automation Opportunities

- AI-powered workforce scheduling and route optimization.
- Predictive travel time estimation using live traffic data.
- Automatic clinician assignment based on skills, proximity, and workload.
- Integration with wearable devices for continuous patient monitoring.
- Geofencing to automatically update visit status on arrival and departure.
- AI-assisted documentation using voice-to-text after the visit.
- Predictive follow-up recommendations based on visit outcomes.
- Automated inventory replenishment for mobile healthcare kits.
- Analytics to optimize service coverage areas and staffing levels.