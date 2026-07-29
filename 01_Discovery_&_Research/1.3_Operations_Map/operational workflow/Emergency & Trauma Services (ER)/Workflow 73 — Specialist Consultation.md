# 1. Workflow Overview

## Purpose

The Specialist Consultation workflow enables authorized clinicians to request, coordinate, track, document, and complete consultations with specialist services during the emergency encounter. It ensures timely multidisciplinary collaboration, standardized communication, documented clinical recommendations, and complete visibility into the consultation lifecycle while supporting safe clinical decision-making and continuity of care.

---

# 2. Business Objectives

- Support multidisciplinary clinical collaboration.
    
- Improve specialist response times.
    
- Standardize consultation workflows.
    
- Reduce delays in patient care.
    
- Ensure complete consultation documentation.
    
- Improve communication between care teams.
    
- Support consultation prioritization.
    
- Maintain accountability through response tracking.
    
- Improve disposition planning.
    
- Maintain complete auditability.
    

---

# 3. Workflow Trigger

The workflow begins whenever the treating emergency clinician determines that specialist evaluation or recommendations are required.

Typical triggers include:

- Emergency Physician Assessment.
    
- Trauma protocols.
    
- Clinical Decision Support recommendations.
    
- Complex diagnosis.
    
- Critical laboratory or imaging findings.
    
- Failed initial treatment.
    
- Need for procedural expertise.
    
- Admission planning.
    
- ICU evaluation.
    
- Operating Theatre evaluation.
    

---

# 4. Actors

## Primary Actors

- Emergency Physician (Requesting Clinician)
    
- Consulting Specialist
    

---

## Supporting Clinical Actors

- Emergency Nurse
    
- Trauma Surgeon
    
- Resident Physician
    
- Specialty Registrar/Fellow
    
- Advanced Practice Provider
    
- Care Coordinator
    
- Bed Management Team (if applicable)
    

---

## Supporting Systems

- Consultation Management Service
    
- EMR/EHR
    
- Clinical Documentation Service
    
- Clinical Decision Support Service
    
- Notification Service
    
- Scheduling & On-Call Management
    
- Bed Management Service
    
- Audit Service
    

---

# 5. Preconditions

- Emergency encounter is active.
    
- Patient identity or temporary identifier exists.
    
- Consultation request is clinically justified.
    
- Requesting clinician is authorized.
    
- Specialist service is available or on-call.
    

---

# 6. Inputs

## Patient Information

- UHID / MRN or Temporary Identifier
    
- Encounter ID
    
- Age
    
- Gender
    

---

## Clinical Information

- Working Diagnosis
    
- Chief Complaint
    
- Clinical Assessment
    
- Vital Signs
    
- Laboratory Results
    
- Imaging Results
    
- Procedures Performed
    
- Current Medications
    
- Allergies
    

---

## Consultation Information

- Requested Specialty
    
- Clinical Question
    
- Consultation Priority
    
- Reason for Consultation
    
- Supporting Clinical Notes
    
- Required Response Time
    

---

## Enterprise Information

- On-call Specialist Schedule
    
- Specialty Availability
    
- Consultation Protocols
    
- Previous Consultations
    
- Clinical Pathways
    

---

# 7. High-Level Workflow

Determine need for consultation

↓

Create consultation request

↓

Validate request

↓

Assign specialty

↓

Notify specialist

↓

Specialist reviews patient

↓

Document recommendations

↓

Communicate management plan

↓

Close consultation

↓

Workflow completed

---

# 8. Detailed Process Steps

### Step 1

The emergency clinician determines that specialist expertise is required.

Common specialties include:

- Cardiology
    
- Neurology
    
- Neurosurgery
    
- General Surgery
    
- Trauma Surgery
    
- Orthopedics
    
- Plastic Surgery
    
- Vascular Surgery
    
- Gastroenterology
    
- Pulmonology
    
- Nephrology
    
- Infectious Diseases
    
- Endocrinology
    
- Obstetrics & Gynecology
    
- Pediatrics
    
- Psychiatry
    
- ENT
    
- Ophthalmology
    
