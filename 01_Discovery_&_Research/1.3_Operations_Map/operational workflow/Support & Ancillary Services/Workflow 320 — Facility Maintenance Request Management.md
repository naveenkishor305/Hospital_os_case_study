
# 1. Workflow Overview

## Purpose

The **Facility Maintenance Request Management** workflow governs the enterprise-wide intake, classification, prioritization, assignment, execution, tracking, verification, and closure of maintenance requests related to healthcare facilities, infrastructure, utilities, building systems, and non-clinical physical assets. It provides a centralized service for managing both planned and unplanned maintenance requests originating from hospital staff, patients, visitors, automated building monitoring systems, IoT sensors, and regulatory inspections.

The workflow ensures that facility-related issues—including electrical faults, plumbing failures, HVAC problems, building damage, utility interruptions, environmental hazards, security infrastructure defects, and general repair requests—are addressed efficiently while minimizing disruption to clinical operations, protecting patient safety, and ensuring regulatory compliance.

Facility Maintenance Request Management serves as the enterprise operational capability responsible for coordinating facility maintenance requests from initiation through resolution.

Unlike **Medical Equipment Maintenance**, which focuses on biomedical devices, Facility Maintenance Request Management governs **building infrastructure, engineering services, utilities, environmental systems, and facility assets** supporting healthcare delivery.

The workflow begins when a maintenance issue is reported or automatically detected.

---

# 2. Business Objectives

- Centralize facility maintenance requests.
- Ensure timely response to infrastructure issues.
- Minimize disruption to clinical operations.
- Improve patient, visitor, and staff safety.
- Standardize maintenance workflows.
- Optimize engineering workforce utilization.
- Improve maintenance SLA compliance.
- Enhance infrastructure reliability.
- Support regulatory compliance.
- Enable data-driven facility management.

---

# 3. Workflow Trigger

The workflow begins after:

- Staff submits a maintenance request.
- Patient or visitor reports a facility issue.
- Building Management System (BMS) detects a fault.
- IoT sensors generate alerts.
- Routine inspections identify deficiencies.
- Regulatory inspections identify noncompliance.
- Utility outage occurs.
- Emergency infrastructure failure occurs.
- Environmental hazard is identified.
- Planned maintenance follow-up requires corrective work.

Common request categories include:

- Electrical Repairs
- Plumbing Repairs
- HVAC Issues
- Lighting Repairs
- Water Leakage
- Structural Damage
- Ceiling Repairs
- Flooring Repairs
- Doors and Windows
- Medical Gas Infrastructure
- Fire Protection Systems
- Elevators and Escalators
- Waste Management Systems
- Building Automation Systems
- General Facility Repairs

---

# 4. Actors

## Primary Actors

- Facility Maintenance Technician
- Facility Engineer

## Supporting Actors

- Facility Maintenance Supervisor
- Department Manager
- Operations Manager
- Housekeeping Supervisor
- Security Officer
- Biomedical Engineer (where coordination is required)
- Infection Prevention Officer
- Safety Officer

## External Actors

- Specialized Contractors
- Utility Providers
- OEM Service Providers
- Fire Safety Vendors
- Elevator Maintenance Companies
- Regulatory Authorities

---

## Supporting Systems

- Facility Maintenance Request Management Service
- Computerized Maintenance Management System (CMMS)
- Enterprise Asset Management (EAM) System
- Building Management System (BMS)
- IoT Monitoring Platform
- ERP System
- Incident Management System
- Notification Service
- Audit Service

---

# 5. Preconditions

- Facility assets registered where applicable.
- Maintenance request channels available.
- Engineering staff assigned.
- SLA definitions established.
- Escalation policies configured.
- Maintenance priorities defined.

---

# 6. Inputs

## Request Information

- Request Identifier
- Request Type
- Problem Description
- Reported Date & Time
- Reporter Information
- Photos or Attachments

---

## Location Information

- Building
- Floor
- Department
- Room
- Zone
- GPS/Indoor Location (where available)

---

## Operational Information

- Priority
- Clinical Impact
- Safety Risk
- Business Impact
- Estimated Downtime

---

## Asset Information (if applicable)

- Facility Asset Identifier
- Infrastructure Component
- Manufacturer
- Service History
- Warranty Status

