# 1. Workflow Overview

## Purpose

The Inpatient Procedure Management workflow governs the complete lifecycle of diagnostic, therapeutic, interventional, and bedside procedures performed during an inpatient encounter. It enables clinicians to request procedures, validates procedural appropriateness, coordinates scheduling and resource allocation, manages patient preparation, supports safe procedure execution, monitors recovery, documents outcomes, and integrates procedural findings into the patient's care plan. The workflow ensures patient safety, multidisciplinary coordination, procedural traceability, and regulatory compliance.

---

# 2. Business Objectives

- Enable safe and efficient inpatient procedures.
    
- Standardize procedure planning and execution.
    
- Coordinate multidisciplinary procedural workflows.
    
- Optimize resource and schedule utilization.
    
- Ensure patient preparedness.
    
- Reduce procedural delays and cancellations.
    
- Improve documentation quality.
    
- Enhance patient safety.
    
- Maintain complete procedural traceability.
    
- Maintain complete auditability.
    

---

# 3. Workflow Trigger

The workflow begins when an authorized clinician requests a procedure during an active inpatient encounter.

Typical triggers include:

- Daily ward rounds.
    
- Physician assessment.
    
- Clinical deterioration.
    
- Diagnostic evaluation.
    
- Therapeutic intervention.
    
- Bedside treatment.
    
- Interventional radiology request.
    
- Endoscopy request.
    
- Cardiac catheterization.
    
- Surgical intervention.
    
- Follow-up procedures.
    

---

# 4. Actors

## Primary Actors

- Attending Physician
    
- Procedural Specialist
    
- Registered Nurse
    

---

## Supporting Clinical Actors

- Surgeon
    
- Anesthesiologist
    
- Interventional Radiologist
    
- Cardiologist
    
- Gastroenterologist
    
- Procedure Room Nurse
    
- Operating Theatre Staff
    
- Recovery Nurse
    
- Patient Transport Team
    

---

## Supporting Systems

- Procedure Management Service
    
- Enterprise Order Management Service
    
- Operating Theatre Management Service
    
- Scheduling Service
    
- Clinical Decision Support Service
    
- Nursing Management Service
    
- Clinical Documentation Service
    
- Consent Management Service
    
- Patient Transport Management Service
    
- Inventory & Equipment Management Service
    
- EMR/EHR
    
- Notification Service
    
- Audit Service
    

---

# 5. Preconditions

- Active inpatient encounter exists.
    
- Authorized clinician has requested the procedure.
    
- Patient identity has been verified.
    
- Clinical indication has been documented.
    
- Required resources are available.
    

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
    
- Clinical assessment
    
- Laboratory results
    
- Imaging findings
    
- Allergies
    
- Medication profile
    
- Vital signs
    
- Care plan
    

---

## Procedure Information

- Procedure requested
    
- Clinical indication
    
- Priority
    
- Planned location
    
- Estimated duration
    
- Required specialty
    
- Required equipment
    
- Sedation or anesthesia requirements
    

---

## Operational Information

- Procedure room availability
    
- Operating theatre schedule
    
- Staff availability
    
- Equipment availability
    
- Implant availability (if applicable)
    

---

# 7. High-Level Workflow

Create procedure request

↓

Clinical validation

↓

Schedule procedure

↓

Prepare patient

↓

Obtain consent

↓

Perform procedure

↓

Monitor recovery

↓

Document outcome

↓

Update care plan

↓

Workflow completed

---

# 8. Detailed Process Steps

### Step 1

The clinician requests the required procedure electronically.

The request includes:

- Procedure type.
    
- Clinical indication.
    
- Priority.
    
- Planned location.
    
- Special instructions.
    
- Sedation or anesthesia requirements.
    

---

### Step 2

The Enterprise Order Management Service validates the request.

Validation includes:

- Patient identity.
    
- Active encounter.
    
- Order completeness.
    
- Duplicate procedure detection.
    
- Authorization.
    
- Resource availability.
    

---

### Step 3

The Clinical Decision Support Service evaluates the request.

Evaluation includes:

- Clinical appropriateness.
    
- Contraindications.
    
- Required investigations.
    
- Medication considerations.
    
- Anticoagulation management.
    
- Infection precautions.
    