- Urology
    
- Anesthesiology
    
- Intensive Care Medicine
    

---

### Step 2

A consultation request is created using the enterprise consultation catalog.

The request includes:

- Specialty
    
- Clinical question
    
- Priority
    
- Summary of patient condition
    
- Supporting investigations
    
- Relevant procedures performed
    
- Requesting clinician
    

---

### Step 3

The Consultation Management Service validates the request.

Validation includes:

- Authorization verification.
    
- Required clinical information.
    
- Specialty availability.
    
- Consultation priority.
    
- Duplicate consultation detection.
    
- Organizational consultation policies.
    

---

### Step 4

The consultation request is routed to the appropriate specialist or on-call service.

Routing may consider:

- Specialty.
    
- On-call schedule.
    
- Clinical urgency.
    
- Location.
    
- Workload balancing.
    
- Escalation policies.
    

Notifications are sent to the assigned specialist.

---

### Step 5

The consulting specialist reviews the patient.

The consultation may include:

- Chart review.
    
- Patient examination.
    
- Review of laboratory and imaging results.
    
- Discussion with emergency clinicians.
    
- Additional diagnostic recommendations.
    
- Treatment recommendations.
    
- Procedure recommendations.
    
- Admission, ICU, or surgery recommendations.
    

---

### Step 6

The consulting specialist documents findings and recommendations.

Documentation typically includes:

- Consultation assessment.
    
- Clinical impression.
    
- Recommendations.
    
- Required follow-up.
    
- Responsibility for ongoing care.
    
- Escalation recommendations.
    

---

### Step 7

The Consultation Management Service updates consultation status.

Typical statuses include:

- Requested
    
- Accepted
    
- Assigned
    
- In Progress
    
- Specialist at Bedside
    
- Recommendations Completed
    
- Awaiting Follow-up
    
- Completed
    
- Cancelled
    

---

### Step 8

The emergency team reviews the recommendations and incorporates them into the patient's management plan.

If the specialist assumes responsibility for care (e.g., admission under surgery), responsibility transfer is coordinated through subsequent workflows such as Admission Management or Transfer of Care.

Workflow completed.

---

# 9. Decision Points

- Is specialist consultation clinically required?
    
- Which specialty is most appropriate?
    
- Is the consultation urgent or routine?
    
- Is an on-call specialist available?
    
- Does the specialist recommend additional investigations?
    
- Does the specialist recommend a procedure?
    
- Does the specialist recommend admission, ICU, or surgery?
    
- Will responsibility remain with the Emergency Department or transfer to another service?
    

---

# 10. Business Rules

- Consultation requests shall be initiated only by authorized clinicians or approved organizational protocols.
    
- Every consultation request shall include a documented clinical indication and specific consultation question.
    
- Consultation priority shall follow configurable organizational Service Level Agreements (SLAs).
    
- Consultation requests shall be routed to the appropriate specialty or on-call clinician based on availability and organizational policies.
    
- Consulting specialists shall document assessments, recommendations, and responsibility for ongoing care.
    
- Recommendations shall support—but not automatically replace—the clinical judgment of the treating emergency team unless formal transfer of care occurs.
    
- All consultation lifecycle events, communications, assignments, escalations, and recommendations shall be fully auditable.
    

---

# 11. Exception Scenarios

- Requested specialty unavailable.
    
- No on-call specialist responds within the required SLA.
    
- Consultation reassigned to another specialist.
    
- Duplicate consultation request identified.
    
- Patient deteriorates before specialist evaluation, requiring immediate escalation.
    
- Multiple specialties consulted simultaneously with conflicting recommendations.
    
- Consultation cancelled because the patient's condition changes or disposition occurs first.
    
- System downtime requiring telephone or paper-based consultation documentation.
    

---

# 12. Outputs

Successful completion generates:

- Consultation Request
    
- Specialist Consultation Record
    
- Consultation Recommendations
    
- Consultation Status Timeline
    
- Consultation Audit Log
    

---

# 13. Systems Involved

- Consultation Management Service
    
- EMR/EHR
    
- Clinical Documentation Service
    
