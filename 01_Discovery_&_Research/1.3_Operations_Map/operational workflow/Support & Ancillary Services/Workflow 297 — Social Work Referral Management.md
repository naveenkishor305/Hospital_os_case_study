
# 1. Workflow Overview

## Purpose

The **Social Work Referral Management** workflow governs the identification, intake, triage, prioritization, assignment, coordination, tracking, and closure of referrals requiring clinical social work intervention across the healthcare enterprise. It ensures that patients experiencing psychosocial, financial, legal, safeguarding, behavioral, family, housing, or community support challenges are identified early and connected with appropriate social work services to improve health outcomes and care continuity.

The workflow supports social work referrals across emergency departments, inpatient care, intensive care, maternity, pediatrics, mental health, oncology, geriatrics, rehabilitation, palliative care, home care, outpatient services, and community health programs. It coordinates referrals originating from physicians, nurses, therapists, case managers, care coordinators, community agencies, and automated screening tools.

Social Work Referral Management serves as the enterprise intake and orchestration capability for all social work services.

Unlike **Rehabilitation Referral Management**, which coordinates rehabilitation services, Social Work Referral Management focuses on **psychosocial assessment requests, social care coordination, safeguarding referrals, financial assistance referrals, community resource linkage, and social work case assignment**.

The workflow begins when a social work need is identified and a referral is submitted.

---

# 2. Business Objectives

- Ensure timely access to social work services.
- Identify psychosocial risks early.
- Improve care coordination.
- Support vulnerable patient populations.
- Standardize social work referral management.
- Optimize social worker workload allocation.
- Improve discharge readiness.
- Strengthen community service integration.
- Reduce avoidable readmissions.
- Ensure regulatory and safeguarding compliance.

---

# 3. Workflow Trigger

The workflow begins after:

- Physician submits a social work referral.
- Nurse identifies psychosocial concerns.
- Therapist recommends social work involvement.
- Safeguarding concern identified.
- Domestic violence suspected.
- Child or adult protection concern raised.
- Financial hardship identified.
- Homelessness risk identified.
- Complex discharge planning required.
- Community resource assistance requested.
- Automated psychosocial risk screening generates a referral.

Common referral categories include:

- Financial Assistance
- Housing & Homelessness
- Safeguarding & Protection
- Domestic Violence
- Elder Abuse
- Child Protection
- Mental Health Support
- Substance Abuse Support
- Community Resource Coordination
- Family Counseling
- Caregiver Support
- End-of-Life Social Support
- Disability Support Services
- Legal Assistance
- Insurance & Benefits Assistance

---

# 4. Actors

## Primary Actors

- Medical Social Worker

## Supporting Actors

- Social Work Coordinator
- Physician
- Nurse
- Case Manager
- Care Coordinator
- Rehabilitation Therapist
- Psychologist
- Discharge Planner
- Financial Counselor

## External Actors

- Patient
- Family Members
- Caregivers
- Community Organizations
- Government Social Services
- NGOs
- Insurance Agencies
- Legal Authorities
- Child Protection Agencies
- Adult Safeguarding Agencies

---

## Supporting Systems

- Social Work Referral Management Service
- Electronic Medical Record (EMR)
- Care Coordination Platform
- Case Management System
- Scheduling & Resource Management System
- Community Resource Directory
- Clinical Decision Support System (CDSS)
- Notification Service
- Audit Service

---

# 5. Preconditions

- Patient registered.
- Clinical encounter established.
- Referral request submitted.
- Referral reason documented.
- Appropriate authorization available where required.
- Social work services available.

---

# 6. Inputs

## Patient Information

- Patient Demographics
- Contact Information
- Family Information
- Emergency Contacts
- Living Situation
- Insurance Information

---

## Clinical Information

- Diagnosis
- Functional Status
- Mental Health Status
- Discharge Planning Information
- Rehabilitation Status
- Physician Notes

---

## Social Assessment Information

- Financial Status
- Housing Status
- Employment Status
- Education
- Family Support
- Caregiver Availability
- Community Support
- Safeguarding Concerns

---

## Operational Information

- Referral Priority
- Social Worker Availability
- Community Resource Availability
- Geographic Coverage

