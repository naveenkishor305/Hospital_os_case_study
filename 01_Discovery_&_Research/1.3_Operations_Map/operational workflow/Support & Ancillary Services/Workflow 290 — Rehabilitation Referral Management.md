
# 1. Workflow Overview

## Purpose

The **Rehabilitation Referral Management** workflow governs the initiation, triage, prioritization, assignment, coordination, tracking, and closure of referrals for rehabilitation services across the healthcare enterprise. It ensures that patients requiring rehabilitative care are identified early, referred appropriately, assessed promptly, and connected with the appropriate rehabilitation disciplines to maximize functional recovery, independence, and quality of life.

The workflow supports referrals for inpatient, outpatient, emergency, intensive care, post-operative, neurological, orthopedic, cardiopulmonary, pediatric, geriatric, oncology, and community rehabilitation services. It enables coordinated management across physicians, nurses, rehabilitation specialists, care coordinators, discharge planners, and external rehabilitation providers.

Rehabilitation Referral Management serves as the entry point into the Rehabilitation Services domain, orchestrating referrals to Physiotherapy, Occupational Therapy, Speech & Language Therapy, Respiratory Therapy, and multidisciplinary rehabilitation programs.

Unlike **Physiotherapy Management** or other rehabilitation treatment workflows, which manage therapy delivery, Rehabilitation Referral Management focuses on **the lifecycle of rehabilitation referrals—from identification through acceptance, scheduling, and service initiation**.

The workflow begins whenever a rehabilitation need is identified.

---

# 2. Business Objectives

- Identify rehabilitation needs early.
- Ensure timely rehabilitation interventions.
- Standardize rehabilitation referral processes.
- Improve multidisciplinary coordination.
- Reduce delays in rehabilitation services.
- Optimize rehabilitation resource utilization.
- Support evidence-based referral prioritization.
- Improve patient recovery outcomes.
- Enhance continuity of care.
- Ensure regulatory and accreditation compliance.

---

# 3. Workflow Trigger

The workflow begins after:

- Physician requests rehabilitation services.
- Nursing assessment identifies rehabilitation needs.
- Post-operative rehabilitation required.
- Stroke or neurological event diagnosed.
- Orthopedic injury identified.
- ICU discharge requiring rehabilitation.
- Functional decline identified.
- Discharge planning initiated.
- Community rehabilitation requested.
- Existing rehabilitation plan requires additional specialty services.

Common rehabilitation referrals include:

- Physiotherapy
- Occupational Therapy
- Speech & Language Therapy
- Respiratory Therapy
- Cardiac Rehabilitation
- Pulmonary Rehabilitation
- Neurological Rehabilitation
- Orthopedic Rehabilitation
- Pediatric Rehabilitation
- Geriatric Rehabilitation
- Oncology Rehabilitation
- Community Rehabilitation
- Home-Based Rehabilitation
- Multidisciplinary Rehabilitation

---

# 4. Actors

## Primary Actors

- Referring Physician
- Rehabilitation Coordinator

## Supporting Actors

- Clinical Dietitian
- Nurse
- Physiotherapist
- Occupational Therapist
- Speech & Language Therapist
- Respiratory Therapist
- Care Coordinator
- Discharge Planner
- Case Manager

## External Actors

- Patient
- Family Members
- Caregivers
- External Rehabilitation Providers
- Community Health Services

---

## Supporting Systems

- Rehabilitation Referral Management Service
- Electronic Medical Record (EMR)
- Scheduling & Resource Management System
- Patient Administration System
- Bed Management System
- Care Coordination Platform
- Clinical Decision Support System (CDSS)
- Notification Service
- Audit Service

---

# 5. Preconditions

- Patient registered.
- Clinical encounter established.
- Rehabilitation need identified.
- Clinical documentation available.
- Referral criteria configured.
- Rehabilitation services operational.

---

# 6. Inputs

## Patient Information

- Patient Demographics
- Medical Record Number
- Current Location
- Admission Status
- Contact Information

---

## Clinical Information

- Diagnosis
- Clinical Notes
- Functional Status
- Mobility Assessment
- Cognitive Assessment
- Surgical History
- Laboratory Results (where applicable)

---

## Referral Information

- Referring Clinician
- Referral Reason
- Clinical Priority
- Requested Rehabilitation Discipline
- Clinical Goals
- Expected Outcomes

