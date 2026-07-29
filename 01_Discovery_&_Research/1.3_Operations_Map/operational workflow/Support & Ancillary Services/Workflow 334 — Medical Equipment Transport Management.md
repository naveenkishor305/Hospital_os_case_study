# 1. Workflow Overview

## Purpose

The **Medical Equipment Transport Management** workflow governs the request, prioritization, dispatch, transportation, tracking, delivery, return, cleaning coordination, and lifecycle visibility of movable medical equipment throughout the healthcare enterprise. It ensures that critical medical devices are available at the right location, at the right time, in a safe, operational, and regulatory-compliant condition to support uninterrupted patient care.

The workflow coordinates the movement of equipment between inpatient units, emergency departments, ICUs, operating theatres, diagnostic departments, outpatient clinics, rehabilitation units, biomedical engineering workshops, central equipment pools, sterilization services, and storage areas. It integrates with Enterprise Asset Management (EAM), Computerized Maintenance Management Systems (CMMS), Biomedical Engineering, RTLS, Environmental Services, and Hospital Information Systems.

Medical Equipment Transport Management serves as the enterprise capability responsible for governing the operational movement of movable clinical equipment within healthcare facilities.

Unlike **Infrastructure Asset Management**, which governs the lifecycle of facility assets, or **Biomedical Engineering**, which governs maintenance and technical servicing, this workflow focuses on the **operational logistics and movement of medical equipment**.

The workflow begins when an authorized request for equipment movement is initiated.

---

# 2. Business Objectives

- Ensure timely availability of medical equipment.
- Reduce equipment search time.
- Improve equipment utilization.
- Support uninterrupted clinical operations.
- Minimize equipment downtime.
- Improve transport efficiency.
- Enhance patient safety.
- Reduce equipment loss.
- Support infection prevention.
- Enable enterprise equipment logistics analytics.

---

# 3. Workflow Trigger

The workflow begins after:

- Clinical equipment requested.
- Patient transfer requiring equipment.
- Equipment relocation requested.
- Operating theatre preparation.
- ICU admission.
- Emergency equipment deployment.
- Biomedical maintenance completed.
- Equipment cleaning completed.
- Equipment recall initiated.
- Equipment returned to central inventory.

Common equipment categories include:

- Ventilators
- Infusion Pumps
- Syringe Pumps
- Patient Monitors
- Defibrillators
- ECG Machines
- Portable Ultrasound
- Portable X-Ray Units
- Anesthesia Machines
- Dialysis Machines
- Transport Monitors
- Oxygen Concentrators
- Suction Machines
- Wheelchairs
- Stretchers
- Bariatric Equipment
- Neonatal Incubators
- Portable Ventilators
- Feeding Pumps
- Specialty Beds

---

# 4. Actors

## Primary Actors

- Equipment Dispatcher
- Equipment Transport Technician

## Supporting Actors

- Biomedical Engineer
- Nurse
- Clinical Engineer
- Department Manager
- Central Equipment Pool Coordinator
- Environmental Services Staff
- Sterile Processing Department
- RTLS Administrator

## External Actors

- Equipment Vendors (Loaner Devices)
- Third-Party Service Providers

---

## Supporting Systems

- Medical Equipment Transport Management Service
- Enterprise Asset Management (EAM)
- Computerized Maintenance Management System (CMMS)
- Biomedical Engineering Management System
- Real-Time Location System (RTLS)
- Hospital Information System (HIS)
- Environmental Services Management
- Sterile Processing System
- Notification Service
- Audit Service

---

# 5. Preconditions

- Equipment registered in enterprise asset inventory.
- Equipment available for operational use.
- Preventive maintenance status verified.
- Cleaning/disinfection status confirmed.
- Transport policies established.
- RTLS operational (where deployed).

---

# 6. Inputs

## Equipment Information

- Equipment Identifier
- Asset Number
- Equipment Type
- Manufacturer
- Model
- Serial Number
- Current Status
- Current Location

---

## Transport Information

- Request Identifier
- Pickup Location
- Destination
- Priority
- Requested Time
- Clinical Justification

---

## Operational Information

- Equipment Availability
- Cleaning Status
- Maintenance Status
- Calibration Status
- Battery Status
- RTLS Coordinates

---

## Clinical Information

- Patient Association (if applicable)
- Department
- Procedure
- Isolation Requirements
- Urgency

---

