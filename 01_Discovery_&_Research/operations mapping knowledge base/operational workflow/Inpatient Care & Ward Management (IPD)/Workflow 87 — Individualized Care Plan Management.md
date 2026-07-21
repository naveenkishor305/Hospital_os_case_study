
# 1. Workflow Overview

## Purpose

The Individualized Care Plan Management workflow enables the multidisciplinary care team to develop, coordinate, monitor, and continuously update a patient-centered inpatient care plan based on the patient's diagnoses, clinical condition, functional status, personal preferences, and expected outcomes. It aligns clinical goals, interventions, responsibilities, and timelines across all participating disciplines while supporting coordinated, evidence-based, and measurable inpatient care.

---

# 2. Business Objectives

- Develop an individualized multidisciplinary care plan.
    
- Coordinate care across clinical disciplines.
    
- Establish measurable treatment goals.
    
- Improve continuity of inpatient care.
    
- Support evidence-based clinical pathways.
    
- Enhance patient and family engagement.
    
- Reduce duplication of care activities.
    
- Improve communication between care teams.
    
- Support outcome monitoring.
    
- Maintain complete auditability.
    

---

# 3. Workflow Trigger

The workflow begins after:

- Admission Nursing Assessment has been completed.
    
- Admission Physician Assessment has established the initial diagnosis and treatment strategy.
    
- The patient has an active inpatient encounter.
    

The care plan remains active throughout the inpatient stay and is continuously reviewed and updated.

---

# 4. Actors

## Primary Actors

- Attending Physician
    
- Registered Nurse
    

---

## Supporting Clinical Actors

- Hospitalist
    
- Clinical Pharmacist
    
- Physiotherapist
    
- Occupational Therapist
    
- Respiratory Therapist
    
- Dietitian
    
- Social Worker
    
- Case Manager
    
- Speech Therapist
    
- Consulting Specialists
    

---

## Patient Participants

- Patient
    
- Family Members
    
- Caregivers
    

---

## Supporting Systems

- Care Plan Management Service
    
- Inpatient Care & Ward Management Service
    
- Clinical Documentation Service
    
- Medication Management Service
    
- Enterprise Order Management Service
    
- Clinical Decision Support Service
    
- Task Management Service
    
- Patient Portal
    
- Notification Service
    
- Audit Service
    

---

# 5. Preconditions

- Active inpatient encounter exists.
    
- Admission physician assessment is available.
    
- Admission nursing assessment is available.
    
- Initial diagnoses have been documented.
    
- Patient identity has been verified.
    

---

# 6. Inputs

## Patient Information

- UHID / MRN
    
- Demographics
    
- Preferences
    
- Advance directives (if applicable)
    

---

## Clinical Information

- Diagnoses
    
- Comorbidities
    
- Vital signs
    
- Laboratory results
    
- Imaging findings
    
- Functional assessment
    
- Nursing assessment
    
- Physician assessment
    

---

## Care Coordination Information

- Medication plan
    
- Therapy recommendations
    
- Nutrition assessment
    
- Consultation recommendations
    
- Risk assessments
    

---

## Organizational Information

- Clinical pathways
    
- Care protocols
    
- Quality measures
    
- Organizational policies
    

---

# 7. High-Level Workflow

Review patient assessment

↓

Identify care needs

↓

Define care goals

↓

Develop multidisciplinary interventions

↓

Assign responsibilities

↓

Schedule reviews

↓

Monitor goal achievement

↓

Update care plan

↓

Workflow completed

---

# 8. Detailed Process Steps

### Step 1

The Care Plan Management Service aggregates information from physician assessments, nursing assessments, laboratory results, imaging, medications, consultations, and risk assessments to establish a comprehensive clinical picture.

---

### Step 2

The multidisciplinary team identifies the patient's care needs.

These may include:

- Acute medical management.
    
- Nursing care.
    
- Medication management.
    
- Pain management.
    
- Nutritional support.
    
- Rehabilitation.
    
- Infection prevention.
    
- Patient education.
    
- Psychosocial support.
    
