
# 1. Workflow Overview

## Purpose

The **Housekeeping Request Management** workflow governs the creation, prioritization, assignment, execution, monitoring, verification, and closure of housekeeping service requests across the healthcare enterprise. It ensures that patient care areas, operating rooms, intensive care units, outpatient departments, laboratories, public areas, offices, isolation rooms, and support facilities receive timely environmental cleaning and housekeeping services while maintaining infection prevention standards, operational efficiency, regulatory compliance, and patient safety.

The workflow supports routine cleaning, discharge cleaning, terminal cleaning, emergency spill response, isolation room decontamination, operating room turnover, waste removal requests, linen-related housekeeping requests, public area maintenance, and ad hoc housekeeping services. It coordinates activities between clinical departments, housekeeping supervisors, environmental services (EVS), infection prevention teams, facilities management, and bed management.

Housekeeping Request Management serves as the enterprise operational capability responsible for managing the complete lifecycle of housekeeping service requests.

Unlike **Long-Term Care & Home Care Coordination Management**, which coordinates ongoing patient care outside acute settings, Housekeeping Request Management focuses on **environmental service request intake, prioritization, workforce assignment, execution, quality verification, and operational tracking**.

The workflow begins when a housekeeping service request is generated.

---

# 2. Business Objectives

- Ensure timely housekeeping service delivery.
- Improve environmental cleanliness.
- Support infection prevention and control.
- Reduce room turnaround time.
- Improve bed availability.
- Standardize housekeeping operations.
- Optimize housekeeping workforce utilization.
- Improve patient satisfaction.
- Enhance operational visibility.
- Ensure environmental regulatory compliance.

---

# 3. Workflow Trigger

The workflow begins after:

- Patient discharge.
- Bed becomes vacant.
- Routine scheduled cleaning.
- Emergency spill reported.
- Isolation patient discharged.
- Operating room case completed.
- Public area cleaning requested.
- Department requests housekeeping.
- Infection prevention requests enhanced cleaning.
- Environmental inspection identifies cleaning deficiencies.

Common request categories include:

- Routine Room Cleaning
- Patient Discharge Cleaning
- Terminal Cleaning
- Isolation Room Cleaning
- Operating Room Turnover Cleaning
- Emergency Biohazard Spill Cleanup
- Public Area Cleaning
- Office Cleaning
- Bathroom Cleaning
- Waste Removal
- High-Touch Surface Disinfection
- Event-Based Cleaning
- Deep Cleaning
- Special Infection Control Cleaning

---

# 4. Actors

## Primary Actors

- Housekeeping Staff (Environmental Services Technician)

## Supporting Actors

- Housekeeping Supervisor
- Infection Prevention Officer
- Bed Management Coordinator
- Nursing Staff
- Facilities Manager
- Environmental Services Manager
- Quality Officer

## External Actors

- Patient
- Visitors
- External Cleaning Contractors (where applicable)

---

## Supporting Systems

- Housekeeping Request Management Service
- Electronic Medical Record (EMR)
- Bed Management System
- Environmental Services Management System
- Facilities Management System
- Workforce Management System
- Infection Prevention System
- Clinical Decision Support System (CDSS)
- Notification Service
- Audit Service

---

# 5. Preconditions

- Housekeeping service available.
- Area or room identified.
- Request source authenticated.
- Cleaning protocols defined.
- Required cleaning resources available.
- Workforce available.

---

# 6. Inputs

## Request Information

- Request Type
- Priority
- Requesting Department
- Request Time
- Special Instructions

---

## Location Information

- Building
- Floor
- Department
- Room Number
- Bed Number
- Isolation Status

---

## Operational Information

- Staff Availability
- Cleaning Equipment
- PPE Requirements
- Cleaning Supplies
- Infection Control Requirements

---

## Clinical Information (where applicable)

- Isolation Category
- Infection Precautions
- Biohazard Status
- Terminal Cleaning Requirement

---

# 7. High-Level Workflow

```
Housekeeping request generated
              ↓
Validate request
              ↓
Determine priority
              ↓
Assign housekeeping staff
              ↓
Perform cleaning service
              ↓
Verify cleaning completion
              ↓
Update operational systems
              ↓
Close request
```