---

## Operational Information

- Rehabilitation Capacity
- Therapist Availability
- Service Locations
- Scheduling Constraints

---

# 7. High-Level Workflow

```
Identify rehabilitation need
           ↓
Create rehabilitation referral
           ↓
Review and triage referral
           ↓
Assign rehabilitation service
           ↓
Schedule rehabilitation assessment
           ↓
Notify care team and patient
           ↓
Track referral progress
           ↓
Close referral
```

---

# 8. Detailed Process Steps

## Step 1

A rehabilitation need is identified.

The referral may originate from:

- Physician
- Nurse
- Discharge planner
- ICU team
- Emergency physician
- Specialist consultation

The rehabilitation referral process begins.

---

## Step 2

A rehabilitation referral is created.

The referral includes:

- Clinical diagnosis
- Functional limitations
- Rehabilitation goals
- Priority level
- Requested discipline
- Supporting documentation

The referral is submitted.

---

## Step 3

Referral triage is performed.

The rehabilitation coordinator reviews:

- Referral completeness
- Clinical urgency
- Patient stability
- Rehabilitation eligibility
- Resource availability

Priority is assigned.

---

## Step 4

The appropriate rehabilitation service is assigned.

Assignment considers:

- Required specialty
- Therapist expertise
- Location
- Workload
- Scheduling availability

Referral ownership is established.

---

## Step 5

Initial rehabilitation assessment is scheduled.

Scheduling includes:

- Patient availability
- Therapist availability
- Equipment needs
- Care setting
- Clinical urgency

Appointments are confirmed.

---

## Step 6

Stakeholders are notified.

Notifications are sent to:

- Referring clinician
- Assigned therapist
- Nursing team
- Patient
- Caregiver (where applicable)

Care coordination begins.

---

## Step 7

Referral progress is monitored.

Tracking includes:

- Referral acceptance
- Assessment completion
- Scheduling delays
- Service initiation
- Pending actions

Escalations occur when necessary.

---

## Step 8

Referral is completed.

Completion occurs when:

- Initial assessment performed
- Rehabilitation plan initiated
- Referral transferred
- Referral cancelled with documented reason

Referral outcome is documented.

---

## Step 9

Referral history is archived.

Historical information supports:

- Continuity of care
- Rehabilitation analytics
- Operational reporting
- Regulatory compliance
- Quality improvement

Workflow completed.

---

# 9. Decision Points

- Does the patient require rehabilitation?
- Which rehabilitation discipline is appropriate?
- Is urgent rehabilitation required?
- Is the patient clinically stable?
- Are rehabilitation resources available?
- Should multiple rehabilitation services be involved?
- Is external rehabilitation required?
- Should the referral be closed or redirected?

---

# 10. Business Rules

- Rehabilitation referrals shall be initiated by authorized clinical personnel or approved protocols.
- Every referral shall include sufficient clinical justification.
- Urgent referrals shall follow defined organizational response times.
- Referral prioritization shall follow standardized triage criteria.
- Rehabilitation referrals shall be electronically tracked throughout their lifecycle.
- Significant clinical status changes shall trigger referral review.
- Referral decisions shall be documented in the patient's clinical record.
- Every referral activity shall be fully auditable.

---

# 11. Exception Scenarios

- Incomplete referral information.
- Patient medically unstable.
- Rehabilitation service unavailable.
- Therapist unavailable.
- Duplicate referral submitted.
- Patient declines rehabilitation.
- Referral redirected to another specialty.
- External referral required.
- Scheduling conflict.
- Enterprise integration failure.

---

# 12. Outputs

- Rehabilitation Referral Record
- Referral Priority Classification
- Assigned Rehabilitation Service
- Rehabilitation Appointment
- Referral Status Report
- Referral Outcome Record
- Audit Record

---

# 13. Systems Involved

- Rehabilitation Referral Management Service
- Electronic Medical Record (EMR)
- Scheduling & Resource Management System
- Patient Administration System
- Bed Management System
- Care Coordination Platform
- Clinical Decision Support System (CDSS)
- Notification Service
- Audit Service

---

# 14. Documents Generated

- Rehabilitation Referral Form
- Referral Triage Assessment
- Appointment Confirmation
- Rehabilitation Assignment Record
- Referral Outcome Report
- Referral Progress Report
- Rehabilitation Referral Audit Log

