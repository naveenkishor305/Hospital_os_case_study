
# 1. Workflow Overview

## Purpose

The **Physiotherapy Management** workflow governs the comprehensive assessment, treatment planning, therapy delivery, progress monitoring, reassessment, and discharge of patients requiring physiotherapy services across the healthcare enterprise. It enables physiotherapists and multidisciplinary care teams to restore movement, improve functional independence, reduce pain, prevent disability, and optimize recovery following illness, injury, surgery, or chronic disease.

The workflow supports physiotherapy services across inpatient, outpatient, emergency, intensive care, rehabilitation, home care, sports medicine, orthopedic, neurological, cardiopulmonary, pediatric, geriatric, oncology, and community care settings. It coordinates patient assessments, individualized treatment plans, therapy sessions, exercise prescriptions, assistive device recommendations, functional outcome measurement, and interdisciplinary collaboration.

Physiotherapy Management serves as the operational service responsible for delivering evidence-based physiotherapy interventions after patients have been referred through **Rehabilitation Referral Management**.

Unlike **Rehabilitation Referral Management**, which manages referral intake and assignment, Physiotherapy Management focuses on **clinical assessment, therapy planning, treatment execution, progress evaluation, and functional recovery**.

The workflow begins once a physiotherapy referral is accepted and the patient is scheduled for assessment.

---

# 2. Business Objectives

- Improve functional mobility.
- Restore physical independence.
- Reduce pain and disability.
- Accelerate recovery after illness or surgery.
- Standardize physiotherapy care.
- Improve multidisciplinary collaboration.
- Optimize therapist productivity.
- Enhance patient engagement.
- Support evidence-based rehabilitation.
- Ensure regulatory and clinical compliance.

---

# 3. Workflow Trigger

The workflow begins after:

- Physiotherapy referral accepted.
- Initial physiotherapy assessment scheduled.
- Post-operative rehabilitation initiated.
- Neurological rehabilitation required.
- Orthopedic rehabilitation initiated.
- ICU early mobilization requested.
- Functional decline identified.
- Chronic pain management initiated.
- Sports injury rehabilitation required.
- Follow-up physiotherapy scheduled.

Common physiotherapy programs include:

- Orthopedic Physiotherapy
- Neurological Physiotherapy
- Cardiopulmonary Physiotherapy
- ICU Early Mobilization
- Pediatric Physiotherapy
- Geriatric Physiotherapy
- Sports Rehabilitation
- Oncology Rehabilitation
- Women's Health Physiotherapy
- Vestibular Rehabilitation
- Pain Management
- Home Exercise Programs
- Community Physiotherapy

---

# 4. Actors

## Primary Actors

- Physiotherapist

## Supporting Actors

- Rehabilitation Coordinator
- Physician
- Nurse
- Occupational Therapist
- Speech & Language Therapist
- Respiratory Therapist
- Clinical Dietitian
- Care Coordinator
- Rehabilitation Assistant

## External Actors

- Patient
- Family Members
- Caregivers
- Community Rehabilitation Providers

---

## Supporting Systems

- Physiotherapy Management Service
- Rehabilitation Referral Management Service
- Electronic Medical Record (EMR)
- Scheduling & Resource Management System
- Clinical Documentation System
- Care Coordination Platform
- Clinical Decision Support System (CDSS)
- Notification Service
- Audit Service

---

# 5. Preconditions

- Physiotherapy referral accepted.
- Patient registered.
- Clinical encounter established.
- Initial assessment scheduled.
- Relevant clinical documentation available.
- Physiotherapy resources available.

---

# 6. Inputs

## Patient Information

- Patient Demographics
- Medical History
- Functional Status
- Mobility Level
- Pain History
- Social History

---

## Clinical Information

- Diagnosis
- Surgical History
- Imaging Results
- Laboratory Results (where applicable)
- Medication Profile
- Rehabilitation Referral

---

## Functional Assessment

- Range of Motion
- Muscle Strength
- Balance Assessment
- Gait Assessment
- Functional Independence
- Mobility Assessment
- Pain Scores

---

## Operational Information

- Therapist Availability
- Therapy Equipment
- Treatment Location
- Appointment Schedule

---

# 7. High-Level Workflow

```
Receive physiotherapy referral
            ↓
Perform physiotherapy assessment
            ↓
Develop individualized treatment plan
            ↓
Schedule therapy sessions
            ↓
Deliver physiotherapy interventions
            ↓
Monitor patient progress
            ↓
Reassess functional outcomes
            ↓
Discharge or continue therapy
```

