
# 1. Workflow Overview

## Purpose

The **Hospital Access Control Management** workflow governs the authorization, provisioning, enforcement, monitoring, auditing, and lifecycle management of physical access rights across the healthcare enterprise. It ensures that only authorized individuals can enter designated buildings, departments, clinical areas, laboratories, pharmacies, data centers, engineering facilities, and other restricted zones while supporting patient safety, regulatory compliance, operational continuity, and emergency response.

The workflow provides centralized governance for physical access policies, access roles, badge lifecycle management, door schedules, zone security, temporary access, emergency overrides, and continuous monitoring of physical access events. It integrates with identity management, human resources, visitor management, clinical operations, security systems, emergency management, and facility infrastructure to enforce least-privilege physical access.

Hospital Access Control Management serves as the enterprise capability responsible for governing physical access permissions across all healthcare facilities.

Unlike **Visitor Access Management**, which governs the lifecycle of temporary visitor access, Hospital Access Control Management focuses on **permanent and temporary physical access authorization for employees, contractors, vendors, clinicians, researchers, students, volunteers, and privileged users**, as well as the operation of enterprise access control infrastructure.

The workflow begins whenever an access request is initiated, an identity changes role, or an access event occurs.

---

# 2. Business Objectives

- Protect restricted healthcare environments.
- Enforce role-based physical access.
- Improve enterprise security.
- Support regulatory compliance.
- Reduce unauthorized entry.
- Enable rapid access provisioning.
- Improve emergency access management.
- Strengthen auditability.
- Support operational continuity.
- Enable enterprise physical security governance.

---

# 3. Workflow Trigger

The workflow begins after:

- Employee onboarding.
- Staff role change.
- Department transfer.
- Contractor engagement.
- Temporary privileged access request.
- Badge replacement request.
- Access policy modification.
- Security incident requiring access review.
- Emergency access activation.
- Employee or contractor offboarding.

Common protected access zones include:

- Operating Theatres
- Intensive Care Units
- Emergency Department
- Pharmacy
- Blood Bank
- Laboratory
- Radiology
- Neonatal ICU
- Isolation Units
- Medical Gas Plant
- Electrical Substation
- Data Center
- Server Room
- Biomedical Engineering Workshop
- Security Control Room
- Finance Department
- Executive Offices
- Controlled Drug Storage
- Research Laboratories
- Sterile Processing Department

---

# 4. Actors

## Primary Actors

- Access Control Administrator
- Security Administrator

## Supporting Actors

- Security Manager
- Human Resources
- Department Managers
- Facility Manager
- IT Identity Administrator
- Compliance Officer
- Biomedical Engineering Manager
- Pharmacy Manager
- Laboratory Manager

## External Actors

- Contractors
- Vendors
- Regulatory Inspectors
- Law Enforcement
- Accreditation Surveyors
- Access Control Vendors

---

## Supporting Systems

- Hospital Access Control Management Service
- Physical Access Control System (PACS)
- Enterprise Identity & Access Management (IAM)
- Human Resource Management System (HRMS)
- Visitor Access Management Service
- Security Incident Management Service
- Video Management System (VMS)
- Building Management System (BMS)
- Notification Service
- Audit Service

---

# 5. Preconditions

- Physical access policies approved.
- Enterprise identity established.
- Facility zones configured.
- Access control hardware operational.
- Organizational roles defined.
- Door schedules configured.

---

# 6. Inputs

## Identity Information

- Employee Identifier
- Contractor Identifier
- Identity Type
- Department
- Job Role
- Employment Status
- Security Clearance

---

## Access Request Information

- Requested Access Areas
- Access Level
- Start Date
- Expiration Date
- Business Justification
- Approving Authority

---

## Infrastructure Information

- Door Identifier
- Access Zone
- Building
- Floor
- Security Classification
- Emergency Override Configuration

---

## Operational Information

- Shift Schedule
- Department Assignment
- Emergency Status
- Existing Access Rights
- Badge Status

---

# 7. High-Level Workflow