# 7. High-Level Workflow

```
Receive equipment transport request
              ↓
Validate equipment readiness
              ↓
Determine transport priority
              ↓
Assign transporter
              ↓
Track equipment movement
              ↓
Deliver equipment
              ↓
Confirm operational readiness
              ↓
Generate equipment logistics analytics
```

---

# 8. Detailed Process Steps

## Step 1

An equipment transport request is initiated.

Requests may originate from:

- Nursing Unit
- ICU
- Operating Theatre
- Emergency Department
- Biomedical Engineering
- Equipment Pool
- Bed Management
- Clinical Engineering

A transport request is created.

---

## Step 2

Equipment readiness is verified.

Verification includes:

- Asset identification
- Operational status
- Cleaning/disinfection status
- Calibration validity
- Preventive maintenance compliance
- Battery charge
- Required accessories

Equipment is approved for transport.

---

## Step 3

Transport priority is determined.

Priority categories include:

- Emergency
- STAT
- Urgent
- Scheduled
- Routine
- Return to Equipment Pool

Dispatch priority is established.

---

## Step 4

Transport resources are assigned.

Assignment considers:

- Nearest transporter
- Equipment size
- Special handling requirements
- Elevator availability
- RTLS location
- Clinical urgency

Transport assignment is completed.

---

## Step 5

Equipment movement is executed.

Activities include:

- Barcode/RFID scan
- Pickup confirmation
- Chain of custody update
- RTLS tracking
- Route monitoring
- Safe handling
- Delivery confirmation

Movement is continuously tracked.

---

## Step 6

Equipment handover occurs.

Receiving department verifies:

- Asset identity
- Equipment functionality
- Accessories
- Cleaning indicator
- Battery level
- Operational readiness

Responsibility is transferred.

---

## Step 7

Post-transport activities are completed.

Activities include:

- Availability update
- RTLS location update
- Equipment utilization tracking
- Return scheduling
- Cleaning request (if required)

Equipment inventory is updated.

---

## Step 8

Enterprise equipment logistics governance is completed.

Transport KPIs,  
equipment utilization,  
asset movement analytics,  
equipment availability,  
and operational dashboards are updated.

---

# 9. Decision Points

- Is the equipment operational?
- Is preventive maintenance current?
- Has cleaning been completed?
- Is emergency transport required?
- Is specialized handling required?
- Is the destination prepared?
- Should Biomedical Engineering inspect the equipment before use?
- Can equipment be returned to inventory?

---

# 10. Business Rules

- Every equipment movement shall have a unique transport record.
- Equipment identity shall be verified before movement.
- Equipment shall not be dispatched if maintenance or calibration has expired.
- Cleaning status shall be validated before patient use.
- RTLS updates shall be recorded whenever available.
- Equipment ownership shall transfer through electronic handover.
- High-value equipment shall maintain continuous traceability.
- Every transport activity shall be fully auditable.

---

# 11. Exception Scenarios

- Equipment unavailable.
- Equipment under maintenance.
- Calibration expired.
- Equipment battery depleted.
- RTLS unavailable.
- Equipment damaged during transport.
- Destination rejects equipment.
- Wrong equipment dispatched.
- Equipment lost.
- Enterprise integration failure.

---

# 12. Outputs

- Equipment Transport Record
- Equipment Delivery Confirmation
- Equipment Location Update
- Chain-of-Custody Record
- Equipment Utilization Record
- Equipment Logistics Report
- Audit Record

---

# 13. Systems Involved

- Medical Equipment Transport Management Service
- Enterprise Asset Management (EAM)
- Computerized Maintenance Management System (CMMS)
- Biomedical Engineering Management System
- Real-Time Location System (RTLS)
- Hospital Information System (HIS)
- Environmental Services Management
- Sterile Processing System
- Notification Service
- Audit Service

---

# 14. Documents Generated

- Equipment Transport Request
- Equipment Movement Record
- Electronic Handover Record
- Equipment Delivery Confirmation
- Equipment Cleaning Request
- Equipment Utilization Report
- Asset Movement Report
- Medical Equipment Transport Audit Log

---

# 15. Notifications

### Internal

- Equipment Requested
- Equipment Assigned
- Transport Started
- Equipment Delivered
- Equipment Delayed
- Equipment Ready for Use
- Equipment Return Requested
- Transport Completed

### External