---

# 8. Detailed Process Steps

## Step 1

A housekeeping request is initiated.

Requests may originate from:

- Nursing unit
- Bed management
- Operating room
- Infection prevention
- Facilities
- Outpatient department
- Automated discharge workflow

The request is recorded.

---

## Step 2

The request is validated.

Validation includes:

- Room identification
- Cleaning category
- Isolation precautions
- Biohazard requirements
- Special cleaning protocols

Incomplete requests are returned.

---

## Step 3

The request is prioritized.

Priority considers:

- Patient discharge
- Emergency spill
- Infection risk
- Operating room turnover
- Bed demand
- Regulatory requirements

Priority level is assigned.

---

## Step 4

The request is assigned.

Assignment considers:

- Staff availability
- Workload
- Skill requirements
- Isolation training
- Geographic proximity
- Shift schedule

Assignment is confirmed.

---

## Step 5

Cleaning activities are performed.

Activities may include:

- Surface cleaning
- Floor cleaning
- Waste removal
- Linen collection
- Bathroom sanitization
- Equipment cleaning
- Terminal disinfection
- High-touch surface disinfection

Cleaning follows organizational protocols.

---

## Step 6

Cleaning quality is verified.

Verification may include:

- Supervisor inspection
- Infection prevention review
- Cleaning checklist validation
- ATP or environmental testing (where applicable)
- Digital sign-off

Deficiencies trigger rework.

---

## Step 7

Operational systems are updated.

Updates include:

- Room status
- Bed availability
- Cleaning completion time
- Staff productivity
- Infection control clearance

Dependent workflows continue.

---

## Step 8

The request is closed.

Closure includes:

- Completion confirmation
- Timestamp recording
- Quality verification
- Audit logging

Workflow completed.

---

# 9. Decision Points

- Is the request complete?
- Does the request involve an isolation room?
- Is emergency response required?
- Is supervisor verification required?
- Did cleaning pass quality inspection?
- Should the room be released for occupancy?
- Is re-cleaning required?
- Can the request be closed?

---

# 10. Business Rules

- Every housekeeping request shall have a defined priority.
- Isolation and terminal cleaning shall follow approved infection prevention protocols.
- Discharge cleaning shall be completed before room release.
- Cleaning completion shall require documentation.
- Quality verification shall be mandatory for designated cleaning categories.
- Staff assignments shall consider competency and workload.
- Every request shall remain traceable until closure.
- Every housekeeping activity shall be fully auditable.

---

# 11. Exception Scenarios

- Incorrect room identified.
- Staff unavailable.
- Cleaning supplies unavailable.
- Biohazard escalation required.
- Isolation protocol changes.
- Cleaning quality failure.
- Equipment malfunction.
- Emergency reprioritization.
- Duplicate request.
- Enterprise integration failure.

---

# 12. Outputs

- Housekeeping Work Order
- Cleaning Completion Record
- Quality Inspection Report
- Room Readiness Status
- Bed Release Notification
- Productivity Report
- Audit Record

---

# 13. Systems Involved

- Housekeeping Request Management Service
- Electronic Medical Record (EMR)
- Bed Management System
- Environmental Services Management System
- Facilities Management System
- Workforce Management System
- Infection Prevention System
- Clinical Decision Support System (CDSS)
- Notification Service
- Audit Service

---

# 14. Documents Generated

- Housekeeping Request
- Cleaning Checklist
- Terminal Cleaning Record
- Isolation Cleaning Record
- Supervisor Inspection Report
- Cleaning Completion Certificate
- Housekeeping Audit Log

---

# 15. Notifications

### Internal

- New Housekeeping Request
- High Priority Cleaning Alert
- Emergency Spill Alert
- Request Assigned
- Cleaning Completed
- Quality Inspection Required
- Room Released
- Request Closed

### External

- Department Cleaning Complete Notification
- Bed Management Room Ready Notification
- Facilities Escalation Request (if required)

---

# 16. KPIs

### Operational Performance

- Average Response Time
- Average Cleaning Completion Time
- Room Turnaround Time
- Staff Utilization Rate

### Quality Performance

