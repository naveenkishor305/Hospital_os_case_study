
# 1. Workflow Overview

## Purpose

The Bed Request / Admission Decision workflow enables clinicians to determine whether a patient requires inpatient admission, identify the appropriate level of care, request an appropriate hospital bed, and initiate transition from emergency care to inpatient services. It ensures disposition decisions are clinically justified, coordinated with hospital capacity, and communicated efficiently while maintaining complete visibility into the admission decision lifecycle.

---

# 2. Business Objectives

- Support evidence-based admission decisions.
    
- Standardize emergency disposition workflows.
    
- Improve patient flow.
    
- Reduce emergency department boarding.
    
- Ensure appropriate level-of-care assignment.
    
- Improve multidisciplinary coordination.
    
- Optimize hospital bed utilization.
    
- Support timely escalation of care.
    
- Improve transition to inpatient services.
    
- Maintain complete auditability.
    

---

# 3. Workflow Trigger

The workflow begins when ongoing evaluation indicates that the patient requires hospital admission rather than discharge or continued observation.

Typical triggers include:

- Continuous Monitoring & Reassessment.
    
- Observation Unit completion.
    
- Specialist consultation recommendation.
    
- Emergency Physician decision.
    
- Trauma pathway.
    
- ICU recommendation.
    
- Failed outpatient management.
    
- Persistent clinical instability.
    
- Need for ongoing inpatient treatment.
    

---

# 4. Actors

## Primary Actors

- Emergency Physician
    

---

## Supporting Clinical Actors

- Consulting Specialist
    
- Observation Physician
    
- Trauma Surgeon
    
- Intensivist
    
- Emergency Nurse
    
- Bed Manager
    
- Admission Coordinator
    
- Case Manager
    

---

## Supporting Systems

- Patient Flow & Admission Decision Service
    
- EMR/EHR
    
- Bed Management Service
    
- Admission Management Service
    
- Clinical Documentation Service
    
- Clinical Decision Support Service
    
- Notification Service
    
- Audit Service
    

---

# 5. Preconditions

- Emergency encounter is active.
    
- Clinical assessment has been completed.
    
- Required investigations are available or sufficient for disposition.
    
- Admission is clinically indicated.
    

---

# 6. Inputs

## Patient Information

- UHID / MRN
    
- Encounter ID
    
- Age
    
- Gender
    

---

## Clinical Information

- Working Diagnosis
    
- Vital Signs
    
- Clinical Stability
    
- Laboratory Results
    
- Imaging Results
    
- Medication History
    
- Procedures Performed
    
- Observation Outcome
    
- Specialist Recommendations
    

---

## Admission Information

- Requested Specialty
    
- Level of Care
    
- Admission Priority
    
- Isolation Requirements
    
- Clinical Justification
    
- Expected Admission Type
    

---

## Enterprise Information

- Hospital Capacity
    
- Bed Availability
    
- Admission Policies
    
- Specialty Service Availability
    

---

# 7. High-Level Workflow

Evaluate patient disposition

↓

Determine admission requirement

↓

Determine level of care

↓

Select admitting specialty

↓

Create bed request

↓

Notify Bed Management

↓

Await bed allocation

↓

Prepare patient transfer

↓

Workflow completed

---

# 8. Detailed Process Steps

### Step 1

The treating clinician determines that inpatient admission is required because discharge or continued observation is no longer appropriate.

---

### Step 2

The admission decision is documented.

The clinician records:

- Clinical indication.
    
- Diagnosis.
    
- Reason for admission.
    
- Required specialty.
    
- Expected treatment needs.
    
- Admission priority.
    

---

### Step 3

The Patient Flow & Admission Decision Service determines the appropriate level of care.

Examples include:

- General Medical Ward
    
- General Surgical Ward
    
- High Dependency Unit (HDU)
    
- Intensive Care Unit (ICU)
    
- Cardiac Care Unit (CCU)
    
- Stroke Unit
    
- Pediatric Ward
    
- Maternity Ward
    
- Isolation Unit
    
- Burn Unit
    

---

### Step 4

The appropriate admitting specialty is selected.

Examples include:

- Internal Medicine
    
- General Surgery
    
- Orthopedics
    
- Cardiology
    
- Neurology
    
- Neurosurgery
    
- Pulmonology
    
- Gastroenterology
    
- Nephrology
    
- Oncology
    
- Pediatrics
    

---

### Step 5

A Bed Request is created.

The request includes:

- Level of care.
    
- Specialty.
    
- Admission priority.
    
- Isolation requirements.
    
- Equipment requirements.
    
- Infection precautions.
    
- Estimated transfer urgency.
    
- Clinical justification.
    

---

### Step 6

The Bed Request is electronically transmitted to the Bed Management Service.

The Bed Management Service becomes responsible for:

- Bed search.
    
- Bed reservation.
    
- Bed allocation.
    
- Bed preparation.
    
- Environmental readiness.
    
- Transfer coordination.
    

---

### Step 7

The Emergency team continues caring for the patient while awaiting bed allocation.

During this period:

- Monitoring continues.
    
- Treatment continues.
    
- Reassessment continues.
    
- Escalation remains possible.
    

---

### Step 8

When a bed is allocated, responsibility transitions to the Admission Management workflow.

Workflow completed.

---

# 9. Decision Points

- Does the patient require admission?
    
- Which specialty should admit?
    
- What level of care is appropriate?
    
- Does the patient require ICU?
    
- Does the patient require isolation?
    
- Is immediate transfer required?
    
- Has the bed request been accepted?
    
- Is the patient clinically stable while awaiting transfer?
    

---

# 10. Business Rules