```
Receive access request
          ↓
Validate identity and role
          ↓
Evaluate access policy
          ↓
Approve or reject request
          ↓
Provision physical credentials
          ↓
Enforce access permissions
          ↓
Monitor access events
          ↓
Review and revoke access
```

---

# 8. Detailed Process Steps

## Step 1

An access request is initiated.

Requests may originate from:

- Employee onboarding
- HR events
- Manager request
- Contractor onboarding
- Emergency access request
- Department transfer
- Privileged access request
- Badge replacement

The request is recorded.

---

## Step 2

Identity validation is performed.

Validation includes:

- Employment verification
- Contractor status
- Department assignment
- Security clearance
- Professional role
- Background verification status
- Existing access review

Identity eligibility is confirmed.

---

## Step 3

Access policy evaluation is performed.

Evaluation considers:

- Role-Based Access Control (RBAC)
- Zone classification
- Least privilege principles
- Separation of duties
- Time restrictions
- Shift schedules
- Regulatory requirements

Recommended permissions are generated.

---

## Step 4

Approval workflow is executed.

Approvals may involve:

- Department Manager
- Security Administration
- Facility Management
- Pharmacy Leadership
- Laboratory Leadership
- Executive Management

Approved access is authorized.

---

## Step 5

Physical credentials are provisioned.

Provisioning includes:

- Smart badge
- RFID credential
- NFC credential
- Mobile credential
- Biometric enrollment (if applicable)
- PIN assignment
- Multi-factor access configuration

Access rights are activated.

---

## Step 6

Access events are continuously monitored.

Events include:

- Door entry
- Door denial
- Tailgating alerts
- Forced door events
- Anti-passback violations
- Badge misuse
- Emergency overrides
- Zone occupancy

Security telemetry is collected.

---

## Step 7

Periodic access reviews are performed.

Reviews evaluate:

- Active permissions
- Dormant credentials
- Expired contractor access
- Department transfers
- Privileged access
- Regulatory compliance

Unnecessary access is revoked.

---

## Step 8

Enterprise access governance is completed.

Access dashboards,  
credential inventories,  
privileged access reports,  
security metrics,  
and compliance analytics are updated.

---

# 9. Decision Points

- Is the requester a verified identity?
- Does the role justify requested access?
- Is additional approval required?
- Is temporary access sufficient?
- Does access conflict with segregation-of-duty policies?
- Has the credential expired?
- Should emergency override be activated?
- Can access be revoked?

---

# 10. Business Rules

- Every access credential shall be uniquely assigned.
- Physical access shall follow least-privilege principles.
- Access rights shall align with approved organizational roles.
- Temporary access shall automatically expire.
- Privileged areas shall require enhanced authorization where applicable.
- Dormant credentials shall be periodically reviewed.
- Access changes shall synchronize with workforce lifecycle events.
- Every access event shall be fully auditable.

---

# 11. Exception Scenarios

- Identity verification unavailable.
- Badge lost or stolen.
- Door controller offline.
- Emergency lockdown initiated.
- Emergency override activated.
- Access database unavailable.
- Unauthorized credential cloning detected.
- Network outage affecting controllers.
- Access conflict due to role inconsistency.
- Enterprise integration failure.

---

# 12. Outputs

- Access Authorization Record
- Physical Credential
- Access Rights Matrix
- Access Event Log
- Privileged Access Report
- Credential Revocation Record
- Compliance Report
- Audit Record

---

# 13. Systems Involved

- Hospital Access Control Management Service
- Physical Access Control System (PACS)
- Enterprise Identity & Access Management (IAM)
- Human Resource Management System (HRMS)
- Visitor Access Management Service
- Security Incident Management Service
- Video Management System (VMS)
- Building Management System (BMS)
- Notification Service
- Audit Service

---

# 14. Documents Generated

- Physical Access Request
- Access Approval Record
- Credential Issuance Record
- Privileged Access Authorization
- Access Review Report
- Credential Revocation Record
- Compliance Report
- Hospital Access Control Audit Log

---

# 15. Notifications

### Internal

