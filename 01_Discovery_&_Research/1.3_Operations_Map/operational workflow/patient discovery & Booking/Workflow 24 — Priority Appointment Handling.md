# 1. Workflow Overview

## Purpose

The Priority Appointment Handling workflow enables hospitals to identify, prioritize, schedule, and manage appointments for patients who qualify for preferential access based on clinical urgency, regulatory requirements, organizational policies, contractual obligations, or special care programs.

The workflow ensures that eligible patients receive timely access to healthcare services while maintaining fairness, transparency, and efficient utilization of appointment capacity.

---

# 2. Business Objectives

- Ensure timely care for high-priority patients.
- Support clinical prioritization.
- Comply with regulatory and organizational policies.
- Improve access for vulnerable patient groups.
- Reduce delays in critical care pathways.
- Balance priority access with routine scheduling.
- Improve patient satisfaction.
- Optimize appointment utilization.
- Maintain transparent prioritization.
- Improve continuity of care.

---

# 3. Workflow Trigger

The workflow begins whenever a patient qualifies for priority scheduling or when an appointment request is evaluated for priority status.

Possible triggers include:

- Cancer care pathway.
- Organ transplant program.
- Pregnancy care.
- Pediatric priority.
- Geriatric priority.
- Disability accommodations.
- Government healthcare scheme.
- Corporate SLA requirements.
- Specialist referral.
- Chronic disease management.
- Clinician escalation.
- Administrative priority approval.

---

# 4. Actors

## Primary Actors

- Patient
- Authorized Caregiver

---

## Clinical Actors

- Treating Doctor
- Specialist
- Care Coordinator
- Triage Nurse

---

## Hospital Actors

- Receptionist
- Scheduling Administrator
- Department Coordinator
- Call Centre Executive
- Operations Manager

---

## Supporting Systems

- Priority Scheduling Service
- Appointment Management System
- Waitlist Management Service
- Slot Management Service
- Provider Scheduling System
- Hospital Information System (HIS)
- Electronic Medical Record (EMR/EHR)
- CRM
- Notification Service
- Analytics Platform

---

## Administrative Actors

- Hospital Administrator
- Medical Director
- IT Administrator

---

# 5. Preconditions

- Patient record exists.
- Priority policies are configured.
- Priority eligibility criteria are defined.
- Appointment scheduling is operational.
- Required approvals are available (where applicable).
- Notification services are operational.

---

# 6. Inputs

## Patient Information

- UHID
- Patient Name
- Date of Birth
- Contact Information

---

## Clinical Information

- Diagnosis
- Clinical Priority
- Referral Details
- Care Pathway
- Risk Classification

---

## Priority Information

- Priority Category
- Priority Level
- Priority Reason
- Validity Period
- Supporting Documentation

---

## Scheduling Information

- Preferred Department
- Preferred Doctor
- Preferred Branch
- Consultation Mode
- Required Appointment Window

---

# 7. High-Level Workflow

Appointment request received

↓

Evaluate priority eligibility

↓

Assign priority level

↓

Search appointment inventory

↓

Allocate priority appointment

↓

Update scheduling systems

↓

Notify stakeholders

↓

Monitor compliance

↓

Workflow completed

---

# 8. Detailed Process Steps

### Step 1

A patient requests an appointment or is identified as eligible for priority scheduling.

The request may originate from:

- Mobile App
- Website
- Reception
- Call Centre
- Referral System
- EMR
- Care Coordinator

---

### Step 2

The Priority Scheduling Service evaluates eligibility using:

- Clinical diagnosis
- Referral information
- Care program enrollment
- Government scheme eligibility
- Corporate agreements
- Hospital policies

---

### Step 3

The patient is assigned a priority classification.

Examples include:

- Critical Priority
- High Priority
- Standard Priority
- Low Priority

Hospital-specific categories may also apply.

---

### Step 4

The system searches appointment inventory.

Eligible appointment sources include:

- Reserved priority slots
- Available routine slots
- Released emergency capacity (where policy permits)
- Newly generated slots
- Waitlist opportunities

---

### Step 5

If immediate capacity is unavailable, the system determines whether to:

- Offer the next available priority slot.
- Place the patient on a priority waitlist.
- Escalate for manual scheduling.
- Expand provider capacity according to policy.

---

### Step 6

The appointment is allocated.

Priority metadata is associated with the appointment for downstream operational handling.

---

### Step 7

Scheduling, waitlists, provider calendars, and operational dashboards are synchronized.

---

### Step 8

Notifications are sent to patients, providers, and scheduling teams.

