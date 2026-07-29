
# 1. Workflow Overview

## Purpose

The **Hospitality Service Request Management** workflow governs the intake, prioritization, assignment, fulfillment, tracking, escalation, and closure of non-clinical hospitality service requests across the healthcare enterprise. It enables patients, families, caregivers, visitors, and clinical staff to request hospitality-related services while ensuring timely, high-quality, patient-centered service delivery.

Hospitality services improve the overall care experience by supporting comfort, convenience, dignity, and well-being throughout the patient journey. Requests may include patient amenities, room comfort adjustments, visitor assistance, concierge services, religious accommodations, comfort items, hospitality kits, accommodation coordination, meal-related support (outside clinical nutrition workflows), entertainment requests, and special patient experience services.

The workflow coordinates activities across Patient Experience, Environmental Services, Nutrition Services, Volunteer Services, Facilities Management, Security, Spiritual Care, Interpreter Services, Concierge Services, Housekeeping, and Hospitality Operations.

Hospitality Service Request Management serves as the enterprise capability responsible for governing the complete lifecycle of hospitality service requests.

Unlike **Nutrition Management**, **Environmental Services**, or **Facilities Management**, which execute specialized operational services, this workflow governs the **request orchestration, prioritization, coordination, fulfillment tracking, and service experience** across hospitality-related functions.

The workflow begins whenever a hospitality service request is submitted.

---

# 2. Business Objectives

- Improve patient comfort and satisfaction.
- Enhance family and visitor experience.
- Standardize hospitality service delivery.
- Reduce request fulfillment times.
- Improve coordination across support departments.
- Ensure equitable access to hospitality services.
- Improve operational transparency.
- Optimize hospitality resource utilization.
- Support patient-centered care.
- Enable enterprise hospitality analytics.

---

# 3. Workflow Trigger

The workflow begins after:

- Patient submits a hospitality request.
- Family requests support services.
- Nurse submits comfort request.
- Patient Experience team initiates service recovery.
- Concierge request received.
- VIP patient admitted.
- Spiritual care accommodation requested.
- Accessibility assistance requested.
- Visitor assistance requested.
- Patient discharge hospitality request initiated.

Common hospitality request categories include:

- Comfort Item Request
- Extra Bedding Request
- Pillow or Blanket Request
- Visitor Hospitality Support
- Family Lounge Services
- Concierge Services
- Religious Accommodation
- Patient Welcome Kit
- Entertainment Services
- Reading Materials
- Personal Hygiene Kit
- Charging Device Request
- Lost & Found Assistance
- Wheelchair for Visitors
- VIP Hospitality Services
- Accommodation Coordination

---

# 4. Actors

## Primary Actors

- Hospitality Services Coordinator
- Patient Experience Associate

## Supporting Actors

- Nurse
- Unit Clerk
- Concierge Staff
- Volunteer
- Environmental Services Staff
- Nutrition Services Staff
- Facilities Staff
- Security Officer
- Chaplain
- Interpreter
- Social Worker

## External Actors

- Patient
- Family Member
- Visitor
- Hotel Partner
- Community Hospitality Provider

---

## Supporting Systems

- Hospitality Service Request Management Service
- Hospital Information System (HIS)
- Patient Experience Platform
- Enterprise Service Request Platform
- Volunteer Services Management
- Environmental Services Management
- Facilities Management System
- Concierge Management System
- Notification Service
- Audit Service

---

# 5. Preconditions

- Patient or visitor identified.
- Hospitality catalog configured.
- Service ownership defined.
- Departments available for fulfillment.
- SLA definitions established.
- Escalation rules configured.

---

# 6. Inputs

## Request Information

- Request Identifier
- Request Category
- Priority
- Request Time
- Description
- Requested Service

---

## Patient Information

- Patient Identifier
- Encounter
- Unit
- Room
- Accessibility Requirements
- Preferred Language

---

## Fulfillment Information

- Assigned Department
- Assigned Staff
- SLA
- Estimated Completion Time
- Required Resources

---

## Operational Information

- Staff Availability
- Inventory Availability
- Room Status
- Department Capacity
- Escalation Status

---

# 7. High-Level Workflow

