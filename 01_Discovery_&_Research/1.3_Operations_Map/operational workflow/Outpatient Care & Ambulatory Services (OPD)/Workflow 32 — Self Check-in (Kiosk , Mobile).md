# 1. Workflow Overview

## Purpose

The Self Check-in workflow enables patients to independently confirm their arrival for scheduled outpatient appointments using self-service kiosks, mobile applications, patient portals, or QR-code-based check-in. The workflow validates patient identity, confirms visit readiness, captures any required updates, activates the outpatient encounter, and places the patient into the clinic queue without requiring assistance from reception staff.

---

# 2. Business Objectives

- Reduce reception workload.
    
- Shorten patient waiting times.
    
- Improve check-in efficiency.
    
- Enable contactless patient arrival.
    
- Improve patient experience.
    
- Increase digital adoption.
    
- Reduce operational costs.
    
- Improve queue accuracy.
    
- Ensure administrative readiness before consultation.
    
- Support seamless outpatient flow.
    

---

# 3. Workflow Trigger

The workflow begins when a patient chooses to check in using a self-service channel.

Possible triggers include:

- Mobile app check-in.
    
- Patient portal check-in.
    
- Self-service kiosk.
    
- QR code scan.
    
- SMS or email check-in link.
    
- Tablet-based reception check-in.
    

---

# 4. Actors

## Primary Actors

- Patient
    
- Authorized Caregiver (where permitted)
    

---

## Hospital Actors

- Receptionist (exception handling)
    
- OPD Coordinator
    
- Registration Officer
    
- Care Coordinator
    

---

## Clinical Actors

- Nurse
    
- Consulting Physician
    

---

## Supporting Systems

- Patient Self-Service Platform
    
- OPD Management Service
    
- Appointment Management System
    
- Master Patient Index (MPI)
    
- Queue Management System
    
- Registration System
    
- Insurance & Payer Management Service
    
- Referral Management Service
    
- Payment Service
    
- Notification Service
    
- EMR/EHR
    

---

## Administrative Actors

- Hospital Administrator
    
- IT Administrator
    

---

# 5. Preconditions

- Patient has a scheduled appointment or is eligible for self-service check-in.
    
- Digital self-service channels are operational.
    
- Patient identity can be verified.
    
- Clinic session is active.
    
- Organizational policies permit self check-in for the visit type.
    

---

# 6. Inputs

## Patient Information

- UHID / MRN
    
- Mobile Number
    
- Appointment ID
    
- QR Code
    
- National Health ID
    
- Date of Birth
    

---

## Appointment Information

- Appointment Date & Time
    
- Department
    
- Specialty
    
- Physician
    
- Visit Type
    

---

## Administrative Information

- Arrival Time
    
- Device Type
    
- Check-in Channel
    
- Branch
    
- Clinic
    

---

## Verification Information

- Insurance Status
    
- Referral Status
    
- Outstanding Forms
    
- Pending Payments (if policy requires)
    

---

# 7. High-Level Workflow

Patient initiates self check-in

↓

Verify patient identity

↓

Retrieve appointment

↓

Validate visit readiness

↓

Capture required confirmations

↓

Activate outpatient encounter

↓

Assign queue position

↓

Notify care team

↓

Display visit instructions

↓

Workflow completed

---

# 8. Detailed Process Steps

### Step 1

The patient accesses a supported self-service channel.

Examples include:

- Mobile application
    
- Patient portal
    
- Self-service kiosk
    
- QR code
    
- Tablet device
    

---

### Step 2

The patient's identity is verified.

Verification methods may include:

- OTP authentication
    
- QR code
    
- Appointment ID
    
- UHID
    
- National Health ID
    
- Biometric authentication (if supported)
    

---

### Step 3

The Patient Self-Service Platform retrieves the scheduled appointment and validates eligibility for self check-in.

Validation includes:

- Appointment status
    
- Clinic session
    
- Provider availability
    
- Check-in window
    
- Visit type
    

---

### Step 4

The system verifies administrative prerequisites.

Checks may include:

- Registration completeness
    
- Referral validation
    
- Insurance eligibility
    
- Pending consent forms
    
- Outstanding payments (where required)
    
- Required patient information updates
    

---

### Step 5

If required, the patient reviews and updates information such as:

- Contact details
    
- Emergency contact
    
- Insurance information
    
- Consent acknowledgments
    
- Demographic changes
    

---

### Step 6

The patient confirms arrival.

The system:

- Records arrival time.
    
- Activates the outpatient encounter.
    
- Updates the appointment status to **Checked-in**.
    
- Associates the patient with the clinic session.
    

---

### Step 7

The Queue Management System assigns or updates the patient's queue position.

Estimated waiting time and waiting area information are displayed.

---

### Step 8

Notifications are sent to the clinical team, and the patient receives confirmation with queue details and visit instructions.

Workflow completed.

---

# 9. Decision Points

- Patient identity verified?
    
- Appointment found?
    
- Appointment eligible for self check-in?
    
- Check-in window open?
    
- Clinic session active?
    
- Referral valid?
    
- Insurance verified?
    
- Required forms completed?
    
- Payment required before check-in?
    
- Self check-in completed successfully?
    

---

# 10. Business Rules

- Self check-in is available only for appointment types and patient categories approved by organizational policy.
    
- Patients may check in only within the configured check-in time window unless authorized staff override the restriction.
    
- Identity verification must be completed before the encounter is activated.
    
