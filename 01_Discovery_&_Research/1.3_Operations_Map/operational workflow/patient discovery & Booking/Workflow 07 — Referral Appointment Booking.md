# 1. Workflow Overview

## Purpose

The Referral Appointment Booking workflow enables patients to schedule appointments based on a referral issued by another healthcare provider, department, hospital, clinic, insurance provider, or healthcare program. The workflow validates referral eligibility, verifies supporting documents, coordinates with the receiving department, and ensures continuity of patient care.

This workflow reduces delays in specialist consultations, maintains accurate referral records, and supports integrated healthcare delivery across organizations.

---

# 2. Business Objectives

- Enable seamless referral-based appointment booking.
- Ensure continuity of patient care.
- Validate referral authenticity and eligibility.
- Reduce manual referral processing.
- Improve specialist appointment utilization.
- Support interdepartmental and inter-hospital collaboration.
- Maintain complete referral history.
- Improve patient experience during transitions of care.
- Support insurance and government referral requirements.
- Provide traceability and auditability of referral cases.

---

# 3. Workflow Trigger

The workflow begins when a patient presents or submits a valid referral requesting consultation with a specialist or another healthcare provider.

Possible triggers include:

- Internal specialist referral
- Referral from another hospital
- Referral from a primary care physician
- Referral from a diagnostic center
- Insurance-authorized referral
- Government healthcare referral
- Corporate medical referral
- Telemedicine referral

---

# 4. Actors

## Primary Actor

- Patient

---

## Referring Actors

- Referring Physician
- Referring Hospital
- Referring Clinic
- Primary Care Provider
- Insurance Provider
- Corporate Medical Officer

---

## Receiving Hospital Actors

- Referral Coordinator
- Appointment Desk Executive
- Receptionist
- Specialist Doctor
- Department Coordinator

---

## Supporting Systems

- Referral Management System
- Appointment Management System
- Hospital Information System (HIS)
- Electronic Medical Record (EMR/EHR)
- Customer Relationship Management (CRM)
- Document Management System
- Insurance Verification System
- Notification Service
- Analytics Platform

---

## Administrative Actors

- Hospital Administrator
- IT Administrator

---

# 5. Preconditions

- Referral management system is operational.
- Appointment schedules are available.
- Receiving department accepts referrals.
- Referral documentation is available.
- Insurance verification services are operational (if applicable).
- Patient records are accessible.
- Notification services are functioning.

---

# 6. Inputs

## Patient Information

- UHID (if existing)
- Full Name
- Date of Birth
- Gender
- Mobile Number
- Email Address
- Address

---

## Referral Information

- Referral ID
- Referral Source
- Referring Organization
- Referring Doctor
- Referral Date
- Referral Expiry Date
- Referral Reason
- Priority Level
- Requested Specialty

---

## Clinical Information

- Chief Complaint
- Diagnosis
- Clinical Notes
- Previous Treatment
- Laboratory Reports
- Imaging Reports
- Prescription History

---

## Insurance / Authorization

- Insurance Provider
- Policy Number
- Referral Authorization Number
- Corporate Details (if applicable)

---

# 7. High-Level Workflow

Patient submits referral

↓

Verify patient identity

↓

Validate referral

↓

Review referral details

↓

Determine specialty

↓

Identify suitable specialist

↓

Check doctor availability

↓

Book appointment

↓

Notify specialist

↓

Share appointment confirmation

↓

Workflow completed

---

# 8. Detailed Process Steps

### Step 1

The patient submits a referral through one of the supported channels:

- Reception
- Online portal
- Mobile application
- WhatsApp
- Email
- Call centre

---

### Step 2

The system verifies the patient's identity using:

- UHID
- Mobile Number
- Date of Birth
- Government ID (if applicable)

If the patient does not exist, a new patient profile is created.

---

### Step 3

The referral is validated by checking:

- Referral authenticity
- Referring organization
- Referring physician
- Expiry date
- Specialty requested
- Authorization status (if applicable)

---

### Step 4

The receiving department reviews the referral.

The system determines:

- Appropriate specialty
- Required specialist
- Consultation priority
- Supporting documentation requirements

---

### Step 5

Available specialists and appointment slots are retrieved.

If the preferred specialist is unavailable, suitable alternatives may be suggested.

---

### Step 6

