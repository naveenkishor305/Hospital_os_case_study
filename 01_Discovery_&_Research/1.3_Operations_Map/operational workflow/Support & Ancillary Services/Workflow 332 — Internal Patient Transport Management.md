
# 1. Workflow Overview

## Purpose

The **Internal Patient Transport Management** workflow governs the planning, prioritization, assignment, execution, monitoring, and completion of patient movement within a healthcare facility. It ensures that patients are transported safely, efficiently, and on time between clinical departments while maintaining continuity of care, patient safety, infection prevention, equipment readiness, and operational efficiency.

The workflow coordinates transport requests originating from inpatient wards, emergency departments, operating theatres, ICUs, outpatient clinics, imaging departments, laboratories, rehabilitation units, dialysis centers, and procedural areas. It integrates with patient flow management, bed management, clinical scheduling, nursing operations, environmental services, transport teams, and real-time location systems (RTLS) to optimize transport operations.

Internal Patient Transport Management serves as the enterprise capability responsible for governing the complete lifecycle of intra-facility patient movement.

Unlike **Ambulance Management**, which governs inter-facility or external transportation, this workflow focuses exclusively on **patient movement within the healthcare enterprise**.

The workflow begins when an authorized transport request is initiated.

---

# 2. Business Objectives

- Ensure safe patient movement.
- Reduce patient transport delays.
- Improve clinical workflow efficiency.
- Optimize transporter utilization.
- Support timely diagnostics and procedures.
- Improve patient experience.
- Enhance patient safety during transport.
- Improve equipment utilization.
- Enable enterprise transport analytics.
- Support coordinated patient flow.

---

# 3. Workflow Trigger

The workflow begins after:

- Diagnostic procedure scheduled.
- Surgical transfer requested.
- Admission completed.
- Bed assignment completed.
- Patient discharge transfer initiated.
- ICU transfer requested.
- Emergency transfer required.
- Rehabilitation session scheduled.
- Dialysis appointment scheduled.
- Clinical procedure completed requiring patient return.

Common transport destinations include:

- Emergency Department
- Operating Theatre
- ICU
- NICU
- Radiology
- CT Scan
- MRI
- Ultrasound
- Cardiac Catheterization Lab
- Endoscopy Unit
- Dialysis Unit
- Laboratory
- Rehabilitation Department
- Ward
- Isolation Unit
- Recovery Room
- Pharmacy
- Discharge Lounge
- Mortuary (where applicable)

---

# 4. Actors

## Primary Actors

- Transport Dispatcher
- Patient Transporter

## Supporting Actors

- Nurse
- Physician
- Ward Clerk
- Bed Manager
- Radiology Staff
- Operating Theatre Coordinator
- Rehabilitation Staff
- Infection Prevention Team
- Environmental Services
- Security (for high-risk patients)

## External Actors

- Patient
- Family Members (where permitted)

---

## Supporting Systems

- Internal Patient Transport Management Service
- Hospital Information System (HIS)
- Patient Flow Management System
- Bed Management System
- Real-Time Location System (RTLS)
- Clinical Scheduling System
- Nurse Call System
- Environmental Services Management
- Notification Service
- Audit Service

---

# 5. Preconditions

- Patient registered.
- Clinical order authorizing transport exists.
- Destination department available.
- Required transport equipment available.
- Patient clinically stable for transport or accompanied as required.
- Transport policies established.

---

# 6. Inputs

## Patient Information

- Patient Identifier
- Patient Name
- Age
- Clinical Status
- Isolation Status
- Mobility Status
- Fall Risk
- Oxygen Requirement
- Monitoring Requirement

---

## Transport Information

- Request Time
- Origin Location
- Destination Location
- Requested Arrival Time
- Priority Level
- Estimated Duration

---

## Clinical Information

- Responsible Physician
- Responsible Nurse
- Procedure Type
- Escort Requirements
- Required Clinical Equipment

---

## Operational Information

- Transport Team Availability
- Wheelchair Availability
- Stretcher Availability
- Transport Ventilator Availability
- RTLS Location Data

---

# 7. High-Level Workflow