---

# 15. Notifications

### Internal

- Rehabilitation Referral Submitted
- Referral Assigned
- Referral Accepted
- Assessment Scheduled
- Referral Delayed
- Urgent Rehabilitation Referral
- Referral Redirected
- Referral Completed

### External

- Patient Appointment Notification
- Caregiver Appointment Information
- External Rehabilitation Referral Package (where applicable)

---

# 16. KPIs

### Clinical Performance

- Rehabilitation Referral Rate
- Time from Referral to Assessment
- Urgent Referral Response Time
- Rehabilitation Service Initiation Rate

### Operational Performance

- Referral Processing Time
- Referral Acceptance Rate
- Scheduling Efficiency
- Referral Backlog

### Patient Outcomes

- Rehabilitation Access Time
- Patient Satisfaction
- Referral Completion Rate
- Care Continuity Rate

### Quality Performance

- Referral Documentation Completeness
- Referral Appropriateness
- Multidisciplinary Referral Rate
- Clinical Guideline Compliance

### Governance

- SLA Compliance
- Audit Compliance
- Regulatory Compliance
- Referral Traceability

---

# 17. Pain Points (Current State)

- Rehabilitation referrals are frequently submitted using inconsistent documentation, leading to incomplete clinical information and delayed triage.
- Referral prioritization often depends on manual review, resulting in inconsistent urgency classification across departments.
- Physicians, nurses, therapists, and discharge planners have limited visibility into referral status after submission.
- Multiple rehabilitation disciplines may receive duplicate or fragmented referrals for the same patient.
- Scheduling rehabilitation assessments requires manual coordination across therapists, departments, and patient availability.
- Changes in patient condition are not always communicated promptly, leading to unnecessary appointments or inappropriate referrals.
- Community rehabilitation referrals often require manual preparation of referral documents and coordination with external providers.
- Leadership has limited visibility into rehabilitation demand, referral backlogs, response times, and service capacity.
- Measuring referral-to-treatment timelines requires consolidating information from multiple operational systems.
- Audit preparation requires reviewing referral records, scheduling systems, and clinical documentation separately.

---

# 18. UX Opportunities

- **Rehabilitation Referral Workspace** providing a unified interface for creating referrals, attaching clinical documentation, selecting rehabilitation disciplines, and tracking referral status.
- **Referral Triage Dashboard** displaying pending referrals prioritized by urgency, diagnosis, functional impairment, and service-level agreements.
- **Therapist Assignment Console** matching referrals with therapists based on specialty, workload, location, and availability.
- **Referral Timeline** presenting every milestone from referral creation through assessment, therapy initiation, and completion.
- **Care Coordination Dashboard** enabling physicians, therapists, nurses, and discharge planners to collaborate on rehabilitation planning in real time.
- **Executive Rehabilitation Dashboard** summarizing referral volumes, waiting times, discipline utilization, capacity, and performance indicators.
- **Community Referral Portal** supporting secure referral exchange with external rehabilitation providers and community services.
- **Patient Appointment Portal** allowing patients to view referral status, scheduled appointments, therapist information, and preparation instructions.
- **Capacity Planning Dashboard** forecasting rehabilitation demand and therapist utilization across specialties.
- **Enterprise Search** supporting retrieval by patient, diagnosis, rehabilitation discipline, therapist, referral priority, referring clinician, or referral status.

---

# 19. Future Automation Opportunities

- AI-powered referral triage automatically prioritizing rehabilitation referrals based on diagnosis, functional status, clinical severity, and evidence-based guidelines.
- Machine learning models predicting rehabilitation needs immediately after admission or surgery, enabling proactive referrals.
- Intelligent therapist assignment balancing workload, specialization, patient location, and appointment availability.
- Predictive capacity planning forecasting rehabilitation demand, staffing requirements, and service bottlenecks.
- Generative AI producing referral summaries, clinical handoff documentation, and rehabilitation intake reports.
- Digital care orchestration automatically coordinating referrals across multiple rehabilitation disciplines for complex patients.
- Clinical decision support recommending rehabilitation pathways based on diagnosis, functional assessments, and expected recovery trajectories.
- Autonomous scheduling continuously optimizing appointments as patient status, therapist availability, or discharge plans change.
- AI copilots assisting rehabilitation coordinators by identifying delayed referrals, high-risk patients, and missed service opportunities.
- **Enterprise Rehabilitation Intelligence Platform** integrating referral management, multidisciplinary therapy services, scheduling, care coordination, discharge planning, predictive analytics, AI decision support, and community rehabilitation networks into a unified rehabilitation ecosystem.

