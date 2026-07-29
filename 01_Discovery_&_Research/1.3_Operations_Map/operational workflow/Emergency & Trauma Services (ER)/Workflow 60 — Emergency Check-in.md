# 1. Workflow Overview

## Purpose

The Emergency Check-in workflow formally admits a triaged patient into an emergency treatment area, assigns the patient to an appropriate care location and clinical team based on acuity and operational capacity, updates the emergency encounter status, and initiates active emergency treatment. It serves as the operational transition from emergency triage to clinical care while ensuring efficient patient flow, resource utilization, and continuity of care.

---

# 2. Business Objectives

- Transition patients from triage to active treatment.
    
- Allocate treatment spaces according to acuity and availability.
    
- Optimize emergency department patient flow.
    
- Reduce waiting times after triage.
    
- Improve utilization of emergency resources.
    
- Support rapid initiation of treatment.
    
- Enable real-time patient tracking.
    
- Improve multidisciplinary coordination.
    
- Maintain accurate encounter status.
    
- Support emergency performance metrics.
    

---

# 3. Workflow Trigger

The workflow begins when a patient has completed Emergency Triage or has been directed immediately to treatment under emergency protocols.

Possible triggers include:

- Triage completed.
    
- Trauma activation.
    
- Resuscitation activation.
    
- Emergency physician request.
    
- Treatment area becomes available.
    
- Patient upgraded during reassessment.
    

---

# 4. Actors

## Primary Actors

- Triage Nurse
    
- Emergency Nurse
    
- Emergency Department Coordinator
    

---

## Supporting Clinical Actors

- Emergency Physician
    
- Trauma Team
    
- Care Coordinator
    
- Bed Manager
    

---

## Supporting Systems

- Emergency Management Service
    
- Encounter Management Service
    
- Bed Management Service
    
- EMR/EHR
    
- Clinical Documentation Service
    
- Notification Service
    
- Audit Service
    

---

# 5. Preconditions

- Emergency encounter exists.
    
- Patient has been triaged or appropriately exempted due to critical condition.
    
- Treatment area is available or prioritized.
    
- Clinical staff are available to receive the patient.
    

---

# 6. Inputs

## Patient Information

- UHID / MRN or Temporary Identifier
    
- Name (if available)
    
- Age
    
- Gender
    

---

## Triage Information

- Triage Category
    
- Treatment Priority
    
- Assigned Clinical Pathway
    
- Isolation Requirement
    

---

## Operational Information

- Available Treatment Areas
    
- Bed or Bay Availability
    
- Assigned Clinical Team
    
- Resource Availability
    

---

## Encounter Information

- Emergency Encounter ID
    
- Arrival Time
    
- Registration Status
    
- Trauma Activation Status (if applicable)
    

---

# 7. High-Level Workflow

Review triage outcome

↓

Identify appropriate treatment area

↓

Assign treatment location

↓

Assign clinical team

↓

Update encounter status

↓

Notify receiving team

↓

Transfer patient

↓

Confirm patient arrival in treatment area

↓

Begin active emergency care

↓

Workflow completed

---

# 8. Detailed Process Steps

### Step 1

The Emergency Management Service reviews the patient's triage outcome, clinical priority, and any activated emergency pathways.

---

### Step 2

An appropriate treatment location is selected based on clinical needs and operational availability.

Examples include:

- Resuscitation Bay
    
- Trauma Bay
    
- Major Treatment Area
    
- Minor Treatment Area
    
- Fast Track
    
- Pediatric Emergency Area
    
- Psychiatric Assessment Area
    
- Isolation Room
    
- Observation Unit
    

---

### Step 3

The patient is assigned to the selected treatment area, bed, or treatment chair.

The assignment considers:

- Clinical acuity.
    
- Infection control requirements.
    
- Required equipment.
    
- Staff availability.
    
- Specialty requirements.
    

---

### Step 4

The receiving clinical team is assigned.

This may include:

- Emergency Physician.
    
- Emergency Nurse.
    
- Trauma Team.
    
- Specialty Team.
    
- Respiratory Therapist.
    

---

### Step 5

The Emergency Management Service updates the encounter status to indicate that the patient has entered active treatment.

Example encounter statuses:

- Arrived
    
- Registered
    
- Triaged
    
- Waiting for Treatment
    
- Checked-In
    
- Under Treatment
    
- Observation
    
- Admitted
    
- Discharged
    
- Transferred
    
- Closed
    

---

### Step 6

The receiving team is notified and the patient is physically transferred to the assigned treatment location.

The transfer may include a structured clinical handoff using standardized communication methods (e.g., SBAR or equivalent organizational protocols).

---

### Step 7

The receiving clinician confirms patient arrival in the treatment area.

Emergency Nursing Assessment and Emergency Physician Assessment may begin immediately, often in parallel for high-acuity patients.

Workflow completed.

---

# 9. Decision Points

- Has triage been completed?
    
- Does the patient require immediate treatment?
    
- Which treatment area is appropriate?
    
- Is isolation required?
    
