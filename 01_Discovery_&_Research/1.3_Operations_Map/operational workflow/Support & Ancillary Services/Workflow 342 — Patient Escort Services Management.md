
# 1. Workflow Overview

## Purpose

The **Patient Escort Services Management** workflow governs the planning, request management, assignment, coordination, execution, monitoring, and completion of patient escort services throughout the healthcare enterprise. It ensures patients are safely accompanied between clinical and non-clinical locations while maintaining dignity, safety, infection control, accessibility, security, and continuity of care.

Patient escort services support patients who require supervision, mobility assistance, cognitive support, emotional support, or communication assistance during movement within or outside the healthcare facility. Escorts may accompany patients to diagnostic departments, treatment areas, outpatient clinics, discharge areas, transportation pickup points, pharmacies, accommodation facilities, or other authorized destinations.

The workflow coordinates activities across Nursing, Patient Transport Services, Security, Rehabilitation, Interpreter Services, Social Work, Patient Experience, Environmental Services, Ambulatory Care, Emergency Department, and external transport providers.

Patient Escort Services Management serves as the enterprise capability responsible for governing **non-clinical and clinical escort coordination**, ensuring patients requiring accompaniment receive appropriate assistance throughout their healthcare journey.

Unlike **Internal Patient Transport Management**, which governs the movement of patients from one location to another, this workflow governs the **human accompaniment, supervision, safety, communication support, and continuous assistance** provided before, during, and after patient movement.

The workflow begins whenever an escort requirement is identified.

---

# 2. Business Objectives

- Ensure patient safety during escorted movement.
- Improve patient experience.
- Support patients with mobility or cognitive limitations.
- Ensure timely escort availability.
- Improve coordination across departments.
- Reduce missed appointments caused by navigation difficulties.
- Enhance accessibility services.
- Support infection prevention requirements.
- Improve operational efficiency.
- Enable enterprise escort service analytics.

---

# 3. Workflow Trigger

The workflow begins after:

- Clinical staff request an escort.
- Patient registration identifies escort requirements.
- Diagnostic appointment scheduled.
- Patient discharge requires accompaniment.
- Wheelchair assistance requested.
- High-fall-risk patient identified.
- Pediatric patient requires supervision.
- Geriatric patient requires assistance.
- Cognitive impairment identified.
- Interpreter-assisted escort required.

Common escort categories include:

- General Patient Escort
- Wheelchair Escort
- Pediatric Escort
- Geriatric Escort
- Behavioral Health Escort
- High Fall Risk Escort
- Bariatric Patient Escort
- Interpreter-Assisted Escort
- Security Escort
- Isolation Patient Escort
- VIP Escort
- Discharge Escort
- Pharmacy Escort
- Diagnostic Escort
- Outpatient Escort

---

# 4. Actors

## Primary Actors

- Patient Escort Coordinator
- Patient Escort Staff

## Supporting Actors

- Nurse
- Physician
- Rehabilitation Therapist
- Security Officer
- Social Worker
- Patient Transport Staff
- Interpreter
- Patient Experience Representative
- Registration Staff

## External Actors

- Family Caregiver
- Ambulance Crew
- Community Care Provider
- External Transport Provider

---

## Supporting Systems

- Patient Escort Services Management Service
- Hospital Information System (HIS)
- Internal Patient Transport Management Service
- Enterprise Scheduling System
- Real-Time Location System (RTLS)
- Security Management System
- Interpreter Request Management Service
- Notification Service
- Audit Service

---

# 5. Preconditions

- Escort requirement identified.
- Patient identity verified.
- Destination confirmed.
- Escort resources available.
- Safety assessment completed.
- Escort policies established.

---

# 6. Inputs

## Patient Information

- Patient Identifier
- Encounter
- Age
- Mobility Status
- Cognitive Status
- Fall Risk
- Infection Status
- Accessibility Needs

---

## Escort Request

- Request Type
- Pickup Location
- Destination
- Requested Time
- Clinical Priority
- Estimated Duration

---

## Escort Requirements

- Wheelchair Requirement
- Interpreter Requirement
- Security Requirement
- Family Participation
- Oxygen Requirement
- Mobility Assistance
- Isolation Precautions