---

# 7. High-Level Workflow

```
Maintenance issue reported
          ↓
Create maintenance request
          ↓
Classify and prioritize request
          ↓
Assign engineering resources
          ↓
Execute maintenance work
          ↓
Verify repair quality
          ↓
Restore facility operations
          ↓
Close maintenance request
```

---

# 8. Detailed Process Steps

## Step 1

A maintenance issue is reported.

Requests may originate from:

- Employees
- Clinical departments
- Patients
- Visitors
- IoT sensors
- Building Management System
- Regulatory inspections

A maintenance request is created.

---

## Step 2

The request is classified.

Classification includes:

- Maintenance category
- Severity
- Clinical impact
- Safety risk
- Infrastructure type
- Required expertise

Priority is assigned according to enterprise SLA policies.

---

## Step 3

Resource assignment occurs.

Activities include:

- Technician assignment
- Contractor assignment (if required)
- Parts reservation
- Work scheduling
- Department notification

Work order is generated.

---

## Step 4

Maintenance work is executed.

Activities may include:

- Inspection
- Troubleshooting
- Repair
- Component replacement
- Testing
- Cleaning
- Temporary mitigation
- Permanent resolution

Work progress is continuously updated.

---

## Step 5

Repair verification is completed.

Verification includes:

- Functional testing
- Safety inspection
- User confirmation
- Quality review
- Compliance validation

Repair acceptance is documented.

---

## Step 6

Facility operations are restored.

Activities include:

- Area reopened
- Utilities restored
- Temporary controls removed
- Department notified
- Asset status updated

Normal operations resume.

---

## Step 7

Maintenance documentation is finalized.

Records include:

- Labor hours
- Parts consumed
- Contractor costs
- Root cause
- Completion notes
- Photographic evidence

Maintenance history is updated.

---

## Step 8

Request governance is completed.

Enterprise dashboards,  
maintenance KPIs,  
engineering performance,  
and audit logs are updated.

---

# 9. Decision Points

- Is the request an emergency?
- Does patient safety require immediate action?
- Is specialized contractor support required?
- Are replacement parts available?
- Has repair passed verification?
- Does the issue require regulatory reporting?
- Can the maintenance request be closed?
- Should recurring issues trigger preventive maintenance?

---

# 10. Business Rules

- Every maintenance request shall receive a unique identifier.
- Emergency requests shall follow defined emergency SLAs.
- Safety-critical infrastructure failures shall be immediately escalated.
- Maintenance work shall only be performed by authorized personnel.
- Completion shall require verification before closure.
- Repeat failures shall trigger engineering review.
- All maintenance activities shall be documented.
- Every request shall be fully auditable.

---

# 11. Exception Scenarios

- Contractor unavailable.
- Spare parts unavailable.
- Infrastructure shutdown required.
- Utility outage extends repair duration.
- Repair unsuccessful.
- Hidden structural damage discovered.
- Infection control restrictions delay repairs.
- Emergency interrupts scheduled work.
- Regulatory inspection identifies additional deficiencies.
- Enterprise integration failure.

---

# 12. Outputs

- Maintenance Request
- Engineering Work Order
- Repair Report
- Facility Status Update
- Maintenance History Record
- Root Cause Analysis
- Cost Summary
- Audit Record

---

# 13. Systems Involved

- Facility Maintenance Request Management Service
- Computerized Maintenance Management System (CMMS)
- Enterprise Asset Management (EAM) System
- Building Management System (BMS)
- IoT Monitoring Platform
- ERP System
- Incident Management System
- Notification Service
- Audit Service

---

# 14. Documents Generated

- Maintenance Request Form
- Engineering Work Order
- Repair Report
- Inspection Report
- Completion Certificate
- Contractor Service Report
- Root Cause Analysis
- Facility Maintenance Audit Log

---

# 15. Notifications

### Internal

- Maintenance Request Submitted
- Emergency Maintenance Alert
- Technician Assigned
- Work Order Created
- Maintenance Delayed
- Repair Completed
- Facility Restored
- SLA Breach Alert

### External

- Contractor Work Request
- Utility Provider Notification
- OEM Service Request
- Regulatory Notification (where applicable)

