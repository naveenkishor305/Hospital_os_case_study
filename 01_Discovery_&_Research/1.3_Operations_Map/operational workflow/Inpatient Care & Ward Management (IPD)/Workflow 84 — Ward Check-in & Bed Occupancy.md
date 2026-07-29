# 1. Workflow Overview

## Purpose

The Ward Check-in & Bed Occupancy workflow manages the physical placement of an admitted patient into an assigned inpatient bed, confirms occupancy of the allocated location, updates the patient's real-time location within the hospital, and activates ward-based operational services. It ensures accurate bed utilization, patient location tracking, infection control compliance, and enterprise-wide visibility into inpatient capacity.

---

# 2. Business Objectives

- Assign the patient to the correct inpatient bed.
    
- Ensure accurate real-time patient location tracking.
    
- Update enterprise bed occupancy status.
    
- Improve bed utilization and patient flow.
    
- Support infection prevention and isolation management.
    
- Enable location-based clinical workflows.
    
- Minimize bed assignment errors.
    
- Improve operational visibility.
    
- Support regulatory compliance.
    
- Maintain complete auditability.
    

---

# 3. Workflow Trigger

The workflow begins after:

- The patient has been received by the inpatient ward.
    
- Clinical responsibility has been accepted.
    
- The assigned bed is ready for occupancy.
    

Typical admission sources include:

- Emergency Department
    
- Operating Theatre / PACU
    
- Observation Unit
    
- Outpatient Admission
    
- External Hospital Transfer
    
- Internal Ward Transfer
    

---

# 4. Actors

## Primary Actors

- Ward Nurse
    

---

## Supporting Clinical Actors

- Charge Nurse
    
- Bed Manager
    
- Patient Transport Team
    

---

## Supporting Administrative Actors

- Ward Clerk
    
- Admission Office
    

---

## Supporting Systems

- Bed Management Service
    
- Patient Flow Management Service
    
- Inpatient Care & Ward Management Service
    
- EMR/EHR
    
- Location Management Service
    
- Infection Prevention Service
    
- Notification Service
    
- Audit Service
    

---

# 5. Preconditions

- Patient has completed Inpatient Admission Reception.
    
- Bed allocation exists.
    
- Assigned bed is available and prepared.
    
- Patient has arrived in the ward.
    
- Clinical responsibility has transferred to the inpatient team.
    

---

# 6. Inputs

## Patient Information

- UHID / MRN
    
- Patient demographics
    
- Admission encounter
    
- Clinical alerts
    
- Isolation requirements
    

---

## Bed Information

- Ward
    
- Room
    
- Bed Number
    
- Bed Type
    
- Specialty Unit
    
- Isolation Status
    

---

## Operational Information

- Bed Readiness Status
    
- Cleaning Status
    
- Equipment Availability
    
- Occupancy Status
    

---

## Clinical Information

- Admission Diagnosis
    
- Acuity Level
    
- Mobility Status
    
- Infection Precautions
    
- Fall Risk
    

---

# 7. High-Level Workflow

Confirm patient arrival

↓

Verify assigned bed

↓

Position patient in bed

↓

Update occupancy status

↓

Activate patient location

↓

Notify enterprise services

↓

Complete ward check-in

↓

Workflow completed

---

# 8. Detailed Process Steps

### Step 1

The ward nurse confirms that the patient has physically arrived at the assigned ward and escorts or supervises placement into the allocated room and bed.

---

### Step 2

The assigned bed is verified.

Validation includes:

- Correct ward
    
- Correct room
    
- Correct bed number
    
- Appropriate bed type
    
- Isolation suitability
    
- Specialty requirements
    

If discrepancies exist, Bed Management is notified before occupancy is confirmed.

---

### Step 3

The patient is positioned safely in the assigned bed.

Where applicable, staff verify:

- Bed rails
    
- Oxygen supply
    
- Monitoring devices
    
- Call bell availability
    
- Pressure-relieving mattress
    
- Mobility aids
    
- Required medical equipment
    

---

### Step 4

The Bed Management Service updates the bed status.

Typical lifecycle includes:

- Available
    
- Reserved
    
- Cleaning
    
- Ready
    
- Occupied
    
- Maintenance
    
- Blocked
    

The assigned bed transitions to **Occupied**.

---

### Step 5

The Patient Flow Management Service updates the patient's active location.

The enterprise location record includes:

- Building
    
- Floor
    
- Ward
    
- Room
    
- Bed
    
- Specialty Unit
    
- Effective timestamp
    

This becomes the patient's official inpatient location.

---

### Step 6

Dependent enterprise services are notified.

Examples include:

- Nursing worklists
    
- Medication Administration (eMAR)
    
- Dietary services
    
- Environmental services
    
- Laboratory specimen routing
    
- Radiology transport
    
- Clinical monitoring systems
    
- Visitor management
    

---

### Step 7

The patient's ward check-in is completed.

The inpatient location becomes active, and the Admission Nursing Assessment workflow is initiated.

Workflow completed.

---

# 9. Decision Points

- Has the patient arrived at the assigned ward?
    
- Is the assigned bed available and ready?
    
- Does the bed meet clinical and isolation requirements?
    
- Is the patient safely positioned?
    
- Has the occupancy status been updated?
    
- Has the patient's active location been recorded?
    
- Have dependent enterprise services been notified?
    
- Can the patient proceed to inpatient clinical assessment?
    

---

# 10. Business Rules

- A patient shall occupy only one active inpatient bed at a time.
    