- Admission decisions shall be made only by authorized clinicians or according to approved organizational policies.
    
- Every admission decision shall include documented clinical justification, admitting specialty, and required level of care.
    
- Bed requests shall specify priority, isolation requirements, equipment needs, and any special accommodation requirements.
    
- Patients shall remain under Emergency Department responsibility until formal transfer of care to the admitting service occurs.
    
- Clinical deterioration while awaiting bed allocation shall trigger reassessment and may require modification of the requested level of care.
    
- Bed allocation shall be managed independently by the Bed Management Service.
    
- All admission decisions, bed requests, updates, cancellations, and transfers shall be fully auditable.
    

---

# 11. Exception Scenarios

- No appropriate inpatient bed available.
    
- ICU bed unavailable requiring escalation or temporary critical care management.
    
- Patient deteriorates while awaiting admission.
    
- Admitting specialty declines or redirects the admission request.
    
- Isolation bed unavailable.
    
- Hospital operating at surge capacity or disaster mode.
    
- Patient elects to leave against medical advice before admission.
    
- Network or system outage requiring manual bed request processes.
    

---

# 12. Outputs

Successful completion generates:

- Admission Decision Record
    
- Bed Request
    
- Clinical Justification Record
    
- Requested Level-of-Care Record
    
- Patient Flow Status Update
    
- Admission Decision Audit Log
    

---

# 13. Systems Involved

- Patient Flow & Admission Decision Service
    
- EMR/EHR
    
- Bed Management Service
    
- Admission Management Service
    
- Clinical Documentation Service
    
- Clinical Decision Support Service
    
- Notification Service
    
- Audit Service
    

---

# 14. Documents Generated

- Admission Decision Note
    
- Bed Request
    
- Admission Recommendation
    
- Transfer Preparation Record
    
- Admission Decision Audit Log
    

---

# 15. Notifications

### Bed Management

- New Bed Request
    
- STAT Bed Request
    
- ICU Bed Request
    
- Isolation Bed Request
    

### Admitting Service

- Admission Requested
    
- Clinical Summary Available
    
- Bed Request Pending
    

### Emergency Team

- Bed Allocated
    
- Bed Request Delayed
    
- Bed Request Escalated
    

### Admission Coordinator

- Admission Preparation Required
    
- Patient Ready for Transfer
    

### Care Coordination Team

- Inpatient Transition Planning Initiated
    

---

# 16. KPIs

- Emergency Decision-to-Bed Request Time
    
- Bed Request-to-Bed Allocation Time
    
- Emergency Boarding Time
    
- Admission Decision Accuracy
    
- ICU Escalation Rate
    
- Bed Request Cancellation Rate
    
- Average Time Awaiting Admission
    
- Admission SLA Compliance
    
- Level-of-Care Appropriateness
    
- Time to Transfer to Inpatient Unit
    

---

# 17. Pain Points (Current State)

- Delays in bed availability frequently prolong emergency department boarding, increasing crowding and reducing patient throughput.
    
- Selecting the correct admitting specialty and level of care may require multiple consultations and manual coordination.
    
- Changes in patient condition while awaiting admission often require repeated reassessment and updates to bed requests.
    
- Communication between emergency clinicians, admitting services, and bed management may rely on fragmented workflows or manual phone calls.
    
- Isolation requirements, specialized equipment, and unit-specific capabilities complicate bed selection.
    
- Lack of real-time visibility into hospital capacity can delay admission decisions or lead to inappropriate bed requests.
    
- Responsibility for patient care during prolonged boarding periods may become unclear without structured transition workflows.
    

---

# 18. UX Opportunities

- Unified disposition workspace combining clinical stability, investigations, consultations, observation outcomes, and recommended level of care in a single decision-support view.
    
- Intelligent admission recommendation panel suggesting the most appropriate specialty and level of care based on diagnosis, acuity, and organizational protocols.
    
- Real-time hospital capacity dashboard displaying available beds by specialty, level of care, isolation capability, and expected turnover.
    
- Bed request wizard with dynamic prompts for isolation needs, equipment requirements, and specialty-specific admission criteria.
    
- Live patient flow timeline showing admission decision, bed request status, allocation progress, and estimated transfer time.
    
- Collaborative view shared between emergency clinicians, admitting services, bed management, and admission coordinators to improve communication.
    
- Automatic alerts when patient deterioration may require upgrading the requested level of care while awaiting bed allocation.
    
- Mobile notifications informing clinicians of bed assignment, transfer readiness, and delays requiring clinical reassessment.
    

---

# 19. Future Automation Opportunities

- AI-assisted admission recommendations using diagnosis, physiological trends, investigations, specialist input, and historical outcomes to suggest the most appropriate level of care while preserving clinician authority.
    
- Predictive bed demand forecasting that aligns expected emergency admissions with hospital discharge patterns and capacity planning.
    
- Intelligent bed request prioritization considering patient acuity, waiting time, infection control requirements, and organizational policies.
    
- Automated coordination between Patient Flow, Bed Management, Transport, Environmental Services, and Admission Management to reduce transfer delays.
    
- Predictive identification of patients likely to require ICU escalation while still in the emergency department, enabling proactive resource planning.
    
- Enterprise analytics monitoring boarding times, admission appropriateness, specialty utilization, bed request delays, and patient flow bottlenecks.
    
- AI-assisted optimization of patient placement to balance clinical needs, infection prevention, specialty availability, and operational efficiency.
    
- Standards-based interoperability using HL7 FHIR **Encounter**, **ServiceRequest**, **Task**, **EpisodeOfCare**, and **Location** resources to support integrated admission decision and patient flow workflows.
    

---