---

# 8. Detailed Process Steps

## Step 1

The physiotherapy referral is accepted.

The therapist reviews:

- Referral information
- Clinical diagnosis
- Functional limitations
- Imaging
- Previous rehabilitation
- Physician recommendations

The assessment is prepared.

---

## Step 2

A comprehensive physiotherapy assessment is performed.

Assessment includes:

- Pain evaluation
- Posture assessment
- Range of motion
- Muscle strength
- Functional mobility
- Balance
- Gait analysis
- Neurological examination
- Cardiopulmonary assessment (when applicable)

Baseline functional status is documented.

---

## Step 3

An individualized physiotherapy treatment plan is developed.

The plan includes:

- Rehabilitation goals
- Therapy frequency
- Exercise prescription
- Manual therapy
- Mobility training
- Balance training
- Strengthening program
- Assistive device recommendations
- Home exercise program

Goals are agreed with the patient.

---

## Step 4

Therapy sessions are scheduled.

Scheduling considers:

- Clinical priority
- Therapist availability
- Patient availability
- Equipment availability
- Multidisciplinary coordination

Appointments are confirmed.

---

## Step 5

Physiotherapy interventions are delivered.

Treatment may include:

- Therapeutic exercises
- Manual therapy
- Gait training
- Mobility training
- Strength training
- Balance exercises
- Functional training
- Electrotherapy
- Patient education
- Home exercise instruction

Session details are documented.

---

## Step 6

Patient progress is monitored.

Monitoring includes:

- Pain reduction
- Mobility improvement
- Functional independence
- Goal achievement
- Exercise compliance
- Treatment tolerance

Progress is recorded after each session.

---

## Step 7

Periodic reassessment is performed.

Reassessment evaluates:

- Functional improvement
- Goal attainment
- Treatment effectiveness
- New limitations
- Rehabilitation progression

Treatment plans are modified if necessary.

---

## Step 8

Discharge planning is completed.

Discharge occurs when:

- Goals achieved
- Maximum rehabilitation benefit reached
- Referral transferred
- Patient declines further treatment
- Community rehabilitation arranged

Discharge recommendations are documented.

---

## Step 9

Physiotherapy history is archived.

Historical information supports:

- Continuity of care
- Clinical research
- Rehabilitation analytics
- Regulatory compliance
- Quality improvement

Workflow completed.

---

# 9. Decision Points

- Is physiotherapy clinically indicated?
- Does the patient require urgent intervention?
- Are rehabilitation goals appropriate?
- Is treatment producing measurable improvement?
- Should therapy frequency change?
- Is multidisciplinary rehabilitation required?
- Is community follow-up required?
- Is the patient ready for discharge?

---

# 10. Business Rules

- Physiotherapy treatment shall follow an approved referral or organizational protocol.
- Every patient shall receive a documented initial assessment before treatment begins.
- Individualized rehabilitation goals shall be established with the patient whenever possible.
- Treatment plans shall be reviewed periodically based on patient progress.
- Functional outcome measures shall be documented using standardized assessment tools where applicable.
- Significant clinical deterioration shall trigger reassessment.
- All therapy sessions shall be documented in the patient's clinical record.
- Every physiotherapy activity shall be fully auditable.

---

# 11. Exception Scenarios

- Patient medically unstable.
- Patient refuses therapy.
- Pain prevents treatment.
- Equipment unavailable.
- Therapist unavailable.
- Missed appointment.
- Clinical deterioration during therapy.
- Therapy contraindicated.
- Emergency medical event.
- Enterprise integration failure.

---

# 12. Outputs

- Physiotherapy Assessment Report
- Physiotherapy Treatment Plan
- Therapy Session Record
- Functional Outcome Assessment
- Home Exercise Program
- Discharge Summary
- Audit Record

---

# 13. Systems Involved

- Physiotherapy Management Service
- Rehabilitation Referral Management Service
- Electronic Medical Record (EMR)
- Scheduling & Resource Management System
- Clinical Documentation System
- Care Coordination Platform
- Clinical Decision Support System (CDSS)
- Notification Service
- Audit Service

---

# 14. Documents Generated

- Initial Physiotherapy Assessment
- Treatment Plan
- Therapy Session Notes
- Functional Outcome Report
- Home Exercise Program
- Physiotherapy Discharge Summary
- Physiotherapy Audit Log

---

# 15. Notifications

### Internal

- Physiotherapy Assessment Scheduled
- Treatment Plan Approved
- Therapy Session Reminder
- Missed Appointment Alert
- Progress Review Due
- Therapy Plan Updated
- Discharge Completed
- Referral to Another Rehabilitation Service

