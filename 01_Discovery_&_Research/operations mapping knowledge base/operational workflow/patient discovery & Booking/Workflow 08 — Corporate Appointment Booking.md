# 1. Workflow Overview

## Purpose

The Corporate Appointment Booking workflow enables employees of organizations that have contractual agreements with the hospital to schedule healthcare appointments under their corporate healthcare benefits. The workflow verifies employee eligibility, validates corporate coverage, checks authorization requirements, schedules appointments, and links the consultation to the appropriate corporate billing account.

This workflow ensures accurate utilization of corporate healthcare benefits while simplifying appointment scheduling for employees and reducing administrative effort for both the hospital and corporate partners.

---

# 2. Business Objectives

- Support healthcare services under corporate agreements.
- Verify employee eligibility before booking.
- Link appointments to corporate contracts.
- Automate corporate authorization workflows.
- Improve employee healthcare accessibility.
- Reduce manual verification and billing errors.
- Support occupational health programs.
- Maintain complete corporate utilization records.
- Improve employer satisfaction through streamlined services.
- Enable accurate corporate billing and reporting.

---

# 3. Workflow Trigger

The workflow begins when an eligible employee requests an appointment under a corporate healthcare agreement.

Possible triggers include:

- Employee books through corporate portal.
- Employee books via hospital website or mobile app using corporate credentials.
- HR schedules an appointment.
- Occupational health referral.
- Corporate health check campaign.
- Call centre booking for a corporate employee.
- Walk-in employee requesting corporate benefits.

---

# 4. Actors

## Primary Actor

- Employee (Patient)

---

## Corporate Actors

- HR Representative
- Corporate Health Coordinator
- Corporate Administrator
- Occupational Health Officer

---

## Hospital Actors

- Receptionist
- Appointment Desk Executive
- Corporate Relationship Manager
- Billing Executive
- Specialist Doctor

---

## Supporting Systems

- Corporate Management System
- Appointment Management System
- Hospital Information System (HIS)
- CRM
- EMR/EHR
- Billing System
- Contract Management System
- Authorization Engine
- Notification Service
- Analytics Platform

---

## Administrative Actors

- Hospital Administrator
- Finance Department
- IT Administrator

---

# 5. Preconditions

- A valid corporate agreement exists.
- The organization is active in the hospital's corporate registry.
- The employee is eligible under the agreement.
- Doctor schedules are available.
- Billing rules are configured.
- Authorization workflows are operational.
- Notification services are active.

---

# 6. Inputs

## Employee Information

- Employee ID
- Corporate ID
- Employee Name
- UHID (if existing)
- Date of Birth
- Mobile Number
- Email Address

---

## Corporate Information

- Organization Name
- Corporate Contract ID
- Department / Cost Center
- Corporate Package
- Coverage Type
- Authorization Requirements

---

## Appointment Information

- Hospital Branch
- Department
- Specialty
- Preferred Doctor
- Consultation Type
- Visit Type
- Preferred Date
- Preferred Time

---

## Supporting Documents

- Employee ID Card
- Referral Letter (if applicable)
- Corporate Authorization Letter (if required)

---

# 7. High-Level Workflow

Employee requests appointment

↓

Verify employee identity

↓

Validate corporate eligibility

↓

Check corporate agreement

↓

Determine coverage

↓

Verify authorization (if required)

↓

Search available doctors

↓

Select appointment slot

↓

Create appointment

↓

Link appointment to corporate account

↓

Notify employee and hospital

↓

Workflow completed

---

# 8. Detailed Process Steps

### Step 1

The employee initiates an appointment request through an approved channel.

Supported channels include:

- Corporate Portal
- Hospital Website
- Mobile Application
- Call Centre
- Reception
- HR Department

---

### Step 2

The system verifies the employee using:

- Employee ID
- Mobile Number
- Corporate Email
- UHID (if available)

---

### Step 3

The corporate agreement is validated by checking:

- Active contract
- Employee eligibility
- Covered services
- Benefit limits
- Validity period

---

### Step 4

If authorization is required, the system requests approval from:

- Corporate HR
- Corporate Health Coordinator
- Insurance/TPA (if applicable)

---

### Step 5

The employee selects:

- Department
- Specialty
- Preferred Doctor
- Appointment Date and Time

The system retrieves available appointment slots.

---