```
Receive transport request
           ↓
Validate clinical readiness
           ↓
Prioritize transport request
           ↓
Assign transporter and equipment
           ↓
Execute patient transport
           ↓
Confirm arrival
           ↓
Return transport resources
           ↓
Generate transport analytics
```

---

# 8. Detailed Process Steps

## Step 1

A transport request is initiated.

Requests may originate from:

- Nursing unit
- Physician order
- Radiology
- Operating theatre
- ICU
- Rehabilitation
- Emergency Department
- Bed Management

The request is recorded.

---

## Step 2

Transport readiness is verified.

Validation includes:

- Patient identity
- Clinical stability
- Destination readiness
- Required documentation
- Infection precautions
- Required escort
- Special equipment

Transport eligibility is confirmed.

---

## Step 3

Transport priority is determined.

Priority categories include:

- Emergency
- Urgent
- Scheduled
- Routine
- Return Transport

Priority determines dispatch order.

---

## Step 4

Resources are assigned.

Assignment considers:

- Nearest transporter
- Equipment availability
- Skill requirements
- Isolation precautions
- Pediatric transport needs
- Bariatric transport
- Security escort requirements

Transport assignment is completed.

---

## Step 5

Patient transport is executed.

Activities include:

- Patient identification
- Handover verification
- Equipment preparation
- Safe movement
- Continuous observation
- Route management
- Arrival confirmation

Transport is safely completed.

---

## Step 6

Clinical handover occurs.

Receiving staff verify:

- Patient identity
- Clinical condition
- Documentation
- Equipment transfer
- Special instructions

Responsibility is transferred.

---

## Step 7

Transport resources are released.

Activities include:

- Equipment cleaning
- Equipment return
- Transport completion
- Availability update
- Staff assignment closure

Resources become available.

---

## Step 8

Enterprise transport governance is completed.

Transport KPIs,  
utilization reports,  
patient wait times,  
resource analytics,  
and operational dashboards are updated.

---

# 9. Decision Points

- Is the patient clinically stable for transport?
- Does the patient require a clinical escort?
- Is the destination ready?
- Is isolation transport required?
- Is specialized equipment required?
- Is emergency transport overriding routine requests?
- Is additional security required?
- Can transport be completed safely?

---

# 10. Business Rules

- Every transport request shall have a unique identifier.
- Patient identity shall be verified before transport.
- Clinical handover shall occur at both origin and destination.
- High-risk patients shall receive appropriate escort.
- Isolation precautions shall be maintained throughout transport.
- Transport priorities shall follow organizational policy.
- Equipment shall be disinfected after use according to infection prevention protocols.
- Every transport activity shall be fully auditable.

---

# 11. Exception Scenarios

- Destination unavailable.
- Patient condition deteriorates before transport.
- Emergency transport supersedes scheduled transport.
- Equipment unavailable.
- Transporter unavailable.
- RTLS failure.
- Elevator outage.
- Infection isolation route blocked.
- Incorrect patient identified.
- Enterprise integration failure.

---

# 12. Outputs

- Patient Transport Record
- Transport Completion Confirmation
- Handover Record
- Equipment Utilization Record
- Transport Timeline
- Operational KPI Report
- Audit Record

---

# 13. Systems Involved

- Internal Patient Transport Management Service
- Hospital Information System (HIS)
- Patient Flow Management System
- Bed Management System
- Real-Time Location System (RTLS)
- Clinical Scheduling System
- Nurse Call System
- Environmental Services Management
- Notification Service
- Audit Service

---

# 14. Documents Generated

- Patient Transport Request
- Transport Assignment Record
- Patient Handover Checklist
- Transport Completion Report
- Equipment Cleaning Record
- Daily Transport Activity Report
- Transport Performance Report
- Internal Patient Transport Audit Log

---

# 15. Notifications

### Internal

- Transport Request Submitted
- Transport Assigned
- Transport Delayed
- Patient Ready for Pickup
- Destination Ready
- Patient Arrived
- Emergency Transport Requested
- Transport Completed

### External

- Family Notification (where authorized)
- Interdepartmental Coordination Messages

---

# 16. KPIs

### Transport Performance

- Average Transport Response Time
- Average Pickup Time
- Average Delivery Time
- On-Time Transport Rate