### External

- Patient Appointment Reminder
- Home Exercise Program Available
- Caregiver Rehabilitation Instructions
- Community Physiotherapy Referral (where applicable)

---

# 16. KPIs

### Clinical Performance

- Functional Improvement Rate
- Pain Reduction Rate
- Goal Achievement Rate
- Mobility Improvement Score

### Operational Performance

- Time from Referral to Assessment
- Therapist Utilization
- Session Completion Rate
- Appointment No-Show Rate

### Patient Outcomes

- Patient Satisfaction
- Functional Independence Improvement
- Readmission Related to Mobility
- Home Exercise Compliance

### Quality Performance

- Assessment Documentation Completeness
- Treatment Plan Compliance
- Outcome Measure Completion
- Evidence-Based Practice Compliance

### Governance

- Audit Compliance
- Clinical Documentation Compliance
- Regulatory Compliance
- Rehabilitation SLA Compliance

---

# 17. Pain Points (Current State)

- Physiotherapy assessments are often documented using inconsistent templates, making longitudinal outcome comparison difficult.
- Therapists spend significant time manually reviewing referrals, imaging, physician notes, and previous rehabilitation records before treatment.
- Scheduling therapy sessions across inpatient, outpatient, and multidisciplinary services is frequently coordinated manually.
- Progress documentation varies between therapists, limiting standardized measurement of functional recovery.
- Home exercise programs are commonly provided on paper, reducing patient engagement and adherence monitoring.
- Communication between physiotherapists, physicians, nurses, and other rehabilitation disciplines often depends on manual updates.
- Therapy equipment utilization and treatment room availability are difficult to optimize without centralized scheduling.
- Measuring rehabilitation effectiveness across patient populations requires manual aggregation of clinical outcomes.
- Community follow-up and continuity of care are often fragmented after discharge.
- Leadership has limited visibility into therapist productivity, patient outcomes, waiting times, and rehabilitation capacity.

---

# 18. UX Opportunities

- **Physiotherapy Clinical Workspace** integrating referral information, medical history, imaging, assessments, treatment plans, and therapy documentation into a single interface.
- **Functional Assessment Dashboard** capturing standardized outcome measures, pain scores, range of motion, muscle strength, gait analysis, and mobility progress over time.
- **Therapy Planning Workspace** enabling structured treatment planning, rehabilitation goals, exercise prescriptions, and multidisciplinary collaboration.
- **Therapist Schedule Dashboard** optimizing appointments, treatment rooms, equipment availability, and therapist workload.
- **Patient Progress Timeline** visualizing assessments, therapy sessions, functional milestones, reassessments, and discharge readiness chronologically.
- **Home Exercise Portal** providing personalized exercise programs, instructional videos, progress tracking, reminders, and adherence monitoring.
- **Executive Rehabilitation Dashboard** summarizing patient outcomes, therapist utilization, waiting times, treatment effectiveness, and operational performance.
- **Equipment Utilization Dashboard** monitoring rehabilitation equipment availability, maintenance status, and utilization rates.
- **Care Coordination Workspace** facilitating communication among physicians, therapists, nurses, discharge planners, and community rehabilitation providers.
- **Enterprise Search** supporting retrieval by patient, diagnosis, therapist, treatment program, functional outcome, appointment, or rehabilitation status.

---

# 19. Future Automation Opportunities

- AI-powered movement analysis using computer vision to assess gait, posture, balance, range of motion, and rehabilitation progress.
- Machine learning models predicting rehabilitation outcomes, expected recovery timelines, therapy intensity, and discharge readiness.
- Intelligent treatment planning recommending evidence-based physiotherapy interventions based on diagnosis, functional assessments, and clinical guidelines.
- Wearable device integration continuously monitoring mobility, exercise adherence, activity levels, and functional recovery between therapy sessions.
- Generative AI producing therapy session summaries, progress reports, home exercise instructions, and discharge documentation.
- Digital rehabilitation twins simulating patient recovery trajectories under different therapy strategies.
- Voice-assisted clinical documentation allowing therapists to capture assessments and treatment notes hands-free during therapy sessions.
- AI copilots identifying patients at risk of poor recovery, missed appointments, or therapy non-adherence.
- Autonomous scheduling continuously optimizing therapist assignments, treatment rooms, and equipment utilization based on demand.
- **Enterprise Intelligent Physiotherapy Platform** integrating referral management, therapy delivery, wearable monitoring, AI-assisted assessments, predictive analytics, digital rehabilitation twins, patient engagement, and multidisciplinary care coordination into a unified physiotherapy ecosystem.

