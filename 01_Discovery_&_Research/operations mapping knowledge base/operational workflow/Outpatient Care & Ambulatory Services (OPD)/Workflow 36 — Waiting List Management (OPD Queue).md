# 1. Workflow Overview

## Purpose

The Waiting List Management (OPD Queue) workflow manages patients who are actively waiting for outpatient services after check-in. It continuously monitors queue progression, patient status, provider availability, clinic delays, and operational priorities to ensure fair, efficient, and clinically appropriate movement of patients through the outpatient care process.

---

# 2. Business Objectives

- Manage active outpatient waiting queues.
    
- Improve patient flow.
    
- Reduce waiting times.
    
- Improve clinic efficiency.
    
- Optimize provider utilization.
    
- Support priority-based patient progression.
    
- Improve operational visibility.
    
- Reduce queue abandonment.
    
- Improve patient satisfaction.
    
- Enable real-time queue management.
    

---

# 3. Workflow Trigger

The workflow begins when a patient is placed into an active outpatient queue.

Possible triggers include:

- Queue assignment.
    
- Queue reassignment.
    
- Patient check-in.
    
- Nursing assessment completion.
    
- Provider becomes available.
    
- Consultation completed.
    
- Queue status update.
    
- Operational delay.
    
- Clinic reopening.
    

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
    
- Clinic Administrator
    

---

## Clinical Actors

- Nurse
    
- Physician
    
- Department Coordinator
    
- Care Coordinator
    

---

## Supporting Systems

- Queue Management Service
    
- OPD Management Service
    
- Provider Scheduling Service
    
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
    
- Patient is assigned to an active queue.
    
- Clinic session is operational.
    
- Queue management rules are configured.
    
- Queue monitoring services are active.
    

---

# 6. Inputs

## Patient Information

- UHID / MRN
    
- Patient Name
    
- Priority Category
    
- Visit Type
    

---

## Queue Information

- Queue ID
    
- Queue Position
    
- Waiting Time
    
- Queue Status
    
- Queue Type
    

---

## Provider Information

- Assigned Physician
    
- Clinic
    
- Department
    
- Consultation Status
    

---

## Operational Information

- Clinic Capacity
    
- Current Queue Length
    
- Estimated Consultation Time
    
- Operational Delays
    
- Priority Rules
    

---

# 7. High-Level Workflow

Patient enters queue

↓

Monitor waiting queue

↓

Track queue progression

↓

Evaluate operational changes

↓

Adjust queue order if required

↓

Notify patient and staff

↓

Call next patient

↓

Remove patient from waiting list

↓

Workflow completed

---

# 8. Detailed Process Steps

### Step 1

The patient enters the outpatient waiting queue after successful queue assignment.

---

### Step 2

The Queue Management Service continuously monitors:

- Queue position
    
- Waiting time
    
- Provider availability
    
- Consultation progress
    
- Operational delays
    
- Patient status
    

---

### Step 3

Queue progression rules are evaluated.

Examples include:

- First Come First Served
    
- Appointment schedule
    
- Clinical priority
    
- Emergency override
    
- VIP policies
    
- Pediatric priority
    
- Senior citizen priority
    
- Disability accommodations
    

---

### Step 4

Operational changes are evaluated.

Examples include:

- Provider delay
    
- Clinic closure
    
- Additional provider available
    
- Consultation completed
    
- Queue reassignment
    
- Patient temporarily unavailable
    

---

### Step 5

If necessary, the waiting list is updated.

Possible updates include:

- Queue position adjustment
    
- Waiting time recalculation
    
- Queue balancing
    
- Temporary hold
    
- Queue reassignment
    

---

### Step 6

Patients receive real-time updates regarding:

- Current queue position
    
- Estimated waiting time
    
- Provider delays
    
- Queue movement
    
- Call status
    

---

### Step 7

When the provider becomes available, the next eligible patient is called for service.

The patient's queue status changes from **Waiting** to **Called**.

---

### Step 8

The patient leaves the waiting list and proceeds to the next stage of care.

Workflow completed.

---

# 9. Decision Points

- Patient currently waiting?
    
- Provider available?
    
- Clinical priority changed?
    
- Queue balancing required?
    
- Patient temporarily unavailable?
    
- Provider delayed?
    
- Queue reassignment required?
    
- Patient called successfully?
    
- Patient responded to the call?
    

---

# 10. Business Rules

- Every checked-in patient awaiting service must remain in an active waiting queue until called, reassigned, cancelled, or the encounter is closed.
    
- Queue progression must follow configurable organizational policies while allowing authorized priority overrides for clinical or operational reasons.
    
- Estimated waiting times should be recalculated whenever significant operational changes occur.
    
- Patients who do not respond within the configured calling policy may be marked as **Skipped**, **Temporarily Unavailable**, or handled according to organizational procedures.
    
- Waiting list updates must be synchronized across all patient-facing and staff-facing systems in real time.
    
- Complete waiting history, including position changes and delays, must be retained for operational reporting and audit purposes.
    
- Any deviation from the standard queue sequence must be recorded with an appropriate reason.
    

---

# 11. Exception Scenarios

- Provider unavailable.
    
- Clinic temporarily closed.
    
- Patient leaves the waiting area.
    
- Patient unavailable when called.
    
- Emergency patient inserted into the queue.
    
