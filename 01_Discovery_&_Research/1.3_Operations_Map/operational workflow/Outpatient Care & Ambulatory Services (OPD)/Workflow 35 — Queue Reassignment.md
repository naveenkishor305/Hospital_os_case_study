# 1. Workflow Overview

## Purpose

The Queue Reassignment workflow transfers a patient from one operational queue to another during an active outpatient encounter. It ensures that patient movement resulting from operational, clinical, or administrative changes is performed in a controlled, auditable, and synchronized manner while minimizing disruption to patient care and clinic operations.

---

# 2. Business Objectives

- Support dynamic patient routing.
    
- Minimize delays caused by operational disruptions.
    
- Balance provider workload.
    
- Maintain continuity of care.
    
- Improve clinic efficiency.
    
- Reduce manual coordination.
    
- Ensure accurate queue tracking.
    
- Synchronize operational systems.
    
- Preserve complete audit history.
    
- Improve patient experience.
    

---

# 3. Workflow Trigger

The workflow begins whenever a patient must be transferred from one active queue to another.

Possible triggers include:

- Provider unavailable.
    
- Physician delay.
    
- Clinic closure.
    
- Room reassignment.
    
- Internal referral.
    
- Change of specialty.
    
- Equipment failure.
    
- Queue balancing.
    
- Patient request.
    
- Clinical escalation.
    
- Administrative override.
    

---

# 4. Actors

## Primary Actors

- Patient
    
- Authorized Caregiver
    

---

## Hospital Actors

- Receptionist
    
- OPD Coordinator
    
- Queue Manager
    
- Registration Officer
    
- Clinic Administrator
    

---

## Clinical Actors

- Physician
    
- Nurse
    
- Department Coordinator
    
- Care Coordinator
    

---

## Supporting Systems

- Queue Management Service
    
- OPD Management Service
    
- Provider Scheduling Service
    
- Appointment Management System
    
- EMR/EHR
    
- Notification Service
    
- Digital Display System
    
- Analytics Platform
    

---

## Administrative Actors

- Operations Manager
    
- Hospital Administrator
    
- IT Administrator
    

---

# 5. Preconditions

- Active outpatient encounter exists.
    
- Patient is currently assigned to a queue.
    
- Target queue is available.
    
- Queue reassignment permissions are configured.
    
- Provider schedules are synchronized.
    
- Queue routing rules are available.
    

---

# 6. Inputs

## Patient Information

- UHID / MRN
    
- Patient Name
    
- Current Queue
    
- Visit Type
    
- Priority Category
    

---

## Queue Information

- Current Queue ID
    
- Target Queue ID
    
- Queue Position
    
- Queue Capacity
    
- Queue Type
    

---

## Provider Information

- Current Provider
    
- Target Provider
    
- Clinic
    
- Department
    
- Room
    

---

## Operational Information

- Reassignment Reason
    
- Clinic Status
    
- Resource Availability
    
- Authorization Information
    

---

# 7. High-Level Workflow

Reassignment request received

↓

Validate reassignment request

↓

Verify target queue availability

↓

Evaluate routing rules

↓

Approve reassignment

↓

Transfer patient to target queue

↓

Update queue position

↓

Synchronize connected systems

↓

Notify stakeholders

↓

Workflow completed

---

# 8. Detailed Process Steps

### Step 1

A reassignment request is initiated through:

- Reception
    
- Clinic coordinator
    
- Physician
    
- Nurse
    
- Automated operational rules
    
- Authorized administrator
    

---

### Step 2

The Queue Management Service validates the reassignment request.

Validation includes:

- Active encounter
    
- Current queue membership
    
- User authorization
    
- Reassignment reason
    
- Organizational policies
    

---

### Step 3

The system evaluates the target queue.

Checks include:

- Queue availability
    
- Provider availability
    
- Clinic session
    
- Capacity limits
    
- Service compatibility
    

---

### Step 4

Operational routing and prioritization rules are applied.

Examples include:

- Clinical priority
    
- Existing appointment
    
- Referral destination
    
- Provider specialization
    
- Queue balancing policies
    
- Emergency overrides
    

---

### Step 5

Upon successful validation, the patient is removed from the current queue and assigned to the target queue.

The system updates:

- Queue identifier
    
- Queue position
    
- Assigned provider
    
- Assigned clinic
    
- Service location
    

Historical queue information is retained for audit purposes.

---

### Step 6

All connected operational systems are synchronized.

Updates are propagated to:

- Digital display boards
    
- Nurse dashboards
    
- Physician dashboards
    
- Mobile application
    
- Reception dashboard
    
- EMR/EHR
    

---

### Step 7

Notifications are sent to the patient and relevant operational teams with updated queue information and instructions.

---

### Step 8