```
Receive hospitality request
            ↓
Classify request
            ↓
Determine responsible department
            ↓
Assign fulfillment team
            ↓
Execute requested service
            ↓
Confirm service completion
            ↓
Collect feedback
            ↓
Update enterprise hospitality dashboard
```

---

# 8. Detailed Process Steps

## Step 1

A hospitality request is received.

Requests may originate from:

- Patient bedside application
- Patient portal
- Family member
- Nursing staff
- Concierge desk
- Volunteer
- Patient Experience team
- Call center

The request is registered.

---

## Step 2

The request is classified.

Classification considers:

- Request category
- Urgency
- Patient condition
- Hospitality service type
- Department responsibility
- Required approvals
- SLA

The request priority is determined.

---

## Step 3

Responsible service provider is identified.

Possible departments include:

- Hospitality
- Housekeeping
- Facilities
- Concierge
- Volunteers
- Nutrition
- Security
- Spiritual Care

Ownership is assigned.

---

## Step 4

Service execution is coordinated.

Activities include:

- Staff assignment
- Resource reservation
- Inventory verification
- Department notification
- ETA communication

Work begins.

---

## Step 5

Hospitality service is delivered.

Examples include:

- Delivering comfort items
- Escorting visitors
- Arranging religious support
- Providing welcome amenities
- Coordinating accommodations
- Concierge assistance
- Family support services

The requested service is completed.

---

## Step 6

Completion is verified.

Verification includes:

- Patient confirmation
- Staff confirmation
- SLA compliance
- Service quality review
- Exception recording

Request completion is confirmed.

---

## Step 7

Feedback is collected.

Activities include:

- Satisfaction survey
- Patient comments
- Family feedback
- Complaint capture
- Service recovery initiation if required

Experience data is updated.

---

## Step 8

Enterprise governance is completed.

Hospitality utilization,

service quality,

patient experience,

operational dashboards,

and audit records are updated.

---

# 9. Decision Points

- Is the request valid?
- Which department owns fulfillment?
- Is inventory available?
- Does the request require escalation?
- Has the service been delivered?
- Was SLA achieved?
- Is service recovery required?
- Can the request be closed?

---

# 10. Business Rules

- Every hospitality request shall have a defined service owner.
- SLAs shall vary by request category and priority.
- Patient safety shall take precedence over hospitality requests.
- Hospitality services shall not replace clinical care.
- Patient feedback shall be recorded after service completion when applicable.
- Escalations shall follow enterprise service policies.
- Inventory consumption shall be recorded where applicable.
- Every hospitality request shall be fully auditable.

---

# 11. Exception Scenarios

- Inventory unavailable.
- Department unavailable.
- Staff unavailable.
- Request withdrawn.
- Duplicate request.
- Incorrect service assignment.
- VIP escalation.
- Patient discharged before fulfillment.
- Service delay exceeding SLA.
- Enterprise integration failure.

---

# 12. Outputs

- Hospitality Request Record
- Assignment Record
- Fulfillment Record
- Patient Feedback
- Service Recovery Record (if applicable)
- Utilization Update
- Audit Record

---

# 13. Systems Involved

- Hospitality Service Request Management Service
- Hospital Information System (HIS)
- Patient Experience Platform
- Enterprise Service Request Platform
- Volunteer Services Management
- Environmental Services Management
- Facilities Management System
- Concierge Management System
- Notification Service
- Audit Service

---

# 14. Documents Generated

- Hospitality Service Request
- Assignment Record
- Service Completion Record
- Hospitality Fulfillment Report
- Patient Feedback Summary
- Service Recovery Report
- Hospitality Performance Report
- Hospitality Service Audit Log

---

# 15. Notifications

### Internal

- Hospitality Request Received
- Request Assigned
- SLA Warning
- Service Started
- Service Completed
- Escalation Triggered
- Service Recovery Required
- Request Closed

### External

- Patient Service Confirmation
- Family Notification
- Concierge Coordination
- Community Hospitality Partner Notification
- Satisfaction Survey Invitation

---

# 16. KPIs

## Service Performance

