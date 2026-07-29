
---

# 1. Workflow Overview

## Purpose

The Admission Physician Assessment workflow enables the admitting physician to perform a comprehensive medical evaluation of a newly admitted inpatient, establish the principal diagnosis and differential diagnoses, assess disease severity, define the treatment strategy, initiate medical orders, and formulate the initial medical management plan. It provides the clinical foundation for inpatient care while ensuring standardized documentation, multidisciplinary coordination, and evidence-based decision-making.

---

# 2. Business Objectives

- Establish an accurate medical diagnosis.
    
- Define the patient's initial treatment plan.
    
- Initiate evidence-based inpatient management.
    
- Identify acute and chronic medical conditions.
    
- Assess disease severity and clinical risks.
    
- Coordinate multidisciplinary care.
    
- Support safe clinical decision-making.
    
- Improve continuity of inpatient care.
    
- Ensure regulatory compliance.
    
- Maintain complete auditability.
    

---

# 3. Workflow Trigger

The workflow begins after:

- The patient has completed the Admission Nursing Assessment.
    
- The patient has been admitted to the inpatient ward.
    
- The inpatient encounter is active.
    

---

# 4. Actors

## Primary Actors

- Admitting Physician
    
- Hospitalist
    
- Attending Consultant
    

---

## Supporting Clinical Actors

- Resident Physician
    
- Ward Nurse
    
- Clinical Pharmacist
    
- Consulting Specialists
    
- Case Manager
    

---

## Supporting Systems

- Inpatient Care & Ward Management Service
    
- Physician Management Service
    
- Clinical Documentation Service
    
- Care Plan Management Service
    
- Medication Management Service
    
- Enterprise Order Management Service
    
- Clinical Decision Support Service
    
- EMR/EHR
    
- Audit Service
    

---

# 5. Preconditions

- Patient has been admitted to the ward.
    
- Admission Nursing Assessment has been completed or is available for review.
    
- Patient identity has been verified.
    
- Initial clinical information is available.
    

---

# 6. Inputs

## Patient Information

- UHID / MRN
    
- Demographics
    
- Emergency contacts
    

---

## Admission Information

- Admission diagnosis
    
- Admission source
    
- Admitting specialty
    
- Level of care
    

---

## Clinical Information

- Emergency department summary
    
- Referral documentation
    
- Nursing assessment
    
- Medication history
    
- Allergies
    
- Vital signs
    
- Laboratory results
    
- Imaging studies
    
- Previous medical records
    

---

## Assessment Information

- History of Present Illness
    
- Past Medical History
    
- Surgical History
    
- Family History
    
- Social History
    
- Medication History
    
- Review of Systems
    

---

# 7. High-Level Workflow

Review clinical information

↓

Perform physician assessment

↓

Establish diagnoses

↓

Assess disease severity

↓

Develop treatment strategy

↓

Initiate medical orders

↓

Create initial medical management plan

↓

Workflow completed

---

# 8. Detailed Process Steps

### Step 1

The physician reviews all available clinical information.

This includes:

- Admission documentation.
    
- Emergency or referral summary.
    
- Nursing assessment.
    
- Previous medical records.
    
- Laboratory and imaging results.
    
- Active medications.
    
- Allergies.
    
- Existing care plans.
    

---

### Step 2

A comprehensive physician assessment is performed.

Assessment includes:

- Chief complaint.
    
- History of Present Illness.
    
- Past Medical History.
    
- Surgical History.
    
- Family History.
    
- Social History.
    
- Medication review.
    
- Allergy review.
    
- Review of Systems.
    

---

### Step 3

A complete physical examination is conducted.

The examination typically includes:

- General appearance.
    
- Neurological examination.
    
- Cardiovascular examination.
    
- Respiratory examination.
    
- Gastrointestinal examination.
    
- Genitourinary examination.
    
- Musculoskeletal examination.
    
- Skin examination.
    
- Specialty-specific examinations as required.
    

---

### Step 4

