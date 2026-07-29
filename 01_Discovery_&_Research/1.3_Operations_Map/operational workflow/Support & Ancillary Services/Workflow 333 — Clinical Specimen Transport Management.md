
# 1. Workflow Overview

## Purpose

The **Clinical Specimen Transport Management** workflow governs the collection handoff, packaging, labeling, tracking, transportation, chain of custody, environmental monitoring, delivery, and receipt of clinical specimens within the healthcare enterprise. It ensures that specimens are transported safely, accurately, and within required turnaround times while preserving specimen integrity, maintaining regulatory compliance, and supporting reliable laboratory diagnostics.

The workflow coordinates specimen movement between inpatient units, outpatient clinics, emergency departments, operating theatres, intensive care units, laboratories, blood banks, pathology departments, microbiology laboratories, molecular diagnostics, and external reference laboratories. It integrates with Laboratory Information Systems (LIS), Hospital Information Systems (HIS), pneumatic tube systems, courier management, RTLS, and laboratory automation.

Clinical Specimen Transport Management serves as the enterprise capability responsible for governing the complete lifecycle of clinical specimen transportation.

Unlike **Internal Patient Transport Management**, which governs movement of patients, this workflow governs the **movement of diagnostic specimens while ensuring traceability, environmental compliance, specimen integrity, and uninterrupted chain of custody**.

The workflow begins when a specimen is released for transport after collection.

---

# 2. Business Objectives

- Preserve specimen integrity.
- Ensure complete chain of custody.
- Reduce specimen transport delays.
- Improve laboratory turnaround time.
- Minimize specimen loss.
- Ensure regulatory compliance.
- Improve patient safety.
- Optimize transport resources.
- Support laboratory automation.
- Enable enterprise specimen logistics analytics.

---

# 3. Workflow Trigger

The workflow begins after:

- Specimen collection completed.
- Laboratory order generated.
- Additional specimen requested.
- STAT specimen requested.
- Blood bank specimen collected.
- Pathology specimen collected.
- Microbiology specimen collected.
- External laboratory referral initiated.
- Specimen recollection completed.
- Point-of-care specimen requires laboratory processing.

Common specimen categories include:

- Blood
- Serum
- Plasma
- Whole Blood
- Urine
- Stool
- Sputum
- Swab
- Tissue Biopsy
- Histopathology Specimen
- Cytology Specimen
- CSF
- Pleural Fluid
- Synovial Fluid
- Bone Marrow
- Molecular Diagnostics Sample
- Genetic Testing Sample
- Blood Culture
- COVID/Respiratory Samples
- Frozen Specimens

---

# 4. Actors

## Primary Actors

- Specimen Collection Staff
- Specimen Transport Technician

## Supporting Actors

- Nurse
- Phlebotomist
- Laboratory Technician
- Laboratory Reception Staff
- Pathologist
- Microbiologist
- Blood Bank Staff
- Courier Coordinator
- Infection Prevention Team
- Quality Manager

## External Actors

- External Laboratory Courier
- Reference Laboratory
- Public Health Laboratory
- Diagnostic Partners

---

## Supporting Systems

- Clinical Specimen Transport Management Service
- Laboratory Information System (LIS)
- Hospital Information System (HIS)
- Barcode & Labeling System
- Pneumatic Tube System
- Courier Management System
- Real-Time Location System (RTLS)
- Temperature Monitoring System
- Notification Service
- Audit Service

---

# 5. Preconditions

- Laboratory order exists.
- Specimen correctly collected.
- Patient identity verified.
- Specimen labeled according to policy.
- Transport container available.
- Transport protocols defined.

---

# 6. Inputs

## Patient Information

- Patient Identifier
- Encounter Identifier
- Ordering Provider
- Clinical Priority

---

## Specimen Information

- Specimen Identifier
- Specimen Type
- Collection Time
- Collector
- Volume
- Container Type
- Preservation Requirements

---

## Transport Information

- Pickup Location
- Destination Laboratory
- Transport Priority
- Courier Assignment
- Estimated Delivery Time

---

## Environmental Information

- Required Temperature
- Light Protection
- Frozen Transport
- Biohazard Classification
- Chain-of-Custody Requirements

---

# 7. High-Level Workflow

```
Complete specimen collection
           ↓
Verify labeling and packaging
           ↓
Determine transport priority
           ↓
Assign transport method
           ↓
Track specimen movement
           ↓
Deliver to laboratory
           ↓
Verify laboratory receipt
           ↓
Generate logistics analytics
```