- Access Request Submitted
- Access Approved
- Access Denied
- Credential Issued
- Credential Expiring
- Unauthorized Access Attempt
- Privileged Access Granted
- Access Revoked

### External

- Contractor Access Approval
- Vendor Access Notification
- Regulatory Inspector Access Approval
- Emergency Services Access Activation

---

# 16. KPIs

### Access Governance

- Access Approval Time
- Credential Provisioning Time
- Access Review Completion Rate
- Dormant Credential Rate

### Security

- Unauthorized Access Attempts
- Door Denial Rate
- Tailgating Incidents
- Forced Entry Events

### Operational Performance

- Credential Replacement Time
- Emergency Access Activation Time
- Badge Utilization Rate
- Mobile Credential Adoption

### Compliance

- Role-Based Access Compliance
- Privileged Access Review Compliance
- Temporary Access Expiration Compliance
- Audit Findings

### Governance

- Access Policy Compliance
- Access Synchronization Accuracy
- Identity Lifecycle Accuracy
- Enterprise Physical Security Index

---

# 17. Pain Points (Current State)

- Physical access permissions are frequently managed independently by HR, security, IT, and facilities, resulting in inconsistent authorization practices.
- Employee onboarding, transfers, and offboarding are often not synchronized with physical access systems, leaving obsolete access rights active.
- Separate access control platforms across campuses make enterprise governance difficult.
- Temporary contractor and vendor access is often manually managed and may not automatically expire.
- Access control systems are commonly disconnected from workforce identity management, requiring duplicate administration.
- Security teams have limited visibility into dormant credentials and excessive access privileges.
- Badge replacement, lost credentials, and emergency overrides are frequently managed through manual processes.
- Physical access analytics are limited, reducing insight into occupancy patterns, policy violations, and access trends.
- Regulatory audits require manual extraction of access logs, approval records, and credential histories.
- Emergency lockdowns and access policy changes often require manual coordination across multiple systems.

---

# 18. UX Opportunities

- **Enterprise Access Control Command Center** displaying live door status, credential health, active access events, denied entries, occupancy, and security alerts.
- **Role-Based Access Management Workspace** allowing administrators to define standardized access templates aligned with organizational roles.
- **Access Request Portal** enabling managers to request, approve, extend, or revoke physical access with automated workflow guidance.
- **Credential Lifecycle Dashboard** tracking badge issuance, expiration, replacements, lost credentials, and dormant access rights.
- **Interactive Facility Security Map** visualizing access-controlled zones, secured doors, emergency overrides, occupancy, and active alarms.
- **Privileged Access Dashboard** monitoring high-security areas such as pharmacies, laboratories, data centers, operating theatres, and controlled drug storage.
- **Mobile Security Administration App** supporting credential activation, temporary access issuance, badge suspension, and emergency override management.
- **Executive Security Governance Dashboard** presenting enterprise access trends, compliance, unauthorized access attempts, and policy adherence.
- **Emergency Lockdown Dashboard** coordinating access restrictions, emergency responder access, and real-time facility security status.
- **Enterprise Search** supporting retrieval by credential ID, employee, contractor, department, door, access zone, role, or authorization status.

---

# 19. Future Automation Opportunities

- AI-powered access governance automatically recommending least-privilege access based on job role, department, historical behavior, and organizational policy.
- Behavioral analytics identifying anomalous physical access patterns, unusual movement, after-hours access, and credential misuse.
- Mobile digital credentials replacing physical badges using secure NFC and digital identity wallets.
- Biometric authentication for high-security clinical and infrastructure areas using facial recognition, fingerprint, or palm vein technologies where organizational policy permits.
- AI copilots assisting administrators with access reviews, policy validation, segregation-of-duty analysis, and regulatory compliance.
- Intelligent access provisioning automatically synchronizing HR lifecycle events with physical access permissions in real time.
- Predictive occupancy analytics optimizing security staffing, emergency planning, and building utilization.
- Computer vision detecting tailgating, piggybacking, unauthorized entry, and abnormal access behaviors.
- Enterprise interoperability automatically coordinating access management with HR, visitor management, security incidents, emergency management, workforce scheduling, and facilities operations.
- **Enterprise Intelligent Physical Access Platform** integrating AI-driven access governance, behavioral analytics, digital credentials, biometrics, computer vision, predictive occupancy, and enterprise physical security into a unified healthcare access management ecosystem.

