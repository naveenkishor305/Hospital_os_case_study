
# 1. Workflow Overview

## Purpose

The **Rehabilitation Care Planning Management** workflow governs the creation, coordination, execution, monitoring, review, and continuous optimization of individualized multidisciplinary rehabilitation care plans across the healthcare enterprise. It ensures that rehabilitation interventions delivered by physiotherapy, occupational therapy, speech & language therapy, respiratory therapy, nursing, physicians, psychology, nutrition, social work, and care coordination teams are aligned toward shared functional goals and measurable patient outcomes.

The workflow supports rehabilitation planning across inpatient, outpatient, intensive care, post-acute care, neurological rehabilitation, orthopedic rehabilitation, cardiac rehabilitation, pulmonary rehabilitation, pediatric rehabilitation, geriatric rehabilitation, oncology rehabilitation, home rehabilitation, and community rehabilitation programs.

Rehabilitation Care Planning Management serves as the enterprise orchestration layer that coordinates multiple rehabilitation disciplines into a single patient-centered rehabilitation program throughout the patient's episode of care.

Unlike **Physiotherapy Management**, **Occupational Therapy Management**, **Speech & Language Therapy Management**, and **Respiratory Therapy Management**, which each manage discipline-specific interventions, Rehabilitation Care Planning Management focuses on **coordinating the overall rehabilitation strategy, shared goals, interdisciplinary collaboration, care transitions, and longitudinal rehabilitation planning**.

The workflow begins after one or more rehabilitation services determine that an integrated rehabilitation care plan is required.

---

# 2. Business Objectives

- Coordinate multidisciplinary rehabilitation.
- Improve functional recovery outcomes.
- Align rehabilitation goals across disciplines.
- Improve continuity of rehabilitation care.
- Support patient-centered rehabilitation planning.
- Optimize rehabilitation resource utilization.
- Enhance care transition planning.
- Improve communication across rehabilitation teams.
- Reduce duplication of rehabilitation interventions.
- Ensure evidence-based rehabilitation planning.

---

# 3. Workflow Trigger

The workflow begins after:

- Initial rehabilitation assessment completed.
- Multiple rehabilitation disciplines involved.
- Comprehensive rehabilitation program initiated.
- Post-acute rehabilitation required.
- ICU rehabilitation initiated.
- Stroke rehabilitation pathway activated.
- Orthopedic rehabilitation initiated.
- Discharge planning begins.
- Functional reassessment indicates plan revision.
- Community rehabilitation transition initiated.

Common rehabilitation care plans include:

- Stroke Rehabilitation Plan
- Orthopedic Rehabilitation Plan
- Neurological Rehabilitation Plan
- Cardiac Rehabilitation Plan
- Pulmonary Rehabilitation Plan
- Oncology Rehabilitation Plan
- Pediatric Rehabilitation Plan
- Geriatric Rehabilitation Plan
- ICU Early Rehabilitation Plan
- Home Rehabilitation Plan
- Community Rehabilitation Plan
- Multidisciplinary Functional Recovery Plan

---

# 4. Actors

## Primary Actors

- Rehabilitation Coordinator

## Supporting Actors

- Physician
- Physiotherapist
- Occupational Therapist
- Speech-Language Pathologist
- Respiratory Therapist
- Rehabilitation Nurse
- Clinical Psychologist
- Dietitian
- Social Worker
- Case Manager
- Care Coordinator

## External Actors

- Patient
- Family Members
- Caregivers
- Community Rehabilitation Providers
- Home Healthcare Providers

---

## Supporting Systems

- Rehabilitation Care Planning Management Service
- Rehabilitation Referral Management Service
- Physiotherapy Management Service
- Occupational Therapy Management Service
- Speech & Language Therapy Management Service
- Respiratory Therapy Management Service
- Electronic Medical Record (EMR)
- Care Coordination Platform
- Scheduling & Resource Management System
- Clinical Decision Support System (CDSS)
- Notification Service
- Audit Service

---

# 5. Preconditions

