
# 1. Workflow Overview

## Purpose

The **Ambulance Coordination Management** workflow governs the planning, dispatch, tracking, coordination, clinical readiness, patient transfer, communication, and operational management of ambulance services across the healthcare enterprise. It ensures timely, safe, and efficient transportation of patients between healthcare facilities, emergency scenes, homes, and specialized care centers while maintaining clinical continuity, regulatory compliance, and real-time operational visibility.

The workflow coordinates emergency (911/112/108 equivalent), non-emergency, scheduled, inter-facility, neonatal, bariatric, critical care, organ transport, and disaster-response ambulance operations. It integrates with Emergency Department operations, Emergency Medical Services (EMS), Computer-Aided Dispatch (CAD), GPS/AVL systems, Hospital Information Systems, Bed Management, Emergency Response Coordination, Billing, and regional emergency networks.

Ambulance Coordination Management serves as the enterprise capability responsible for governing the complete operational lifecycle of ambulance transportation and dispatch.

Unlike **Internal Patient Transport Management**, which manages movement within hospital facilities, this workflow governs **pre-hospital, inter-facility, and community-based ambulance operations**.

The workflow begins when an ambulance request is initiated or an emergency dispatch is received.

---

# 2. Business Objectives

- Ensure rapid emergency response.
- Coordinate efficient ambulance dispatch.
- Improve patient transfer safety.
- Optimize ambulance fleet utilization.
- Reduce response and transport times.
- Improve continuity of clinical care.
- Support regional emergency coordination.
- Enhance crew safety.
- Improve operational visibility.
- Enable enterprise EMS analytics.

---

# 3. Workflow Trigger

The workflow begins after:

- Emergency call received.
- Inter-facility transfer requested.
- Scheduled patient transport booked.
- Hospital discharge transport requested.
- Critical care transfer initiated.
- Neonatal transfer requested.
- Organ transport initiated.
- Bariatric transport requested.
- Disaster response activated.
- Public health emergency declared.

Common ambulance services include:

- Emergency Response
- Advanced Life Support (ALS)
- Basic Life Support (BLS)
- Critical Care Transport
- Neonatal Transport
- Pediatric Transport
- Bariatric Transport
- Inter-Facility Transfer
- Psychiatric Patient Transport
- Dialysis Transport
- Oncology Transport
- Home-to-Hospital Transport
- Hospital-to-Home Transport
- Organ Transport
- Disaster Response
- Air Ambulance Coordination (where applicable)

---

# 4. Actors

## Primary Actors

- Ambulance Dispatcher
- Ambulance Crew Leader (Paramedic)

## Supporting Actors

- EMT
- Emergency Physician
- ED Charge Nurse
- Transfer Coordinator
- Bed Manager
- Fleet Manager
- Communications Officer
- Billing Coordinator
- Clinical Operations Manager

## External Actors

- Emergency Medical Services (EMS)
- Public Emergency Dispatch Center
- Referring Hospital
- Receiving Hospital
- Air Ambulance Provider
- Police
- Fire Department
- Public Health Authorities
- Organ Procurement Organizations

---

## Supporting Systems

- Ambulance Coordination Management Service
- Computer-Aided Dispatch (CAD)
- Fleet Management System
- GPS/Automatic Vehicle Location (AVL)
- Hospital Information System (HIS)
- Emergency Department Information System (EDIS)
- Bed Management System
- Emergency Response Coordination Service
- Billing System
- Notification Service
- Audit Service

---

# 5. Preconditions

- Ambulance fleet registered.
- Ambulance crews credentialed.
- Vehicles operational.
- Dispatch protocols configured.
- Communication systems operational.
- EMS regulations established.

---

# 6. Inputs

## Patient Information

- Patient Identifier (if known)
- Demographics
- Clinical Condition
- Acuity Level
- Isolation Status
- Mobility Status
- Special Care Requirements

---

## Transport Information

- Pickup Location
- Destination
- Requested Time
- Priority
- Estimated Distance
- Estimated Travel Time

---

## Operational Information

- Ambulance Availability
- Crew Availability
- Vehicle Type
- Equipment Readiness
- Fuel Status
- GPS Location

---

## Clinical Information

- Clinical Summary
- Transfer Documentation
- Medication Requirements
- Monitoring Requirements
- Ventilator Requirement

---

# 7. High-Level Workflow

```
Receive ambulance request
            ↓
Validate transport requirements
            ↓
Prioritize request
            ↓
Dispatch optimal ambulance
            ↓
Monitor transport in real time
            ↓
Complete patient handover
            ↓
Return ambulance to service
            ↓
Generate operational analytics
```

