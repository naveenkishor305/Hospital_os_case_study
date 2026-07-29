
# 1. Workflow Overview

## Purpose

The **Care Coordination & Transitional Care Management** workflow governs the planning, coordination, execution, monitoring, and evaluation of patient care transitions across the healthcare continuum. It ensures that patients experience safe, timely, and coordinated transitions between care settings while minimizing fragmentation, preventing avoidable readmissions, improving treatment adherence, and supporting long-term health outcomes.

The workflow coordinates transitions across emergency departments, inpatient units, ICUs, operating rooms, rehabilitation, behavioral health, outpatient clinics, home healthcare, skilled nursing facilities, long-term care, hospice, community providers, primary care, specialty care, pharmacies, and social service organizations. It integrates clinical, social, financial, rehabilitation, and community care activities into a single coordinated transition plan.

Care Coordination & Transitional Care Management serves as the enterprise orchestration capability responsible for managing continuity of care beyond individual clinical encounters.

Unlike **Community Resource & Financial Assistance Management**, which coordinates social resources and financial support, Care Coordination & Transitional Care Management focuses on **cross-provider clinical coordination, transition planning, interdisciplinary collaboration, follow-up management, continuity of care, and longitudinal patient navigation**.

The workflow begins when a patient is identified as requiring coordinated care across multiple providers or care settings.

---

# 2. Business Objectives

- Ensure seamless transitions across care settings.
- Improve continuity of care.
- Reduce avoidable hospital readmissions.
- Improve treatment adherence.
- Enhance multidisciplinary collaboration.
- Improve patient and caregiver engagement.
- Coordinate post-discharge services.
- Reduce care fragmentation.
- Improve long-term clinical outcomes.
- Support value-based care initiatives.

---

# 3. Workflow Trigger

The workflow begins after:

- Hospital admission.
- Complex discharge planning initiated.
- Multiple specialties involved.
- High-risk patient identified.
- Chronic disease management enrollment.
- Rehabilitation discharge planned.
- ICU discharge initiated.
- Emergency department discharge requiring follow-up.
- Community care transition required.
- Home healthcare referral initiated.

Common transition pathways include:

- Hospital to Home
- Hospital to Rehabilitation
- Hospital to Skilled Nursing Facility
- Hospital to Long-Term Care
- Hospital to Hospice
- Emergency Department to Primary Care
- ICU to General Ward
- Pediatric Transition to Adult Care
- Oncology Care Continuum
- Chronic Disease Care Coordination
- Behavioral Health Transition
- Home Healthcare Coordination

---

# 4. Actors

## Primary Actors

- Care Coordinator
- Transitional Care Nurse

## Supporting Actors

- Physician
- Nurse
- Case Manager
- Medical Social Worker
- Pharmacist
- Rehabilitation Therapist
- Discharge Planner
- Primary Care Provider

## External Actors

- Patient
- Family Members
- Caregivers
- Home Healthcare Providers
- Community Providers
- Skilled Nursing Facilities
- Pharmacies
- Insurance Providers

---

## Supporting Systems

- Care Coordination & Transitional Care Management Service
- Electronic Medical Record (EMR)
- Care Planning Management Service
- Discharge Planning Management Service
- Social Work Case Management Service
- Community Resource & Financial Assistance Management Service
- Referral Management Service
- Scheduling & Resource Management System
- Clinical Decision Support System (CDSS)
- Notification Service
- Audit Service

---

# 5. Preconditions

- Patient registered.
- Clinical encounter established.
- Transition need identified.
- Relevant clinical documentation available.
- Receiving provider identified where applicable.
- Care coordination resources available.

---

# 6. Inputs

## Patient Information

- Demographics
- Contact Information
- Caregiver Information
- Preferred Language
- Advance Directives

---

## Clinical Information

- Diagnoses
- Medication List
- Allergies
- Care Plans
- Functional Status
- Discharge Summary
- Rehabilitation Status

---

## Coordination Information

- Transition Destination
- Follow-up Requirements
- Community Referrals
- Home Care Requirements
- Equipment Needs
- Transportation Arrangements

---

## Operational Information

- Provider Availability
- Appointment Availability
- Community Capacity
- Insurance Authorizations

---

# 7. High-Level Workflow

```
Identify transition need
           ↓
Assess coordination requirements
           ↓
Develop transition care plan
           ↓
Coordinate multidisciplinary services
           ↓
Execute care transition
           ↓
Monitor post-transition progress
           ↓
Resolve care gaps
           ↓
Complete transitional care episode
```

---

# 8. Detailed Process Steps

## Step 1

A patient requiring coordinated transition is identified.