---

# 8. Detailed Process Steps

## Step 1

The specimen becomes ready for transport.

Requests may originate from:

- Inpatient Ward
- Emergency Department
- ICU
- Operating Theatre
- Outpatient Clinic
- Blood Bank
- Radiology
- Procedure Rooms
- Phlebotomy Center

A transport request is created.

---

## Step 2

Specimen verification is completed.

Verification includes:

- Patient identification
- Barcode validation
- Label completeness
- Collection time verification
- Specimen type validation
- Container verification
- Clinical priority verification

Specimen readiness is confirmed.

---

## Step 3

Packaging and transport requirements are validated.

Validation includes:

- Leak-proof packaging
- Biohazard labeling
- Temperature control
- Light protection
- Triple packaging (where required)
- Frozen transport
- Dry ice requirements
- Chain-of-custody documentation

Transport compliance is confirmed.

---

## Step 4

Transport resources are assigned.

Assignment considers:

- STAT priority
- Routine priority
- Pneumatic tube eligibility
- Dedicated courier
- Manual transport
- External courier
- Hazardous material restrictions

Transport assignment is completed.

---

## Step 5

Specimen transportation is executed.

Activities include:

- Pickup confirmation
- Barcode scanning
- Time recording
- Route monitoring
- Temperature monitoring
- Chain-of-custody updates
- Exception monitoring

Movement is continuously tracked.

---

## Step 6

Laboratory receipt is confirmed.

Receiving staff verify:

- Barcode
- Specimen integrity
- Temperature compliance
- Container condition
- Documentation
- Delivery time

Specimen acceptance is recorded.

---

## Step 7

Exceptions are managed.

Potential issues include:

- Delayed delivery
- Temperature excursion
- Damaged container
- Leaking specimen
- Missing documentation
- Label mismatch

Corrective actions are initiated.

---

## Step 8

Enterprise specimen logistics governance is completed.

Turnaround metrics,  
transport quality,  
chain-of-custody reports,  
specimen integrity indicators,  
and logistics dashboards are updated.

---

# 9. Decision Points

- Is patient identification correct?
- Is specimen labeling complete?
- Is STAT transport required?
- Can the specimen use pneumatic tube transport?
- Are environmental requirements satisfied?
- Has the specimen exceeded transport time limits?
- Can the laboratory accept the specimen?
- Is recollection required?

---

# 10. Business Rules

- Every specimen shall have a unique enterprise identifier.
- Barcode verification shall occur before transport.
- Chain of custody shall be maintained throughout transport.
- Temperature-sensitive specimens shall be continuously protected according to laboratory policy.
- Specimen transport shall comply with biosafety regulations.
- Laboratory receipt shall be electronically acknowledged.
- Transport exceptions shall be documented.
- Every transport activity shall be fully auditable.

---

# 11. Exception Scenarios

- Barcode unreadable.
- Label mismatch.
- Specimen leakage.
- Container damaged.
- Temperature excursion.
- Pneumatic tube failure.
- Courier unavailable.
- Laboratory rejects specimen.
- Specimen lost during transport.
- Enterprise integration failure.

---

# 12. Outputs

- Specimen Transport Record
- Chain-of-Custody Record
- Laboratory Receipt Confirmation
- Temperature Compliance Record
- Exception Report
- Transport Performance Report
- Audit Record

---

# 13. Systems Involved

- Clinical Specimen Transport Management Service
- Laboratory Information System (LIS)
- Hospital Information System (HIS)
- Barcode & Labeling System
- Pneumatic Tube System
- Courier Management System
- Real-Time Location System (RTLS)
- Temperature Monitoring System
- Notification Service
- Audit Service

---

# 14. Documents Generated

- Specimen Transport Request
- Chain-of-Custody Form
- Courier Manifest
- Laboratory Receipt Record
- Temperature Log
- Specimen Exception Report
- Logistics Performance Report
- Clinical Specimen Transport Audit Log

---

# 15. Notifications

### Internal

- Specimen Ready for Pickup
- Courier Assigned
- STAT Specimen Alert
- Specimen Received
- Delivery Delayed
- Temperature Excursion
- Laboratory Rejection
- Transport Completed

### External

- External Laboratory Shipment Notification
- Courier Dispatch Confirmation
- Public Health Laboratory Notification (where applicable)