---

## Operational Information

- Escort Availability
- Department Readiness
- RTLS Location
- Appointment Schedule
- Transport Status

---

# 7. High-Level Workflow

```
Identify escort requirement
           ↓
Create escort request
           ↓
Assess escort needs
           ↓
Assign escort personnel
           ↓
Coordinate pickup
           ↓
Escort patient safely
           ↓
Complete escort documentation
           ↓
Update enterprise escort dashboard
```

---

# 8. Detailed Process Steps

## Step 1

An escort request is initiated.

Requests may originate from:

- Nursing Unit
- Emergency Department
- Outpatient Clinic
- Registration
- Rehabilitation
- Patient Services
- Discharge Planning
- Patient Transport

The escort request is recorded.

---

## Step 2

Escort requirements are assessed.

Assessment includes:

- Mobility limitations
- Fall risk
- Behavioral considerations
- Communication needs
- Interpreter requirement
- Infection precautions
- Security needs
- Equipment accompaniment

Escort level is determined.

---

## Step 3

Escort resources are identified.

Assignment considers:

- Staff competency
- Availability
- Patient needs
- Language compatibility
- Security clearance
- Department proximity
- Current workload

Escort staff are assigned.

---

## Step 4

Pickup coordination is performed.

Activities include:

- Patient readiness confirmation
- Destination readiness
- Appointment confirmation
- Mobility equipment preparation
- Communication with receiving department

Escort begins.

---

## Step 5

Escort services are delivered.

Activities include:

- Patient accompaniment
- Navigation assistance
- Safety monitoring
- Emotional reassurance
- Communication support
- Clinical coordination when required

Patient safety is maintained throughout.

---

## Step 6

Escort completion is documented.

Documentation includes:

- Pickup time
- Arrival time
- Escort staff
- Route completed
- Incidents
- Patient condition
- Exceptions

Escort records are finalized.

---

## Step 7

Operational utilization is updated.

Updates include:

- Escort availability
- Staff workload
- Request completion
- Department metrics
- Operational status

Resource utilization is refreshed.

---

## Step 8

Enterprise governance is completed.

Escort utilization,  
patient safety indicators,  
accessibility metrics,  
operational dashboards,  
and audit records are updated.

---

# 9. Decision Points

- Is an escort required?
- Does the patient require specialized assistance?
- Is interpreter support required?
- Is security accompaniment required?
- Is the destination ready?
- Has the escort been safely completed?
- Were any incidents recorded?
- Is documentation complete?

---

# 10. Business Rules

- Escort assignments shall match patient safety requirements.
- High-risk patients shall receive appropriately trained escort personnel.
- Patient identity shall be confirmed before escort begins.
- Infection prevention precautions shall be maintained throughout the escort.
- Clinical responsibility remains with the responsible clinical team unless formally transferred.
- Escort completion shall be documented.
- Delays shall be communicated to requesting departments.
- Every escort activity shall be fully auditable.

---

# 11. Exception Scenarios

- Escort unavailable.
- Patient not ready.
- Destination unavailable.
- Patient condition deteriorates during escort.
- Fall or safety incident.
- Interpreter unavailable.
- Security incident.
- Equipment failure.
- Appointment cancelled.
- Enterprise integration failure.

---

# 12. Outputs

- Escort Assignment
- Escort Completion Record
- Patient Movement Record
- Incident Report (if applicable)
- Operational Utilization Update
- Compliance Record
- Audit Record

---

# 13. Systems Involved

- Patient Escort Services Management Service
- Hospital Information System (HIS)
- Internal Patient Transport Management Service
- Enterprise Scheduling System
- Real-Time Location System (RTLS)
- Security Management System
- Interpreter Request Management Service
- Notification Service
- Audit Service

---

# 14. Documents Generated

- Escort Request Form
- Escort Assignment Record
- Escort Completion Record
- Patient Assistance Report
- Safety Incident Report
- Accessibility Services Report
- Escort Utilization Report
- Patient Escort Services Audit Log

---

# 15. Notifications

### Internal

- Escort Requested
- Escort Assigned
- Patient Ready
- Escort Started
- Escort Completed
- Delay Notification
- Safety Incident Alert
- Escalation Required