### Resource Utilization

- Transporter Utilization
- Wheelchair Utilization
- Stretcher Utilization
- Equipment Downtime

### Operational Performance

- Delayed Transport Percentage
- Emergency Transport Response Time
- Cancelled Transport Rate
- Completed Transport Volume

### Patient Safety

- Transport-Related Safety Events
- Patient Identification Compliance
- Handover Compliance
- Transport Incident Rate

### Governance

- Audit Compliance
- Documentation Completeness
- Clinical Escort Compliance
- Enterprise Patient Flow Efficiency

---

# 17. Pain Points (Current State)

- Patient transport requests are frequently communicated through phone calls, handwritten notes, or messaging applications, resulting in poor visibility and prioritization.
- Nursing units often spend significant time locating transport staff and tracking transport status.
- Diagnostic departments experience delays because patients do not arrive on time for scheduled procedures.
- Transport priorities are manually managed, causing urgent transports to compete with routine requests.
- Wheelchairs, stretchers, infusion pumps, oxygen cylinders, and transport monitors are not always readily available or easily traceable.
- Clinical handovers between sending and receiving departments are inconsistent, increasing patient safety risks.
- Real-time transporter location and workload visibility is limited.
- Infection isolation transport routes are often coordinated manually.
- Executive leadership lacks comprehensive transport performance analytics across departments.
- Transport delays negatively impact operating theatre schedules, imaging utilization, bed turnover, and discharge efficiency.

---

# 18. UX Opportunities

- **Enterprise Transport Operations Dashboard** displaying live transport requests, transporter availability, patient priorities, delays, and departmental workloads.
- **Transport Dispatcher Workspace** with intelligent queue management, drag-and-drop assignment, ETA prediction, and workload balancing.
- **Mobile Transporter Application** supporting task acceptance, navigation, barcode patient identification, RTLS guidance, and electronic handover.
- **Nursing Transport Panel** allowing nurses to submit requests, monitor transporter arrival, receive delay notifications, and confirm patient readiness.
- **Destination Readiness Dashboard** showing department capacity, procedure readiness, room availability, and expected patient arrivals.
- **Equipment Availability Dashboard** tracking wheelchairs, stretchers, transport monitors, oxygen cylinders, infusion pumps, and specialty transport equipment using RTLS.
- **Executive Patient Flow Dashboard** correlating transport performance with imaging utilization, surgical schedules, emergency throughput, and discharge efficiency.
- **Isolation Transport Workflow** providing predefined transport routes, PPE reminders, elevator coordination, and post-transport cleaning tasks.
- **Transport Heat Map** identifying transport bottlenecks, peak demand periods, elevator congestion, and high-volume clinical pathways.
- **Enterprise Search** supporting retrieval by patient, transport request ID, transporter, destination, department, equipment, or transport status.

---

# 19. Future Automation Opportunities

- AI-powered transport dispatch automatically prioritizing requests using patient acuity, clinical schedules, destination readiness, transporter proximity, and hospital congestion.
- RTLS-enabled dynamic routing optimizing transporter movement while avoiding crowded corridors, isolation restrictions, and elevator congestion.
- Autonomous mobile robots supporting transport of specimens, medications, linens, meals, and selected equipment, allowing transport staff to focus on patient movement.
- AI copilots assisting dispatchers by predicting delays, recommending assignments, and proactively coordinating destination readiness.
- Predictive patient flow analytics forecasting transport demand based on surgery schedules, imaging appointments, emergency arrivals, and discharge plans.
- Smart elevators automatically prioritizing patient transport during emergencies and high-acuity transfers.
- Wearable devices monitoring transporter workload, fatigue, and safety during high-volume operations.
- Enterprise interoperability automatically synchronizing transport workflows with Bed Management, Surgery Scheduling, Radiology, Rehabilitation, Environmental Services, and Patient Flow Management.
- Computer vision monitoring corridor congestion and identifying transport bottlenecks in real time.
- **Enterprise Intelligent Patient Mobility Platform** integrating AI dispatch, RTLS, robotics, predictive patient flow, smart infrastructure, and autonomous operational coordination into a unified patient transport ecosystem.

---

# 20. Enterprise Design Note