- Average Request Response Time
- Average Fulfillment Time
- SLA Compliance Rate
- First-Time Fulfillment Rate

## Operational Performance

- Request Volume
- Department Workload
- Inventory Utilization
- Resource Availability

## Patient Experience

- Hospitality Satisfaction Score
- Service Recovery Success Rate
- Complaint Rate
- Net Promoter Score (Hospitality)

## Efficiency

- Escalation Rate
- Repeat Request Rate
- Cost per Hospitality Request
- Request Closure Time

## Governance

- Documentation Completion Rate
- Audit Compliance
- Service Quality Compliance
- Enterprise Hospitality Service Maturity Index

---

# 17. Pain Points (Current State)

- Hospitality requests are often communicated verbally or through multiple disconnected channels, resulting in missed or delayed services.
- Patients and families have limited visibility into the status of their requests.
- Departments frequently receive requests outside their ownership, requiring manual rerouting.
- Comfort items and hospitality inventory are not consistently tracked, leading to shortages or overstocking.
- Hospitality services are often measured independently from patient experience programs.
- Escalations for delayed services rely on manual follow-up.
- Concierge, volunteer, housekeeping, and patient experience teams frequently maintain separate request logs.
- VIP services require extensive manual coordination across multiple departments.
- Leadership lacks enterprise-wide insight into hospitality demand, fulfillment performance, and service quality.
- Opportunities for proactive service recovery are often missed due to fragmented operational visibility.

---

# 18. UX Opportunities

- **Enterprise Hospitality Operations Dashboard** displaying active requests, fulfillment status, SLA compliance, departmental workload, and patient satisfaction in real time.
- **Patient Hospitality Portal** enabling patients and families to request comfort items, concierge assistance, accessibility services, and hospitality amenities while tracking request progress.
- **Hospitality Coordinator Workspace** supporting intelligent request triage, assignment, SLA monitoring, and cross-department coordination.
- **Mobile Fulfillment Application** allowing hospitality staff, volunteers, and concierge personnel to receive assignments, confirm deliveries, capture photos when appropriate, and document completion.
- **Patient Room Service View** presenting active hospitality requests alongside environmental services, nutrition, and patient support activities to minimize duplicate visits.
- **Hospitality Inventory Dashboard** monitoring comfort item consumption, stock levels, replenishment needs, and utilization trends.
- **Executive Hospitality Analytics Dashboard** correlating hospitality performance with patient satisfaction, complaint resolution, and service recovery outcomes.
- **VIP & Concierge Coordination Workspace** providing centralized management of premium patient and visitor services across departments.
- **Real-Time Service Timeline** visualizing every hospitality interaction throughout the patient's stay.
- **Enterprise Search** supporting retrieval by patient, encounter, room, hospitality request, department, service category, fulfillment status, or SLA.

---

# 19. Future Automation Opportunities

- AI-powered hospitality recommendation engines proactively suggesting comfort services based on patient demographics, clinical journey, length of stay, and previous requests.
- Intelligent request routing automatically assigning work based on departmental ownership, workload, proximity, inventory availability, and service priorities.
- Predictive demand forecasting estimating hospitality supply requirements using admission forecasts, occupancy, seasonal patterns, and patient demographics.
- AI copilots assisting hospitality coordinators with service prioritization, escalation management, and personalized patient experience recommendations.
- Digital twins simulating hospitality operations to optimize staffing, inventory placement, and service workflows across campuses.
- RTLS-enabled fulfillment automatically identifying the nearest qualified staff member to complete hospitality requests.
- Enterprise interoperability automatically coordinating hospitality services with admissions, environmental services, nutrition, interpreter services, volunteer services, discharge planning, and patient experience programs.
- Voice-enabled bedside assistants allowing patients to request hospitality services naturally while integrating requests directly into operational workflows.
- Autonomous service monitoring identifying delayed requests, predicting SLA breaches, and initiating proactive service recovery.
- **Enterprise Intelligent Hospitality Platform** integrating AI personalization, predictive resource planning, digital twins, RTLS optimization, autonomous workflow orchestration, and patient experience intelligence into a unified hospitality ecosystem.

---

# 20. Enterprise Design Note

