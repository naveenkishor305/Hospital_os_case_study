# 1. Workflow Overview

## Purpose

The Doctor Availability Management workflow enables hospitals to define, manage, publish, and maintain healthcare provider schedules across departments, locations, consultation modes, and service lines. It ensures that accurate and up-to-date availability is exposed to all appointment booking channels while supporting leave management, emergency schedule changes, recurring clinics, and operational optimization.

This workflow acts as the foundation for appointment scheduling by maintaining the availability of healthcare providers in real time.

---

# 2. Business Objectives

- Maintain accurate doctor schedules.
- Prevent appointment conflicts and double bookings.
- Optimize clinician utilization.
- Support multiple practice locations.
- Support multiple consultation modes.
- Manage leave and unplanned absences.
- Improve appointment availability.
- Reduce scheduling errors.
- Enable centralized provider scheduling.
- Improve operational efficiency.

---

# 3. Workflow Trigger

The workflow begins whenever a doctor's availability needs to be created, modified, suspended, or published.

Possible triggers include:

- New doctor joins the hospital.
- Regular clinic schedule creation.
- Weekly roster updates.
- Doctor requests leave.
- Emergency absence.
- Holiday scheduling.
- Branch assignment changes.
- Teleconsultation availability updates.
- Home visit availability updates.
- Administrative schedule optimization.

---

# 4. Actors

## Primary Actors

- Doctor
- Department Coordinator
- Scheduling Administrator

---

## Hospital Actors

- Medical Director
- HR Administrator
- Reception Manager
- Operations Manager

---

## Supporting Systems

- Provider Scheduling System
- Appointment Management System
- Hospital Information System (HIS)
- Human Resource Management System (HRMS)
- Leave Management System
- Telemedicine Platform
- Home Healthcare Management System
- Notification Service
- Analytics Platform

---

## Administrative Actors

- Hospital Administrator
- IT Administrator

---

# 5. Preconditions

- Doctor profile exists.
- Department assignment is active.
- Practice locations are configured.
- Consultation services are defined.
- Hospital operating hours are configured.
- Leave management integration is available.
- Appointment system is operational.

---

# 6. Inputs

## Doctor Information

- Doctor ID
- Name
- Specialty
- Department
- Qualifications

---

## Availability Details

- Branch
- Clinic
- Consultation Mode
- Working Days
- Start Time
- End Time
- Slot Duration
- Buffer Time
- Maximum Patients

---

## Operational Details

- Break Timings
- Holidays
- Leave Requests
- On-call Schedule
- Emergency Availability

---

## Configuration

- Recurring Schedule
- Effective Date
- Expiry Date
- Priority Rules

---

# 7. High-Level Workflow

Create or modify schedule

↓

Validate schedule

↓

Check conflicts

↓

Publish availability

↓

Synchronize appointment channels

↓

Monitor schedule changes

↓

Update availability

↓

Notify stakeholders

↓

Workflow completed

---

# 8. Detailed Process Steps

### Step 1

A scheduling administrator or authorized user creates or updates a doctor's availability.

---

### Step 2

The schedule configuration includes:

- Branch
- Department
- Consultation mode
- Working hours
- Slot duration
- Daily patient capacity
- Break periods

---

### Step 3

The system validates:

- Department assignment
- Working hour policies
- Hospital operating hours
- Existing schedules
- Leave records

---

### Step 4

Conflict detection is performed to identify:

- Overlapping clinic sessions
- Double assignments
- Leave conflicts
- Branch conflicts
- Teleconsultation overlaps
- Home visit overlaps

---

### Step 5

If validation succeeds, the schedule is published.

Availability becomes visible across:

- Website
- Mobile App
- Call Centre
- Reception
- WhatsApp
- Kiosk
- Internal scheduling systems

---

### Step 6

If appointments already exist and availability changes, the system identifies affected bookings and initiates appropriate downstream workflows (such as doctor reassignment, rescheduling, or patient notifications).

---

### Step 7

Real-time availability is synchronized with all integrated systems.

---

### Step 8