- Cleaning Quality Pass Rate
- Re-cleaning Rate
- Environmental Inspection Score
- Infection Control Compliance

### Patient Experience

- Patient Satisfaction with Cleanliness
- Public Area Cleanliness Score
- Complaint Resolution Time

### Resource Performance

- Cleaning Supply Utilization
- Equipment Availability
- Workforce Productivity
- Overtime Utilization

### Governance

- Audit Compliance
- Environmental Regulatory Compliance
- Terminal Cleaning Compliance
- Housekeeping SLA Compliance

---

# 17. Pain Points (Current State)

- Housekeeping requests are often submitted through phone calls, paper logs, or multiple disconnected systems, resulting in delayed response and poor visibility.
- Bed management teams frequently lack real-time awareness of cleaning progress, delaying patient admissions and transfers.
- Request prioritization is commonly manual, making it difficult to consistently distinguish routine cleaning from urgent discharge or isolation cleaning.
- Environmental Services supervisors have limited real-time visibility into workforce distribution, productivity, and request backlogs.
- Cleaning protocols for isolation rooms and high-risk infectious cases are difficult to verify without standardized digital workflows.
- Duplicate requests for the same room are common due to lack of centralized request tracking.
- Cleaning quality inspections are frequently paper-based and difficult to audit longitudinally.
- Infection prevention teams often lack immediate confirmation that enhanced cleaning requirements have been completed.
- Executive leadership has limited enterprise insight into room turnaround performance, housekeeping efficiency, and environmental quality metrics.
- Regulatory inspections require manual reconstruction of cleaning histories across multiple operational systems.

---

# 18. UX Opportunities

- **Housekeeping Operations Workspace** providing a centralized view of all housekeeping requests, priorities, assignments, execution status, and quality inspections.
- **Real-Time Cleaning Command Center** displaying live room status, discharge cleaning queues, isolation rooms, operating room turnover requests, and housekeeping workload.
- **Interactive Facility Map** visualizing cleaning requests geographically across buildings, floors, wards, operating rooms, outpatient areas, and public spaces.
- **Housekeeping Mobile App** enabling staff to receive assignments, navigate to locations, complete digital checklists, capture photographs, scan QR codes, and close work orders.
- **Supervisor Operations Dashboard** monitoring productivity, response times, staff utilization, overdue requests, and quality inspection outcomes.
- **Bed Readiness Dashboard** integrating with Bed Management to automatically display rooms awaiting cleaning, in progress, quality verification, and ready for occupancy.
- **Quality Inspection Workspace** supporting standardized cleaning checklists, infection prevention verification, environmental audits, and corrective actions.
- **Executive Environmental Services Dashboard** presenting SLAs, room turnaround times, cleaning quality, workforce utilization, infection control compliance, and operational KPIs.
- **Supply Monitoring Dashboard** tracking cleaning chemical inventory, PPE availability, equipment readiness, and replenishment needs.
- **Enterprise Search** supporting retrieval by room, request number, building, cleaning category, staff member, supervisor, infection status, or completion status.

---

# 19. Future Automation Opportunities

- AI-powered prioritization automatically ranking housekeeping requests based on patient flow, infection risk, bed demand, operating room schedules, and organizational SLAs.
- Machine learning models predicting housekeeping workload, discharge cleaning demand, staffing requirements, and peak operational periods.
- Intelligent workforce optimization dynamically assigning Environmental Services staff based on location, competency, workload, travel distance, and real-time demand.
- IoT-enabled room sensors automatically detecting room vacancy, occupancy changes, waste bin levels, restroom usage, and triggering housekeeping requests.
- Autonomous service robots supporting floor cleaning, UV-C disinfection, environmental monitoring, and repetitive cleaning tasks under human supervision.
- Computer vision systems verifying cleaning completion, PPE compliance, room readiness, and environmental safety using privacy-preserving analytics.
- Generative AI assisting supervisors by summarizing shift performance, generating quality reports, identifying recurring operational issues, and recommending staffing improvements.
- Predictive maintenance integration proactively identifying cleaning equipment failures and scheduling maintenance before operational disruptions occur.
- Enterprise analytics correlating housekeeping performance with infection rates, patient satisfaction, bed utilization, operating room efficiency, and hospital throughput.
- **Enterprise Intelligent Environmental Services Platform** integrating housekeeping operations, infection prevention, workforce optimization, IoT monitoring, robotics, predictive analytics, AI-assisted supervision, and enterprise operational intelligence into a unified environmental services ecosystem.

