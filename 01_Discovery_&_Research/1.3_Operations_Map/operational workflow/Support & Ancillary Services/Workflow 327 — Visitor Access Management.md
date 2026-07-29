
# 1. Workflow Overview

## Purpose

The **Visitor Access Management** workflow governs the registration, identity verification, authorization, screening, access control, monitoring, movement tracking, and exit management of all visitors entering healthcare facilities. It ensures that visitors can safely access authorized areas while protecting patients, staff, sensitive clinical areas, infrastructure, and organizational assets through standardized access governance.

The workflow provides a centralized enterprise process for managing patient visitors, attendants, family members, contractors, vendors, government officials, auditors, researchers, volunteers, interview candidates, delivery personnel, media representatives, and VIP guests. It integrates identity verification, visitor policies, access control systems, appointment scheduling, inpatient information, security operations, and emergency management to enable secure yet patient-friendly access.

Visitor Access Management serves as the enterprise capability responsible for governing the complete lifecycle of visitor access across healthcare facilities.

Unlike **Security Incident Management**, which manages security events after they occur, Visitor Access Management focuses on **preventing unauthorized access through identity verification, visitor authorization, credential issuance, access monitoring, and policy enforcement**.

The workflow begins when a visitor requests access to the healthcare facility through any authorized entry point.

---

# 2. Business Objectives

- Ensure secure visitor access.
- Protect patients, staff, and facilities.
- Improve visitor experience.
- Enforce access control policies.
- Reduce unauthorized entry.
- Support infection prevention protocols.
- Improve emergency accountability.
- Enhance visitor traceability.
- Support regulatory compliance.
- Enable enterprise visitor analytics.

---

# 3. Workflow Trigger

The workflow begins after:

- Visitor arrives at facility.
- Visitor pre-registration is submitted.
- Appointment requires visitor access.
- Vendor requests facility entry.
- Contractor requests worksite access.
- VIP visit is scheduled.
- Government inspection begins.
- Emergency visitor access is requested.
- Delivery personnel arrive.
- External agency requests facility access.

Common visitor categories include:

- Patient Visitor
- Family Member
- Caregiver
- Attendant
- Vendor
- Contractor
- Consultant
- Government Inspector
- Accreditation Surveyor
- Auditor
- Volunteer
- Research Participant
- Student
- Interview Candidate
- Delivery Personnel
- Media Representative
- VIP Guest
- Emergency Responder

---

# 4. Actors

## Primary Actors

- Reception Officer
- Security Officer

## Supporting Actors

- Department Administrator
- Nursing Staff
- Ward Clerk
- Infection Prevention Officer
- Facilities Manager
- HR Representative
- Vendor Coordinator
- Volunteer Coordinator
- Public Relations Officer

## External Actors

- Visitors
- Contractors
- Vendors
- Government Agencies
- Accreditation Bodies
- Law Enforcement
- Emergency Services

---

## Supporting Systems

- Visitor Access Management Service
- Visitor Management System (VMS)
- Physical Access Control System (PACS)
- Identity Verification Service
- Hospital Information System (HIS)
- Appointment Scheduling System
- Security Incident Management Service
- Building Management System (BMS)
- Notification Service
- Audit Service

---

# 5. Preconditions

- Visitor access policies approved.
- Access zones configured.
- Identity verification procedures established.
- Access control infrastructure operational.
- Security personnel available.
- Visiting hours and restrictions defined.

---

# 6. Inputs

## Visitor Information

- Visitor Name
- Government ID
- Contact Number
- Photograph
- Organization
- Visitor Category
- Vehicle Information (if applicable)

---

## Visit Information

- Patient Name
- Department
- Appointment
- Host
- Visit Purpose
- Expected Duration
- Requested Access Areas

---

## Security Information

- Identity Verification Status
- Watch List Results
- Previous Visit History
- Badge Assignment
- Access Permissions

---

## Operational Information

- Visiting Hours
- Infection Control Restrictions
- Emergency Restrictions
- Occupancy Limits
- Special Instructions

---

# 7. High-Level Workflow

```
Receive visitor request
          ↓
Verify identity
          ↓
Validate visit authorization
          ↓
Perform security screening
          ↓
Issue visitor credentials
          ↓
Monitor visitor access
          ↓
Record visitor exit
          ↓
Generate visitor analytics
```

