# 1. Workflow Overview

## Purpose

The Secondary Survey workflow performs a comprehensive head-to-toe evaluation of trauma or critically injured patients after completion of the Primary Survey and physiological stabilization. It identifies injuries not detected during the Primary Survey, refines the clinical diagnosis, guides diagnostic investigations, documents injury patterns, and supports planning for definitive treatment while ensuring standardized trauma assessment and continuity of care.

---

# 2. Business Objectives

- Identify occult or non-immediately life-threatening injuries.
    
- Perform a complete trauma examination.
    
- Support accurate injury diagnosis.
    
- Guide diagnostic imaging and laboratory investigations.
    
- Improve trauma documentation.
    
- Support multidisciplinary treatment planning.
    
- Reduce missed injuries.
    
- Standardize trauma assessment.
    
- Support trauma registry reporting.
    
- Facilitate transition to definitive care.
    

---

# 3. Workflow Trigger

The workflow begins after the Primary Survey has been completed and the patient has achieved sufficient physiological stability.

Possible triggers include:

- Completion of Primary Survey.
    
- Trauma team confirmation of stabilization.
    
- Completion of initial resuscitation.
    
- Return from emergency operative intervention for reassessment.
    
- Physician decision to proceed with detailed trauma evaluation.
    

---

# 4. Actors

## Primary Actors

- Trauma Surgeon
    
- Emergency Physician
    

---

## Supporting Clinical Actors

- Trauma Nurse
    
- Emergency Nurse
    
- Orthopedic Surgeon
    
- Neurosurgeon
    
- General Surgeon
    
- Radiologist
    
- Respiratory Therapist
    

---

## Supporting Systems

- Trauma Management Service
    
- Emergency Clinical Management Service
    
- Clinical Documentation Service
    
- Order Management Service
    
- Radiology Information System (RIS)
    
- Laboratory Information System (LIS)
    
- Clinical Decision Support (CDS)
    
- EMR/EHR
    
- Audit Service
    

---

# 5. Preconditions

- Primary Survey has been completed.
    
- Immediate life-threatening conditions have been treated or stabilized.
    
- Emergency encounter remains active.
    
- Trauma team is available.
    

---

# 6. Inputs

## Patient Information

- UHID / MRN or Temporary Identifier
    
- Emergency Encounter ID
    
- Demographics
    

---

## Trauma Information

- Mechanism of Injury
    
- EMS Handover
    
- Trauma Activation Level
    
- Primary Survey Findings
    
- Interventions Performed
    

---

## Clinical Information

- Current Vital Signs
    
- Neurological Status
    
- Laboratory Results (if available)
    
- Imaging Results (if available)
    
- Medications Administered
    
- Blood Products Administered
    

---

## Historical Information

- Allergies
    
- Medications
    
- Past Medical History
    
- Surgical History
    
- Last Meal
    
- Events Leading to Injury
    

---

# 7. High-Level Workflow

Confirm physiological stability

↓

Obtain detailed trauma history

↓

Perform systematic head-to-toe examination

↓

Identify injuries

↓

Order additional investigations

↓

Document injury findings

↓

Update diagnosis and management plan

↓

Determine definitive treatment

↓

Proceed to disposition

↓

Workflow completed

---

# 8. Detailed Process Steps

### Step 1

The trauma team confirms that immediate life-threatening conditions have been addressed and that the patient is stable enough for a comprehensive examination.

If instability develops at any point, the team returns immediately to the Primary Survey and repeats the ABCDE assessment.

---

### Step 2

A detailed trauma history is obtained whenever feasible.

This commonly follows the **AMPLE** framework:

- Allergies
    
- Medications
    
- Past Medical History
    
- Last Meal
    
- Events surrounding the injury
    

Additional history may be obtained from:

- EMS personnel
    
- Family members
    
- Caregivers
    
- Previous medical records
    

---

### Step 3

A systematic head-to-toe examination is performed.

Assessment includes:

- Head and scalp
    
- Face
    
- Eyes
    
- Ears
    
- Nose
    
- Mouth
    
- Cervical spine
    
- Neck
    
- Chest
    
- Abdomen
    
- Pelvis
    
- Genitourinary system (when indicated)
    
- Perineum
    
- Back and spine
    
- Upper extremities
    
- Lower extremities
    
- Peripheral vascular examination
    
- Neurological examination
    

All identified injuries are documented, including their location, severity, and suspected mechanism.

---

### Step 4

The physician integrates findings from the examination with the patient's history, mechanism of injury, Primary Survey findings, and current clinical status to identify known injuries, suspected occult injuries, and potential complications.

---

### Step 5

Additional diagnostic investigations are initiated as clinically indicated.

Examples include:

- CT imaging
    
- X-rays
    
- Ultrasound (FAST or extended FAST)
    
- MRI (when appropriate)
    
- Laboratory investigations
    
- Specialist diagnostic procedures
    

Orders are managed through the appropriate enterprise services.

---

### Step 6

The trauma management plan is updated.

Potential actions include:

- Surgical intervention.
    
- Interventional radiology.
    
- ICU admission.
    
- Specialist consultation.
    
- Observation.
    
- Inpatient admission.
    
- Transfer to another trauma center.
    

---

### Step 7

All examination findings, investigations, diagnoses, and treatment decisions are documented within the trauma record.

The patient then transitions to definitive treatment or ongoing emergency management.

Workflow completed.

---

# 9. Decision Points

- Is the patient still physiologically stable?
    
- Were any additional injuries identified?
    
- Are further investigations required?
    