**Hospitality Service Request Management** is an **enterprise Hospitality Services & Patient Comfort Coordination capability** responsible for governing hospitality request intake, service orchestration, departmental assignment, fulfillment tracking, patient feedback, and operational analytics across the healthcare enterprise. It owns hospitality requests, request prioritization, service coordination, fulfillment records, SLA monitoring, service recovery initiation, and hospitality performance analytics. It **does not** own environmental cleaning execution, nutrition production, facilities maintenance, volunteer management, or concierge workforce administration, although it orchestrates activities across these operational domains.

Ownership is intentionally separated across enterprise services:

- **Hospitality Service Request Management Service** owns hospitality request workflows, service classification, departmental routing, SLA management, fulfillment tracking, patient feedback, and hospitality analytics.
- **Hospital Hospital Information System (HIS)** owns patient demographics, encounters, room assignments, accessibility needs, and clinical context supporting hospitality services.
- **Patient Experience Platform** owns patient satisfaction surveys, compliments, complaints, service recovery workflows, and overall patient experience measurement.
- **Enterprise Service Request Platform** owns enterprise request lifecycle infrastructure, workflow orchestration, escalation rules, and shared service management capabilities.
- **Volunteer Services Management Service** owns volunteer assignments and volunteer-delivered hospitality activities.
- **Environmental Services Management** owns housekeeping execution, room cleaning, linen services, and environmental maintenance activities.
- **Facilities Management System** owns maintenance work orders, room comfort infrastructure, utilities, and facility asset management.
- **Concierge Management System** owns concierge operations, external accommodation coordination, transportation assistance, and premium hospitality offerings.
- **Notification Service** owns request acknowledgements, assignment alerts, SLA warnings, completion notifications, and satisfaction survey invitations.
- **Audit Service** owns immutable audit trails, request lifecycle history, fulfillment records, workflow changes, escalation history, and governance evidence.

### FHIR Resources

Hospitality Service Request Management interoperates with enterprise healthcare systems using HL7 FHIR resources to coordinate non-clinical support services while maintaining continuity with the patient's care journey.

- **Patient** – Represents individuals requesting or receiving hospitality services.
- **Encounter** – Represents the admission, outpatient visit, emergency encounter, or observation stay associated with hospitality requests.
- **Location** – Represents patient rooms, waiting areas, family lounges, concierge desks, hospitality centers, and service delivery locations.
- **Task** – Represents hospitality requests, assignments, fulfillment activities, escalations, inventory delivery tasks, and service completion.
- **ServiceRequest** – Represents formal hospitality service requests initiated by patients, families, or healthcare staff.
- **Practitioner** – Represents hospitality coordinators, concierge staff, volunteers (where modeled as practitioners), nurses, and operational personnel involved in fulfilling requests.
- **PractitionerRole** – Represents hospitality services, concierge operations, patient experience, volunteer coordination, environmental services, and facilities support roles.
- **Communication** – Supports patient notifications, departmental coordination, assignment updates, service completion messages, and escalation communications.
- **CommunicationRequest** – Represents requests for communication related to hospitality coordination, including follow-up notifications and patient updates.
- **Observation** – Represents patient comfort observations, accessibility indicators, satisfaction inputs, and operational quality measures relevant to hospitality services.
- **DocumentReference** – Stores hospitality request forms, fulfillment records, patient feedback, service recovery documentation, utilization reports, and governance records.
- **Measure** – Defines enterprise hospitality KPIs including response time, fulfillment efficiency, patient satisfaction, SLA compliance, and service quality.
- **MeasureReport** – Represents executive dashboards, hospitality performance scorecards, benchmarking reports, utilization analyses, and enterprise hospitality performance summaries.
- **Organization** – Represents hospitals, hospitality departments, concierge services, volunteer organizations, facilities teams, and external hospitality partners.
- **Provenance** – Provides a complete audit trail for hospitality requests, assignments, fulfillment activities, patient feedback, workflow changes, and governance events.
- **Identifier** – Represents hospitality request identifiers, assignment identifiers, service identifiers, fulfillment identifiers, inventory transaction identifiers, and enterprise hospitality management identifiers supporting complete end-to-end traceability.