- Mandatory administrative requirements, including referrals, insurance verification, consent, and demographic updates, must be completed before check-in when applicable.
    
- Successful self check-in must activate the outpatient encounter and update the appointment status in real time.
    
- All self-service activities must be recorded for audit purposes.
    

---

# 11. Exception Scenarios

- Appointment not found.
    
- Invalid identity verification.
    
- QR code expired.
    
- Check-in window closed.
    
- Clinic session unavailable.
    
- Pending insurance verification.
    
- Missing referral.
    
- Mandatory consent not completed.
    
- Kiosk hardware failure.
    
- Mobile network interruption.
    
- Self check-in not permitted for the visit type.
    

---

# 12. Outputs

Successful completion generates:

- Active OPD Encounter
    
- Updated Appointment Status
    
- Self Check-in Confirmation
    
- Queue Assignment
    
- Patient Arrival Record
    
- Self-Service Audit Log
    

---

# 13. Systems Involved

- Patient Self-Service Platform
    
- OPD Management Service
    
- Appointment Management System
    
- Master Patient Index (MPI)
    
- Queue Management System
    
- Registration System
    
- Insurance & Payer Management Service
    
- Referral Management Service
    
- Payment Service
    
- EMR/EHR
    
- Notification Service
    
- Audit Service
    

---

# 14. Documents Generated

- Self Check-in Record
    
- Patient Arrival Record
    
- Consent Acknowledgment (if updated)
    
- Check-in Audit Log
    

---

# 15. Notifications

### Patient

- Self Check-in Successful
    
- Queue Number
    
- Estimated Waiting Time
    
- Waiting Area Directions
    
- Outstanding Action Alerts (if any)
    

### Clinical Staff

- Patient Ready for Assessment
    
- Queue Updated
    
- Clinic Occupancy Update
    

### Administrative Staff

- Self Check-in Completion
    
- Exception Handling Request (if required)
    

---

# 16. KPIs

- Self Check-in Adoption Rate
    
- Average Self Check-in Time
    
- Reception Workload Reduction
    
- Percentage of Digital Check-ins
    
- Self Check-in Success Rate
    
- Average Queue Activation Time
    
- Patient Waiting Time After Check-in
    
- Identity Verification Success Rate
    
- Exception Handling Rate
    
- Patient Satisfaction Score
    

---

# 17. Pain Points (Current State)

- Long queues at reception despite digital appointment booking.
    
- Patients struggle with manual forms and repetitive demographic verification.
    
- Kiosks may be underutilized due to poor usability or lack of guidance.
    
- Failed identity verification forces patients back to the reception desk.
    
- Inconsistent self-service experiences across mobile, kiosk, and portal channels.
    
- Limited visibility into check-in progress or expected waiting times.
    
- Accessibility challenges for elderly or digitally inexperienced patients.
    

---

# 18. UX Opportunities

- Consistent self-service experience across kiosk, mobile app, and patient portal.
    
- QR-code or deep-link check-in requiring minimal user interaction.
    
- Step-by-step progress indicator showing identity verification, document review, and check-in completion.
    
- Real-time validation of insurance, referrals, consent forms, and demographic information with clear guidance for unresolved issues.
    
- Automatic queue assignment with live estimated waiting time and clinic directions.
    
- Multilingual support, voice guidance, large-text mode, and accessibility features for diverse patient populations.
    
- Digital receipt summarizing appointment details, queue position, and next steps.
    
- Seamless fallback to assisted check-in with context preserved if the patient cannot complete the process independently.
    

---

# 19. Future Automation Opportunities

- Geofencing that automatically offers check-in when patients arrive near the clinic (subject to consent).
    
- Facial recognition or biometric authentication where legally permitted.
    
- AI-powered virtual assistant to guide patients through self check-in and resolve common issues.
    
- Predictive identification of incomplete prerequisites before the patient arrives, enabling proactive reminders.
    
- Integration with indoor navigation to direct patients to registration desks, waiting areas, or consultation rooms.
    
- Smart kiosks capable of scanning identification documents and insurance cards automatically.
    
- Personalized digital check-in based on patient history, visit type, language preference, and accessibility needs.
    
- Enterprise analytics monitoring digital adoption, kiosk utilization, patient flow, and operational efficiency across facilities.
    

---

# Enterprise Design Note

**Self Check-in should be implemented as a dedicated Patient Self-Service Platform that integrates with the OPD Management Service rather than embedding self-service logic directly into OPD or Appointment Management.** The OPD Management Service remains responsible for activating outpatient encounters, while the Patient Self-Service Platform provides the digital channels through which patients complete arrival tasks.

The Patient Self-Service Platform should be responsible for:

- Providing secure self-service check-in through kiosks, mobile applications, patient portals, QR codes, and other approved digital channels.
    
- Verifying patient identity using configurable authentication mechanisms.
    
- Coordinating with Appointment Management, Registration, Referral Management, Insurance & Payer Management, and Payment services to validate visit readiness.
    
- Capturing demographic updates, digital consents, and other patient-provided information before encounter activation.
    
- Invoking the OPD Management Service to activate the outpatient encounter and the Queue Management System to assign the patient to the appropriate queue.
    
- Maintaining comprehensive audit trails, usability metrics, and digital adoption analytics.
    

By implementing Self Check-in as a reusable enterprise self-service capability, the healthcare ERP reduces front-desk congestion, improves patient convenience, supports contactless operations, and provides a consistent digital experience across all outpatient facilities and care channels.