- Is a specialized clinical pathway active?
    
- Is a treatment space available?
    
- Has the receiving team accepted the patient?
    
- Has treatment officially begun?
    

---

# 10. Business Rules

- Every patient receiving emergency care shall be checked into a treatment area before routine treatment begins unless life-saving interventions are already underway.
    
- Treatment area assignment shall prioritize clinical acuity over arrival sequence.
    
- Isolation, trauma, pediatric, psychiatric, and other specialty requirements shall influence treatment location selection.
    
- Structured clinical handoff shall accompany transfers between triage and treatment teams according to organizational policy.
    
- Treatment area occupancy and patient movement shall be updated in real time.
    
- Encounter status changes shall accurately reflect the patient's progression through the emergency department.
    
- All treatment assignments, transfers, and check-in events shall be fully auditable.
    

---

# 11. Exception Scenarios

- No treatment space immediately available.
    
- Patient condition deteriorates while waiting.
    
- Isolation room unavailable.
    
- Trauma patient bypasses standard check-in workflow.
    
- Patient leaves before treatment.
    
- Incorrect treatment area assignment requiring reassignment.
    
- Disaster surge requiring temporary treatment areas.
    
- System outage requiring manual tracking.
    

---

# 12. Outputs

Successful completion generates:

- Emergency Check-in Record
    
- Treatment Area Assignment
    
- Clinical Team Assignment
    
- Updated Encounter Status
    
- Patient Movement Record
    
- Check-in Audit Log
    

---

# 13. Systems Involved

- Emergency Management Service
    
- Encounter Management Service
    
- Bed Management Service
    
- EMR/EHR
    
- Clinical Documentation Service
    
- Notification Service
    
- Audit Service
    

---

# 14. Documents Generated

- Emergency Check-in Record
    
- Treatment Assignment Record
    
- Patient Movement Record
    
- Clinical Handoff Record (if applicable)
    
- Check-in Audit Log
    

---

# 15. Notifications

### Receiving Clinical Team

- Patient Assigned to Treatment Area
    
- High-Acuity Patient Alert
    
- Isolation Requirement Notification
    

### Emergency Physician

- Patient Ready for Assessment
    

### Emergency Nursing Team

- Patient Arrived in Treatment Area
    

### Bed Management

- Treatment Area Occupancy Updated
    

### Emergency Department Coordinator

- Treatment Area Assignment Completed
    
- Capacity Status Updated
    

---

# 16. KPIs

- Triage-to-Check-in Time
    
- Door-to-Treatment Time
    
- Treatment Area Utilization Rate
    
- Time from Check-in to Nursing Assessment
    
- Time from Check-in to Physician Assessment
    
- Emergency Department Throughput
    
- Treatment Area Reassignment Rate
    
- Average Waiting Time by Triage Category
    
- Bed Turnover Time
    
- Emergency Patient Flow Efficiency
    

---

# 17. Pain Points (Current State)

- High-acuity patients may experience delays if treatment spaces are unavailable.
    
- Manual assignment of treatment areas can lead to uneven workload distribution among clinical teams.
    
- Poor visibility into bed and treatment area availability delays patient movement.
    
- Handoffs between triage and treatment teams may omit critical clinical information.
    
- Frequent reassignment of patients due to changing clinical status disrupts workflow.
    
- During surge events, temporary treatment areas complicate patient tracking.
    
- Lack of real-time encounter status updates reduces operational awareness across the emergency department.
    

---

# 18. UX Opportunities

- Real-time emergency department dashboard showing treatment area occupancy, patient queues, and available resources.
    
- Drag-and-drop patient assignment interface for emergency coordinators with automated validation against isolation and specialty requirements.
    
- Visual patient tracking board displaying status transitions from **Triaged** to **Under Treatment**.
    
- Automated SBAR-based handoff templates populated from triage documentation.
    
- Color-coded indicators for high-acuity, isolation, pediatric, trauma, psychiatric, and observation patients.
    
- Mobile notifications to receiving clinicians confirming patient assignment and estimated arrival.
    
- Intelligent recommendations for treatment area assignment based on acuity, resource availability, and departmental workload.
    
- Interactive floor maps displaying real-time occupancy of resuscitation bays, trauma rooms, treatment cubicles, and observation units.
    

---

# 19. Future Automation Opportunities

- AI-assisted treatment area assignment that considers patient acuity, infection control requirements, equipment needs, staff workload, and predicted length of stay.
    
- Predictive bed and treatment space management using historical emergency department flow patterns.
    
- Automated detection of prolonged waits between triage and treatment with escalation to emergency coordinators.
    
- Indoor location tracking to monitor patient movement and reduce delays during transfers.
    
- Intelligent workload balancing across emergency physicians and nursing teams.
    
- AI-generated clinical handoff summaries synthesizing triage findings, pre-hospital information, and initial observations.
    
- Enterprise dashboards forecasting emergency department congestion and recommending proactive patient redistribution.
    
- Integration with hospital command centers to dynamically allocate emergency resources during disaster or mass casualty events.
---