### External

- Family Escort Coordination
- Community Transport Notification
- Accessibility Services Update
- Interpreter Coordination Notification

---

# 16. KPIs

### Service Performance

- Average Escort Response Time
- Escort Assignment Time
- On-Time Escort Rate
- Escort Completion Rate

### Operational Performance

- Escort Staff Utilization
- Request Volume
- Average Escort Duration
- Missed Escort Requests

### Patient Experience

- Patient Satisfaction Score
- Accessibility Support Rate
- Complaint Rate
- Navigation Assistance Effectiveness

### Safety

- Fall Incidents During Escort
- Safety Event Rate
- Incident Resolution Time
- High-Risk Escort Compliance

### Governance

- Documentation Completion Rate
- Audit Compliance
- Accessibility Compliance
- Enterprise Escort Services Maturity Score

---

# 17. Pain Points (Current State)

- Escort requests are frequently coordinated through phone calls or manual communication, delaying patient movement.
- Escort responsibilities may be shared informally between nursing, transport, and patient service staff, leading to unclear ownership.
- High-risk patients may experience delays because specialized escort requirements are not prioritized systematically.
- Escort activities are often not tracked electronically, limiting operational visibility and performance measurement.
- Interpreter services, security escorts, and patient transport are frequently coordinated independently, resulting in duplicated effort.
- Clinical departments have limited visibility into escort availability and estimated arrival times.
- Accessibility needs such as wheelchair assistance or cognitive support are not always communicated consistently during escort requests.
- Escort workload balancing across campuses and departments is difficult without centralized coordination.
- Executive leadership lacks comprehensive reporting on escort utilization, patient experience, and operational efficiency.
- Incident reporting related to escorted movement is often fragmented across multiple systems.

---

# 18. UX Opportunities

- **Enterprise Escort Operations Dashboard** displaying active escort requests, assigned personnel, response times, patient priorities, and service availability across the organization.
- **One-Click Escort Request** embedded within the patient chart, automatically pre-populating mobility status, fall risk, destination, and accessibility needs.
- **Escort Dispatch Board** providing real-time assignment, workload balancing, estimated arrival times, and RTLS-enabled staff location.
- **Escort Mobile Application** enabling escorts to receive assignments, navigate to pickup locations, scan patient identifiers, document completion, and report incidents.
- **Accessibility Coordination Dashboard** integrating interpreter services, wheelchairs, mobility devices, security escorts, and patient transport into a unified coordination workspace.
- **Executive Patient Experience Dashboard** correlating escort response times, patient satisfaction, appointment delays, and accessibility metrics.
- **Live Patient Journey Timeline** visualizing each escort event alongside transport, appointments, procedures, and discharge activities.
- **Operational Heat Maps** identifying departments with the highest escort demand, peak periods, and recurring bottlenecks.
- **Incident Review Workspace** supporting investigation of falls, delays, missed escorts, and safety events during escorted movement.
- **Enterprise Search** supporting retrieval by patient, escort request, escort staff, department, destination, encounter, or completion status.

---

# 19. Future Automation Opportunities

- AI-powered escort demand forecasting predicting staffing requirements based on appointments, admissions, discharge volumes, and historical movement patterns.
- Intelligent escort assignment automatically matching patients with personnel based on competencies, certifications, workload, language skills, and proximity.
- RTLS-driven automated dispatch identifying the nearest qualified escort and dynamically optimizing assignments.
- AI copilots assisting staff by recommending escort requirements based on fall risk, mobility assessments, cognitive status, and clinical documentation.
- Digital twins simulating patient movement and escort demand to optimize staffing, elevator usage, and departmental throughput.
- Autonomous indoor navigation supporting escorts with optimal routes that avoid congestion, construction zones, or infection-control restrictions.
- Enterprise interoperability automatically synchronizing escort workflows with patient transport, interpreter services, discharge planning, rehabilitation, and security operations.
- Predictive safety analytics identifying patients at elevated risk of falls or adverse events during escorted movement and recommending enhanced supervision.
- Voice-enabled mobile assistants allowing escorts to receive updates, report completion, and document incidents hands-free.
- **Enterprise Intelligent Patient Assistance Platform** integrating AI workforce optimization, RTLS, predictive safety analytics, digital twins, accessibility coordination, and enterprise operational intelligence into a unified patient escort ecosystem.