---

# 8. Detailed Process Steps

## Step 1

An ambulance request is initiated.

Requests may originate from:

- Emergency Call Center
- Emergency Department
- Hospital Ward
- Physician
- Transfer Center
- Community Care
- Dialysis Unit
- Public Health Agency

A transport request is recorded.

---

## Step 2

Transport requirements are validated.

Validation includes:

- Clinical urgency
- Pickup location
- Destination readiness
- Required ambulance type
- Required crew qualifications
- Equipment requirements
- Isolation precautions

Transport eligibility is confirmed.

---

## Step 3

Transport priority is determined.

Priority categories include:

- Immediate Emergency
- Life Threatening
- Urgent
- Scheduled
- Routine
- Disaster Deployment

Dispatch priority is established.

---

## Step 4

Ambulance resources are assigned.

Assignment considers:

- Nearest available ambulance
- Crew competency
- Vehicle capability
- Traffic conditions
- Hospital destination
- Fleet workload
- Predicted response time

Dispatch instructions are issued.

---

## Step 5

Ambulance transport is executed.

Activities include:

- Crew acknowledgment
- Navigation
- Patient assessment
- Clinical stabilization
- Continuous monitoring
- Destination updates
- Hospital pre-arrival notification

Transport is monitored continuously.

---

## Step 6

Patient handover occurs.

Receiving team verifies:

- Patient identity
- Clinical condition
- Transfer documentation
- Medications
- Monitoring devices
- Handover communication

Clinical responsibility is transferred.

---

## Step 7

Post-transport activities are completed.

Activities include:

- Vehicle cleaning
- Equipment replenishment
- Medication replacement
- Documentation completion
- Crew availability update
- Vehicle readiness verification

Ambulance returns to operational status.

---

## Step 8

Enterprise ambulance operations governance is completed.

Fleet KPIs,  
response metrics,  
patient transfer analytics,  
crew utilization,  
and operational dashboards are updated.

---

# 9. Decision Points

- Is emergency dispatch required?
- What level of clinical transport is required?
- Is the destination capable of receiving the patient?
- Is air ambulance required?
- Is specialized equipment required?
- Does the patient require isolation transport?
- Is mutual aid required?
- Can the ambulance safely return to service?

---

# 10. Business Rules

- Every ambulance request shall have a unique enterprise identifier.
- Emergency requests shall follow approved EMS dispatch protocols.
- Clinical handover shall occur at every patient transfer.
- Ambulance crews shall possess required certifications.
- Vehicles shall meet operational readiness requirements before dispatch.
- GPS tracking shall remain active throughout transport.
- Fleet readiness shall be verified before returning to service.
- Every ambulance operation shall be fully auditable.

---

# 11. Exception Scenarios

- No ambulance available.
- Crew unavailable.
- Vehicle breakdown.
- Traffic obstruction.
- Destination hospital unavailable.
- Patient condition deteriorates during transport.
- Communication failure.
- Disaster overwhelms capacity.
- GPS failure.
- Enterprise integration failure.

---

# 12. Outputs

- Ambulance Dispatch Record
- Patient Transport Record
- Electronic Patient Care Report (ePCR)
- Clinical Handover Record
- Fleet Utilization Record
- Response Time Report
- Audit Record

---

# 13. Systems Involved

- Ambulance Coordination Management Service
- Computer-Aided Dispatch (CAD)
- Fleet Management System
- GPS/Automatic Vehicle Location (AVL)
- Hospital Information System (HIS)
- Emergency Department Information System (EDIS)
- Bed Management System
- Emergency Response Coordination Service
- Billing System
- Notification Service
- Audit Service

---

# 14. Documents Generated

- Ambulance Dispatch Order
- Electronic Patient Care Report (ePCR)
- Clinical Transfer Record
- Ambulance Trip Sheet
- Fleet Utilization Report
- Vehicle Readiness Checklist
- Operational Performance Report
- Ambulance Coordination Audit Log

---

# 15. Notifications

### Internal

- Ambulance Requested
- Ambulance Dispatched
- Crew Assigned
- Ambulance En Route
- Patient Picked Up
- Estimated Arrival Updated
- Patient Delivered
- Ambulance Available for Service

### External

- EMS Dispatch Notification
- Receiving Hospital Alert
- Referring Hospital Confirmation
- Public Health Notification (where applicable)
- Air Ambulance Coordination
- Organ Procurement Coordination

