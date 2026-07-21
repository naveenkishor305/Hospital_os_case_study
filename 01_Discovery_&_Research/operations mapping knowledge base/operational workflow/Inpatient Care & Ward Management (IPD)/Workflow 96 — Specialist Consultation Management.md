
---

# 1. Workflow Overview

## Purpose

The Specialist Consultation Management workflow governs the complete lifecycle of specialist consultation requests for hospitalized patients. It enables clinicians to request specialist opinions, validates consultation requests, coordinates specialist assignment and scheduling, facilitates multidisciplinary collaboration, captures specialist recommendations, integrates consultation outcomes into the patient's care plan, and monitors follow-up actions. The workflow ensures timely access to specialist expertise, coordinated clinical decision-making, continuity of care, and complete consultation traceability.

---

# 2. Business Objectives

- Facilitate timely specialist consultations.
    
- Improve multidisciplinary collaboration.
    
- Support evidence-based clinical decision-making.
    
- Ensure accountability throughout the consultation lifecycle.
    
- Reduce delays in specialist review.
    
- Improve communication between care teams.
    
- Integrate specialist recommendations into ongoing care.
    
- Standardize consultation workflows.
    
- Maintain complete consultation traceability.
    
- Maintain complete auditability.
    

---

# 3. Workflow Trigger

The workflow begins when an authorized clinician requests a specialist consultation during an active inpatient encounter.

Typical triggers include:

- Admission physician assessment.
    
- Daily ward rounds.
    
- Clinical deterioration.
    
- Complex diagnosis.
    
- Treatment optimization.
    
- Surgical evaluation.
    
- Pre-operative clearance.
    
- Post-operative complications.
    
- ICU review.
    
- Multidisciplinary care planning.
    
- Second opinion requests.
    

---

# 4. Actors

## Primary Actors

- Attending Physician
    
- Consulting Specialist
    

---

## Supporting Clinical Actors

- Resident Physician
    
- Registered Nurse
    
- Case Manager
    
- Allied Health Professionals
    
- Charge Nurse
    

---

## Supporting Systems

- Consultation Management Service
    
- Scheduling Service
    
- Clinical Documentation Service
    
- Care Plan Management Service
    
- Task Management Service
    
- Clinical Decision Support Service
    
- Inpatient Care & Ward Management Service
    
- Notification Service
    
- EMR/EHR
    
- Audit Service
    

---

# 5. Preconditions

- Active inpatient encounter exists.
    
- Consultation request is initiated by an authorized clinician.
    
- Patient identity has been verified.
    
- Relevant clinical information is available.
    
- Appropriate specialty service is available.
    

---

# 6. Inputs

## Patient Information

- UHID / MRN
    
- Demographics
    
- Current ward and bed
    
- Admission diagnosis
    

---

## Clinical Information

- Active diagnoses
    
- Physician assessment
    
- Nursing assessment
    
- Laboratory results
    
- Imaging studies
    
- Medication profile
    
- Care plan
    
- Clinical documentation
    

---

## Consultation Information

- Requested specialty
    
- Clinical question
    
- Consultation priority
    
- Reason for consultation
    
- Supporting documents
    
- Expected response time
    

---

## Operational Information

- Specialist availability
    
- On-call schedules
    
- Consultation service policies
    

---

# 7. High-Level Workflow

Create consultation request

↓

Validate request

↓

Assign specialist

↓

Review patient information

↓

Perform specialist assessment

↓

Provide recommendations

↓

Update care plan

↓

Assign follow-up tasks

↓

Close consultation

↓

Workflow completed

---

# 8. Detailed Process Steps

### Step 1

The attending physician submits a specialist consultation request electronically.

The request includes:

- Specialty required.
    
- Clinical question.
    
- Reason for consultation.
    
- Priority.
    
- Relevant clinical history.
    
- Supporting investigations.
    

---

### Step 2

The Consultation Management Service validates the request.

Validation includes:

- Patient identity.
    
- Active encounter.
    
- Specialty availability.
    
- Request completeness.
    
- Duplicate consultation detection.
    
- Authorization.
    

---

### Step 3