The physician establishes the medical assessment.

Documentation includes:

- Principal diagnosis.
    
- Differential diagnoses.
    
- Comorbidities.
    
- Severity assessment.
    
- Clinical reasoning.
    
- Prognostic considerations.
    

---

### Step 5

The physician formulates the initial treatment strategy.

The management plan may include:

- Medication therapy.
    
- Intravenous fluids.
    
- Oxygen therapy.
    
- Diagnostic investigations.
    
- Bedside procedures.
    
- Specialist consultations.
    
- Monitoring requirements.
    
- Nutritional recommendations.
    
- Activity restrictions.
    

---

### Step 6

Required medical orders are initiated.

Examples include:

- Laboratory investigations.
    
- Radiology requests.
    
- Medication orders.
    
- Blood product requests.
    
- Procedures.
    
- Nursing instructions.
    
- Diet orders.
    
- Monitoring protocols.
    
- Isolation orders.
    

---

### Step 7

The physician creates the Initial Medical Management Plan.

The plan documents:

- Clinical objectives.
    
- Expected outcomes.
    
- Daily review strategy.
    
- Escalation criteria.
    
- Follow-up investigations.
    
- Multidisciplinary involvement.
    

The completed assessment becomes the baseline physician record for the inpatient episode.

Workflow completed.

---

# 9. Decision Points

- Is the admission diagnosis confirmed?
    
- Are additional investigations required?
    
- Is immediate treatment required?
    
- Does the patient require specialist consultation?
    
- Are critical care or higher-level monitoring requirements identified?
    
- Are isolation precautions indicated?
    
- Are multidisciplinary referrals required?
    
- Can the initial medical management plan be finalized?
    

---

# 10. Business Rules

- A comprehensive physician admission assessment shall be completed within the organization-defined timeframe after inpatient admission.
    
- The physician assessment shall incorporate available nursing assessments, referral documentation, previous medical records, and diagnostic findings where available.
    
- Principal diagnosis, differential diagnoses, comorbidities, and clinical reasoning shall be documented using structured clinical documentation standards.
    
- Initial medical orders shall be entered through the Enterprise Order Management and Medication Management services and linked to the inpatient encounter.
    
- Significant clinical findings requiring urgent intervention or escalation shall be communicated immediately to the responsible care team.
    
- The initial medical management plan shall be reviewed and updated throughout the inpatient stay as the patient's condition evolves.
    
- All physician assessments, orders, decisions, modifications, and approvals shall be fully auditable.
    

---

# 11. Exception Scenarios

- Patient is unable to provide history because of altered consciousness or severe illness.
    
- Previous medical records are unavailable at the time of assessment.
    
- Critical deterioration requires emergency intervention before the assessment is completed.
    
- Patient declines portions of the examination.
    
- Significant discrepancies exist between referral documentation and current findings.
    
- Unexpected diagnostic results alter the initial diagnosis shortly after assessment.
    
- Multiple specialties assume shared responsibility requiring collaborative assessment.
    
- System outage necessitates temporary paper-based physician documentation.
    

---

# 12. Outputs

Successful completion generates:

- Admission Physician Assessment
    
- Initial Medical Management Plan
    
- Admission Diagnoses
    
- Medical Orders
    
- Physician Progress Record
    
- Physician Assessment Audit Log
    

---

# 13. Systems Involved

- Inpatient Care & Ward Management Service
    
- Physician Management Service
    
- Clinical Documentation Service
    
- Care Plan Management Service
    
- Enterprise Order Management Service
    
- Medication Management Service
    
- Clinical Decision Support Service
    
- EMR/EHR
    
- Audit Service
    

---

# 14. Documents Generated

- Admission Physician Assessment
    
- History and Physical Examination (H&P)
    
- Initial Medical Management Plan
    
- Admission Orders
    
- Physician Assessment Audit Log
    

---

# 15. Notifications

### Nursing Team

- Physician Assessment Completed
    
- Initial Medical Orders Available
    