- Vendor Loan Equipment Return
- Third-Party Service Pickup
- Vendor Equipment Delivery Notification

---

# 16. KPIs

### Transport Performance

- Average Equipment Delivery Time
- Emergency Equipment Response Time
- Equipment Pickup Time
- Transport Completion Rate

### Asset Utilization

- Equipment Utilization Rate
- Idle Equipment Time
- Equipment Availability Rate
- RTLS Coverage Rate

### Operational Performance

- Equipment Search Time
- Transport Delay Rate
- Equipment Turnaround Time
- Equipment Pool Utilization

### Quality

- Wrong Equipment Delivery Rate
- Equipment Damage During Transport
- Chain-of-Custody Compliance
- Cleaning Verification Compliance

### Governance

- Asset Traceability Compliance
- Preventive Maintenance Compliance Before Dispatch
- Calibration Compliance
- Enterprise Equipment Logistics Index

---

# 17. Pain Points (Current State)

- Clinical staff spend significant time searching for infusion pumps, monitors, ventilators, wheelchairs, and other shared equipment.
- Equipment movement is frequently coordinated through phone calls, resulting in poor visibility and inefficient dispatching.
- RTLS coverage is often incomplete, making equipment location unreliable.
- Biomedical Engineering, Central Equipment Pool, and clinical departments frequently maintain separate equipment status records.
- Equipment may arrive with depleted batteries, missing accessories, or expired calibration, delaying patient care.
- Cleaning status is not always visible before equipment is reassigned.
- High-demand equipment experiences bottlenecks because utilization patterns are poorly understood.
- Equipment is sometimes duplicated across departments while other areas experience shortages.
- Executive leadership lacks enterprise visibility into equipment movement, availability, and utilization.
- Manual audits are required to reconcile equipment inventories and movement histories.

---

# 18. UX Opportunities

- **Enterprise Equipment Logistics Command Center** displaying live equipment requests, asset locations, transport queues, utilization, and availability.
- **Dispatcher Workspace** with intelligent assignment, RTLS-enabled nearest-asset selection, workload balancing, and transport ETA prediction.
- **Mobile Equipment Transport App** supporting RFID/barcode scanning, route guidance, electronic handovers, and delivery confirmation.
- **Clinical Equipment Request Portal** allowing departments to request equipment, monitor delivery status, and reserve specialized devices.
- **Central Equipment Pool Dashboard** showing available inventory, maintenance status, cleaning readiness, and utilization trends.
- **Biomedical Engineering Dashboard** displaying equipment awaiting maintenance, post-service delivery requests, recalls, and calibration schedules.
- **Executive Equipment Utilization Dashboard** correlating transport efficiency, equipment utilization, maintenance downtime, and capital planning opportunities.
- **RTLS Facility Map** providing real-time visualization of equipment movement, congestion areas, idle assets, and transport activity.
- **Cleaning & Readiness Dashboard** coordinating Environmental Services, Sterile Processing, and Biomedical Engineering before equipment returns to service.
- **Enterprise Search** supporting retrieval by asset ID, equipment type, department, transporter, maintenance status, RTLS location, or transport request.

---

# 19. Future Automation Opportunities

- AI-powered equipment dispatch automatically selecting the nearest clinically appropriate device while considering maintenance status, cleaning status, battery health, and utilization.
- RTLS-driven autonomous equipment routing providing optimized movement paths and congestion avoidance throughout the facility.
- Autonomous mobile robots transporting portable medical equipment between departments and central equipment pools.
- IoT-enabled smart equipment continuously reporting battery level, operational health, calibration status, environmental conditions, and location.
- AI copilots assisting dispatchers by forecasting equipment demand based on surgery schedules, ICU occupancy, emergency arrivals, and patient acuity.
- Predictive utilization analytics identifying underused assets, equipment shortages, and opportunities to optimize capital investments.
- Smart charging stations automatically dispatching fully charged equipment while routing depleted devices for charging.
- Enterprise interoperability automatically coordinating equipment transport with Bed Management, Surgery Scheduling, Biomedical Engineering, Environmental Services, RTLS, and Clinical Engineering.
- Digital twins simulating equipment demand, transport pathways, and resource allocation during surge events.
- **Enterprise Intelligent Medical Equipment Logistics Platform** integrating AI dispatch, RTLS, IoT-enabled smart devices, robotics, predictive analytics, and autonomous logistics orchestration into a unified enterprise equipment mobility ecosystem.