---

# 20. Enterprise Design Note

**Housekeeping Request Management** is an **enterprise Environmental Services Operations capability** responsible for receiving, validating, prioritizing, assigning, tracking, verifying, and closing housekeeping service requests across the healthcare enterprise. It owns the housekeeping request lifecycle, operational work orders, workforce assignment, cleaning execution tracking, quality verification workflows, and room readiness status updates. It **does not** own infection prevention policies, bed allocation decisions, facilities maintenance, waste disposal operations, or environmental compliance governance.

Ownership is intentionally separated across enterprise services:

- **Housekeeping Request Management Service** owns housekeeping request intake, prioritization, work order management, staff assignment, execution tracking, quality verification, request closure, and room readiness updates.
- **Environmental Services Management System** owns housekeeping operational standards, cleaning protocols, workforce administration, productivity reporting, and operational governance.
- **Bed Management System** owns bed assignment, patient placement, occupancy management, and admission readiness decisions.
- **Facilities Management System** owns building infrastructure, maintenance work orders, engineering services, utilities, and non-housekeeping facility operations.
- **Infection Prevention System** owns infection control policies, isolation protocols, enhanced cleaning standards, outbreak management, and environmental surveillance.
- **Electronic Medical Record (EMR)** owns patient clinical information, encounter data, discharge status, isolation orders, and clinical documentation that may trigger housekeeping activities.
- **Workforce Management System** owns staff scheduling, shift planning, competency records, attendance, and labor allocation.
- **Clinical Decision Support System (CDSS)** owns infection prevention alerts, environmental cleaning recommendations, isolation-related guidance, and operational decision support.
- **Notification Service** owns housekeeping alerts, assignment notifications, supervisor escalations, room readiness notifications, and stakeholder communications.
- **Audit Service** owns immutable audit trails, housekeeping history, cleaning verification records, quality inspection history, documentation revisions, and regulatory compliance evidence.

### FHIR Resources

Housekeeping Request Management is primarily an operational support capability that interoperates with clinical systems through selected HL7 FHIR resources.

- **Patient** – Represents the patient occupying the room when housekeeping activities are associated with patient discharge, transfer, or isolation status.
- **Encounter** – Represents the patient encounter associated with room occupancy, discharge, transfer, or environmental service requests.
- **Task** – Represents housekeeping work orders, cleaning assignments, supervisor reviews, quality inspections, re-cleaning activities, and request lifecycle management.
- **Location** – Represents patient rooms, operating rooms, isolation rooms, outpatient clinics, public areas, wards, buildings, and other physical locations requiring housekeeping services.
- **ServiceRequest** – Represents requests initiated by clinical or operational departments for housekeeping, terminal cleaning, enhanced environmental cleaning, or special cleaning services.
- **Practitioner** – Represents housekeeping supervisors, infection prevention officers, environmental services managers, and authorized personnel responsible for oversight and verification.
- **PractitionerRole** – Represents housekeeping staff, environmental services supervisors, infection prevention roles, and operational responsibilities within the organization.
- **Organization** – Represents hospitals, environmental services departments, contracted housekeeping providers, and affiliated healthcare facilities.
- **DocumentReference** – Stores digital cleaning checklists, terminal cleaning records, quality inspection reports, supervisor sign-offs, environmental audit reports, and housekeeping documentation.
- **Communication** – Supports housekeeping notifications, assignment alerts, room readiness notifications, supervisor escalations, and coordination between operational and clinical departments.
- **Provenance** – Provides a complete audit trail for request creation, prioritization, assignments, cleaning completion, quality inspections, approvals, documentation revisions, and governance activities.
- **Identifier** – Represents housekeeping request identifiers, work order identifiers, cleaning activity identifiers, inspection identifiers, room readiness identifiers, and enterprise environmental services tracking identifiers supporting complete end-to-end operational traceability.