- Rehabilitation referral accepted.
- Initial rehabilitation assessments completed.
- Relevant rehabilitation disciplines identified.
- Patient clinically stable for rehabilitation planning.
- Clinical documentation available.
- Rehabilitation services available.

---

# 6. Inputs

## Patient Information

- Patient Demographics
- Medical History
- Functional Status
- Living Situation
- Family Support
- Social Determinants of Health

---

## Clinical Information

- Diagnoses
- Functional Assessments
- Rehabilitation Assessments
- Physician Recommendations
- Nursing Assessments
- Laboratory and Imaging Results

---

## Rehabilitation Information

- Physiotherapy Assessment
- Occupational Therapy Assessment
- Speech & Language Assessment
- Respiratory Therapy Assessment
- Psychological Assessment
- Nutrition Assessment

---

## Operational Information

- Therapist Availability
- Rehabilitation Capacity
- Equipment Availability
- Community Resource Availability

---

# 7. High-Level Workflow

```
Receive multidisciplinary rehabilitation assessments
                 ↓
Develop integrated rehabilitation care plan
                 ↓
Define shared rehabilitation goals
                 ↓
Coordinate multidisciplinary interventions
                 ↓
Execute rehabilitation care plan
                 ↓
Monitor patient progress
                 ↓
Review and optimize rehabilitation plan
                 ↓
Transition or discharge rehabilitation care
```

---

# 8. Detailed Process Steps

## Step 1

Rehabilitation assessments are consolidated.

The rehabilitation coordinator reviews:

- Functional assessments
- Discipline-specific evaluations
- Medical diagnosis
- Functional limitations
- Patient goals
- Family concerns

Comprehensive rehabilitation planning begins.

---

## Step 2

A multidisciplinary care conference is conducted.

Participants may include:

- Physicians
- Therapists
- Nurses
- Psychologists
- Dietitians
- Social workers
- Case managers

Clinical priorities are established.

---

## Step 3

An integrated rehabilitation care plan is created.

The plan defines:

- Long-term rehabilitation goals
- Short-term goals
- Functional milestones
- Therapy frequencies
- Discipline responsibilities
- Expected outcomes
- Review schedule

Shared ownership is established.

---

## Step 4

Interventions are coordinated.

Scheduling considers:

- Therapy sequencing
- Patient tolerance
- Equipment requirements
- Therapist availability
- Medical appointments
- Family participation

Resource conflicts are resolved.

---

## Step 5

The rehabilitation plan is executed.

Disciplines deliver coordinated interventions including:

- Mobility rehabilitation
- ADL training
- Communication rehabilitation
- Pulmonary rehabilitation
- Cognitive rehabilitation
- Nutrition interventions
- Psychological support

Care remains synchronized across disciplines.

---

## Step 6

Progress is monitored.

Monitoring includes:

- Functional recovery
- Goal achievement
- Therapy attendance
- Clinical stability
- Patient engagement
- Caregiver participation

Performance is documented continuously.

---

## Step 7

Regular multidisciplinary reviews occur.

The team evaluates:

- Goal achievement
- Functional outcomes
- Therapy effectiveness
- Barriers to recovery
- Care transition readiness

The rehabilitation plan is modified where required.

---

## Step 8

Transition planning is completed.

Transitions may include:

- Home rehabilitation
- Community rehabilitation
- Outpatient rehabilitation
- Long-term rehabilitation
- Skilled nursing facility
- Home healthcare

Care continuity is ensured.

---

## Step 9

The rehabilitation care plan is closed.

Final documentation includes:

- Goals achieved
- Remaining limitations
- Follow-up recommendations
- Community referrals
- Long-term rehabilitation recommendations

Workflow completed.

---

# 9. Decision Points

- Does the patient require multidisciplinary rehabilitation?
- Are rehabilitation goals realistic?
- Should rehabilitation intensity change?
- Are additional rehabilitation disciplines required?
- Is discharge planning appropriate?
- Does the patient require community rehabilitation?
- Have rehabilitation goals been achieved?
- Should the rehabilitation plan be revised?

---

# 10. Business Rules