---

# 8. Detailed Process Steps

## Step 1

Visitor requests access.

Request may originate from:

- Reception desk
- Self-service kiosk
- Mobile application
- Online pre-registration
- Department invitation
- Appointment scheduling
- Vendor portal

A visitor request is initiated.

---

## Step 2

Visitor identity is verified.

Verification may include:

- Government-issued identification
- Facial photograph
- QR invitation code
- Appointment confirmation
- Vendor authorization
- Contractor credentials
- Host verification

Identity verification status is recorded.

---

## Step 3

Access authorization is evaluated.

Validation considers:

- Visiting hours
- Patient consent
- Department restrictions
- Clinical isolation status
- Infection prevention policies
- Security restrictions
- Visitor eligibility

Access approval is determined.

---

## Step 4

Security screening is completed.

Screening may include:

- Bag inspection
- Metal detector screening
- Visitor declaration
- Watch list verification
- Contractor documentation
- PPE requirements
- Health screening (where applicable)

Security clearance is documented.

---

## Step 5

Visitor credentials are issued.

Credentials include:

- Visitor badge
- QR code
- RFID card
- Temporary access card
- Parking permit
- Area permissions
- Visit expiration

Access permissions are activated.

---

## Step 6

Visitor movement is monitored.

Activities include:

- Entry recording
- Access event logging
- Area transitions
- Badge usage
- Time monitoring
- Occupancy tracking

Visitor activity remains traceable.

---

## Step 7

Visitor exit is processed.

Activities include:

- Badge return
- Exit verification
- Credential deactivation
- Outstanding issue review
- Visit completion

Visitor record is closed.

---

## Step 8

Enterprise visitor governance is completed.

Visitor dashboards,  
occupancy statistics,  
access trends,  
security analytics,  
and compliance reports are updated.

---

# 9. Decision Points

- Is visitor identity verified?
- Is the visit authorized?
- Are visiting hours valid?
- Is patient consent available (where required)?
- Is security clearance required?
- Does the visitor require escorted access?
- Should visitor access be denied?
- Can visitor credentials be deactivated?

---

# 10. Business Rules

- Every visitor shall have a unique visit record.
- Visitor identity shall be verified before access is granted unless emergency protocols apply.
- Temporary credentials shall expire automatically.
- Visitors shall only access authorized areas.
- Restricted clinical areas shall require additional authorization where applicable.
- All visitor access events shall be logged.
- Visitor records shall comply with organizational retention policies.
- Every visitor management activity shall be fully auditable.

---

# 11. Exception Scenarios

- Visitor arrives without identification.
- Patient declines visitor access.
- Emergency lockdown initiated.
- Visitor appears on security watch list.
- Badge printer failure.
- Identity verification service unavailable.
- Visitor exceeds authorized visit duration.
- Lost visitor badge.
- Unauthorized area access detected.
- Enterprise integration failure.

---

# 12. Outputs

- Visitor Registration Record
- Visitor Badge
- Access Authorization Record
- Entry and Exit Log
- Visitor Movement Log
- Visitor Access Report
- Compliance Report
- Audit Record

---

# 13. Systems Involved

- Visitor Access Management Service
- Visitor Management System (VMS)
- Physical Access Control System (PACS)
- Identity Verification Service
- Hospital Information System (HIS)
- Appointment Scheduling System
- Security Incident Management Service
- Building Management System (BMS)
- Notification Service
- Audit Service

---

# 14. Documents Generated

- Visitor Registration Form
- Visitor Authorization Record
- Temporary Access Credential
- Visitor Declaration Form
- Contractor Access Permit (where applicable)
- Visitor Activity Report
- Visitor Compliance Report
- Visitor Access Audit Log

---

# 15. Notifications

### Internal

- Visitor Registered
- Host Arrival Notification
- Visitor Approved
- Visitor Denied
- Visitor Badge Expiring
- Unauthorized Access Attempt
- Visitor Overstayed
- Visitor Checked Out

### External

- Visitor Confirmation
- Appointment Arrival Notification
- Vendor Access Approval
- Contractor Entry Authorization
- Emergency Access Notification