- Queue synchronization failure.
    
- Digital display outage.
    
- Notification failure.
    
- Network interruption.
    
- Manual intervention required.
    

---

# 12. Outputs

Successful completion generates:

- Updated Waiting List
    
- Current Queue Position
    
- Estimated Waiting Time
    
- Queue Status Update
    
- Waiting History Record
    
- Queue Audit Log
    

---

# 13. Systems Involved

- Queue Management Service
    
- OPD Management Service
    
- Provider Scheduling Service
    
- EMR/EHR
    
- Notification Service
    
- Digital Display System
    
- Analytics Platform
    
- Audit Service
    

---

# 14. Documents Generated

- Waiting List Record
    
- Queue Activity Log
    
- Waiting History Record
    
- Queue Audit Log
    

---

# 15. Notifications

### Patient

- Queue Position Updated
    
- Estimated Waiting Time Updated
    
- Provider Delay Notification
    
- Your Turn is Approaching
    
- Please Proceed to Consultation Room
    
- Missed Call Notification
    

### Clinical Staff

- Next Patient Ready
    
- Queue Progress Update
    
- Provider Delay Alert
    
- Waiting Queue Status
    

### Administrative Staff

- Queue Congestion Alert
    
- Operational Delay Notification
    
- Waiting Time Dashboard Update
    

---

# 16. KPIs

- Average Waiting Time
    
- Maximum Waiting Time
    
- Queue Throughput
    
- Queue Abandonment Rate
    
- Average Time from Check-in to Consultation
    
- Provider Idle Time
    
- Queue Congestion Index
    
- Percentage of Patients Seen Within SLA
    
- Average Delay per Clinic
    
- Patient Satisfaction with Waiting Experience
    

---

# 17. Pain Points (Current State)

- Patients often have little visibility into how long they will wait or why delays occur.
    
- Queue progression is frequently managed manually, leading to inconsistent prioritization.
    
- Provider delays create cascading congestion across multiple clinics.
    
- Missed patient calls require repeated manual coordination.
    
- Separate waiting lists for different departments create fragmented patient experiences.
    
- Real-time operational bottlenecks are difficult to identify without centralized monitoring.
    
- Staff spend considerable time answering questions about queue status instead of focusing on patient care.
    

---

# 18. UX Opportunities

- Live queue tracker displaying current position, estimated waiting time, and clinic status across mobile apps, kiosks, and waiting-room displays.
    
- Transparent explanations when queue order changes due to emergencies or authorized clinical priorities.
    
- Automatic notifications as patients approach the front of the queue, reducing unnecessary crowding in waiting areas.
    
- Interactive waiting-room dashboards showing provider progress and expected consultation timelines.
    
- Patient status controls allowing authorized staff to temporarily hold, skip, or recall patients without losing historical context.
    
- Accessibility features including multilingual displays, voice announcements, vibration alerts, and large-text interfaces.
    
- Operational dashboards with real-time heatmaps highlighting queue congestion, provider delays, and waiting-time trends.
    
- Self-service options enabling patients to report temporary absence or request assistance while retaining queue context.
    

---

# 19. Future Automation Opportunities

- AI-powered waiting-time prediction based on consultation duration, provider behavior, historical trends, and real-time clinic activity.
    
- Dynamic queue optimization that continuously adjusts patient sequencing to minimize delays while respecting organizational policies.
    
- Automatic patient recall after temporary absence according to configurable business rules.
    
- Smart waiting-room management that distributes patients across available seating or clinics based on occupancy.
    
- Integration with indoor location services to identify patients approaching consultation rooms before they are called.
    
- Predictive identification of clinics likely to exceed waiting-time SLAs with proactive operational recommendations.
    
- Enterprise-wide monitoring of outpatient waiting performance across multiple facilities.
    
- Machine learning models identifying recurring bottlenecks and recommending staffing or scheduling improvements.
    

---

# Enterprise Design Note

**Waiting List Management (OPD Queue) should be implemented as a continuous operational capability within the centralized Queue Management Service rather than as part of OPD Management.** While Queue Assignment determines where a patient waits, Waiting List Management governs the patient's progression through the active operational queue until service begins.

The Queue Management Service should be responsible for:

- Continuously monitoring patient waiting status, queue progression, provider availability, and clinic operations.
    
- Applying configurable progression policies, priority rules, temporary hold logic, skipped-patient handling, and queue balancing strategies.
    
- Managing queue state transitions such as **Waiting → Approaching → Called → In Service → Completed**, while supporting exception states like **Skipped**, **On Hold**, or **Recalled**.
    
- Synchronizing waiting-list updates across OPD Management, Provider Scheduling, EMR/EHR, Digital Display Systems, Notification Services, and patient-facing applications.
    
- Providing real-time operational dashboards, waiting-time analytics, congestion monitoring, and complete audit trails for every waiting-list event.
    
- Supporting automated and manual interventions to maintain efficient patient flow while preserving fairness, transparency, and continuity of care.
    

By implementing Waiting List Management as a dedicated enterprise capability within the Queue Management Service, the healthcare ERP transforms the outpatient waiting experience from a static queue into an intelligent, real-time patient flow system that improves operational efficiency, enhances patient communication, reduces perceived waiting times, and provides hospital leadership with actionable operational insights.