### Step 6

The appointment slot is reserved.

The system links the appointment to:

- Corporate Contract
- Employee Record
- Cost Center (if applicable)

---

### Step 7

Any required supporting documents are uploaded or verified:

- Employee ID
- Authorization Letter
- Referral Document

---

### Step 8

The appointment is confirmed.

The system generates:

- Appointment ID
- Corporate Visit Record
- Billing Reference
- Queue Entry

---

### Step 9

Notifications are sent to:

- Employee
- HR (if configured)
- Corporate Health Coordinator
- Reception
- Doctor

Workflow completed.

---

# 9. Decision Points

- Employee eligible?
- Corporate agreement active?
- Benefit available?
- Authorization required?
- Authorization approved?
- Preferred doctor available?
- Alternative doctor accepted?
- Referral required?
- Benefit limit exceeded?

---

# 10. Business Rules

- Only active employees covered under a valid corporate agreement may use corporate booking.
- Services must comply with the organization's contract terms.
- Certain specialties may require prior authorization.
- Corporate billing must be linked to the correct contract and cost center.
- Benefit limits must be enforced automatically.
- All corporate visits must be traceable for auditing and invoicing.
- Employee privacy must be maintained when sharing information with employers.

---

# 11. Exception Scenarios

- Employee not found.
- Corporate agreement expired.
- Employee not eligible.
- Authorization denied.
- Benefit exhausted.
- Incorrect corporate ID.
- Missing authorization documents.
- Preferred doctor unavailable.
- Duplicate booking.
- Contract synchronization failure.

---

# 12. Outputs

Successful completion generates:

- Appointment Record
- Corporate Visit Record
- Billing Reference
- Authorization Record (if applicable)
- Queue Entry
- Audit Log
- Notification Record

---

# 13. Systems Involved

- Corporate Management System
- Contract Management System
- Appointment Management System
- Hospital Information System (HIS)
- EMR/EHR
- CRM
- Billing System
- Authorization Engine
- Notification Service
- Analytics Platform
- Audit Service

---

# 14. Documents Generated

- Appointment Confirmation
- Corporate Authorization Record
- Corporate Visit Record
- Billing Reference
- Audit Record

---

# 15. Notifications

### Employee

- Appointment Confirmation
- Authorization Status
- Appointment Reminder
- Reschedule Notification
- Cancellation Notification

### Hospital

- Reception Dashboard Update
- Doctor Notification
- Billing Department Notification
- Corporate Relationship Manager Notification

### Corporate Organization (Configurable)

- Appointment Scheduled
- Authorization Request
- Utilization Update
- Monthly Activity Summary

---

# 16. KPIs

- Corporate Appointment Volume
- Employee Eligibility Verification Time
- Authorization Turnaround Time
- Appointment Conversion Rate
- Corporate Utilization Rate
- Benefit Approval Rate
- Corporate Billing Accuracy
- Employer Satisfaction
- Average Booking Time
- No-show Rate for Corporate Patients

---

# 17. Pain Points (Current State)

- Manual verification of employee eligibility.
- Delays in obtaining corporate authorization.
- Inconsistent contract interpretation.
- Incorrect corporate billing.
- Poor visibility into benefit utilization.
- Multiple emails and phone calls between hospital and HR.
- Difficulty tracking authorization status.

---

# 18. UX Opportunities

- Employee dashboard showing available healthcare benefits.
- Instant eligibility verification during booking.
- Real-time authorization status tracking.
- Digital upload of employee ID and authorization letters.
- One-click booking for recurring occupational health appointments.
- Corporate-specific appointment history.
- HR dashboard for managing employee healthcare requests.
- Notifications for expiring authorizations or benefit limits.
- Self-service rescheduling within corporate policy rules.
- Transparent display of covered and non-covered services.

---

# 19. Future Automation Opportunities

- Automatic eligibility verification using HR or identity systems.
- AI-powered contract interpretation to determine coverage.
- Automated authorization routing and approvals.
- Predictive scheduling for recurring occupational health examinations.
- Automated generation of corporate utilization reports.
- Smart alerts when benefit limits are nearing exhaustion.
- Integration with HRMS platforms to synchronize employee status in real time.
- AI-assisted fraud detection for duplicate or ineligible claims.
- Analytics to optimize appointment allocation for high-volume corporate clients.