- Every multidisciplinary rehabilitation program shall have a documented rehabilitation care plan.
- Rehabilitation goals shall be measurable, patient-centered, and time-bound.
- Each participating discipline shall document its responsibilities within the shared care plan.
- Rehabilitation care plans shall be reviewed at predefined intervals or when significant clinical changes occur.
- Changes to rehabilitation goals shall be communicated to all participating disciplines.
- Rehabilitation transitions shall include documented handoff information.
- Care plans shall become part of the permanent clinical record.
- Every rehabilitation planning activity shall be fully auditable.

---

# 11. Exception Scenarios

- Patient medically deteriorates.
- Rehabilitation goals become unattainable.
- Patient refuses rehabilitation.
- Family declines participation.
- Therapist unavailable.
- Community rehabilitation unavailable.
- Equipment unavailable.
- Care conference delayed.
- Transition destination unavailable.
- Enterprise integration failure.

---

# 12. Outputs

- Integrated Rehabilitation Care Plan
- Multidisciplinary Goal Plan
- Rehabilitation Review Summary
- Care Conference Record
- Rehabilitation Transition Plan
- Rehabilitation Discharge Plan
- Audit Record

---

# 13. Systems Involved

- Rehabilitation Care Planning Management Service
- Rehabilitation Referral Management Service
- Physiotherapy Management Service
- Occupational Therapy Management Service
- Speech & Language Therapy Management Service
- Respiratory Therapy Management Service
- Electronic Medical Record (EMR)
- Care Coordination Platform
- Scheduling & Resource Management System
- Clinical Decision Support System (CDSS)
- Notification Service
- Audit Service

---

# 14. Documents Generated

- Rehabilitation Care Plan
- Multidisciplinary Goal Sheet
- Care Conference Minutes
- Progress Review Report
- Transition of Care Plan
- Rehabilitation Discharge Summary
- Rehabilitation Care Planning Audit Log

---

# 15. Notifications

### Internal

- Rehabilitation Care Plan Created
- Multidisciplinary Review Scheduled
- Rehabilitation Goal Updated
- Care Conference Reminder
- Transition Planning Initiated
- Rehabilitation Plan Revised
- Rehabilitation Plan Completed
- Community Transition Approved

### External

- Patient Rehabilitation Schedule
- Caregiver Rehabilitation Plan
- Community Rehabilitation Referral
- Home Healthcare Coordination Notification

---

# 16. KPIs

### Clinical Performance

- Functional Goal Achievement Rate
- Rehabilitation Goal Completion Rate
- Improvement in Functional Independence
- Multidisciplinary Care Plan Completion Rate

### Operational Performance

- Time to Initial Care Plan
- Care Plan Review Compliance
- Therapy Coordination Efficiency
- Rehabilitation Length of Stay

### Patient Outcomes

- Successful Community Transition Rate
- Readmission Following Rehabilitation
- Patient Satisfaction
- Caregiver Satisfaction

### Quality Performance

- Care Plan Documentation Completeness
- Multidisciplinary Participation Rate
- Evidence-Based Care Plan Compliance
- Care Transition Success Rate

### Governance

- Audit Compliance
- Documentation Compliance
- Regulatory Compliance
- Rehabilitation Care Plan SLA Compliance

---

# 17. Pain Points (Current State)

- Rehabilitation goals are often documented separately by each therapy discipline, resulting in fragmented patient care.
- Physicians, therapists, nurses, dietitians, psychologists, and social workers frequently maintain independent care plans with limited synchronization.
- Multidisciplinary meetings require manual preparation by consolidating documentation from multiple systems.
- Changes to rehabilitation goals are not always communicated consistently across all rehabilitation disciplines.
- Therapy scheduling is often optimized within individual departments rather than across the patient's complete rehabilitation journey.
- Discharge planning and community rehabilitation coordination frequently begin late in the rehabilitation process.
- Patients and caregivers often receive inconsistent information regarding rehabilitation priorities and expected recovery milestones.
- Measuring overall rehabilitation outcomes across multiple disciplines requires significant manual data aggregation.
- Leadership lacks enterprise visibility into multidisciplinary rehabilitation effectiveness, resource utilization, and care coordination performance.
- Regulatory audits require reviewing multiple independent therapy records to reconstruct the rehabilitation journey.