Triggers include:

- Hospital discharge
- High-risk admission
- Complex chronic disease
- Rehabilitation completion
- Community referral
- Multiple provider involvement

The care coordination episode is initiated.

---

## Step 2

A comprehensive transition assessment is completed.

Assessment includes:

- Clinical stability
- Functional status
- Medication reconciliation
- Psychosocial needs
- Caregiver readiness
- Home environment
- Community resource requirements
- Follow-up needs

Transition risks are documented.

---

## Step 3

A multidisciplinary transition care plan is created.

The plan includes:

- Follow-up appointments
- Medication management
- Rehabilitation continuation
- Home healthcare
- Community services
- Patient education
- Monitoring schedule
- Escalation criteria

Responsibilities are assigned.

---

## Step 4

Services are coordinated.

Activities include:

- Scheduling appointments
- Confirming referrals
- Coordinating transportation
- Arranging equipment
- Sharing clinical information
- Confirming receiving providers

All stakeholders receive the transition plan.

---

## Step 5

The patient transitions to the next care setting.

Examples include:

- Home discharge
- Rehabilitation admission
- Skilled nursing transfer
- Community care enrollment
- Hospice admission
- Primary care follow-up

Transition completion is confirmed.

---

## Step 6

Post-transition follow-up is performed.

Monitoring includes:

- Appointment attendance
- Medication adherence
- Clinical deterioration
- Patient understanding
- Caregiver concerns
- Community service activation

Care gaps are identified.

---

## Step 7

Care gaps are resolved.

Examples include:

- Missed appointments
- Medication issues
- Equipment delays
- Home care activation
- Financial barriers
- Clinical deterioration

Escalations occur as needed.

---

## Step 8

The transition episode is evaluated.

Evaluation includes:

- Transition success
- Readmission avoidance
- Patient satisfaction
- Care continuity
- Provider communication
- Goal achievement

Lessons learned are documented.

---

## Step 9

The transitional care episode is closed.

Closure documentation includes:

- Transition summary
- Follow-up completion
- Outstanding issues
- Community provider handoff
- Outcome measures

Workflow completed.

---

# 9. Decision Points

- Does the patient require coordinated transition?
- Is the patient medically ready for transition?
- Are follow-up services available?
- Is home support sufficient?
- Are community resources activated?
- Have all referrals been accepted?
- Are post-transition risks identified?
- Can the transition episode be closed?

---

# 10. Business Rules

- Every high-risk transition shall include a documented transition care plan.
- Medication reconciliation shall be completed before transition.
- Follow-up appointments shall be scheduled before discharge whenever feasible.
- Receiving providers shall receive appropriate clinical documentation.
- Patients and caregivers shall receive transition education.
- Post-transition follow-up shall occur according to organizational policy.
- Care coordination activities shall be documented throughout the episode.
- Every transition activity shall be fully auditable.

---

# 11. Exception Scenarios

- Receiving provider unavailable.
- Home environment unsafe.
- Patient declines transition plan.
- Community services unavailable.
- Follow-up appointment unavailable.
- Medication access delayed.
- Transportation unavailable.
- Readmission before follow-up.
- Insurance authorization denied.
- Enterprise integration failure.

---

# 12. Outputs

- Transition Care Plan
- Care Coordination Summary
- Follow-up Schedule
- Community Coordination Record
- Transition Outcome Report
- Care Gap Resolution Log
- Transitional Care Episode Summary
- Audit Record

---

# 13. Systems Involved

- Care Coordination & Transitional Care Management Service
- Electronic Medical Record (EMR)
- Care Planning Management Service
- Discharge Planning Management Service
- Social Work Case Management Service
- Community Resource & Financial Assistance Management Service
- Referral Management Service
- Scheduling & Resource Management System
- Clinical Decision Support System (CDSS)
- Notification Service
- Audit Service

---

# 14. Documents Generated

- Transition Care Plan
- Care Coordination Notes
- Medication Reconciliation Record
- Referral Summary
- Follow-up Appointment Schedule
- Transition Outcome Report
- Transitional Care Episode Summary
- Care Coordination Audit Log

---

# 15. Notifications

### Internal

- Care Coordination Initiated
- Transition Plan Created
- Follow-up Appointment Scheduled
- Referral Accepted
- Care Gap Identified
- High-Risk Transition Alert
- Transition Completed
- Transitional Care Episode Closed

### External

- Patient Discharge Instructions
- Caregiver Education Notification
- Receiving Provider Handoff
- Home Healthcare Referral
- Community Service Activation
- Follow-up Appointment Reminder

---

# 16. KPIs