Notifications are sent to relevant operational teams if significant schedule changes occur.

Workflow completed.

---

# 9. Decision Points

- Doctor profile active?
- Department assigned?
- Schedule conflicts detected?
- Leave overlaps?
- Branch assignment valid?
- Consultation mode enabled?
- Existing appointments affected?
- Administrative approval required?
- Schedule published successfully?

---

# 10. Business Rules

- A doctor cannot have overlapping schedules.
- Published schedules become available across all booking channels.
- Leave automatically blocks future appointment slots.
- Existing confirmed appointments must not be deleted automatically.
- Schedule changes affecting booked patients require appropriate downstream actions.
- Slot duration, buffers, and patient capacity must follow hospital policies.
- Every schedule modification must be auditable.

---

# 11. Exception Scenarios

- Overlapping schedules.
- Doctor inactive.
- Invalid department assignment.
- Leave conflict.
- Branch unavailable.
- Existing appointments conflict with new schedule.
- System synchronization failure.
- Unauthorized schedule modification.
- Hospital holiday configuration conflict.
- Network interruption during publication.

---

# 12. Outputs

Successful completion generates:

- Published Doctor Schedule
- Updated Availability Calendar
- Schedule Change Record
- Audit Log
- Notification Record
- Availability Synchronization Record

---

# 13. Systems Involved

- Provider Scheduling System
- Appointment Management System
- Hospital Information System (HIS)
- HRMS
- Leave Management System
- Telemedicine Platform
- Home Healthcare Management System
- CRM
- Notification Service
- Analytics Platform
- Audit Service

---

# 14. Documents Generated

- Doctor Schedule
- Availability Calendar
- Schedule Change Record
- Leave Adjustment Record (if applicable)
- Audit Record

---

# 15. Notifications

### Doctor

- Schedule Published
- Schedule Updated
- Leave Approved/Rejected
- Schedule Conflict Alert

### Hospital

- Reception Dashboard Update
- Call Centre Update
- Department Coordinator Notification
- Operations Team Notification

### Patients (If Applicable)

- Appointment Impact Notification
- Reschedule Recommendation
- Doctor Change Notification

---

# 16. KPIs

- Schedule Utilization Rate
- Appointment Slot Utilization
- Schedule Conflict Rate
- Doctor Availability Percentage
- Average Schedule Update Time
- Schedule Accuracy
- Unplanned Absence Rate
- Appointment Disruption Rate
- Average Daily Consultation Capacity
- Patient Waiting Time

---

# 17. Pain Points (Current State)

- Manual schedule creation using spreadsheets.
- Delayed communication of schedule changes.
- Overlapping clinic assignments.
- Inaccurate availability across booking channels.
- Last-minute leave causing appointment disruptions.
- Poor visibility into clinician workloads.
- Manual coordination across departments and branches.

---

# 18. UX Opportunities

- Drag-and-drop calendar for schedule management.
- Color-coded view for clinics, teleconsultations, home visits, leave, and on-call duties.
- Real-time conflict detection with inline warnings.
- Bulk schedule creation using recurring templates.
- Visual workload indicators showing capacity and utilization.
- One-click publishing of approved schedules to all booking channels.
- Department-wide calendar for comparing provider availability.
- Intelligent alerts when schedule changes affect booked patients.
- Mobile-friendly interface for doctors to view (and, where permitted, request changes to) their schedules.
- Filters by branch, department, specialty, consultation mode, and provider.

---

# 19. Future Automation Opportunities

- AI-generated schedules optimized for demand, clinician preferences, and hospital capacity.
- Predictive staffing based on historical appointment volumes and seasonal trends.
- Automatic schedule adjustments following approved leave requests.
- Intelligent balancing of patient load across providers with similar specialties.
- AI recommendations for extending clinic hours during periods of high demand.
- Automated detection of underutilized or overbooked schedules.
- Dynamic publication of additional appointment slots during cancellations or no-shows.
- Workforce analytics to optimize provider allocation across branches and specialties.
- Integration with biometric attendance systems to automatically update clinician availability.