---

# 20. Enterprise Design Note

**Medical Equipment Transport Management** is an **enterprise Medical Equipment Logistics capability** responsible for coordinating, dispatching, tracking, delivering, and governing the movement of movable medical equipment across healthcare facilities. It owns equipment transport requests, dispatch operations, transport status, movement history, electronic handovers, equipment logistics, and transport analytics. It **does not** own equipment maintenance, preventive maintenance scheduling, asset lifecycle management, procurement, or biomedical repair activities, although it collaborates closely with those capabilities.

Ownership is intentionally separated across enterprise services:

- **Medical Equipment Transport Management Service** owns equipment movement workflows, transport prioritization, dispatching, transport tracking, handovers, logistics coordination, and equipment movement analytics.
- **Enterprise Asset Management (EAM)** owns the enterprise asset registry, ownership records, lifecycle management, depreciation, replacement planning, and capital asset governance.
- **Computerized Maintenance Management System (CMMS)** owns preventive maintenance schedules, maintenance work orders, calibration schedules, repair history, and maintenance compliance.
- **Biomedical Engineering Management System** owns device servicing, inspections, performance verification, recalls, safety testing, regulatory compliance, and technical acceptance for clinical use.
- **Real-Time Location System (RTLS)** owns continuous location tracking for equipment, transport personnel, and movable clinical assets.
- **Hospital Information System (HIS)** owns patient encounters, clinical orders, department information, and patient context when equipment is associated with patient care.
- **Environmental Services Management** owns cleaning, disinfection, and environmental readiness workflows before equipment returns to clinical use.
- **Sterile Processing System** owns sterilization workflows for reusable medical devices and instruments requiring sterile reprocessing.
- **Notification Service** owns equipment request notifications, dispatch alerts, delivery confirmations, maintenance coordination alerts, and operational communications.
- **Audit Service** owns immutable audit trails, transport histories, electronic handovers, equipment movement records, approvals, and governance evidence.

### FHIR Resources

Medical Equipment Transport Management interoperates with clinical and operational systems using HL7 FHIR resources to coordinate equipment logistics while maintaining traceability and patient safety.

- **Device** – Represents the medical equipment being transported, including manufacturer, model, serial number, operational status, and identifiers.
- **DeviceDefinition** – Represents standardized definitions, classifications, specifications, and approved device types used to validate transport and deployment.
- **Location** – Represents equipment pools, wards, operating theatres, ICUs, diagnostic departments, biomedical workshops, storage areas, and delivery destinations.
- **Task** – Represents transport requests, dispatcher assignments, equipment pickups, deliveries, returns, cleaning requests, and logistics activities.
- **Practitioner** – Represents transport technicians, biomedical engineers, nurses, clinical engineers, dispatchers, and other personnel involved in equipment movement.
- **PractitionerRole** – Represents equipment transport, biomedical engineering, nursing, central equipment pool, environmental services, and logistics coordination roles.
- **Encounter** – Represents the patient encounter when equipment movement is directly associated with an individual patient's care.
- **Patient** – References the patient when equipment is assigned to or transported specifically for that patient's treatment.
- **Communication** – Supports dispatch notifications, delivery confirmations, maintenance alerts, cleaning coordination, and multidisciplinary communications.
- **DocumentReference** – Stores transport records, handover documentation, equipment inspection reports, cleaning verification, delivery confirmations, and logistics documentation.
- **Observation** – Represents battery level, operational readiness, calibration verification, equipment inspection findings, environmental conditions, and transport quality observations.
- **Measure** – Represents logistics KPIs including transport response time, equipment utilization, delivery performance, asset availability, and equipment turnaround metrics.
- **MeasureReport** – Represents executive logistics dashboards, equipment utilization reports, transport scorecards, asset movement analytics, and enterprise equipment logistics performance summaries.
- **Organization** – Represents hospitals, biomedical engineering departments, central equipment pools, clinical departments, vendors, and service providers.
- **Provenance** – Provides a complete audit trail for transport requests, dispatcher decisions, equipment handovers, RTLS updates, cleaning verification, delivery confirmation, and governance activities.
- **Identifier** – Represents equipment identifiers, asset numbers, transport request identifiers, RTLS identifiers, maintenance identifiers, handover identifiers, and enterprise medical equipment logistics identifiers supporting complete end-to-end traceability.