The reassignment event is recorded in operational logs and audit trails.

Workflow completed.

---

# 9. Decision Points

- Active encounter available?
    
- Patient currently assigned to a queue?
    
- Reassignment authorized?
    
- Target queue available?
    
- Provider available?
    
- Capacity sufficient?
    
- Clinical routing rules satisfied?
    
- Reassignment successful?
    
- Notifications delivered?
    

---

# 10. Business Rules

- Queue reassignment may only occur for active encounters.
    
- Every reassignment must include a documented reason.
    
- Patients shall be reassigned only to queues capable of delivering the required service.
    
- Queue positions in the target queue must be determined using configurable organizational routing and prioritization policies.
    
- Historical queue assignments must be preserved and must not be overwritten.
    
- Reassignment activities must be synchronized across all operational systems in real time.
    
- All reassignment actions must be fully auditable and traceable.
    

---

# 11. Exception Scenarios

- Target queue unavailable.
    
- Clinic session closed.
    
- Provider unavailable.
    
- Queue capacity exceeded.
    
- Invalid reassignment request.
    
- Unauthorized reassignment attempt.
    
- Queue synchronization failure.
    
- Notification delivery failure.
    
- Network interruption.
    
- Manual intervention required.
    

---

# 12. Outputs

Successful completion generates:

- Queue Reassignment Record
    
- Updated Queue Assignment
    
- New Queue Position
    
- Operational Routing Update
    
- Queue History Record
    
- Audit Log
    

---

# 13. Systems Involved

- Queue Management Service
    
- OPD Management Service
    
- Provider Scheduling Service
    
- Appointment Management System
    
- EMR/EHR
    
- Notification Service
    
- Digital Display System
    
- Analytics Platform
    
- Audit Service
    

---

# 14. Documents Generated

- Queue Reassignment Record
    
- Queue History Log
    
- Queue Audit Record
    

---

# 15. Notifications

### Patient

- Queue Reassigned
    
- Updated Queue Number (if applicable)
    
- New Waiting Area
    
- Assigned Provider Update
    
- Revised Estimated Waiting Time
    

### Clinical Staff

- Patient Reassigned
    
- Provider Queue Updated
    
- Nurse Queue Updated
    
- Clinic Dashboard Updated
    

### Administrative Staff

- Queue Reassignment Notification
    
- Operational Routing Update
    
- Clinic Load Dashboard Update
    

---

# 16. KPIs

- Queue Reassignment Rate
    
- Average Reassignment Time
    
- Queue Balancing Efficiency
    
- Provider Workload Distribution
    
- Reassignment Success Rate
    
- Operational Delay Reduction
    
- Average Waiting Time After Reassignment
    
- Manual Intervention Rate
    
- Notification Delivery Success Rate
    
- Queue SLA Compliance
    

---

# 17. Pain Points (Current State)

- Manual reassignment often causes confusion and inconsistent queue information.
    
- Patients may not be informed promptly about changes to their assigned provider or waiting area.
    
- Historical queue movements are frequently lost, making operational audits difficult.
    
- Provider schedule changes require multiple disconnected system updates.
    
- Queue balancing is reactive rather than proactive, leading to uneven workloads.
    
- Staff must manually coordinate reassignment across reception, nursing, and physician teams.
    
- Frequent reassignment without clear communication negatively impacts patient satisfaction.
    

---

# 18. UX Opportunities

- Drag-and-drop queue reassignment interface for authorized operational staff.
    
- Side-by-side comparison of current and target queues showing workload, estimated wait times, and provider availability.
    
- Clear display of reassignment reasons and required approvals before confirming the transfer.
    
- Automatic recalculation and display of the patient's new estimated waiting time.
    
- Live synchronization of queue changes across mobile apps, digital displays, and staff dashboards.
    
- Visual history of all queue movements during the encounter for operational transparency.
    
- Intelligent warnings when reassignment may violate clinical priority, appointment rules, or service compatibility.
    
- One-click communication tools to notify patients and care teams immediately after reassignment.
    

---

# 19. Future Automation Opportunities

- AI-driven reassignment recommendations that proactively balance provider workloads and reduce patient waiting times.
    
- Automatic reassignment triggered by provider absence, clinic closure, or equipment failures based on configurable organizational policies.
    
- Predictive congestion detection with real-time queue redistribution before bottlenecks occur.
    
- Enterprise-wide optimization across multiple clinics or facilities to improve resource utilization.
    
- Smart patient routing that considers specialty expertise, language preferences, accessibility requirements, and continuity of care.
    
- Integration with indoor navigation systems to automatically update patient directions after reassignment.
    
- Automated operational alerts identifying repeated reassignment patterns for process improvement.
    
- Enterprise analytics measuring reassignment causes, operational impacts, and workflow optimization opportunities.
    