---

# 16. KPIs

### Transport Performance

- Average Specimen Pickup Time
- Average Transport Time
- Laboratory Receipt Time
- STAT Delivery Performance

### Quality

- Specimen Integrity Rate
- Specimen Rejection Rate
- Temperature Compliance Rate
- Chain-of-Custody Compliance

### Operational Performance

- Pneumatic Tube Utilization
- Courier Utilization
- Lost Specimen Rate
- Delayed Transport Rate

### Laboratory Performance

- Pre-Analytical Turnaround Time
- Specimen Acceptance Rate
- Recollection Rate
- Laboratory Processing Readiness

### Governance

- Audit Compliance
- Barcode Verification Compliance
- Packaging Compliance
- Enterprise Specimen Logistics Score

---

# 17. Pain Points (Current State)

- Specimen transport is frequently coordinated using phone calls, paper logs, or manual courier requests, reducing visibility into specimen status.
- Chain-of-custody documentation is often incomplete, especially during handoffs between departments and external laboratories.
- Temperature-sensitive specimens may not be continuously monitored during transport, risking compromised diagnostic quality.
- STAT specimens compete with routine specimens because transport prioritization is often manual.
- Pneumatic tube systems are not consistently integrated with laboratory workflows or specimen tracking.
- Specimen rejection due to labeling errors, delayed transport, or improper packaging increases recollection rates and delays patient care.
- Courier locations and estimated delivery times are often unavailable in real time.
- Laboratory staff have limited visibility into incoming specimen volumes, affecting workload planning.
- Executive leadership lacks enterprise-wide logistics metrics for pre-analytical laboratory performance.
- Regulatory inspections require manual review of transport records, environmental logs, and chain-of-custody documentation.

---

# 18. UX Opportunities

- **Enterprise Specimen Logistics Dashboard** displaying live specimen queues, transport status, courier locations, laboratory workload, and transport delays.
- **Mobile Courier Application** supporting barcode scanning, pickup confirmation, GPS/RTLS navigation, temperature capture, and chain-of-custody signatures.
- **Collection Station Workspace** providing label verification, packaging guidance, specimen readiness validation, and automated transport requests.
- **Laboratory Receiving Dashboard** showing inbound specimens, estimated arrival times, STAT priorities, environmental alerts, and acceptance workflows.
- **Temperature Compliance Dashboard** monitoring cold-chain performance, excursion alerts, frozen specimen transport, and corrective actions.
- **Courier Performance Dashboard** tracking pickup times, delivery times, workload distribution, and route optimization.
- **Executive Laboratory Logistics Dashboard** correlating transport performance with laboratory turnaround time, specimen rejection, recollection rates, and patient care delays.
- **Pneumatic Tube Operations Dashboard** displaying tube availability, system health, transport queues, failures, and routing status.
- **Exception Management Workspace** consolidating transport delays, rejected specimens, damaged containers, and corrective actions.
- **Enterprise Search** supporting retrieval by specimen ID, patient, laboratory order, courier, collection location, destination, or transport status.

---

# 19. Future Automation Opportunities

- AI-powered dispatch automatically selecting the fastest and safest transport method based on specimen type, urgency, destination, temperature requirements, and current logistics conditions.
- IoT-enabled smart specimen containers continuously monitoring temperature, vibration, shock, humidity, and chain-of-custody throughout transport.
- RTLS and indoor navigation dynamically optimizing courier routes while avoiding congestion and prioritizing STAT deliveries.
- Autonomous mobile robots transporting specimens between wards and laboratories while integrating with elevator and corridor management systems.
- AI copilots assisting laboratory staff by predicting incoming workload, recommending resource allocation, and identifying specimens at risk of exceeding turnaround targets.
- Predictive analytics identifying transport bottlenecks, recurrent specimen rejection causes, and opportunities to improve pre-analytical quality.
- Computer vision verifying specimen packaging, label placement, and container integrity before dispatch.
- Enterprise interoperability automatically synchronizing specimen logistics with LIS, HIS, pathology, microbiology, blood bank, courier systems, and laboratory automation.
- Smart pneumatic tube systems automatically selecting optimal routing while monitoring transport conditions for sensitive specimens.
- **Enterprise Intelligent Specimen Logistics Platform** integrating AI dispatch, IoT-enabled cold-chain monitoring, RTLS, robotics, predictive laboratory analytics, and intelligent logistics orchestration into a unified diagnostic specimen transport ecosystem.