- Bed occupancy shall not be confirmed until physical placement of the patient has occurred.
    
- The assigned bed shall meet the patient's clinical, specialty, and isolation requirements.
    
- Changes to bed occupancy and patient location shall be reflected immediately across enterprise systems.
    
- Bed status transitions shall follow the organization's configured bed lifecycle.
    
- Any bed reassignment after occupancy shall follow the Internal Ward Transfer workflow.
    
- All bed occupancy events, location updates, overrides, and reassignment activities shall be fully auditable.
    

---

# 11. Exception Scenarios

- Assigned bed becomes unavailable before patient placement.
    
- Isolation room is no longer available.
    
- Patient requires a higher level of care before occupying the bed.
    
- Bed equipment malfunction is identified during placement.
    
- Patient refuses assigned accommodation where alternatives exist.
    
- Duplicate occupancy detected due to system synchronization issues.
    
- Transport delay results in temporary reassignment.
    
- System outage requiring manual bed occupancy tracking.
    

---

# 12. Outputs

Successful completion generates:

- Ward Check-in Record
    
- Bed Occupancy Record
    
- Patient Location Record
    
- Bed Status Update
    
- Active Inpatient Location
    
- Bed Occupancy Audit Log
    

---

# 13. Systems Involved

- Bed Management Service
    
- Patient Flow Management Service
    
- Inpatient Care & Ward Management Service
    
- EMR/EHR
    
- Location Management Service
    
- Infection Prevention Service
    
- Notification Service
    
- Audit Service
    

---

# 14. Documents Generated

- Ward Check-in Record
    
- Bed Occupancy Record
    
- Patient Location Record
    
- Bed Assignment Confirmation
    
- Bed Occupancy Audit Log
    

---

# 15. Notifications

### Nursing Team

- Patient Checked Into Ward
    
- Bed Occupied
    

### Bed Management

- Bed Occupancy Confirmed
    

### Admission Office

- Patient Located in Assigned Ward
    

### Dietary Services

- Patient Available for Meal Planning
    

### Pharmacy

- Inpatient Location Activated
    

### Laboratory & Radiology

- Updated Patient Location Available
    

### Environmental Services

- Bed Occupancy Recorded
    

---

# 16. KPIs

- Average Time from Ward Reception to Bed Occupancy
    
- Bed Occupancy Accuracy Rate
    
- Patient Location Accuracy Rate
    
- Bed Assignment Error Rate
    
- Average Bed Turnaround Time
    
- Bed Utilization Rate
    
- Occupancy Update Timeliness
    
- Isolation Bed Utilization Rate
    
- Patient Placement Delay Rate
    
- Location Synchronization Success Rate
    

---

# 17. Pain Points (Current State)

- Delays in bed readiness due to housekeeping, equipment preparation, or poor coordination with Bed Management.
    
- Manual bed occupancy updates leading to inaccurate bed availability and patient location information.
    
- Patients occasionally placed in unsuitable rooms because isolation requirements or specialty needs are not clearly visible.
    
- Multiple enterprise systems may maintain inconsistent patient location records, affecting medication delivery, specimen collection, and transport services.
    
- Communication gaps between transport teams and ward staff can result in patients arriving before beds are ready.
    
- Bed occupancy changes may not immediately trigger downstream workflows, delaying nursing tasks, dietary orders, or clinical services.
    
- Limited real-time visibility into ward occupancy makes capacity planning and patient flow management difficult.
    

---

# 18. UX Opportunities

- Interactive ward occupancy dashboard displaying room layouts, bed status, patient locations, isolation rooms, and occupancy trends in real time.
    
- Guided bedside check-in workflow combining patient verification, bed confirmation, safety checks, and occupancy acknowledgment.
    
- Visual indicators for isolation precautions, fall risk, infection alerts, specialty requirements, and required equipment directly on the bed map.
    
- Real-time synchronization of bed occupancy and patient location across nursing, pharmacy, laboratory, radiology, and dietary workspaces.
    
- Drag-and-drop bed management interface for authorized users supporting reassignment while enforcing validation rules.
    
- Mobile bedside check-in application allowing nurses to confirm occupancy and activate patient location without returning to a workstation.
    
- Capacity management dashboard for charge nurses showing available beds, pending arrivals, cleaning status, and expected discharges.
    
- Integrated alerts for occupancy conflicts, duplicate assignments, blocked beds, or equipment shortages.
    

---

# 19. Future Automation Opportunities

- AI-assisted bed assignment optimization considering specialty requirements, infection status, gender policies, mobility needs, staffing levels, and predicted length of stay.
    
- Predictive bed availability using expected discharges, housekeeping turnaround, operating theatre schedules, and emergency admissions to improve patient flow.
    
- Integration with Real-Time Location Systems (RTLS) to automatically detect patient arrival and initiate occupancy workflows.
    
- Smart room readiness verification combining housekeeping completion, equipment availability, and environmental monitoring before patient placement.
    
- Automated synchronization of patient location with medication administration, laboratory routing, radiology transport, dietary services, and visitor management systems.
    
- Enterprise analytics monitoring occupancy utilization, placement delays, capacity constraints, patient movement, and operational efficiency across inpatient units.
    
- Intelligent recommendations for ward balancing during periods of high occupancy or surge demand.
    
- Standards-based interoperability using HL7 FHIR **Encounter**, **Location**, **EpisodeOfCare**, **Task**, **Communication**, and **Provenance** resources to support standardized inpatient location and bed occupancy management across enterprise healthcare ecosystems.
    

---