---

# 7. High-Level Workflow

```
Identify social work need
            ↓
Submit social work referral
            ↓
Validate referral information
            ↓
Triage and prioritize referral
            ↓
Assign social worker
            ↓
Schedule initial assessment
            ↓
Track referral progress
            ↓
Close referral or escalate to case management
```

---

# 8. Detailed Process Steps

## Step 1

A need for social work intervention is identified.

The referral may originate from:

- Physician
- Nurse
- Therapist
- Care coordinator
- Case manager
- Emergency department
- Community provider
- Automated screening

The referral request is initiated.

---

## Step 2

Referral information is validated.

Validation includes:

- Patient identity
- Referral reason
- Clinical urgency
- Supporting documentation
- Safeguarding indicators
- Required approvals

Incomplete referrals are returned for correction.

---

## Step 3

The referral is triaged.

Assessment includes:

- Clinical urgency
- Psychosocial risk
- Safeguarding concerns
- Discharge impact
- Vulnerability assessment
- Community resource needs

Priority level is assigned.

---

## Step 4

The referral is assigned.

Assignment considers:

- Social worker expertise
- Caseload
- Geographic location
- Language requirements
- Patient complexity
- Regulatory requirements

Assignment is documented.

---

## Step 5

Initial social work assessment is scheduled.

The patient and family are contacted.

Appointment details are communicated.

Urgent referrals may receive immediate intervention.

---

## Step 6

Referral progress is monitored.

Tracking includes:

- Assessment completion
- Assignment status
- Appointment attendance
- Referral aging
- Escalations
- Pending documentation

Supervisors monitor outstanding referrals.

---

## Step 7

Referral disposition is determined.

Possible outcomes include:

- Accepted into social work case management
- Community referral completed
- Financial assistance initiated
- Safeguarding investigation initiated
- Discharge planning support initiated
- Referral declined
- Duplicate referral closed

Disposition is documented.

---

## Step 8

Referral is closed.

Closure includes:

- Outcome documentation
- Communication with referring clinician
- Community service confirmation
- Patient notification
- Audit completion

Workflow completed.

---

# 9. Decision Points

- Is the referral complete?
- Does the referral require urgent intervention?
- Is safeguarding involved?
- Should the referral be escalated?
- Does the patient require ongoing case management?
- Are community services available?
- Should multiple agencies be involved?
- Can the referral be closed?

---

# 10. Business Rules

- Every referral shall include a documented reason for referral.
- High-risk safeguarding referrals shall receive immediate priority.
- Duplicate referrals shall be identified and consolidated where appropriate.
- Referral prioritization shall follow approved organizational criteria.
- Assignment shall consider workload and professional competency.
- Referral status shall remain visible until closure.
- Referral outcomes shall be documented before closure.
- Every referral activity shall be fully auditable.

---

# 11. Exception Scenarios

- Incomplete referral.
- Duplicate referral.
- No social worker available.
- Community resource unavailable.
- Patient declines social work involvement.
- Emergency safeguarding escalation.
- Incorrect referral service selected.
- Communication failure.
- Community agency rejects referral.
- Enterprise integration failure.

---

# 12. Outputs

- Social Work Referral Record
- Referral Priority Assignment
- Social Worker Assignment
- Referral Status Report
- Community Referral Record
- Referral Closure Summary
- Audit Record

---

# 13. Systems Involved

- Social Work Referral Management Service
- Electronic Medical Record (EMR)
- Care Coordination Platform
- Case Management System
- Scheduling & Resource Management System
- Community Resource Directory
- Clinical Decision Support System (CDSS)
- Notification Service
- Audit Service

---

# 14. Documents Generated

- Social Work Referral Form
- Referral Triage Report
- Assignment Record
- Initial Assessment Appointment
- Referral Outcome Summary
- Community Referral Documentation
- Referral Closure Report
- Social Work Referral Audit Log

---

# 15. Notifications

### Internal

- New Social Work Referral
- High Priority Referral Alert
- Safeguarding Referral Escalation
- Referral Assigned
- Assessment Appointment Scheduled
- Referral Aging Alert
- Referral Closed
- Community Agency Response Received