---

# 20. Enterprise Design Note

**Rehabilitation Referral Management** is an **enterprise Rehabilitation Care Coordination capability** responsible for initiating, triaging, prioritizing, assigning, scheduling, tracking, and managing referrals for rehabilitation services across the healthcare enterprise. It owns the rehabilitation referral lifecycle, referral prioritization, service assignment, referral tracking, and coordination between referring clinicians and rehabilitation services. It **does not** own rehabilitation assessments, therapy treatment plans, therapy session documentation, or rehabilitation outcome measurement.

Ownership is intentionally separated across enterprise services:

- **Rehabilitation Referral Management Service** owns referral intake, triage, prioritization, therapist/service assignment, referral tracking, scheduling initiation, and referral lifecycle management.
- **Physiotherapy Management**, **Occupational Therapy Management**, **Speech & Language Therapy Management**, and **Respiratory Therapy Management** own discipline-specific assessments, treatment planning, therapy delivery, progress documentation, and patient outcomes.
- **Electronic Medical Record (EMR)** owns the longitudinal clinical record, diagnoses, physician documentation, functional assessments, and encounter history supporting referral decisions.
- **Scheduling & Resource Management System** owns therapist schedules, appointment booking, room allocation, equipment scheduling, and resource availability.
- **Patient Administration System** owns patient demographics, registration, admissions, discharges, transfers, and patient identity.
- **Bed Management System** owns inpatient location, bed assignments, and patient movement information supporting rehabilitation scheduling.
- **Care Coordination Platform** owns multidisciplinary care coordination, discharge planning, care transitions, and collaboration across rehabilitation disciplines.
- **Clinical Decision Support System (CDSS)** owns evidence-based referral guidance, rehabilitation eligibility rules, prioritization recommendations, and clinical alerts.
- **Notification Service** owns referral notifications, appointment reminders, reassignment alerts, escalation notifications, and stakeholder communications.
- **Audit Service** owns immutable audit trails, referral history, assignment changes, scheduling history, approvals, and regulatory compliance records.

### FHIR Resources

Rehabilitation Referral Management is a care coordination capability that enables standardized rehabilitation referrals using HL7 FHIR resources:

- **Patient** – Represents the individual referred for rehabilitation services.
- **Encounter** – Represents the clinical encounter during which rehabilitation needs are identified and referrals are initiated.
- **ServiceRequest** – Represents rehabilitation referrals requesting physiotherapy, occupational therapy, speech therapy, respiratory therapy, or multidisciplinary rehabilitation services.
- **Condition** – Represents diagnoses and clinical conditions supporting rehabilitation referral decisions.
- **Observation** – Represents functional assessments, mobility evaluations, cognitive assessments, neurological findings, pain scores, and other clinical observations supporting referral prioritization.
- **CarePlan** – Represents multidisciplinary rehabilitation planning following referral acceptance and initial assessment.
- **Appointment** – Represents scheduled rehabilitation assessments and initial therapy appointments.
- **Practitioner** – Represents referring physicians, rehabilitation coordinators, therapists, and rehabilitation specialists involved in referral processing.
- **PractitionerRole** – Represents therapist specialties, rehabilitation disciplines, and organizational roles used during referral assignment.
- **Location** – Represents hospitals, rehabilitation units, therapy departments, outpatient clinics, and community rehabilitation facilities.
- **Organization** – Represents healthcare organizations, rehabilitation departments, and external rehabilitation providers participating in referral management.
- **DocumentReference** – Stores referral forms, supporting clinical documentation, assessment summaries, external referral packages, and referral correspondence.
- **Communication** – Supports referral notifications, scheduling updates, appointment reminders, interdisciplinary coordination, and external provider communications.
- **Provenance** – Provides a complete audit trail for referral creation, triage, prioritization, assignment, scheduling, modifications, approvals, and governance activities.
- **Identifier** – Represents rehabilitation referral identifiers, appointment identifiers, therapist assignment identifiers, referral tracking identifiers, external referral identifiers, and enterprise rehabilitation workflow identifiers supporting complete end-to-end traceability.