- Is emergency surgery indicated?
    
- Is specialist consultation required?
    
- Does the patient require ICU admission?
    
- Can injuries be managed conservatively?
    
- Is transfer to a higher-level trauma center required?
    

---

# 10. Business Rules

- The Secondary Survey shall only begin after completion of the Primary Survey and stabilization of immediate life-threatening conditions, unless organizational protocols specify otherwise.
    
- The examination shall follow a standardized, systematic head-to-toe approach to reduce the risk of missed injuries.
    
- Any deterioration during the Secondary Survey shall immediately trigger a return to the Primary Survey and reassessment using the ABCDE approach.
    
- Diagnostic investigations shall complement, not replace, the clinical examination.
    
- All injuries, examination findings, reassessments, and treatment decisions shall be documented with appropriate timestamps.
    
- Significant findings shall update the trauma management plan and be communicated promptly to the multidisciplinary team.
    
- All Secondary Survey activities shall be fully auditable.
    

---

# 11. Exception Scenarios

- Patient deteriorates during the examination and requires immediate return to Primary Survey.
    
- Emergency surgery interrupts completion of the Secondary Survey.
    
- Patient unable to provide history due to altered mental status.
    
- Pediatric trauma requiring age-specific assessment.
    
- Spinal precautions limiting parts of the examination.
    
- Mass casualty incident requiring abbreviated assessments.
    
- Diagnostic imaging unavailable.
    
- System downtime requiring paper documentation.
    

---

# 12. Outputs

Successful completion generates:

- Secondary Survey Record
    
- Comprehensive Trauma Examination
    
- Injury Assessment Record
    
- Updated Working Diagnoses
    
- Trauma Management Plan
    
- Trauma Audit Log
    

---

# 13. Systems Involved

- Trauma Management Service
    
- Emergency Clinical Management Service
    
- Clinical Documentation Service
    
- Order Management Service
    
- Radiology Information System (RIS)
    
- Laboratory Information System (LIS)
    
- Clinical Decision Support (CDS)
    
- EMR/EHR
    
- Audit Service
    

---

# 14. Documents Generated

- Secondary Survey Record
    
- Comprehensive Physical Examination
    
- Injury Documentation
    
- Trauma Progress Note
    
- Updated Management Plan
    
- Trauma Audit Log
    

---

# 15. Notifications

### Trauma Team

- Secondary Survey Completed
    
- New Injury Identified
    
- Updated Trauma Plan
    

### Radiology

- Additional Imaging Requests
    

### Laboratory

- Additional Diagnostic Orders
    

### Operating Theatre

- Surgical Intervention Required
    

### ICU / Bed Management

- Critical Care Admission Required
    

### Specialist Teams

- Orthopedic Consultation
    
- Neurosurgical Consultation
    
- Plastic Surgery Consultation
    
- General Surgery Consultation
    

---

# 16. KPIs

- Time from Primary Survey Completion to Secondary Survey
    
- Secondary Survey Completion Rate
    
- Missed Injury Rate
    
- Time to Definitive Diagnosis
    
- Time to Advanced Imaging
    
- Time to Surgical Decision
    
- Trauma Documentation Completeness
    
- Compliance with ATLS Secondary Survey Protocol
    
- Time to Definitive Treatment
    
- Trauma Registry Data Completeness
    

---

# 17. Pain Points (Current State)

- Interruptions for urgent procedures or imaging can fragment the examination and documentation process.
    
- Failure to perform a structured head-to-toe assessment increases the risk of missed injuries.
    
- Clinical findings may be scattered across multiple documentation systems, reducing situational awareness.
    
- Delays in imaging or specialist availability can postpone definitive diagnosis.
    
- Reassessment after patient deterioration is not always clearly documented.
    
- Manual injury mapping is time-consuming and may lack precision.
    
- Coordinating updates to the trauma management plan across multiple specialties can be challenging.
    

---

# 18. UX Opportunities

- Interactive digital body map allowing clinicians to document injury locations, severity, and associated findings visually.
    
- Structured Secondary Survey template following the standard ATLS head-to-toe sequence.
    
- Integrated **AMPLE** history checklist with prompts for missing information.
    
- Side-by-side comparison of Primary Survey findings, current examination, imaging results, and laboratory data.
    
- Automatic reminders for incomplete examination regions before survey completion.
    
- Shared multidisciplinary trauma workspace enabling simultaneous review and documentation by different specialists.
    
- Visual timeline linking examination findings with imaging, procedures, and interventions.
    
- One-click transition from identified injuries to imaging orders, specialist consultations, or operative planning.
    

---

# 19. Future Automation Opportunities

- AI-assisted review of examination findings, imaging, and laboratory data to highlight potential occult injuries for clinician consideration without replacing clinical judgment.
    
- Computer vision-assisted injury mapping using annotated medical images or bedside photography where organizational policy permits.
    
- Ambient AI documentation that generates structured Secondary Survey notes from clinician narration and examination activities.
    
- Intelligent correlation of mechanism of injury with likely injury patterns to prompt targeted examination of commonly missed injuries.
    
- Predictive analytics identifying patients at increased risk of delayed or missed traumatic injuries based on injury mechanism, physiology, and examination findings.
    
- Automated synchronization of injury documentation with trauma registries and quality reporting systems.
    
- Enterprise dashboards tracking protocol adherence, missed injury rates, imaging utilization, and time to definitive treatment.
    
- Integration with regional trauma networks to support coordinated transfer decisions and multidisciplinary trauma consultations.
    

---