---

# 18. UX Opportunities

- **Multidisciplinary Rehabilitation Workspace** presenting a unified rehabilitation care plan shared across all rehabilitation disciplines.
- **Shared Goal Dashboard** displaying long-term goals, discipline-specific objectives, milestones, progress, and completion status.
- **Rehabilitation Timeline** visualizing assessments, therapy sessions, care conferences, reassessments, discharge planning, and community transitions.
- **Care Conference Workspace** supporting collaborative planning, real-time documentation, decision tracking, and action assignment.
- **Care Transition Dashboard** coordinating discharge planning, community referrals, home services, follow-up appointments, and caregiver readiness.
- **Patient Rehabilitation Portal** allowing patients and caregivers to view goals, therapy schedules, educational materials, and rehabilitation progress.
- **Executive Rehabilitation Dashboard** summarizing multidisciplinary outcomes, care plan completion, therapist collaboration, resource utilization, and operational KPIs.
- **Resource Coordination Dashboard** optimizing therapist schedules, rehabilitation facilities, specialized equipment, and multidisciplinary appointments.
- **Outcome Analytics Dashboard** correlating rehabilitation interventions with functional recovery, discharge outcomes, and long-term independence.
- **Enterprise Search** supporting retrieval by patient, rehabilitation program, care plan, multidisciplinary team, rehabilitation goal, transition status, or functional outcome.

---

# 19. Future Automation Opportunities

- AI-powered multidisciplinary care planning automatically generating personalized rehabilitation pathways based on diagnosis, functional status, clinical guidelines, and historical outcomes.
- Machine learning models predicting rehabilitation trajectories, functional recovery timelines, discharge readiness, and community support requirements.
- Intelligent scheduling engines optimizing multidisciplinary therapy sequencing, therapist availability, patient tolerance, and equipment utilization.
- Digital rehabilitation twins simulating expected functional recovery under different rehabilitation strategies before implementation.
- Generative AI producing multidisciplinary care plans, conference summaries, transition documents, caregiver education materials, and rehabilitation progress reports.
- AI copilots assisting rehabilitation coordinators by identifying delayed goals, care gaps, therapy conflicts, and high-risk patients.
- Predictive care transition models recommending optimal discharge destinations based on clinical progress, home environment, caregiver readiness, and community resource availability.
- Continuous outcome monitoring automatically recommending care plan modifications when patient recovery deviates from expected trajectories.
- Enterprise knowledge graphs connecting rehabilitation interventions, diagnoses, functional outcomes, therapies, social determinants, and long-term recovery patterns.
- **Enterprise Intelligent Rehabilitation Coordination Platform** integrating rehabilitation referrals, multidisciplinary care planning, therapy services, discharge planning, predictive analytics, AI-assisted decision support, community rehabilitation, and longitudinal outcome management into a unified rehabilitation ecosystem.

---

# 20. Enterprise Design Note

**Rehabilitation Care Planning Management** is an **enterprise Multidisciplinary Rehabilitation Coordination capability** responsible for creating, coordinating, monitoring, reviewing, and optimizing integrated rehabilitation care plans across multiple rehabilitation disciplines. It owns multidisciplinary rehabilitation goal management, shared care planning, interdisciplinary coordination, rehabilitation review meetings, rehabilitation transitions, and longitudinal rehabilitation planning. It **does not** own discipline-specific therapy delivery, rehabilitation referrals, physician medical management, or individual therapy documentation.

Ownership is intentionally separated across enterprise services:

- **Rehabilitation Care Planning Management Service** owns integrated rehabilitation care plans, multidisciplinary goals, care conferences, therapy coordination, rehabilitation reviews, transition planning, and rehabilitation program governance.
- **Rehabilitation Referral Management Service** owns rehabilitation referral intake, prioritization, assignment, scheduling initiation, and referral lifecycle management.
- **Physiotherapy Management**, **Occupational Therapy Management**, **Speech & Language Therapy Management**, and **Respiratory Therapy Management** own discipline-specific assessments, treatment plans, therapy sessions, intervention documentation, and discipline-specific outcomes.
- **Electronic Medical Record (EMR)** owns the longitudinal patient record, diagnoses, physician documentation, medications, laboratory results, imaging, and encounter history.
- **Care Coordination Platform** owns enterprise care coordination infrastructure, interdisciplinary collaboration, discharge coordination, external provider collaboration, and care transitions.
- **Scheduling & Resource Management System** owns therapist scheduling, multidisciplinary appointment coordination, rehabilitation resource allocation, and facility scheduling.
- **Clinical Decision Support System (CDSS)** owns evidence-based rehabilitation pathways, rehabilitation planning recommendations, outcome prediction models, and clinical decision support.
- **Notification Service** owns multidisciplinary meeting reminders, rehabilitation goal updates, transition notifications, patient communications, caregiver communications, and escalation alerts.
- **Audit Service** owns immutable audit trails, care plan revisions, multidisciplinary decisions, rehabilitation reviews, transition history, and regulatory compliance evidence.

### FHIR Resources

Rehabilitation Care Planning Management is an enterprise multidisciplinary coordination capability supporting integrated rehabilitation through HL7 FHIR interoperability resources.

- **Patient** – Represents the individual receiving coordinated rehabilitation services.
- **Encounter** – Represents inpatient, outpatient, rehabilitation, home care, or community encounters associated with the rehabilitation program.
- **CarePlan** – Represents the integrated multidisciplinary rehabilitation care plan, rehabilitation goals, interventions, review schedules, and transition planning.
- **Goal** – Represents patient-centered rehabilitation goals, functional milestones, expected outcomes, and measurable recovery objectives shared across rehabilitation disciplines.
- **ServiceRequest** – Represents rehabilitation referrals and requests for additional rehabilitation services contributing to the care plan.
- **Observation** – Represents functional assessments, rehabilitation outcome measures, mobility scores, ADL assessments, communication outcomes, pulmonary function, cognitive assessments, and other clinical measures used to evaluate rehabilitation progress.
- **Condition** – Represents diagnoses, injuries, disabilities, chronic conditions, and rehabilitation-related clinical problems addressed by the multidisciplinary care plan.
- **Procedure** – Represents completed rehabilitation interventions delivered by physiotherapy, occupational therapy, speech-language therapy, respiratory therapy, and other participating disciplines.
- **Appointment** – Represents multidisciplinary reviews, therapy sessions, care conferences, discharge planning meetings, and follow-up rehabilitation appointments.
- **Practitioner** – Represents physicians, rehabilitation coordinators, therapists, nurses, psychologists, dietitians, social workers, and other clinicians participating in rehabilitation planning.
- **PractitionerRole** – Represents rehabilitation specialties, multidisciplinary roles, and organizational responsibilities supporting collaborative care planning.
- **Location** – Represents rehabilitation units, therapy departments, outpatient clinics, patient homes, community rehabilitation facilities, and other care settings participating in rehabilitation.
- **Organization** – Represents healthcare organizations, rehabilitation departments, community rehabilitation providers, home healthcare agencies, and partner organizations participating in the rehabilitation program.
- **DocumentReference** – Stores multidisciplinary rehabilitation care plans, care conference minutes, transition plans, rehabilitation reviews, discharge summaries, and supporting rehabilitation documentation.
- **Communication** – Supports multidisciplinary collaboration, rehabilitation goal updates, care conference communications, patient and caregiver notifications, and community provider handoffs.
- **Provenance** – Provides a complete audit trail for care plan creation, goal modifications, multidisciplinary decisions, rehabilitation reviews, transition planning, documentation updates, approvals, and governance activities.
- **Identifier** – Represents rehabilitation care plan identifiers, multidisciplinary conference identifiers, rehabilitation goal identifiers, transition plan identifiers, rehabilitation program identifiers, review identifiers, discharge identifiers, and enterprise rehabilitation coordination tracking identifiers supporting complete end-to-end traceability.