### Clinical Performance

- 30-Day Readmission Rate
- Successful Care Transition Rate
- Medication Reconciliation Completion Rate
- Follow-up Completion Rate

### Operational Performance

- Transition Planning Completion Time
- Referral Acceptance Time
- Care Gap Resolution Time
- Coordination Efficiency

### Patient Outcomes

- Patient Satisfaction
- Caregiver Satisfaction
- Treatment Adherence
- Post-Transition Quality of Life

### Quality Performance

- Transition Documentation Completeness
- Handoff Communication Accuracy
- Care Plan Compliance
- Continuity of Care Index

### Governance

- Audit Compliance
- Regulatory Compliance
- Value-Based Care Performance
- Transition SLA Compliance

---

# 17. Pain Points (Current State)

- Care transitions are frequently managed independently by different departments without enterprise-wide coordination.
- Discharge planning often begins late, reducing time available for arranging community services and follow-up care.
- Receiving providers may receive incomplete, delayed, or inconsistent clinical information.
- Medication reconciliation and follow-up scheduling are often performed using separate workflows with limited visibility.
- Community providers frequently lack real-time updates regarding discharge status and transition readiness.
- Patients and caregivers receive fragmented instructions from multiple clinical teams.
- Follow-up activities after discharge rely heavily on manual phone calls and spreadsheets.
- High-risk patients are not consistently identified for enhanced transitional care.
- Leadership has limited visibility into transition performance, care gaps, readmissions, and continuity metrics.
- Regulatory and value-based care reporting requires manual aggregation across multiple systems.

---

# 18. UX Opportunities

- **Care Coordination Workspace** providing a unified view of the patient's complete transition journey, care team, tasks, and follow-up activities.
- **Transition Readiness Dashboard** highlighting outstanding clinical, social, financial, rehabilitation, and operational requirements before transition.
- **Longitudinal Care Timeline** visualizing admissions, referrals, rehabilitation, discharge planning, community services, follow-up visits, and long-term outcomes.
- **Care Gap Dashboard** automatically identifying missed appointments, incomplete referrals, delayed services, medication issues, and unresolved risks.
- **Receiving Provider Portal** enabling secure access to transition documents, care plans, medication reconciliation, and follow-up recommendations.
- **Patient Transition Portal** allowing patients and caregivers to access discharge instructions, appointments, medications, educational resources, and community contacts.
- **Executive Care Coordination Dashboard** presenting readmissions, transition success rates, care gap trends, provider collaboration, and operational KPIs.
- **Multidisciplinary Task Board** coordinating responsibilities across physicians, nurses, pharmacists, therapists, social workers, case managers, and community providers.
- **Population Health Dashboard** identifying high-risk transition cohorts and monitoring longitudinal care outcomes.
- **Enterprise Search** supporting retrieval by patient, transition episode, receiving provider, discharge destination, care coordinator, follow-up status, or transition outcome.

---

# 19. Future Automation Opportunities

- AI-powered transition risk prediction identifying patients at high risk of readmission, care fragmentation, medication non-adherence, or unsuccessful discharge.
- Machine learning models recommending personalized transition pathways based on diagnosis, functional status, social determinants, and historical outcomes.
- Intelligent care orchestration automatically coordinating appointments, referrals, transportation, equipment delivery, and community services.
- AI copilots assisting care coordinators by identifying outstanding tasks, summarizing clinical history, recommending interventions, and generating transition documentation.
- Generative AI producing discharge summaries, transition plans, patient education materials, provider handoff documents, and follow-up communications.
- Digital patient navigators supporting medication reminders, symptom monitoring, appointment adherence, and secure messaging after discharge.
- Predictive analytics identifying care gaps before they result in readmissions or emergency visits.
- Bidirectional interoperability with community providers enabling real-time updates throughout the post-discharge journey.
- Enterprise analytics correlating care coordination activities with patient outcomes, readmissions, healthcare utilization, and value-based reimbursement.
- **Enterprise Intelligent Care Coordination Platform** integrating care planning, discharge management, referral coordination, community services, predictive analytics, AI-assisted care navigation, longitudinal outcome monitoring, and population health intelligence into a unified enterprise continuity-of-care ecosystem.

---

# 20. Enterprise Design Note

**Care Coordination & Transitional Care Management** is an **enterprise Continuity of Care Orchestration capability** responsible for coordinating multidisciplinary care across transitions, developing transition care plans, managing care handoffs, monitoring post-transition progress, resolving care gaps, and ensuring continuity of care throughout the patient's healthcare journey. It owns transition coordination, longitudinal care coordination episodes, transition plans, follow-up orchestration, cross-provider collaboration, and transition outcome monitoring. It **does not** own clinical treatment delivery, discharge authorization, rehabilitation therapy, community resource program administration, or specialty-specific case management.