---

# 20. Enterprise Design Note

**Hospital Access Control Management** is an **enterprise Physical Access Governance capability** responsible for authorizing, provisioning, enforcing, monitoring, reviewing, and governing physical access permissions across all healthcare facilities. It owns access policies, physical access authorizations, credential lifecycle management, access reviews, access event governance, privileged access management, and enterprise access analytics. It **does not** own enterprise workforce identity, visitor registration, security incident investigations, door hardware maintenance, or cybersecurity identity governance.

Ownership is intentionally separated across enterprise services:

- **Hospital Access Control Management Service** owns physical access policies, access requests, approval workflows, credential governance, access reviews, privileged access management, and access analytics.
- **Physical Access Control System (PACS)** owns controllers, readers, doors, credential validation, access enforcement, alarm generation, anti-passback logic, and physical access event recording.
- **Enterprise Identity & Access Management (IAM)** owns enterprise workforce identities, authentication, role assignments, identity lifecycle, federation, and synchronization with HR systems.
- **Human Resource Management System (HRMS)** owns employee lifecycle events including onboarding, transfers, leave, termination, organizational hierarchy, and employment status that drive access provisioning.
- **Visitor Access Management Service** owns visitor identities, temporary visitor credentials, visitor authorization, and visitor movement, while consuming access policies enforced through PACS.
- **Security Incident Management Service** owns investigations arising from unauthorized access, credential misuse, forced entry, or security breaches detected through access control.
- **Video Management System (VMS)** owns surveillance recording, camera management, video evidence, and visual verification of access events.
- **Building Management System (BMS)** owns building automation, door status monitoring, emergency building controls, fire integration, and environmental events influencing access behavior.
- **Notification Service** owns access approval notifications, credential expiration reminders, unauthorized access alerts, emergency lockdown communications, and administrative messaging.
- **Audit Service** owns immutable audit trails, access histories, approval records, credential lifecycle logs, policy changes, privileged access reviews, and governance evidence.

### FHIR Resources

Hospital Access Control Management primarily supports physical security and operational governance while interoperating with healthcare systems using selected HL7 FHIR resources where physical access influences healthcare operations.

- **Person** – Represents enterprise identities reconciled across workforce, contractor, and external identity sources while remaining independent of clinical roles.
- **Practitioner** – Represents clinicians, employees, contractors, and authorized workforce members receiving physical access permissions.
- **PractitionerRole** – Represents organizational roles that determine role-based physical access policies, departmental assignments, and authorization levels.
- **Organization** – Represents healthcare organizations, departments, external contractors, vendors, and partner organizations associated with physical access.
- **Location** – Represents campuses, buildings, departments, operating theatres, pharmacies, laboratories, engineering spaces, server rooms, restricted areas, and access-controlled zones.
- **Task** – Represents access requests, approvals, credential provisioning, access reviews, revocations, badge replacement, and emergency access workflows.
- **Communication** – Supports approval notifications, credential issuance messages, security alerts, emergency lockdown communications, and stakeholder coordination.
- **DocumentReference** – Stores access requests, approval records, authorization documents, policy acknowledgements, credential issuance records, compliance reports, and audit evidence.
- **Measure** – Represents access governance KPIs including provisioning time, unauthorized access attempts, privileged access compliance, credential utilization, and access review performance.
- **MeasureReport** – Represents executive access governance dashboards, compliance reports, security scorecards, access trend analyses, benchmarking reports, and enterprise physical access summaries.
- **Provenance** – Provides a complete audit trail for access requests, approvals, credential lifecycle events, access policy modifications, privilege reviews, and governance activities.
- **Identifier** – Represents credential identifiers, badge identifiers, access authorization identifiers, door identifiers, zone identifiers, access request identifiers, and enterprise hospital access control identifiers supporting complete end-to-end access traceability.