---

# 16. KPIs

### Response Performance

- Average Dispatch Time
- Average Response Time
- Average Scene Time
- Average Transport Time

### Fleet Performance

- Ambulance Utilization Rate
- Fleet Availability
- Vehicle Downtime
- Preventive Maintenance Compliance

### Clinical Performance

- Clinical Handover Compliance
- Patient Safety Events During Transport
- Advanced Life Support Response Rate
- Critical Care Transport Success Rate

### Operational Performance

- On-Time Scheduled Transport Rate
- Crew Utilization
- Dispatch Accuracy
- Mutual Aid Utilization

### Governance

- Documentation Completeness
- Regulatory Compliance Rate
- Electronic Patient Care Report Completion
- Enterprise EMS Performance Index

---

# 17. Pain Points (Current State)

- Ambulance dispatch, hospital transfer coordination, and fleet management frequently operate as separate systems, reducing operational visibility.
- Emergency departments often lack real-time visibility into inbound ambulances and estimated arrival times.
- Inter-facility transfers are coordinated through phone calls, resulting in scheduling delays and inconsistent communication.
- Ambulance selection is often based on manual dispatcher knowledge rather than real-time fleet location, traffic, and clinical capability.
- Ambulance readiness is difficult to verify due to fragmented maintenance, equipment, and staffing systems.
- Clinical handovers may require duplicate documentation across EMS and hospital systems.
- Specialized transport resources such as neonatal, bariatric, or critical care ambulances are difficult to locate quickly.
- Fleet utilization data is often retrospective rather than operationally actionable.
- Disaster response requires manual coordination between hospitals, EMS agencies, and government organizations.
- Executive leadership lacks enterprise-wide operational intelligence covering response times, fleet efficiency, and regional transfer performance.

---

# 18. UX Opportunities

- **Enterprise Ambulance Operations Command Center** displaying live fleet locations, dispatch queues, crew availability, emergency incidents, and transport status.
- **Dispatcher Workspace** with AI-assisted vehicle selection, traffic-aware routing, automatic crew qualification matching, and estimated response predictions.
- **Mobile Crew Application** supporting dispatch acceptance, navigation, electronic patient care reporting, medication documentation, and digital handover.
- **Hospital Transfer Coordination Dashboard** presenting pending transfers, destination readiness, bed availability, and ambulance ETAs.
- **Fleet Readiness Dashboard** monitoring maintenance schedules, fuel status, equipment readiness, medication inventories, and vehicle availability.
- **Emergency Department Arrival Board** displaying inbound ambulances, patient acuity, estimated arrival times, and required clinical resources.
- **Executive EMS Dashboard** correlating fleet utilization, response performance, patient outcomes, regional demand, and operational costs.
- **Disaster Response Dashboard** coordinating mass casualty incidents, mutual aid resources, regional ambulance deployment, and emergency command operations.
- **Clinical Handover Workspace** enabling structured electronic transfer of patient information directly into hospital workflows.
- **Enterprise Search** supporting retrieval by ambulance ID, dispatch ID, patient, crew member, vehicle, destination, incident, or transport status.

---

# 19. Future Automation Opportunities

- AI-powered dispatch automatically assigning the optimal ambulance based on patient acuity, clinical capability, traffic, weather, fleet readiness, and hospital capacity.
- Predictive demand forecasting positioning ambulances dynamically using historical call volumes, public events, weather conditions, and seasonal trends.
- Digital twins simulating regional EMS coverage, disaster scenarios, fleet expansion strategies, and response-time optimization.
- Autonomous vehicle readiness monitoring using IoT sensors to track fuel, battery health, oxygen supply, medical equipment readiness, and vehicle diagnostics.
- AI copilots generating electronic patient care reports, recommending destination hospitals, summarizing clinical handovers, and supporting paramedic decision-making.
- Computer vision supporting vehicle inspections before and after each mission to identify equipment shortages or damage.
- Enterprise interoperability automatically synchronizing ambulance operations with Emergency Departments, Bed Management, Regional EMS Networks, Public Health Systems, Billing, and Emergency Response Coordination.
- Drone-assisted logistics supporting rapid delivery of blood products, medications, defibrillators, and emergency medical supplies ahead of ambulance arrival.
- Intelligent routing continuously adapting travel paths based on traffic, road closures, disasters, and hospital diversion status.
- **Enterprise Intelligent EMS Coordination Platform** integrating AI dispatch, predictive fleet positioning, IoT-enabled vehicle monitoring, digital twins, autonomous logistics, and regional emergency interoperability into a unified ambulance operations ecosystem.