- Discharge preparation.
    

---

### Step 3

Individualized care goals are defined.

Goals should be:

- Patient-centered.
    
- Clinically appropriate.
    
- Measurable.
    
- Time-bound.
    
- Achievable.
    

Examples include:

- Pain score maintained below target.
    
- Independent ambulation.
    
- Infection resolution.
    
- Stable oxygen saturation.
    
- Blood glucose control.
    
- Safe discharge readiness.
    

---

### Step 4

Evidence-based interventions are planned for each goal.

Interventions may include:

- Medical treatments.
    
- Nursing interventions.
    
- Medication therapy.
    
- Diagnostic monitoring.
    
- Therapy sessions.
    
- Dietary modifications.
    
- Patient education.
    
- Preventive measures.
    

---

### Step 5

Responsibilities are assigned.

Each intervention is assigned to an appropriate discipline, such as:

- Physician.
    
- Nurse.
    
- Pharmacist.
    
- Physiotherapist.
    
- Dietitian.
    
- Social Worker.
    
- Case Manager.
    

Associated tasks, due dates, and review frequencies are established.

---

### Step 6

The care plan is communicated to the multidisciplinary team and, where appropriate, discussed with the patient and caregivers to encourage shared decision-making.

---

### Step 7

The care plan is continuously monitored and updated throughout the hospitalization.

Updates occur when:

- Clinical condition changes.
    
- Goals are achieved.
    
- New diagnoses are established.
    
- Investigations reveal new findings.
    
- Treatments are modified.
    
- Patient preferences change.
    
- Discharge planning progresses.
    

Workflow completed.

---

# 9. Decision Points

- Have all major care needs been identified?
    
- Are care goals measurable and achievable?
    
- Are multidisciplinary interventions required?
    
- Has responsibility for each intervention been assigned?
    
- Does the patient require pathway modifications?
    
- Have patient preferences been considered?
    
- Are goals being achieved?
    
- Does the care plan require revision?
    

---

# 10. Business Rules

- Every inpatient shall have an individualized care plan appropriate to the complexity of their condition.
    
- The care plan shall be based on documented physician and nursing assessments together with multidisciplinary evaluations.
    
- Care goals shall be patient-centered, measurable, and periodically reviewed.
    
- Responsibilities for each intervention shall be explicitly assigned to the appropriate discipline.
    
- Material changes in the patient's condition shall trigger review and, where necessary, revision of the care plan.
    
- Patients and caregivers should be involved in care planning whenever clinically appropriate and feasible.
    
- All care plan creation, revisions, approvals, acknowledgments, and completed interventions shall be fully auditable.
    

---

# 11. Exception Scenarios

- Patient's condition changes rapidly, requiring immediate revision of the care plan.
    
- Patient declines participation in portions of the proposed care plan.
    
- Conflicting recommendations are received from different specialties.
    
- Required allied health services are temporarily unavailable.
    
- Clinical pathway does not fully address the patient's complex needs.
    
- New diagnosis significantly changes treatment priorities.
    
- Patient transfers to another unit before care plan implementation.
    
- System outage requires temporary paper-based care planning.
    

---

# 12. Outputs

Successful completion generates:

- Individualized Care Plan
    
- Care Goals
    
- Multidisciplinary Intervention Plan
    
- Assigned Clinical Tasks
    
- Care Plan Review Schedule
    
- Care Plan Audit Log
    

---

# 13. Systems Involved

- Care Plan Management Service
    
- Inpatient Care & Ward Management Service
    
- Clinical Documentation Service
    
- Medication Management Service
    
- Enterprise Order Management Service
    
- Clinical Decision Support Service
    
- Task Management Service
    
- Patient Portal
    
- Notification Service
    
- Audit Service
    

---

# 14. Documents Generated

- Individualized Care Plan
    
- Multidisciplinary Care Plan
    
- Goal Tracking Record
    
- Intervention Schedule
    
- Care Plan Review Record
    
- Care Plan Audit Log
    

---

# 15. Notifications

### Multidisciplinary Team