The consultation request is assigned.

Assignment may be based on:

- On-call specialist.
    
- Specialty roster.
    
- Subspecialty expertise.
    
- Patient location.
    
- Organizational scheduling rules.
    

The specialist receives the consultation notification.

---

### Step 4

The specialist reviews the patient's clinical information.

Review includes:

- Medical history.
    
- Current diagnosis.
    
- Laboratory results.
    
- Imaging.
    
- Medication profile.
    
- Previous consultations.
    
- Current care plan.
    

---

### Step 5

The specialist evaluates the patient.

Activities may include:

- Bedside assessment.
    
- Physical examination.
    
- Review of investigations.
    
- Ordering additional investigations.
    
- Recommending procedures.
    
- Medication adjustments.
    
- Differential diagnosis.
    

---

### Step 6

The specialist documents consultation findings and recommendations.

Recommendations may include:

- Diagnosis refinement.
    
- Treatment modifications.
    
- Medication recommendations.
    
- Additional investigations.
    
- Procedures.
    
- Follow-up review.
    
- Referral to another specialty.
    
- ICU transfer recommendation.
    

---

### Step 7

The Consultation Management Service distributes consultation outcomes.

Recommendations are integrated with:

- Care Plan Management.
    
- Clinical Documentation.
    
- Task Management.
    
- Medication Management.
    
- Enterprise Order Management.
    

Required follow-up activities are assigned to the responsible clinicians.

---

### Step 8

The consultation remains active until:

- Recommendations have been acknowledged.
    
- Required follow-up actions are assigned.
    
- Additional reviews (if requested) are completed.
    

The consultation is then formally closed.

---

# 9. Decision Points

- Is specialist consultation clinically indicated?
    
- Is the requested specialty available?
    
- Is an urgent consultation required?
    
- Are additional investigations necessary?
    
- Should treatment be modified?
    
- Are additional specialty consultations required?
    
- Is follow-up consultation required?
    
- Can the consultation be closed?
    

---

# 10. Business Rules

- All specialist consultations shall be requested through the Consultation Management Service unless approved downtime procedures apply.
    
- Consultation requests shall include a clearly documented clinical question and reason for consultation.
    
- Consultation priorities shall determine expected response times according to organizational service-level agreements.
    
- Specialist recommendations shall be documented in structured consultation notes before consultation closure.
    
- Recommendations requiring implementation shall generate follow-up tasks or orders for responsible clinicians.
    
- Consultation requests may remain active for serial reviews until clinically resolved.
    
- All consultation requests, assignments, assessments, recommendations, acknowledgments, follow-up actions, and closures shall be fully auditable.
    

---

# 11. Exception Scenarios

- Requested specialist unavailable.
    
- Incorrect specialty selected.
    
- Duplicate consultation request detected.
    
- Patient transferred before specialist review.
    
- Emergency consultation supersedes scheduled consultation.
    
- Specialist recommends higher level of care (ICU transfer).
    
- Patient refuses specialist evaluation.
    
- System outage requires manual consultation documentation.
    

---

# 12. Outputs

Successful completion generates:

- Consultation Request
    
- Specialist Assignment Record
    
- Consultation Note
    
- Specialist Recommendation Record
    
- Follow-up Task List
    
- Updated Care Plan
    
- Consultation Closure Record
    
- Consultation Audit Log
    

---

# 13. Systems Involved

- Consultation Management Service
    
- Scheduling Service
    
- Clinical Documentation Service
    
- Care Plan Management Service
    
- Task Management Service
    
- Clinical Decision Support Service
    
- Enterprise Order Management Service
    
- Medication Management Service
    
- Inpatient Care & Ward Management Service
    
- Notification Service
    
- EMR/EHR
    
- Audit Service
    

---

# 14. Documents Generated

- Consultation Request
    
- Consultation Note
    
- Specialist Assessment Report
    
- Recommendation Summary
    
- Follow-up Task List
    
- Consultation Closure Record
    
- Consultation Audit Log
    

---

# 15. Notifications

### Consulting Specialist

- New Consultation Request
    
- Urgent Consultation Required
    