**Internal Patient Transport Management** is an **enterprise Patient Mobility & Transport Coordination capability** responsible for planning, prioritizing, dispatching, monitoring, and governing all intra-facility patient transportation. It owns transport requests, dispatch operations, transporter assignments, transport status, patient movement coordination, transport performance metrics, and transport analytics. It **does not** own clinical care decisions, procedure scheduling, bed assignment, ambulance operations, or environmental cleaning execution, although it collaborates closely with those services.

Ownership is intentionally separated across enterprise services:

- **Internal Patient Transport Management Service** owns transport request lifecycle, dispatching, prioritization, transporter assignments, transport tracking, operational coordination, and transport analytics.
- **Hospital Information System (HIS)** owns patient demographics, encounters, clinical orders, patient status, and medical information required to determine transport readiness.
- **Patient Flow Management System** owns enterprise patient movement strategy, admission-discharge-transfer (ADT) coordination, throughput optimization, and operational flow governance.
- **Bed Management System** owns bed assignments, occupancy, patient placement, transfer destinations, and discharge bed availability.
- **Real-Time Location System (RTLS)** owns real-time tracking of patients (where enabled), transport staff, wheelchairs, stretchers, infusion pumps, transport monitors, and other movable assets.
- **Clinical Scheduling System** owns appointment schedules, imaging bookings, procedure times, surgical schedules, and destination readiness.
- **Nurse Call System** owns bedside readiness notifications, patient assistance requests, and communication between nursing staff and transport teams.
- **Environmental Services Management** owns post-transport cleaning requests for equipment and isolation pathways, ensuring infection prevention compliance.
- **Notification Service** owns transport alerts, assignment notifications, arrival messages, delay notifications, escalation alerts, and stakeholder communications.
- **Audit Service** owns immutable audit trails, transport histories, assignment records, handover logs, equipment usage history, and governance evidence.

### FHIR Resources

Internal Patient Transport Management is tightly integrated with clinical operations and uses HL7 FHIR resources to coordinate safe and efficient patient movement.

- **Patient** – Represents the patient being transported and provides the primary identity for all transport activities.
- **Encounter** – Represents the active hospitalization, outpatient visit, emergency encounter, or procedural encounter associated with the transport request.
- **Location** – Represents wards, ICUs, operating theatres, radiology suites, laboratories, rehabilitation units, procedure rooms, elevators, discharge lounges, and all transport origin and destination points.
- **Task** – Represents transport requests, dispatcher assignments, transporter activities, patient pickup, handover, arrival confirmation, and transport completion workflows.
- **Practitioner** – Represents transporters, nurses, physicians, therapists, dispatchers, and other healthcare professionals participating in patient movement.
- **PractitionerRole** – Represents transport personnel, nursing staff, radiology staff, surgical coordinators, rehabilitation staff, and dispatcher roles involved in transport coordination.
- **ServiceRequest** – Represents the authorized clinical request for patient transport initiated by a clinician or operational workflow.
- **Observation** – Represents transport readiness assessments, mobility evaluations, fall risk, oxygen requirements, isolation precautions, and other clinical observations influencing transport.
- **Communication** – Supports assignment notifications, transport status updates, destination readiness alerts, delay notifications, and multidisciplinary coordination.
- **DocumentReference** – Stores transport requests, handover documentation, transport checklists, equipment cleaning records, transport reports, and operational documentation.
- **Measure** – Represents transport KPIs including response times, transport delays, transporter utilization, patient wait times, equipment utilization, and patient flow performance.
- **MeasureReport** – Represents executive transport dashboards, throughput reports, departmental transport scorecards, operational benchmarking, and enterprise patient mobility analytics.
- **Organization** – Represents hospitals, departments, transport services, diagnostic units, rehabilitation services, and operational teams involved in patient transport.
- **Provenance** – Provides a complete audit trail for transport requests, dispatcher decisions, transporter assignments, patient handovers, transport completion, and governance activities.
- **Identifier** – Represents transport request identifiers, dispatcher assignment identifiers, transporter identifiers, equipment identifiers, handover identifiers, encounter identifiers, and enterprise patient transport identifiers supporting complete end-to-end transport traceability.