- New Care Plan Available
    
- Care Plan Updated
    

### Nursing Team

- Nursing Goals Assigned
    

### Physicians

- Care Plan Ready for Review
    

### Allied Health Professionals

- Therapy and Intervention Tasks Assigned
    

### Patient / Caregiver

- Care Plan Available (where appropriate)
    
- Education and Shared Decision-Making Updates
    

### Case Manager

- Discharge Planning Goals Initiated
    

---

# 16. KPIs

- Care Plan Completion Rate
    
- Time from Admission to Initial Care Plan
    
- Multidisciplinary Participation Rate
    
- Care Goal Achievement Rate
    
- Care Plan Review Compliance
    
- Intervention Completion Rate
    
- Patient Participation Rate
    
- Average Time to Care Plan Revision
    
- Documentation Completeness
    
- Care Coordination Effectiveness Score
    

---

# 17. Pain Points (Current State)

- Care plans are often fragmented across physician notes, nursing documentation, therapy records, and discharge planning documents, making coordinated care difficult.
    
- Goals and interventions may be duplicated or inconsistent between different disciplines due to the absence of a shared multidisciplinary care plan.
    
- Care plan reviews are frequently performed manually and may not reflect changes in the patient's clinical condition in a timely manner.
    
- Responsibilities for interventions are sometimes unclear, resulting in missed or delayed clinical activities.
    
- Patients and caregivers may have limited visibility into agreed treatment goals and expected outcomes.
    
- Specialty-specific care pathways may not integrate well with broader multidisciplinary care planning.
    
- Progress toward care goals is often difficult to measure because goals are documented as unstructured narrative text rather than measurable outcomes.
    

---

# 18. UX Opportunities

- Unified multidisciplinary care plan workspace combining physician goals, nursing interventions, therapies, medications, nutrition, education, and discharge planning in a single timeline.
    
- Goal-oriented interface displaying active goals, target outcomes, progress indicators, responsible disciplines, due dates, and completion status.
    
- Drag-and-drop intervention management allowing clinicians to assign, prioritize, and reassign multidisciplinary tasks with automatic notifications.
    
- Dynamic care plan templates that adapt to diagnoses, clinical pathways, patient complexity, and specialty-specific requirements.
    
- Visual progress dashboard highlighting achieved goals, overdue interventions, unresolved risks, and barriers to discharge.
    
- Patient-facing care plan view within the patient portal supporting education, shared decision-making, and transparency of treatment goals.
    
- Integrated collaboration tools enabling comments, acknowledgments, and discussions among physicians, nurses, therapists, pharmacists, and case managers.
    
- Smart reminders for scheduled care plan reviews, unresolved tasks, and outcome reassessments.
    

---

# 19. Future Automation Opportunities

- AI-assisted generation of individualized care plans using diagnoses, assessments, clinical pathways, patient preferences, and evidence-based guidelines while requiring clinician review before activation.
    
- Predictive analytics identifying patients at risk for delayed recovery, prolonged length of stay, clinical deterioration, or readmission and recommending proactive care plan modifications.
    
- Intelligent orchestration of multidisciplinary interventions by automatically assigning tasks, scheduling reviews, and coordinating dependencies across care teams.
    
- Automated monitoring of care goal achievement using real-time observations, laboratory results, medication administration records, and therapy documentation.
    
- AI-powered recommendations for updating care plans when significant clinical events, new diagnoses, or treatment changes occur.
    
- Enterprise analytics evaluating care plan effectiveness, multidisciplinary collaboration, goal attainment, discharge readiness, and quality outcomes across inpatient populations.
    
- Integration with remote monitoring, patient engagement platforms, and digital therapeutics where appropriate to extend care planning beyond hospitalization.
    
- Standards-based interoperability using HL7 FHIR **CarePlan**, **Goal**, **Task**, **Condition**, **Observation**, **ServiceRequest**, **MedicationRequest**, **Communication**, and **Provenance** resources to support coordinated multidisciplinary care planning across enterprise healthcare ecosystems.
    

---