### External

- Patient Appointment Reminder
- Caregiver Notification
- Community Agency Referral
- Government Social Service Referral
- Referring Clinician Outcome Notification

---

# 16. KPIs

### Clinical Performance

- High-Risk Referral Response Time
- Safeguarding Referral Compliance
- Appropriate Referral Acceptance Rate
- Referral-to-Assessment Time

### Operational Performance

- Referral Volume
- Assignment Time
- Referral Aging
- Social Worker Caseload Distribution

### Patient Outcomes

- Community Resource Connection Rate
- Discharge Delay Reduction
- Patient Satisfaction
- Caregiver Satisfaction

### Quality Performance

- Referral Documentation Completeness
- Duplicate Referral Rate
- Referral Prioritization Accuracy
- Community Referral Success Rate

### Governance

- Audit Compliance
- Safeguarding Compliance
- Regulatory Reporting Compliance
- Referral SLA Compliance

---

# 17. Pain Points (Current State)

- Social work referrals are frequently submitted using inconsistent forms and varying clinical documentation standards.
- High-risk safeguarding referrals may compete with routine referrals without standardized enterprise prioritization.
- Referral tracking often relies on spreadsheets or manual follow-up, making referral aging difficult to monitor.
- Community resource availability is not always visible during referral triage, leading to delayed coordination.
- Multiple departments may submit duplicate referrals for the same patient without centralized visibility.
- Assignment decisions are frequently manual and do not account for workload balancing, specialization, or geographic coverage.
- Communication with community organizations often occurs outside the hospital information system through phone calls or email.
- Clinicians have limited visibility into referral status after submission.
- Leadership lacks real-time insight into referral demand, response times, safeguarding workload, and service capacity.
- Regulatory audits require manually reconstructing referral histories across multiple systems and external agencies.

---

# 18. UX Opportunities

- **Social Work Referral Workspace** providing a unified interface for referral submission, triage, assignment, tracking, and closure.
- **Referral Triage Dashboard** prioritizing referrals based on psychosocial risk, safeguarding concerns, discharge impact, and organizational SLAs.
- **Social Worker Caseload Dashboard** balancing assignments based on expertise, workload, geography, language, and service specialization.
- **Referral Lifecycle Timeline** visualizing submission, validation, triage, assignment, assessment, disposition, and closure.
- **Community Resource Explorer** enabling rapid discovery of available housing, financial assistance, counseling, disability, legal, and social support services.
- **Safeguarding Command Center** highlighting urgent child protection, elder abuse, domestic violence, and high-risk social cases requiring immediate escalation.
- **Executive Social Work Dashboard** presenting referral volumes, turnaround times, caseload distribution, safeguarding metrics, community referral success, and operational KPIs.
- **Multidisciplinary Collaboration Workspace** facilitating communication between clinicians, case managers, social workers, discharge planners, and community organizations.
- **Patient & Caregiver Portal** allowing patients to receive appointment information, educational resources, referral updates, and community service contacts.
- **Enterprise Search** supporting retrieval by patient, referral type, social worker, community agency, safeguarding status, referral priority, or referral outcome.

---

# 19. Future Automation Opportunities

- AI-powered psychosocial risk screening automatically identifying patients likely to require social work intervention based on clinical, demographic, behavioral, and social determinant data.
- Machine learning models predicting discharge barriers, homelessness risk, caregiver burden, financial hardship, and likelihood of community support needs.
- Intelligent referral routing automatically assigning referrals based on urgency, specialization, language, geography, workload, and historical outcomes.
- AI copilots assisting social workers by summarizing clinical history, identifying missing referral information, recommending community resources, and drafting documentation.
- Knowledge graph–based community resource matching dynamically recommending the most appropriate government, NGO, charitable, and healthcare support programs.
- Generative AI producing referral summaries, community referral letters, safeguarding documentation, case handoff notes, and follow-up communications.
- Predictive workload balancing continuously optimizing social worker assignments across facilities and service lines.
- Automated outcome tracking monitoring successful community engagement, service utilization, and long-term social support effectiveness.
- Digital collaboration platforms securely integrating healthcare organizations with community agencies for real-time referral status updates.
- **Enterprise Intelligent Social Care Coordination Platform** integrating psychosocial screening, referral management, safeguarding, community resource coordination, predictive analytics, AI-assisted case assignment, and longitudinal social care intelligence into a unified enterprise social work ecosystem.