---

# 20. Enterprise Design Note

**Physiotherapy Management** is an **enterprise Rehabilitation Treatment capability** responsible for performing physiotherapy assessments, developing treatment plans, delivering physiotherapy interventions, monitoring patient progress, evaluating functional outcomes, and managing physiotherapy discharge. It owns physiotherapy clinical documentation, therapy session management, exercise prescriptions, functional assessments, and rehabilitation progress within the physiotherapy discipline. It **does not** own rehabilitation referrals, occupational therapy, speech therapy, respiratory therapy, overall care coordination, or physician-led medical management.

Ownership is intentionally separated across enterprise services:

- **Physiotherapy Management Service** owns physiotherapy assessments, treatment plans, therapy sessions, exercise programs, reassessments, functional outcome measurement, and physiotherapy discharge.
- **Rehabilitation Referral Management Service** owns referral intake, triage, prioritization, rehabilitation assignment, referral tracking, and rehabilitation scheduling initiation.
- **Occupational Therapy Management**, **Speech & Language Therapy Management**, and **Respiratory Therapy Management** own discipline-specific rehabilitation assessments, treatment plans, interventions, and outcomes.
- **Electronic Medical Record (EMR)** owns the longitudinal patient record, diagnoses, physician documentation, medications, imaging, and encounter history.
- **Scheduling & Resource Management System** owns therapist schedules, appointment management, room allocation, equipment reservations, and resource utilization.
- **Clinical Documentation System** owns standardized clinical documentation infrastructure and rehabilitation note management.
- **Care Coordination Platform** owns multidisciplinary rehabilitation planning, discharge coordination, care transitions, and collaboration across rehabilitation services.
- **Clinical Decision Support System (CDSS)** owns evidence-based rehabilitation guidance, clinical protocols, standardized assessment recommendations, and decision support.
- **Notification Service** owns appointment reminders, therapy schedule notifications, reassessment alerts, patient communications, and care team notifications.
- **Audit Service** owns immutable audit trails, treatment history, assessment revisions, therapy documentation history, and regulatory compliance records.

### FHIR Resources

Physiotherapy Management is a rehabilitation treatment capability that interoperates with clinical and rehabilitation systems using HL7 FHIR resources:

- **Patient** – Represents the individual receiving physiotherapy services.
- **Encounter** – Represents inpatient, outpatient, rehabilitation, or community encounters during which physiotherapy services are delivered.
- **ServiceRequest** – Represents the accepted physiotherapy referral authorizing rehabilitation services.
- **CarePlan** – Represents individualized physiotherapy treatment plans, rehabilitation goals, interventions, and multidisciplinary care planning.
- **Observation** – Represents pain scores, range of motion, muscle strength, gait analysis, balance assessments, functional outcome measures, mobility scores, and reassessment findings.
- **Condition** – Represents diagnoses, injuries, postoperative conditions, neurological disorders, musculoskeletal disorders, and rehabilitation-related clinical conditions.
- **Procedure** – Represents physiotherapy interventions, therapeutic exercises, manual therapy, gait training, mobility training, and other completed rehabilitation procedures.
- **Appointment** – Represents scheduled physiotherapy assessments, therapy sessions, reassessments, and follow-up appointments.
- **Practitioner** – Represents physiotherapists and clinicians delivering physiotherapy services.
- **PractitionerRole** – Represents physiotherapist specialties, rehabilitation roles, and organizational responsibilities.
- **Location** – Represents rehabilitation gyms, therapy rooms, inpatient units, outpatient clinics, and community treatment locations.
- **Device** – Represents rehabilitation equipment, mobility assessment devices, exercise equipment, wearable rehabilitation sensors, and assistive technologies used during therapy.
- **DocumentReference** – Stores physiotherapy assessments, treatment plans, therapy notes, home exercise programs, discharge summaries, and rehabilitation documentation.
- **Communication** – Supports appointment reminders, multidisciplinary coordination, patient education, caregiver communications, and community rehabilitation handoffs.
- **Provenance** – Provides a complete audit trail for assessments, treatment plans, therapy sessions, reassessments, documentation updates, approvals, and governance activities.
- **Identifier** – Represents physiotherapy assessment identifiers, treatment plan identifiers, therapy session identifiers, rehabilitation program identifiers, outcome assessment identifiers, discharge identifiers, and enterprise physiotherapy workflow tracking identifiers supporting complete end-to-end traceability.