---

# 16. KPIs

### Maintenance Performance

- Average Response Time
- Mean Time to Repair (MTTR)
- Work Order Completion Rate
- SLA Compliance Rate

### Operational Performance

- Facility Downtime
- Emergency Maintenance Rate
- Repeat Failure Rate
- Technician Productivity

### Financial Performance

- Maintenance Cost per Work Order
- Contractor Cost
- Labor Utilization
- Parts Consumption

### Quality Performance

- First-Time Fix Rate
- User Satisfaction
- Inspection Pass Rate
- Root Cause Analysis Completion

### Governance

- Documentation Completeness
- Audit Compliance
- Safety Compliance
- Preventive Maintenance Conversion Rate

---

# 17. Pain Points (Current State)

- Facility maintenance requests are frequently submitted through multiple disconnected channels such as phone calls, emails, messaging apps, and paper forms.
- Engineering teams often lack real-time visibility into maintenance priorities, resulting in inefficient resource allocation.
- Clinical departments have limited visibility into the progress and estimated completion time of maintenance requests.
- Emergency infrastructure failures compete with routine maintenance work without standardized prioritization.
- Building Management Systems (BMS), IoT monitoring platforms, and CMMS solutions are often poorly integrated, requiring manual fault reporting.
- Maintenance history for building assets is frequently fragmented, making recurring failures difficult to identify.
- Contractor coordination, approvals, and documentation often rely on manual processes.
- Regulatory compliance evidence must often be assembled manually from multiple engineering systems.
- Facility performance reporting is typically retrospective, limiting proactive maintenance planning.
- Leadership lacks enterprise visibility into infrastructure reliability, maintenance costs, and engineering workload.

---

# 18. UX Opportunities

- **Facility Operations Command Center** displaying active maintenance requests, technician locations, emergency incidents, SLA status, and facility health across all hospital buildings.
- **Mobile Maintenance Workspace** enabling technicians to receive assignments, navigate to locations, scan asset QR/RFID tags, capture photos, record labor, and close work orders on-site.
- **Interactive Facility Map** showing live maintenance requests, affected utilities, restricted areas, engineering activities, and infrastructure status by building and floor.
- **Engineering Supervisor Dashboard** presenting technician workload, response times, emergency requests, backlog, contractor activities, and SLA compliance.
- **Requester Self-Service Portal** allowing staff to submit requests, upload photos, track progress, communicate with engineers, and confirm work completion.
- **Building Systems Dashboard** integrating BMS alarms, IoT telemetry, utility status, and maintenance activities into a unified operational view.
- **Contractor Management Workspace** supporting digital work orders, permits, service reports, invoices, and contractor performance tracking.
- **Executive Facilities Dashboard** presenting infrastructure reliability, maintenance costs, asset performance, recurring failures, and capital improvement priorities.
- **Predictive Maintenance Dashboard** identifying infrastructure components showing early signs of degradation using IoT and engineering analytics.
- **Enterprise Search** supporting retrieval by work order, building, room, infrastructure system, contractor, technician, SLA, or maintenance status.

---

# 19. Future Automation Opportunities

- AI-powered request triage automatically classifying maintenance requests, assessing safety impact, and assigning priorities.
- IoT-enabled predictive maintenance continuously monitoring HVAC, electrical, plumbing, elevators, generators, and utility systems to create work orders before failures occur.
- Computer vision systems detecting ceiling damage, leaks, corrosion, structural defects, or equipment room hazards using cameras and drones.
- AI copilots assisting engineers with troubleshooting, repair procedures, parts recommendations, and regulatory compliance guidance.
- Digital twins simulating hospital infrastructure performance to optimize maintenance schedules, renovations, and energy consumption.
- Autonomous maintenance robots performing inspections of mechanical rooms, rooftops, tunnels, and hazardous areas.
- Intelligent workforce optimization dynamically assigning technicians based on skills, proximity, workload, and SLA commitments.
- Predictive spare parts optimization forecasting inventory needs using maintenance history and equipment degradation models.
- Enterprise interoperability automatically coordinating facility maintenance with infection prevention, environmental services, biomedical engineering, security, and disaster management.
- **Enterprise Intelligent Facility Maintenance Platform** integrating AI-driven diagnostics, IoT monitoring, digital twins, autonomous inspections, predictive maintenance, workforce optimization, and enterprise engineering operations into a unified facility maintenance ecosystem.