---

# 20. Enterprise Design Note

**Social Work Referral Management** is an **enterprise Social Care Intake and Referral capability** responsible for receiving, validating, triaging, prioritizing, assigning, tracking, escalating, and closing referrals requiring social work intervention. It owns the social work referral lifecycle, referral prioritization, assignment workflows, safeguarding referral routing, and referral status management. It **does not** own comprehensive social work assessments, ongoing social work case management, discharge planning, community service delivery, or multidisciplinary care planning.

Ownership is intentionally separated across enterprise services:

- **Social Work Referral Management Service** owns referral intake, validation, prioritization, assignment, referral tracking, referral escalation, referral disposition, and referral closure.
- **Social Work Case Management Service** owns psychosocial assessments, intervention planning, ongoing case management, family support, community coordination, advocacy, and longitudinal social work documentation.
- **Electronic Medical Record (EMR)** owns the longitudinal clinical record, diagnoses, physician documentation, nursing documentation, encounter history, medications, and supporting clinical information.
- **Care Coordination Platform** owns multidisciplinary collaboration, discharge coordination, care transitions, and cross-functional communication.
- **Case Management System** owns active social work cases, intervention plans, case reviews, and longitudinal case tracking.
- **Scheduling & Resource Management System** owns appointment scheduling, social worker calendars, workload balancing, and resource allocation.
- **Community Resource Directory** owns the catalog of community organizations, eligibility criteria, referral endpoints, and available social support programs.
- **Clinical Decision Support System (CDSS)** owns referral screening rules, psychosocial risk scoring, safeguarding alerts, and referral prioritization recommendations.
- **Notification Service** owns referral alerts, assignment notifications, appointment reminders, safeguarding escalations, and communications with patients, caregivers, clinicians, and community organizations.
- **Audit Service** owns immutable audit trails, referral history, assignment history, escalation records, documentation revisions, and regulatory compliance evidence.

### FHIR Resources

Social Work Referral Management is an enterprise referral coordination capability supporting standardized interoperability through HL7 FHIR resources.

- **Patient** – Represents the individual requiring social work services.
- **Encounter** – Represents the clinical encounter during which the need for social work intervention was identified.
- **ServiceRequest** – Represents the social work referral requesting psychosocial assessment, safeguarding intervention, financial assistance, community support, or other social services.
- **Task** – Represents referral validation, triage, assignment, follow-up, community coordination, escalation, and closure activities assigned to social workers or coordinators.
- **Condition** – Represents social, behavioral, or clinical conditions contributing to the referral, including safeguarding concerns where clinically documented.
- **Observation** – Represents psychosocial screening results, social determinant assessments, vulnerability scores, caregiver assessments, and referral prioritization metrics.
- **Appointment** – Represents scheduled social work intake appointments, family meetings, safeguarding reviews, or community coordination sessions.
- **Practitioner** – Represents medical social workers, coordinators, and clinicians participating in referral processing.
- **PractitionerRole** – Represents social work specialties, safeguarding roles, discharge planning roles, and organizational responsibilities.
- **Organization** – Represents hospitals, social work departments, community organizations, government agencies, NGOs, and partner service providers participating in referral coordination.
- **Location** – Represents hospitals, outpatient clinics, community centers, social service offices, patient homes, and other locations where referral activities occur.
- **DocumentReference** – Stores referral forms, triage reports, supporting documentation, referral outcomes, and referral closure summaries.
- **Communication** – Supports referral notifications, community agency communications, patient and caregiver notifications, multidisciplinary coordination, and safeguarding communications.
- **Provenance** – Provides a complete audit trail for referral creation, triage decisions, assignments, escalations, status changes, documentation updates, approvals, and governance activities.
- **Identifier** – Represents referral identifiers, triage identifiers, assignment identifiers, safeguarding referral identifiers, community referral identifiers, closure identifiers, and enterprise social work referral tracking identifiers supporting complete end-to-end traceability.