- Clinical Decision Support Service
    
- Notification Service
    
- Scheduling & On-Call Management
    
- Bed Management Service
    
- Audit Service
    

---

# 14. Documents Generated

- Consultation Request
    
- Specialist Consultation Note
    
- Clinical Recommendations
    
- Escalation Record (if applicable)
    
- Consultation Completion Record
    
- Consultation Audit Log
    

---

# 15. Notifications

### Consulting Specialist

- New Consultation Request
    
- STAT Consultation Request
    
- Consultation Escalation
    

### Requesting Emergency Clinician

- Consultation Accepted
    
- Specialist Assigned
    
- Recommendations Available
    
- Consultation Completed
    

### Emergency Nurse

- Specialist Arriving
    
- New Care Plan Following Consultation
    

### Bed Management

- Admission Recommendation
    
- ICU Bed Recommendation
    
- Transfer Recommendation
    

### Clinical Documentation & Care Team

- Consultation Note Finalized
    
- Updated Management Plan Available
    

---

# 16. KPIs

- Consultation Request-to-Acceptance Time
    
- Consultation Response Time
    
- Time to Specialist Bedside Evaluation
    
- Consultation Completion Time
    
- SLA Compliance Rate
    
- Consultation Cancellation Rate
    
- Escalation Rate
    
- Documentation Completion Rate
    
- Time from Recommendation to Clinical Action
    
- Multidisciplinary Care Coordination Rate
    

---

# 17. Pain Points (Current State)

- Identifying the appropriate specialty and on-call clinician can be time-consuming during emergencies.
    
- Communication between emergency and consulting teams often relies on phone calls or fragmented messaging systems.
    
- Delays in specialist response can prolong diagnosis, treatment, and patient disposition.
    
- Recommendations may be documented inconsistently or in separate locations within the medical record.
    
- Multiple simultaneous consultations can lead to conflicting recommendations and unclear responsibility for patient management.
    
- Tracking consultation progress and escalation against organizational response targets is often difficult.
    
- Lack of structured handoff documentation can create ambiguity when responsibility transitions from the emergency team to another specialty.
    

---

# 18. UX Opportunities

- One-click consultation requests with specialty-specific templates and predefined clinical questions.
    
- Intelligent specialty recommendation based on diagnosis, imaging findings, laboratory results, and organizational care pathways.
    
- Real-time consultation dashboard displaying request status, assigned specialist, response time, SLA countdown, and escalation indicators.
    
- Unified collaboration workspace where emergency clinicians and specialists can share notes, recommendations, and clinical decisions in a structured format.
    
- Timeline visualization linking consultation requests with investigations, procedures, medications, and disposition decisions.
    
- Mobile-friendly consultation notifications with acknowledgment, estimated arrival time, and secure communication.
    
- Automatic display of previous consultations and active specialty involvement to prevent duplicate requests.
    
- Structured documentation templates capturing assessment, recommendations, follow-up requirements, and responsibility for ongoing care.
    

---

# 19. Future Automation Opportunities

- AI-assisted recommendation of the most appropriate specialty based on presenting symptoms, diagnoses, investigations, and organizational referral pathways.
    
- Predictive analytics identifying patients likely to require early specialist involvement, enabling proactive consultation before clinical deterioration.
    
- Intelligent routing that considers specialist expertise, current workload, location, availability, and historical response times to optimize assignment.
    
- Automated escalation workflows when consultation response times exceed organizational SLAs, including rerouting to alternate on-call specialists when appropriate.
    
- AI-generated draft consultation summaries that compile relevant clinical findings, investigations, medications, and procedures for specialist review before patient evaluation.
    
- Enterprise analytics monitoring consultation utilization, specialty response performance, multidisciplinary collaboration, and consultation outcomes.
    
- Integration with secure clinical communication platforms for real-time messaging, voice, and teleconsultation while preserving the consultation audit trail.
    
- Standards-based interoperability using HL7 FHIR **ServiceRequest**, **Task**, **Communication**, **Encounter**, and **CarePlan** resources to support coordinated specialist consultation across enterprise healthcare systems.
    

---