The appointment slot is selected and temporarily reserved.

---

### Step 7

Supporting documents are uploaded or linked:

- Referral letter
- Clinical reports
- Diagnostic reports
- Imaging studies
- Insurance authorization

---

### Step 8

Insurance eligibility or corporate authorization is verified if required.

---

### Step 9

The appointment is confirmed.

The system generates:

- Appointment ID
- Referral Record
- Queue Entry
- Confirmation Number

---

### Step 10

Notifications are sent to:

- Patient
- Specialist
- Referring Provider (if applicable)
- Department Coordinator

Workflow completed.

---

# 9. Decision Points

- Existing patient or new patient?
- Referral valid?
- Referral expired?
- Correct specialty identified?
- Supporting documents complete?
- Insurance authorization required?
- Insurance approved?
- Preferred specialist available?
- Alternative specialist accepted?
- Urgent referral requiring priority scheduling?

---

# 10. Business Rules

- Every referral must be uniquely identifiable.
- Expired referrals cannot be used unless overridden by authorized personnel.
- Some specialties require mandatory referrals.
- Referral documents must be stored with the patient record.
- Referral priority influences appointment scheduling.
- Insurance-authorized referrals must be verified before confirmation.
- Referral history must remain linked to the patient's medical record.

---

# 11. Exception Scenarios

- Invalid referral.
- Expired referral.
- Missing supporting documents.
- Incorrect specialty selected.
- Referring provider not recognized.
- Insurance authorization denied.
- Specialist unavailable.
- Duplicate referral.
- Patient record not found.
- Referral upload failure.
- System integration failure.

---

# 12. Outputs

Successful completion generates:

- Appointment Record
- Referral Record
- Updated Patient Record
- Queue Entry
- Notification Record
- Audit Log
- Insurance Verification Record (if applicable)

---

# 13. Systems Involved

- Referral Management System
- Appointment Management System
- Hospital Information System (HIS)
- EMR/EHR
- CRM
- Document Management System
- Insurance Verification System
- Notification Service
- Analytics Platform
- Audit Service

---

# 14. Documents Generated

- Referral Record
- Appointment Confirmation
- Referral Acknowledgement
- Consultation Request
- Audit Record

---

# 15. Notifications

### Patient

- Referral Received
- Referral Validation Status
- Appointment Confirmation
- Appointment Reminder
- Reschedule Notification
- Cancellation Notification

### Hospital

- Specialist Notification
- Referral Coordinator Notification
- Department Dashboard Update
- Appointment Dashboard Update

### Referring Provider (Optional)

- Referral Accepted
- Appointment Scheduled
- Consultation Completed (if information sharing agreements permit)

---

# 16. KPIs

- Referral-to-Appointment Time
- Referral Acceptance Rate
- Referral Rejection Rate
- Referral Completion Rate
- Specialist Utilization
- Referral Document Completeness
- Insurance Approval Time
- Patient Satisfaction
- Follow-up Compliance
- Referral Processing Time

---

# 17. Pain Points (Current State)

- Paper-based referral letters.
- Missing or incomplete referral documentation.
- Delays in referral verification.
- Lack of visibility into referral status.
- Manual communication between organizations.
- Repeated data entry across systems.
- Difficulty tracking referral outcomes.

---

# 18. UX Opportunities

- Digital referral submission with document upload.
- QR code or referral ID scanning.
- Automatic referral validation.
- Referral status tracking for patients and providers.
- Unified referral dashboard for coordinators.
- Smart specialty recommendations based on referral content.
- Timeline view showing referral progress.
- Secure messaging between referring and receiving providers.
- Automatic reminders for incomplete referrals.
- Integrated document viewer with annotation support.

---

# 19. Future Automation Opportunities

- AI-assisted extraction of referral information from uploaded documents (OCR + NLP).
- Automatic specialty and doctor recommendation based on referral diagnosis.
- Priority scoring for urgent referrals.
- Real-time interoperability with external hospitals using healthcare standards such as HL7 FHIR.
- Automated insurance pre-authorization checks.
- Referral analytics to identify bottlenecks and optimize specialist capacity.
- AI-powered duplicate referral detection.
- Predictive scheduling to reduce referral waiting times.
- Automated feedback loop to notify referring providers after the consultation (subject to privacy and consent).