---

# 20. Enterprise Design Note

**Patient Escort Services Management** is an **enterprise Patient Assistance & Escort Coordination capability** responsible for governing patient escort requests, escort assignment, accompaniment, safety monitoring, accessibility support, service completion, and operational analytics across the healthcare enterprise. It owns escort requests, escort scheduling, escort assignments, accompaniment records, operational utilization, and service performance analytics. It **does not** own patient transport logistics, clinical care, appointment scheduling, interpreter service execution, or security operations, although it orchestrates activities with these capabilities.

Ownership is intentionally separated across enterprise services:

- **Patient Escort Services Management Service** owns escort requests, escort coordination, assignment workflows, accompaniment records, utilization tracking, accessibility coordination, and escort analytics.
- **Hospital Information System (HIS)** owns patient demographics, encounters, mobility assessments, fall risk indicators, accessibility requirements, and clinical documentation supporting escort decisions.
- **Internal Patient Transport Management Service** owns physical transport requests, transporter dispatch, transport execution, and movement logistics between clinical locations.
- **Enterprise Scheduling System** owns appointments, calendars, encounter schedules, and departmental readiness information that drives escort demand.
- **Real-Time Location System (RTLS)** owns real-time location of escort personnel, patients (where enabled), mobility equipment, and operational assets used for dispatch optimization.
- **Security Management System** owns security escort operations, restricted-area access, incident response, and physical safety services when security involvement is required.
- **Interpreter Request Management Service** owns interpreter requests, interpreter assignments, language access coordination, and interpreter service delivery for patients requiring communication support during escorted movement.
- **Notification Service** owns escort assignments, status updates, delay notifications, escalation alerts, and operational communications.
- **Audit Service** owns immutable audit trails, escort assignments, service history, incident records, workflow changes, and governance evidence.

### FHIR Resources

Patient Escort Services Management uses HL7 FHIR resources to support interoperable coordination of patient assistance services across clinical and operational systems.

- **Patient** – Represents the individual receiving escort services, including mobility, accessibility, and communication needs.
- **Encounter** – Represents the inpatient, outpatient, emergency, rehabilitation, or procedural encounter associated with the escort request.
- **Location** – Represents pickup locations, destinations, waiting areas, diagnostic departments, wards, clinics, pharmacies, discharge lounges, and other areas involved in escorted movement.
- **Task** – Represents escort requests, escort assignments, accompaniment activities, incident follow-up, and service completion tasks.
- **Practitioner** – Represents escort personnel, nurses, physicians, therapists, interpreters, security officers, and other professionals involved in coordinated patient assistance.
- **PractitionerRole** – Represents escort services, nursing, rehabilitation, interpreter services, security, patient experience, and operational coordination roles.
- **Appointment** – Represents scheduled clinical appointments requiring synchronized escort services.
- **Communication** – Supports escort notifications, departmental coordination, patient readiness alerts, delay notifications, and operational messaging.
- **ServiceRequest** – Represents formal requests for escort services initiated by clinical or operational staff.
- **Observation** – Represents mobility assessments, fall risk evaluations, accessibility indicators, and operational observations influencing escort requirements.
- **DocumentReference** – Stores escort requests, completion records, incident reports, accessibility documentation, utilization reports, and governance records.
- **Measure** – Defines enterprise KPIs including escort response time, assignment efficiency, patient safety, accessibility performance, and operational utilization.
- **MeasureReport** – Represents executive dashboards, escort utilization scorecards, patient experience reports, safety analytics, and enterprise escort performance summaries.
- **Organization** – Represents hospitals, patient service departments, rehabilitation services, security departments, interpreter services, and external care partners participating in escort coordination.
- **Provenance** – Provides a complete audit trail for escort requests, assignments, patient handoffs, documentation updates, notifications, and governance activities.
- **Identifier** – Represents escort request identifiers, assignment identifiers, service identifiers, incident identifiers, encounter identifiers, and enterprise escort management identifiers supporting complete end-to-end traceability.