### Pharmacy

- Medication Orders Submitted
    

### Laboratory

- Laboratory Orders Received
    

### Radiology

- Imaging Orders Received
    

### Consulting Specialists

- Consultation Requests Generated
    

### Case Manager

- Complex Care Needs Identified
    

---

# 16. KPIs

- Admission Physician Assessment Completion Rate
    
- Time from Ward Admission to Physician Assessment
    
- History and Physical Completion Compliance
    
- Initial Order Entry Turnaround Time
    
- Diagnosis Documentation Completeness
    
- Medical Management Plan Completion Rate
    
- Specialist Consultation Request Turnaround Time
    
- Clinical Documentation Quality Score
    
- Physician Assessment Audit Compliance
    
- Time to Initial Treatment Initiation
    

---

# 17. Pain Points (Current State)

- Physicians frequently repeat clinical information already documented in emergency, outpatient, or referral records due to limited interoperability.
    
- Admission assessments may be delayed during periods of high patient volume, postponing treatment decisions and order entry.
    
- Clinical documentation often mixes assessment findings, diagnoses, and treatment plans in free text, reducing data quality and limiting decision support.
    
- Important comorbidities, allergies, or prior investigations may not be readily visible, increasing the risk of incomplete assessments.
    
- Diagnostic and medication orders are commonly entered across multiple systems, creating fragmented workflows and duplicate data entry.
    
- Coordination with specialists, pharmacists, and allied health professionals often depends on manual communication rather than integrated workflows.
    
- Subsequent physicians may have difficulty understanding the original clinical reasoning if assessment documentation lacks structured decision-making details.
    

---

# 18. UX Opportunities

- Unified physician admission workspace presenting referral summaries, nursing assessments, previous admissions, laboratory results, imaging, medications, allergies, and clinical alerts in a single interface.
    
- Structured History and Physical (H&P) templates tailored by specialty while supporting efficient narrative documentation where appropriate.
    
- Integrated clinical timeline displaying key events from emergency care, surgery, outpatient visits, and previous admissions to support clinical reasoning.
    
- Context-aware clinical decision support providing evidence-based recommendations, guideline reminders, duplicate investigation alerts, and medication safety warnings.
    
- Intelligent diagnosis builder supporting standardized terminology (e.g., SNOMED CT, ICD) with structured documentation of differential diagnoses and clinical reasoning.
    
- One-screen order entry allowing physicians to create laboratory, radiology, medication, diet, monitoring, consultation, and nursing orders without switching applications.
    
- Collaborative care planning workspace enabling physicians to assign multidisciplinary interventions and monitor completion status.
    
- Voice-assisted documentation and AI-supported note drafting with physician review before finalization.
    

---

# 19. Future Automation Opportunities

- AI-assisted summarization of emergency department, outpatient, referral, and historical medical records to present a concise clinical overview before physician assessment.
    
- Intelligent differential diagnosis support combining symptoms, examination findings, laboratory results, imaging, and prior history while preserving physician autonomy in decision-making.
    
- Automated generation of structured History and Physical documentation from dictated or conversational input with clinician verification.
    
- Predictive models estimating risks for clinical deterioration, ICU transfer, sepsis, prolonged length of stay, readmission, and adverse events to support early intervention.
    
- AI-assisted order recommendations based on diagnosis, organizational clinical pathways, patient-specific factors, and evidence-based guidelines.
    
- Enterprise analytics monitoring assessment timeliness, documentation quality, order utilization, adherence to clinical pathways, and patient outcomes.
    
- Automated multidisciplinary care coordination by creating tasks and referrals based on identified diagnoses, functional needs, and clinical risks.
    
- Standards-based interoperability using HL7 FHIR **Encounter**, **Condition**, **Observation**, **CarePlan**, **ServiceRequest**, **MedicationRequest**, **Procedure**, **Task**, **Composition**, and **Provenance** resources to support standardized physician assessment across enterprise healthcare ecosystems.
    

---