Ownership is intentionally separated across enterprise services:

- **Care Coordination & Transitional Care Management Service** owns transition assessments, transition care plans, multidisciplinary coordination, provider handoffs, follow-up orchestration, care gap management, and transition outcome monitoring.
- **Discharge Planning Management Service** owns discharge readiness assessments, discharge approvals, discharge documentation, discharge instructions, and discharge execution.
- **Care Planning Management Service** owns multidisciplinary clinical care plans and ongoing treatment goals during active episodes of care.
- **Social Work Case Management Service** owns psychosocial case management, advocacy, social interventions, and longitudinal social support.
- **Community Resource & Financial Assistance Management Service** owns eligibility determination, financial assistance coordination, community resource referrals, and non-clinical support program management.
- **Referral Management Service** owns referral creation, routing, acceptance, tracking, and referral lifecycle management across internal and external providers.
- **Electronic Medical Record (EMR)** owns the longitudinal clinical record, diagnoses, physician documentation, medications, laboratory results, encounter history, and supporting clinical information.
- **Scheduling & Resource Management System** owns appointment scheduling, provider calendars, resource allocation, and follow-up appointment management.
- **Clinical Decision Support System (CDSS)** owns transition risk scoring, evidence-based care coordination recommendations, readmission prediction, and clinical decision support.
- **Notification Service** owns appointment reminders, care coordination alerts, patient communications, caregiver notifications, provider handoff notifications, and escalation alerts.
- **Audit Service** owns immutable audit trails, transition history, care coordination activities, documentation revisions, handoff history, and regulatory compliance evidence.

### FHIR Resources

Care Coordination & Transitional Care Management is an enterprise continuity-of-care capability supporting standardized interoperability through HL7 FHIR resources.

- **Patient** – Represents the individual undergoing coordinated transitions between care settings.
- **Encounter** – Represents hospitalizations, outpatient visits, rehabilitation stays, home care encounters, community care episodes, and other transitions throughout the patient's care journey.
- **CarePlan** – Represents multidisciplinary transition care plans, longitudinal coordination plans, follow-up activities, and continuity-of-care objectives.
- **Goal** – Represents clinical, functional, rehabilitation, and transition-related goals monitored throughout the coordinated care episode.
- **ServiceRequest** – Represents referrals for follow-up care, rehabilitation, home healthcare, specialist consultation, community services, and ancillary services supporting the transition.
- **Task** – Represents care coordination activities, follow-up tasks, referral tracking, appointment coordination, medication reconciliation, patient outreach, and care gap resolution.
- **Observation** – Represents transition risk assessments, functional assessments, medication adherence indicators, patient-reported outcomes, social determinant assessments, and post-transition monitoring data.
- **Condition** – Represents diagnoses and clinical conditions influencing care coordination decisions and transition planning.
- **MedicationRequest** – Represents active medication therapy requiring continuation across care settings.
- **MedicationStatement** – Represents patient-reported medication use during transitional care follow-up.
- **Appointment** – Represents follow-up visits, primary care appointments, specialist consultations, rehabilitation sessions, home healthcare visits, and community service appointments.
- **Practitioner** – Represents physicians, nurses, pharmacists, therapists, care coordinators, social workers, case managers, and other professionals participating in coordinated care.
- **PractitionerRole** – Represents organizational roles and responsibilities supporting multidisciplinary care coordination.
- **Organization** – Represents hospitals, primary care providers, rehabilitation centers, home healthcare agencies, community organizations, pharmacies, skilled nursing facilities, and partner healthcare organizations.
- **Location** – Represents hospitals, outpatient clinics, rehabilitation facilities, patient homes, community care settings, long-term care facilities, and other locations involved in care transitions.
- **DocumentReference** – Stores transition care plans, discharge summaries, medication reconciliation records, care coordination notes, referral documents, follow-up summaries, and transition outcome reports.
- **Communication** – Supports provider handoffs, patient communications, caregiver notifications, appointment reminders, community coordination, and multidisciplinary collaboration.
- **Provenance** – Provides a complete audit trail for transition planning, care coordination activities, provider handoffs, follow-up actions, documentation revisions, approvals, and governance activities.
- **Identifier** – Represents transition episode identifiers, care coordination identifiers, transition care plan identifiers, follow-up identifiers, referral identifiers, provider handoff identifiers, discharge identifiers, and enterprise continuity-of-care workflow tracking identifiers supporting complete end-to-end traceability.