Workflow completed.

---

# 9. Decision Points

- Patient eligible for priority scheduling?
- Clinical documentation complete?
- Priority category assigned?
- Reserved priority slot available?
- Manual approval required?
- Priority waitlist required?
- Capacity expansion permitted?
- SLA target achievable?
- Appointment confirmed?

---

# 10. Business Rules

- Priority eligibility must follow configurable clinical, regulatory, and organizational policies.
- Clinical priority should take precedence over administrative or commercial priorities unless regulations specify otherwise.
- Priority scheduling must not compromise emergency care capacity.
- Reserved priority slots should be protected until configurable release conditions are met.
- Every priority assignment must include a documented reason and, where applicable, supporting evidence.
- Appointments allocated through priority handling must retain their priority status throughout the scheduling lifecycle.
- All priority decisions must be fully auditable.

---

# 11. Exception Scenarios

- Patient not eligible for priority scheduling.
- Required documentation missing.
- No priority slots available.
- Conflicting priority requests.
- Manual approval denied.
- Provider unavailable.
- Scheduling policy conflict.
- System synchronization failure.
- Patient declines offered appointment.
- Network interruption during processing.

---

# 12. Outputs

Successful completion generates:

- Priority Appointment Record
- Priority Classification Record
- Updated Appointment Schedule
- Priority Waitlist Entry (if applicable)
- Notification Record
- Audit Log

---

# 13. Systems Involved

- Priority Scheduling Service
- Appointment Management System
- Waitlist Management Service
- Slot Management Service
- Provider Scheduling System
- Hospital Information System (HIS)
- EMR/EHR
- CRM
- Notification Service
- Analytics Platform
- Audit Service

---

# 14. Documents Generated

- Priority Appointment Confirmation
- Priority Eligibility Record
- Priority Approval Record (if applicable)
- Waitlist Record (if applicable)
- Audit Record

---

# 15. Notifications

### Patient

- Priority Appointment Confirmation
- Priority Eligibility Confirmation
- Appointment Reminder
- Priority Waitlist Status (if applicable)
- Appointment Change Notification

### Hospital

- Provider Notification
- Scheduling Team Alert
- Department Coordinator Notification
- Operations Dashboard Update

### External Parties (If Applicable)

- Referring Physician
- Care Coordinator
- Insurance/TPA
- Corporate Health Coordinator
- Government Health Program Administrator

---

# 16. KPIs

- Priority Appointment SLA Compliance
- Average Wait Time for Priority Patients
- Priority Slot Utilization Rate
- Priority Waitlist Conversion Rate
- Time from Referral to Appointment
- Clinical Pathway Compliance
- Provider Utilization
- Appointment No-show Rate for Priority Patients
- Patient Satisfaction (CSAT)
- Manual Intervention Rate

---

# 17. Pain Points (Current State)

- Inconsistent application of priority rules across departments.
- Manual verification of eligibility documents.
- Limited visibility into reserved priority capacity.
- High-priority patients competing with routine appointments.
- Difficulty monitoring compliance with regulatory or contractual SLAs.
- Administrative burden in coordinating expedited appointments.
- Lack of transparency for patients regarding priority status.

---

# 18. UX Opportunities

- Real-time eligibility indicators during appointment booking.
- Configurable priority badges visible across scheduling dashboards.
- Automated checklist for required documentation before granting priority status.
- Dedicated dashboard showing reserved priority capacity, utilization, and SLA compliance.
- Explainable priority decisions so staff understand why a patient received expedited scheduling.
- Self-service portal allowing patients to view their priority status and required documentation.
- Color-coded calendars highlighting priority appointments alongside routine and emergency bookings.
- Intelligent alerts when SLA deadlines are approaching or priority capacity is exhausted.
- Operational analytics showing demand by priority category, specialty, and branch.

---

# 19. Future Automation Opportunities

- AI-assisted priority scoring using diagnosis, clinical history, laboratory results, referral urgency, and evidence-based guidelines.
- Automatic enrollment into priority care pathways based on EMR data.
- Predictive identification of patients at risk of delayed treatment who should receive priority scheduling.
- Dynamic adjustment of reserved priority capacity according to seasonal demand and historical utilization.
- Intelligent balancing of priority and routine appointments to maximize access while meeting service-level commitments.
- Automated verification of eligibility using integrated government, insurance, or corporate program data.
- Population health analytics to monitor access equity and optimize priority scheduling policies.
- Continuous monitoring of regulatory and contractual SLA performance with proactive escalation for potential breaches.