---

# 16. KPIs

### Visitor Operations

- Average Visitor Registration Time
- Visitor Processing Time
- Visitor Wait Time
- Daily Visitor Volume

### Security

- Unauthorized Access Attempts
- Visitor Identity Verification Success Rate
- Badge Return Rate
- Restricted Area Violations

### Operational Performance

- Pre-Registered Visitor Percentage
- Self-Service Check-in Adoption
- Escort Compliance Rate
- Peak Visitor Throughput

### Experience

- Visitor Satisfaction Score
- Registration Completion Rate
- Average Check-out Time
- Complaint Rate

### Governance

- Audit Compliance
- Identity Verification Compliance
- Visitor Record Completeness
- Credential Expiration Compliance

---

# 17. Pain Points (Current State)

- Visitor registration is frequently manual, resulting in long queues during peak visiting hours.
- Identity verification processes vary across entrances, leading to inconsistent security practices.
- Visitor Management Systems, Hospital Information Systems, appointment scheduling, and access control platforms are often poorly integrated.
- Temporary visitor badges are commonly paper-based, making real-time tracking difficult.
- Patient visitation restrictions (ICU, isolation, pediatric, maternity) are often communicated manually, increasing the risk of policy violations.
- Contractors, vendors, auditors, and clinical visitors often follow different registration processes, creating operational complexity.
- Emergency evacuation accountability is difficult because visitor location data is incomplete or outdated.
- Visitor analytics are limited, reducing insight into occupancy trends and security risks.
- Badge deactivation and return tracking are frequently manual, leading to lost credentials.
- Accreditation and regulatory audits require manual compilation of visitor access records.

---

# 18. UX Opportunities

- **Enterprise Visitor Operations Dashboard** displaying visitor volumes, waiting times, active visitors, restricted-area visits, occupancy, and security alerts.
- **Self-Service Visitor Kiosks** enabling pre-registered visitors to verify identity, print badges, and receive wayfinding instructions with minimal staff assistance.
- **Mobile Visitor Pass** providing QR-based digital credentials, navigation, visit updates, parking information, and automatic checkout reminders.
- **Reception Workspace** integrating appointment schedules, patient information (subject to privacy controls), host availability, visitor history, and badge issuance.
- **Security Monitoring Dashboard** presenting live visitor locations, access events, overstays, unauthorized access attempts, and emergency accountability.
- **Host Portal** allowing departments to pre-register visitors, approve access requests, extend visits, and receive arrival notifications.
- **Contractor & Vendor Portal** supporting document submission, safety induction verification, permit approvals, and recurring access management.
- **Executive Visitor Analytics Dashboard** visualizing visitor trends, throughput, peak periods, security incidents, and operational performance across facilities.
- **Emergency Muster Dashboard** identifying visitors currently inside the facility and their last known locations during evacuations.
- **Enterprise Search** supporting retrieval by visitor ID, badge number, patient, host, contractor, vendor, department, access zone, or visit status.

---

# 19. Future Automation Opportunities

- AI-powered visitor risk assessment dynamically evaluating visitor eligibility using historical visits, security alerts, scheduling data, and organizational policies.
- Computer vision automatically recognizing returning visitors, detecting tailgating, and identifying unauthorized access attempts at controlled entrances.
- Mobile digital identity wallets replacing printed badges with secure QR or NFC credentials.
- AI copilots assisting reception staff by validating documentation, recommending access permissions, and answering visitor policy questions.
- Indoor positioning and RTLS enabling real-time visitor navigation, occupancy analytics, and emergency accountability.
- Intelligent queue management automatically balancing reception workloads and directing visitors to the fastest available registration point.
- Biometric identity verification supporting rapid repeat visitor authentication while complying with applicable privacy regulations.
- Predictive visitor analytics forecasting visitor demand by department, clinic schedules, and seasonal patterns to optimize staffing.
- Enterprise interoperability automatically synchronizing visitor access with appointments, inpatient admissions, infection prevention restrictions, security operations, emergency management, and parking systems.
- **Enterprise Intelligent Visitor Management Platform** integrating AI-driven identity verification, digital credentials, RTLS, predictive occupancy analytics, computer vision, intelligent wayfinding, and enterprise visitor governance into a unified visitor experience ecosystem.