- Recommended preparation.
    

Clinicians may override recommendations according to organizational policy.

---

### Step 4

The Procedure Management Service coordinates planning.

Activities include:

- Scheduling.
    
- Resource allocation.
    
- Staff assignment.
    
- Equipment reservation.
    
- Procedure room or theatre booking.
    
- Patient transport coordination.
    

---

### Step 5

The patient undergoes pre-procedure preparation.

Preparation may include:

- Identity verification.
    
- Consent verification.
    
- Fasting confirmation.
    
- Laboratory review.
    
- Medication adjustments.
    
- Intravenous access.
    
- Site marking.
    
- Equipment readiness.
    
- Safety checklist completion.
    

---

### Step 6

The procedure is performed.

Depending on the procedure, this may occur in:

- Ward.
    
- Procedure room.
    
- Endoscopy suite.
    
- Catheterization laboratory.
    
- Interventional radiology suite.
    
- Operating theatre.
    
- Intensive Care Unit.
    

The Procedure Management Service tracks procedural milestones while specialty systems document technical details.

---

### Step 7

Following completion, the patient enters recovery and post-procedure monitoring.

Recovery activities include:

- Vital signs monitoring.
    
- Pain assessment.
    
- Bleeding assessment.
    
- Complication monitoring.
    
- Recovery scoring.
    
- Post-procedure instructions.
    

---

### Step 8

The procedural outcome is documented.

Documentation includes:

- Procedure performed.
    
- Findings.
    
- Interventions.
    
- Complications.
    
- Specimens collected.
    
- Implants used.
    
- Immediate outcome.
    
- Follow-up recommendations.
    

The care plan is updated accordingly, and the workflow concludes when post-procedure activities have been completed.

---

# 9. Decision Points

- Is the procedure clinically appropriate?
    
- Is informed consent available?
    
- Is patient preparation complete?
    
- Are required resources available?
    
- Is anesthesia or sedation required?
    
- Were intra-procedural complications encountered?
    
- Does the patient require extended recovery or ICU transfer?
    
- Is additional follow-up intervention required?
    

---

# 10. Business Rules

- All inpatient procedures shall be requested through the Enterprise Order Management Service unless approved downtime procedures apply.
    
- Clinical appropriateness, patient preparation, and required investigations shall be verified before procedure execution.
    
- Valid informed consent shall be documented before elective procedures according to organizational policy and legal requirements.
    
- Standardized procedural safety checklists shall be completed before procedure initiation.
    
- Procedural findings, complications, implanted devices, collected specimens, and immediate outcomes shall be documented before procedure completion.
    
- Post-procedure monitoring shall follow organization-defined recovery protocols.
    
- All requests, scheduling events, preparation activities, procedural milestones, documentation, complications, and follow-up actions shall be fully auditable.
    

---

# 11. Exception Scenarios

- Procedure cancelled because of clinical instability.
    
- Required consent unavailable.
    
- Required equipment unavailable.
    
- Procedure room unavailable.
    
- Emergency procedure supersedes scheduled case.
    
- Laboratory abnormalities delay procedure.
    
- Unexpected intra-procedural complication occurs.
    
- Patient refuses procedure.
    
- System outage requires manual procedure documentation.
    

---

# 12. Outputs

Successful completion generates:

- Procedure Request
    
- Procedure Schedule
    
- Consent Verification Record
    
- Procedure Record
    
- Recovery Monitoring Record
    
- Procedure Outcome Report
    
- Updated Care Plan
    
- Procedure Audit Log
    

---

# 13. Systems Involved

- Procedure Management Service
    
- Enterprise Order Management Service
    
- Operating Theatre Management Service
    
- Scheduling Service
    
- Clinical Decision Support Service
    
- Nursing Management Service
    
- Clinical Documentation Service
    
- Consent Management Service
    
- Patient Transport Management Service
    
- Inventory & Equipment Management Service
    
- EMR/EHR
    
- Notification Service
    
- Audit Service
    

---

# 14. Documents Generated

- Procedure Request
    
- Procedure Schedule
    
- Procedure Safety Checklist
    
- Consent Record
    
- Procedure Note
    
- Operative/Procedure Report
    
- Recovery Record
    
- Procedure Audit Log
    