---

# 20. Enterprise Design Note

**Ambulance Coordination Management** is an **enterprise Emergency Medical Transport & Fleet Coordination capability** responsible for planning, dispatching, coordinating, tracking, and governing ambulance transportation across the healthcare enterprise. It owns ambulance requests, dispatch workflows, fleet assignment, transport monitoring, patient transfer coordination, operational status, and ambulance performance analytics. It **does not** own emergency call intake, definitive clinical treatment, vehicle maintenance execution, hospital bed assignment, or emergency incident command, although it collaborates closely with those capabilities.

Ownership is intentionally separated across enterprise services:

- **Ambulance Coordination Management Service** owns ambulance request lifecycle, dispatch operations, vehicle assignment, transport tracking, fleet coordination, patient transfer logistics, and operational analytics.
- **Computer-Aided Dispatch (CAD)** owns emergency call processing, dispatch recommendations, incident prioritization, resource dispatch, and communication with field crews.
- **Fleet Management System** owns ambulance inventory, vehicle lifecycle, maintenance scheduling, fuel management, mileage, and operational readiness.
- **GPS/Automatic Vehicle Location (AVL)** owns real-time ambulance location, route tracking, estimated arrival calculations, and fleet visibility.
- **Hospital Information System (HIS)** owns patient demographics, encounters, transfer documentation, and clinical information shared during transport.
- **Emergency Department Information System (EDIS)** owns emergency department workflows, inbound patient tracking, triage preparation, and emergency care coordination.
- **Bed Management System** owns destination bed availability, patient placement, transfer acceptance, and capacity management.
- **Emergency Response Coordination Service** owns enterprise incident command, disaster coordination, mass casualty response, and multi-agency emergency operations.
- **Billing System** owns transport billing, reimbursement workflows, insurance claims, and financial reconciliation.
- **Notification Service** owns dispatch alerts, ETA notifications, hospital arrival updates, crew communications, escalation messages, and stakeholder notifications.
- **Audit Service** owns immutable audit trails, dispatch histories, vehicle assignments, electronic patient care reports, handover records, and governance evidence.

### FHIR Resources

Ambulance Coordination Management interoperates with healthcare and EMS systems using HL7 FHIR resources to ensure seamless clinical and operational coordination.

- **Patient** – Represents the patient requiring ambulance transportation and serves as the primary clinical identity throughout transport.
- **Encounter** – Represents emergency encounters, inter-facility transfers, scheduled transports, and hospital admissions associated with ambulance operations.
- **ServiceRequest** – Represents the clinical or operational request authorizing ambulance transportation.
- **Location** – Represents emergency scenes, hospitals, clinics, patient residences, ambulance stations, staging areas, and destination facilities.
- **Task** – Represents ambulance dispatches, crew assignments, transport activities, patient pickup, handovers, and post-transport readiness tasks.
- **Practitioner** – Represents paramedics, EMTs, emergency physicians, nurses, dispatchers, and transfer coordinators participating in transport.
- **PractitionerRole** – Represents EMS roles such as dispatcher, EMT, paramedic, critical care transport nurse, transfer coordinator, and emergency physician.
- **Device** – Represents transport ventilators, cardiac monitors, defibrillators, infusion pumps, and other medical devices used during ambulance transport.
- **Communication** – Supports dispatch messages, pre-arrival notifications, hospital communications, crew coordination, mutual aid messaging, and emergency updates.
- **DocumentReference** – Stores electronic patient care reports (ePCRs), transfer documentation, dispatch records, trip sheets, and operational reports.
- **Observation** – Represents prehospital vital signs, patient assessments, transport observations, and monitoring data captured during transport.
- **Measure** – Represents EMS KPIs including response time, transport time, fleet utilization, clinical handover performance, and operational readiness.
- **MeasureReport** – Represents executive EMS dashboards, fleet performance reports, regional benchmarking, disaster response analytics, and enterprise ambulance performance summaries.
- **Organization** – Represents hospitals, EMS agencies, ambulance providers, public health authorities, emergency services, and mutual aid organizations.
- **Provenance** – Provides a complete audit trail for dispatch decisions, crew assignments, transport activities, patient handovers, documentation updates, and governance activities.
- **Identifier** – Represents ambulance identifiers, dispatch identifiers, incident identifiers, vehicle identifiers, crew identifiers, transport request identifiers, and enterprise EMS identifiers supporting complete end-to-end transport traceability.