### Attending Physician

- Consultation Accepted
    
- Consultation Completed
    
- Specialist Recommendations Available
    

### Nursing Team

- Care Plan Updated
    
- New Clinical Instructions
    
- Follow-up Monitoring Required
    

### Case Manager

- Discharge Planning Impact
    
- Care Coordination Required
    

### Task Management Service

- New Follow-up Tasks Generated
    

### Clinical Documentation

- Consultation Note Pending Signature
    

---

# 16. KPIs

- Consultation Response Time
    
- Time from Request to Specialist Assessment
    
- Consultation Completion Time
    
- Urgent Consultation SLA Compliance
    
- Follow-up Task Completion Rate
    
- Consultation Documentation Completion Rate
    
- Consultation Recommendation Acceptance Rate
    
- Repeat Consultation Rate
    
- Consultation Cancellation Rate
    
- Consultation Audit Compliance
    

---

# 17. Pain Points (Current State)

- Consultation requests are often communicated through phone calls, messaging applications, or paper forms, resulting in inconsistent tracking and delayed specialist engagement.
    
- Attending physicians frequently have limited visibility into consultation status, making it difficult to determine whether the specialist has accepted, reviewed, or completed the request.
    
- Consultation notes are commonly documented as free text, making specialist recommendations difficult to identify, track, and implement.
    
- Follow-up actions arising from specialist recommendations are frequently managed manually, increasing the risk that important investigations, medication changes, or procedures are overlooked.
    
- Multiple specialty consultations can result in conflicting recommendations without a structured mechanism for multidisciplinary reconciliation.
    
- Urgent consultations may compete with routine requests when prioritization and service-level monitoring are not automated.
    
- Communication between specialists, primary teams, nurses, and allied health professionals is often fragmented across multiple communication channels.
    

---

# 18. UX Opportunities

- Unified consultation dashboard displaying pending requests, assigned specialists, consultation priority, response times, recommendations, and follow-up status in a single interface.
    
- Guided consultation request form with structured clinical questions, specialty recommendations, supporting investigations, and urgency indicators.
    
- Real-time consultation timeline showing request submission, specialist assignment, bedside review, recommendations, acknowledgments, and closure.
    
- Interactive consultation workspace allowing specialists to review patient history, laboratory results, imaging, medications, and previous consultations without navigating multiple screens.
    
- Structured consultation documentation templates capturing assessment, diagnosis, recommendations, follow-up requirements, and clinical rationale in standardized formats.
    
- Automatic generation of actionable tasks from specialist recommendations with assignment, due dates, and completion tracking.
    
- Multidisciplinary recommendation comparison view highlighting complementary or conflicting recommendations across specialties.
    
- Mobile consultation workflow enabling specialists to accept requests, review patient information, document findings, and communicate securely while away from workstations.
    

---

# 19. Future Automation Opportunities

- AI-assisted specialist recommendation support using diagnoses, laboratory trends, imaging findings, medications, and evidence-based clinical guidelines while preserving specialist clinical judgment.
    
- Intelligent specialty routing that automatically recommends the most appropriate specialty or subspecialty based on the clinical question and patient condition.
    
- Predictive prioritization of consultation requests using patient acuity, Early Warning Scores, diagnosis, and expected clinical impact to optimize specialist workload.
    
- Automated extraction of specialist recommendations into structured tasks, medication changes, laboratory orders, procedure requests, and care plan updates with clinician approval.
    
- Enterprise analytics monitoring consultation response times, workload distribution, specialty utilization, recommendation implementation, and clinical outcomes.
    
- AI-assisted identification of unresolved consultation recommendations or overdue follow-up actions to improve continuity of care.
    
- Automated multidisciplinary conference preparation by summarizing consultations, unresolved clinical issues, investigations, and care plan changes.
    
- Standards-based interoperability using HL7 FHIR **ServiceRequest**, **Task**, **Encounter**, **CarePlan**, **Composition**, **Condition**, **Observation**, **Communication**, **PractitionerRole**, and **Provenance** resources to support comprehensive specialist consultation management across enterprise healthcare ecosystems.
    

---