---

# 15. Notifications

### Procedure Team

- New Procedure Request
    
- Procedure Scheduled
    
- Patient Ready
    

### Nursing Team

- Pre-procedure Preparation Required
    
- Recovery Monitoring Required
    

### Operating Theatre / Procedure Unit

- Procedure Booking Confirmed
    
- Equipment Preparation Required
    

### Patient Transport Team

- Transport Request Generated
    

### Attending Physician

- Procedure Completed
    
- Complication Reported
    
- Procedure Outcome Available
    

### Clinical Documentation

- Procedure Note Pending Signature
    

---

# 16. KPIs

- Procedure Order Turnaround Time
    
- Time from Request to Procedure
    
- Procedure Cancellation Rate
    
- On-Time Procedure Start Rate
    
- Procedure Completion Rate
    
- Procedure Complication Rate
    
- Recovery Time
    
- Consent Compliance Rate
    
- Safety Checklist Compliance
    
- Procedure Documentation Completion Rate
    

---

# 17. Pain Points (Current State)

- Procedure requests, scheduling, patient preparation, and documentation are frequently managed across multiple disconnected systems, creating fragmented workflows.
    
- Coordination between inpatient wards, procedure units, operating theatres, transport teams, and specialty departments often relies on manual communication, resulting in delays.
    
- Missing investigations, incomplete consent, unavailable equipment, or inadequate patient preparation frequently cause last-minute procedure cancellations.
    
- Clinicians have limited visibility into procedure status, making it difficult to track scheduling, patient transport, procedure progress, or recovery.
    
- Procedural documentation may be delayed or incomplete, affecting continuity of care and coding accuracy.
    
- Recovery monitoring and follow-up instructions are not always integrated with the patient's ongoing care plan.
    
- Tracking implants, devices, and collected specimens often requires reconciliation across multiple systems.
    

---

# 18. UX Opportunities

- Unified procedure management dashboard displaying pending requests, schedules, preparation status, resource availability, procedure progress, recovery, and follow-up tasks.
    
- Interactive pre-procedure checklist consolidating consent, investigations, fasting status, medication adjustments, equipment readiness, and safety verification.
    
- Visual procedure timeline showing request, approval, scheduling, transport, preparation, execution, recovery, and documentation milestones.
    
- Mobile workflow supporting bedside patient preparation, barcode identity verification, safety checklist completion, and real-time procedural updates.
    
- Integrated procedure room and operating theatre scheduling view showing resource utilization, staff assignments, equipment availability, and conflicts.
    
- Context-aware alerts for missing prerequisites, overdue preparation tasks, delayed procedures, or pending procedural documentation.
    
- Digital implant, specimen, and device tracking integrated directly into the procedural record.
    
- Structured post-procedure documentation templates automatically updating the patient's care plan, discharge planning, and follow-up tasks.
    

---

# 19. Future Automation Opportunities

- AI-assisted procedure recommendations based on diagnoses, imaging, laboratory results, evidence-based guidelines, and patient-specific risk factors while preserving clinician oversight.
    
- Intelligent scheduling algorithms optimizing procedure rooms, operating theatres, equipment, staff availability, and inpatient transport to maximize utilization and reduce delays.
    
- Automated readiness verification confirming completion of consent, investigations, medication management, fasting, equipment preparation, and safety checklist requirements before scheduled procedures.
    
- Predictive identification of patients at increased risk for procedural complications using clinical history, comorbidities, laboratory values, and physiological trends.
    
- Enterprise analytics monitoring procedure utilization, scheduling efficiency, cancellations, complications, recovery performance, and procedural outcomes across inpatient services.
    
- AI-assisted generation of structured procedure notes by combining procedural milestones, device data, and clinician input for review before finalization.
    
- End-to-end interoperability with specialty systems such as operating theatre management, catheterization laboratories, endoscopy systems, interventional radiology platforms, anesthesia systems, and implant registries.
    
- Standards-based interoperability using HL7 FHIR **ServiceRequest**, **Procedure**, **Task**, **Encounter**, **Consent**, **Device**, **Specimen**, **CarePlan**, **Communication**, and **Provenance** resources to support comprehensive inpatient procedure management across enterprise healthcare ecosystems.
    

---