---

# 20. Enterprise Design Note

**Facility Maintenance Request Management** is an **enterprise Facilities Operations Management capability** responsible for receiving, prioritizing, coordinating, executing, tracking, and governing maintenance requests related to healthcare infrastructure and building systems. It owns maintenance request intake, work order initiation, engineering coordination, maintenance execution governance, request lifecycle management, SLA monitoring, and maintenance performance analytics. It **does not** own biomedical equipment maintenance, enterprise asset lifecycle governance, capital construction management, procurement execution, or financial accounting.

Ownership is intentionally separated across enterprise services:

- **Facility Maintenance Request Management Service** owns maintenance request intake, request classification, prioritization, work order orchestration, maintenance lifecycle management, SLA monitoring, engineering coordination, and facilities maintenance analytics.
- **Computerized Maintenance Management System (CMMS)** owns maintenance work orders, technician scheduling, labor tracking, preventive maintenance execution, engineering task management, and maintenance resource coordination.
- **Enterprise Asset Management (EAM) System** owns facility asset identity, infrastructure asset registry, lifecycle management, depreciation, and capital asset governance.
- **Building Management System (BMS)** owns real-time monitoring of HVAC, electrical systems, lighting, utilities, building automation, alarms, and operational telemetry.
- **IoT Monitoring Platform** owns sensor data collection, predictive infrastructure monitoring, environmental telemetry, condition monitoring, and automated fault detection.
- **ERP System** owns procurement, contractor payments, budgeting, inventory accounting, vendor management, and financial reporting.
- **Incident Management System** owns facility-related safety incidents, operational disruptions, investigations, corrective actions, and enterprise risk management.
- **Notification Service** owns maintenance alerts, technician assignments, requester updates, contractor communications, SLA escalations, and operational notifications.
- **Audit Service** owns immutable audit trails, maintenance history, approvals, documentation revisions, engineering records, and regulatory evidence.

### FHIR Resources

Although Facility Maintenance Request Management primarily operates as a facilities engineering capability, it interoperates with healthcare systems using selected HL7 FHIR resources where facility maintenance impacts clinical operations.

- **Location** – Represents hospitals, campuses, buildings, departments, wards, operating rooms, patient rooms, utility areas, engineering spaces, and maintenance locations where facility work is performed.
- **Task** – Represents facility maintenance requests, engineering work orders, inspections, repair activities, contractor assignments, and follow-up actions.
- **Organization** – Represents healthcare organizations, engineering departments, contractors, utility providers, service vendors, and external maintenance organizations.
- **Practitioner** – Represents facility engineers, maintenance technicians, supervisors, safety officers, inspectors, and authorized maintenance personnel.
- **PractitionerRole** – Represents engineering, facilities management, maintenance supervision, contractor coordination, safety management, and inspection responsibilities.
- **Communication** – Supports maintenance notifications, work order updates, requester communications, contractor coordination, escalation alerts, and multidisciplinary operational communication.
- **DocumentReference** – Stores maintenance requests, work orders, inspection reports, repair reports, contractor documentation, photographs, permits, and regulatory evidence.
- **Observation** – Represents facility condition observations, environmental measurements, utility readings, IoT sensor outputs, inspection findings, and infrastructure performance indicators relevant to maintenance decisions.
- **Measure** – Represents facility maintenance KPIs including response time, MTTR, SLA compliance, infrastructure availability, first-time fix rate, maintenance backlog, and engineering productivity.
- **MeasureReport** – Represents operational dashboards, executive facilities reports, infrastructure reliability analyses, SLA performance summaries, benchmarking reports, and regulatory compliance reports.
- **Provenance** – Provides a complete audit trail for maintenance request creation, work assignment, engineering activities, approvals, documentation revisions, inspections, repairs, and governance activities.
- **Identifier** – Represents maintenance request identifiers, work order identifiers, contractor identifiers, inspection identifiers, facility asset references, SLA identifiers, and enterprise facility maintenance tracking identifiers supporting complete end-to-end operational traceability.