---

# 20. Enterprise Design Note

**Visitor Access Management** is an **enterprise Visitor Identity & Access Governance capability** responsible for registering, verifying, authorizing, credentialing, monitoring, and managing all non-employee visitors throughout their facility visit. It owns visitor identities, visit records, temporary credentials, access authorizations, visitor movement logs, and visitor analytics. It **does not** own physical access hardware, inpatient scheduling, security incident investigations, employee identity management, or emergency command governance.

Ownership is intentionally separated across enterprise services:

- **Visitor Access Management Service** owns visitor registration, visit lifecycle management, visitor authorization, credential issuance, visitor policies, visit history, movement records, and visitor analytics.
- **Visitor Management System (VMS)** owns visitor workflows, digital registration, kiosks, badge generation, pre-registration, visitor declarations, and recurring visitor management.
- **Physical Access Control System (PACS)** owns doors, controllers, badge readers, credential validation, access permissions, and physical enforcement of access rights.
- **Identity Verification Service** owns document validation, identity verification, biometric verification (where implemented), and watch-list screening integrations.
- **Hospital Information System (HIS)** owns patient admissions, inpatient status, visit eligibility rules derived from patient care, and clinical restrictions that influence visitor authorization.
- **Appointment Scheduling System** owns outpatient appointments, scheduled visits, provider calendars, and appointment-based visitor validation.
- **Security Incident Management Service** owns investigations, security event response, unauthorized access incidents, and enforcement activities arising from visitor-related security events.
- **Building Management System (BMS)** owns occupancy sensing, environmental controls, emergency building status, and facility events that may affect visitor access.
- **Notification Service** owns visitor confirmations, host notifications, arrival alerts, credential expiration reminders, overstay alerts, and emergency communications.
- **Audit Service** owns immutable audit trails, visitor registration history, credential lifecycle, access events, approvals, policy exceptions, and regulatory evidence.

### FHIR Resources

Visitor Access Management is primarily a non-clinical operational capability but interoperates with healthcare systems using selected HL7 FHIR resources where visitor access affects patient care, operational coordination, or emergency response.

- **Person** – Represents the visitor's enterprise identity when reconciling identities across multiple systems while remaining distinct from workforce or patient records.
- **RelatedPerson** – Represents visitors who have a defined relationship to a patient, such as family members, guardians, caregivers, or legally authorized representatives.
- **Patient** – References the patient being visited when patient consent, visitation restrictions, or care unit rules determine visitor authorization.
- **Location** – Represents hospitals, campuses, entrances, wards, ICUs, patient rooms, restricted areas, waiting areas, and access-controlled zones.
- **Appointment** – Represents scheduled outpatient appointments or planned visits that authorize visitor access.
- **Task** – Represents visitor registration, identity verification, escort requests, access approvals, badge issuance, and visitor checkout activities.
- **Organization** – Represents healthcare organizations, vendors, contractors, government agencies, employers, and external organizations associated with visitors.
- **Practitioner** – Represents hosts, clinicians, reception staff, security personnel, and other authorized personnel involved in approving or coordinating visitor access.
- **PractitionerRole** – Represents reception, security, nursing, volunteer coordination, vendor management, and departmental hosting responsibilities.
- **Communication** – Supports visitor confirmations, host notifications, arrival messages, emergency alerts, access denials, and operational communications.
- **DocumentReference** – Stores visitor declarations, identification documents (or references where permitted), authorization letters, permits, contractor documentation, and visitor reports.
- **Measure** – Represents visitor KPIs including registration time, visitor throughput, access compliance, badge return rate, and occupancy metrics.
- **MeasureReport** – Represents executive visitor dashboards, operational reports, security summaries, occupancy analyses, and visitor performance scorecards.
- **Provenance** – Provides a complete audit trail for visitor registration, approvals, identity verification, credential issuance, access events, checkout, and governance activities.
- **Identifier** – Represents visitor identifiers, visit identifiers, badge identifiers, authorization identifiers, contractor identifiers, vendor identifiers, and enterprise visitor management identifiers supporting complete end-to-end visitor traceability.