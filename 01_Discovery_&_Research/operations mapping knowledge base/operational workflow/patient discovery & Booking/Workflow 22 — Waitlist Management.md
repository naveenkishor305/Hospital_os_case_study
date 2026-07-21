This is the final major operational workflow in the appointment scheduling lifecycle.

Unlike normal appointment booking, **Waitlist Management** is **capacity optimization**. It ensures that cancelled appointments, newly created slots, released emergency capacity, or schedule changes are immediately offered to eligible patients instead of remaining unused.

It is tightly connected with many workflows you've already documented:

- Appointment Cancellation
- Appointment Rescheduling
- Doctor Change
- Department Change
- Slot Creation
- Slot Blocking
- Emergency Slot Allocation
- Leave Synchronization

Because of these dependencies, Waitlist Management should be implemented as a **centralized Waitlist Service** that continuously listens for slot availability events.

---

# Workflow 22 — Waitlist Management

---

# 1. Workflow Overview

## Purpose

The Waitlist Management workflow enables hospitals to maintain, prioritize, and automatically manage patients who are waiting for earlier appointment availability. It optimizes appointment utilization by filling newly available slots created through cancellations, rescheduling, schedule changes, or additional capacity while ensuring fair, policy-driven, and clinically appropriate allocation.

The workflow improves patient access to care, reduces idle appointment capacity, and minimizes revenue loss caused by unused appointment slots.

---

# 2. Business Objectives

- Maximize appointment slot utilization.
- Reduce unused appointment capacity.
- Improve patient access to earlier appointments.
- Reduce appointment waiting times.
- Support priority-based scheduling.
- Improve continuity of care.
- Automate waitlist processing.
- Reduce manual administrative effort.
- Improve patient satisfaction.
- Optimize provider utilization.

---

# 3. Workflow Trigger

The workflow begins whenever a patient becomes eligible for the waitlist or when appointment capacity becomes available.

Possible triggers include:

- Patient requests an earlier appointment.
- Appointment cancellation.
- Appointment rescheduling.
- Doctor schedule expansion.
- New clinic session added.
- Additional appointment slots generated.
- Blocked slots released.
- Leave cancellation restores provider availability.
- Emergency reserve slots released.
- Administrative capacity adjustments.

---

# 4. Actors

## Primary Actors

- Patient
- Authorized Caregiver

---

## Hospital Actors

- Receptionist
- Scheduling Administrator
- Department Coordinator
- Call Centre Executive
- Treating Doctor (where approval is required)

---

## Supporting Systems

- Waitlist Management Service
- Appointment Management System
- Slot Management Service
- Provider Scheduling System
- Hospital Information System (HIS)
- CRM
- Notification Service
- Analytics Platform

---

## Administrative Actors

- Hospital Administrator
- IT Administrator

---

# 5. Preconditions

- Waitlist functionality is enabled.
- Appointment scheduling is operational.
- Eligible appointment slots exist or may become available.
- Waitlist prioritization rules are configured.
- Notification services are operational.

---

# 6. Inputs

## Patient Information

- UHID
- Patient Name
- Contact Information
- Age
- Preferred Language

---

## Existing Appointment

- Appointment ID
- Current Appointment Date
- Doctor
- Department
- Consultation Type

---

## Waitlist Preferences

- Earliest Acceptable Date
- Preferred Time
- Preferred Doctor
- Preferred Department
- Preferred Branch
- Consultation Mode

---

## Priority Information

- Clinical Priority
- Referral Status
- Insurance Constraints
- Corporate Eligibility
- Waitlist Priority Level

---

# 7. High-Level Workflow

Patient joins waitlist

↓

Store waitlist preferences

↓

Monitor slot availability

↓

Identify eligible patients

↓

Rank candidates

↓

Offer available slot

↓

Patient accepts or declines

↓

Update appointment

↓

Notify stakeholders

↓

Workflow completed

---

# 8. Detailed Process Steps

### Step 1

A patient requests to join the waitlist through:

- Mobile App
- Patient Portal
- Reception
- Call Centre
- WhatsApp
- Internal Scheduling Dashboard

---

### Step 2

The system captures:

- Appointment details
- Preferred date range
- Doctor preference
- Department preference
- Branch preference
- Consultation mode
- Availability constraints

---

### Step 3

The patient is added to the waitlist.

Priority is calculated according to hospital policies.

Possible factors include:

- Clinical urgency
- Waiting duration
- Referral priority
- Care pathway
- VIP policies
- Government regulations

---

### Step 4

The Waitlist Management Service continuously monitors appointment inventory.

Events include:

- Cancellation
- Rescheduling
- New slot creation
- Released blocked slot
- Schedule extension
- Released emergency slot

---

### Step 5

When an eligible slot becomes available, the system identifies matching patients based on:

- Specialty
- Doctor
- Department
- Consultation mode
- Branch
- Patient preferences
- Clinical eligibility