---

# 20. Enterprise Design Note

**Clinical Specimen Transport Management** is an **enterprise Diagnostic Specimen Logistics capability** responsible for coordinating, tracking, and governing the movement of clinical specimens from collection to laboratory receipt. It owns transport requests, specimen logistics, chain-of-custody management, transport status, environmental monitoring during transport, exception handling, and logistics analytics. It **does not** own laboratory testing, specimen collection procedures, diagnostic interpretation, laboratory accessioning, or courier fleet management, although it orchestrates transport across these collaborating services.

Ownership is intentionally separated across enterprise services:

- **Clinical Specimen Transport Management Service** owns transport workflows, transport prioritization, chain of custody, specimen tracking, transport monitoring, logistics coordination, exception management, and transport analytics.
- **Laboratory Information System (LIS)** owns laboratory orders, specimen accessioning, specimen acceptance/rejection, testing workflows, laboratory processing, and diagnostic reporting.
- **Hospital Information System (HIS)** owns patient demographics, encounters, clinical orders, provider information, and patient identity used during specimen transport.
- **Barcode & Labeling System** owns barcode generation, specimen labeling, unique specimen identification, and label validation.
- **Pneumatic Tube System** owns automated intra-hospital specimen transport infrastructure, routing, carrier status, and equipment health.
- **Courier Management System** owns courier scheduling, external transport operations, vehicle dispatch, route execution, and external shipment tracking.
- **Real-Time Location System (RTLS)** owns real-time tracking of transport staff, specimen carriers (where equipped), and movable logistics assets.
- **Temperature Monitoring System** owns continuous environmental monitoring, cold-chain compliance, excursion detection, and temperature audit records.
- **Notification Service** owns transport alerts, pickup notifications, delivery confirmations, delay alerts, exception notifications, and stakeholder communications.
- **Audit Service** owns immutable audit trails, chain-of-custody histories, transport events, environmental monitoring records, approvals, and governance evidence.

### FHIR Resources

Clinical Specimen Transport Management interoperates closely with diagnostic and clinical systems using HL7 FHIR resources to ensure traceable and interoperable specimen logistics.

- **Patient** – Represents the patient from whom the specimen was collected and provides the primary identity linking transport to clinical care.
- **Encounter** – Represents the inpatient, outpatient, emergency, or procedural encounter associated with specimen collection and transport.
- **ServiceRequest** – Represents the laboratory or diagnostic order authorizing specimen collection and transport.
- **Specimen** – Represents the clinical specimen, including type, collection details, container information, preservation requirements, and transport status.
- **Task** – Represents transport requests, courier assignments, specimen pickup, delivery, laboratory receipt, exception handling, and chain-of-custody activities.
- **Location** – Represents collection locations, transport staging areas, pneumatic tube stations, laboratories, blood banks, pathology departments, and external reference laboratories.
- **Practitioner** – Represents nurses, phlebotomists, laboratory personnel, couriers, transport technicians, and clinicians involved in specimen handling.
- **PractitionerRole** – Represents collection staff, laboratory staff, courier personnel, pathology staff, microbiology staff, and logistics coordinators.
- **Observation** – Represents transport temperature readings, environmental monitoring, specimen integrity checks, packaging verification, and other transport quality observations.
- **Communication** – Supports pickup notifications, delivery confirmations, laboratory alerts, exception notifications, STAT specimen coordination, and multidisciplinary communication.
- **DocumentReference** – Stores chain-of-custody records, courier manifests, transport documentation, temperature logs, exception reports, and logistics records.
- **Measure** – Represents logistics KPIs including transport turnaround time, specimen rejection rate, temperature compliance, chain-of-custody compliance, and courier performance.
- **MeasureReport** – Represents executive logistics dashboards, laboratory transport scorecards, operational benchmarking, and enterprise specimen logistics performance reports.
- **Organization** – Represents hospitals, laboratories, pathology departments, blood banks, courier organizations, and external diagnostic partners.
- **Provenance** – Provides a complete audit trail for specimen collection handoff, transport assignments, barcode scans, chain-of-custody events, laboratory receipt, environmental monitoring, and governance activities.
- **Identifier** – Represents specimen identifiers, transport request identifiers, courier identifiers, chain-of-custody identifiers, shipment identifiers, laboratory order identifiers, and enterprise specimen logistics identifiers supporting complete end-to-end traceability.