---

### Step 6

Matching patients are ranked according to configured prioritization rules.

---

### Step 7

The highest-priority patient receives an appointment offer.

The offer may include an acceptance deadline.

---

### Step 8

If the patient:

**Accepts**

- Existing appointment is updated.
- Waitlist entry is removed.
- Notifications are sent.

**Declines**

- Patient remains on the waitlist or is removed according to hospital policy.
- The offer moves to the next eligible patient.

---

### Step 9

All systems synchronize updated appointment information.

Workflow completed.

---

# 9. Decision Points

- Patient eligible for waitlist?
- Matching slot available?
- Clinical eligibility confirmed?
- Highest-priority patient identified?
- Offer accepted within deadline?
- Existing appointment transferable?
- Insurance or corporate approval required?
- Waitlist entry expired?
- Manual approval required?

---

# 10. Business Rules

- Waitlist entries must be associated with an existing appointment or an approved waiting request.
- Waitlist prioritization must follow configurable hospital policies and applicable regulations.
- Clinical urgency should take precedence over chronological order where required.
- Appointment offers may expire after a configurable time limit.
- Patients declining an offer may remain on or be removed from the waitlist based on policy.
- Once an appointment is reassigned through the waitlist, the previous appointment must be released automatically.
- All waitlist actions must be fully auditable.

---

# 11. Exception Scenarios

- No eligible patients found.
- Patient unreachable.
- Offer expires.
- Slot booked by another workflow.
- Insurance approval pending.
- Doctor unavailable before confirmation.
- System synchronization failure.
- Duplicate waitlist entry.
- Patient no longer eligible.
- Network interruption during offer processing.

---

# 12. Outputs

Successful completion generates:

- Waitlist Entry Record
- Appointment Offer Record
- Updated Appointment
- Released Appointment Slot
- Notification Record
- Audit Log

---

# 13. Systems Involved

- Waitlist Management Service
- Appointment Management System
- Slot Management Service
- Provider Scheduling System
- Hospital Information System (HIS)
- CRM
- Notification Service
- Analytics Platform
- Audit Service

---

# 14. Documents Generated

- Waitlist Registration Record
- Appointment Offer Record
- Updated Appointment Confirmation
- Waitlist Activity Log
- Audit Record

---

# 15. Notifications

### Patient

- Waitlist Registration Confirmation
- Earlier Appointment Offer
- Offer Expiration Reminder
- Appointment Confirmation
- Waitlist Status Update
- Waitlist Removal Notification

### Hospital

- Reception Dashboard Update
- Scheduling Team Notification
- Department Coordinator Alert
- Call Centre Update

---

# 16. KPIs

- Waitlist Conversion Rate
- Average Waitlist Duration
- Average Time to Fill Vacant Slots
- Slot Utilization Rate
- Appointment Offer Acceptance Rate
- Offer Expiration Rate
- Patient Waiting Time Reduction
- No-show Reduction
- Provider Utilization Rate
- Patient Satisfaction (CSAT)

---

# 17. Pain Points (Current State)

- Vacant appointment slots remain unused after cancellations.
- Manual phone calls to patients are time-consuming.
- Lack of transparent prioritization creates perceived unfairness.
- Patients are unaware of earlier appointment opportunities.
- Scheduling staff struggle to identify the best replacement patient quickly.
- Last-minute slot changes result in operational inefficiencies.
- Different booking channels maintain inconsistent waitlists.

---

# 18. UX Opportunities

- Self-service waitlist enrollment during booking or rescheduling.
- Transparent display of waitlist status and estimated likelihood of receiving an earlier appointment.
- Preference management for doctor, department, branch, consultation mode, and acceptable time windows.
- One-tap acceptance or decline of appointment offers from mobile notifications or SMS links.
- Countdown timer indicating offer expiration.
- Administrative dashboard showing live waitlist demand by specialty, provider, and branch.
- Intelligent recommendations explaining why a patient was selected for an available slot.
- Bulk waitlist management tools for scheduling teams during high-volume cancellations.
- Visual analytics highlighting waitlist size, average wait times, and appointment utilization.

---

# 19. Future Automation Opportunities

- AI-powered prioritization balancing clinical urgency, continuity of care, waiting time, and operational efficiency.
- Predictive identification of appointments likely to be cancelled, enabling proactive waitlist preparation.
- Automatic release of appointment offers through multiple communication channels with configurable escalation rules.
- Machine learning models to optimize offer timing and improve acceptance rates.
- Dynamic reprioritization based on changes in patient condition or care plans.
- Intelligent matching across multiple branches, providers, and consultation modes while respecting patient preferences.
- Integration with remote monitoring systems to accelerate appointments for patients showing clinical deterioration.
- Population-level analytics to optimize provider capacity and reduce specialty-specific wait times.
- Automated multilingual communication workflows to improve patient engagement.