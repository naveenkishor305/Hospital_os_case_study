# 1. Workflow Overview

## Purpose

The Diagnosis Recording workflow captures, validates, classifies, and maintains a patient's clinical diagnoses during an active healthcare encounter. It enables clinicians to record provisional, differential, confirmed, chronic, and resolved diagnoses using standardized clinical terminology, supporting patient care, clinical decision support, coding, billing, reporting, and longitudinal health record management.

---

# 2. Business Objectives

- Record accurate clinical diagnoses.
    
- Standardize diagnosis documentation.
    
- Support evidence-based treatment planning.
    
- Enable clinical decision support.
    
- Improve coding accuracy.
    
- Support insurance and reimbursement.
    
- Maintain longitudinal problem lists.
    
- Enable population health analytics.
    
- Support regulatory reporting.
    
- Improve continuity of care.
    

---

# 3. Workflow Trigger

The workflow begins when the clinician determines one or more diagnoses during a clinical encounter.

Possible triggers include:

- Physician consultation.
    
- Specialist consultation.
    
- Follow-up visit.
    
- Emergency consultation.
    
- Telemedicine consultation.
    
- Hospital admission.
    
- Inpatient rounds.
    
- Post-investigation review.
    

---

# 4. Actors

## Primary Actors

- Physician
    
- Specialist Physician
    
- Resident Doctor
    
- Nurse Practitioner
    
- Physician Assistant
    

---

## Supporting Clinical Actors

- Clinical Documentation Specialist
    
- Medical Coder (post-clinical review)
    

---

## Supporting Systems

- Diagnosis Management Service
    
- EMR/EHR
    
- Clinical Decision Support (CDS)
    
- Medical Terminology Service
    
- Coding Support Service
    
- Population Health Platform
    
- Notification Service
    

---

## Administrative Actors

- Health Information Management (HIM)
    
- Medical Records Department
    
- Coding Department
    
- Quality Management Team
    

---

# 5. Preconditions

- Active clinical encounter exists.
    
- Clinical evaluation has been completed.
    
- Relevant clinical findings are available.
    
- Authorized clinician is available.
    
- Diagnosis terminology service is operational.
    

---

# 6. Inputs

## Patient Information

- UHID / MRN
    
- Patient Name
    
- Age
    
- Gender
    
- Date of Birth
    

---

## Encounter Information

- Encounter ID
    
- Visit Type
    
- Department
    
- Specialty
    
- Consulting Physician
    

---

## Clinical Information

- Chief Complaint
    
- History of Present Illness
    
- Physical Examination Findings
    
- Vital Signs
    
- Nursing Assessment
    
- Laboratory Results
    
- Imaging Results
    
- Clinical Notes
    
- Previous Diagnoses
    
- Family History
    
- Medication History
    
- Allergy Profile
    

---

## Diagnosis Information

- Diagnosis Description
    
- Diagnosis Type
    
- Clinical Status
    
- Onset Date
    
- Severity
    
- Supporting Evidence
    
- Confidence Level (if configured)
    

---

# 7. High-Level Workflow

Review clinical findings

↓

Determine diagnosis

↓

Classify diagnosis

↓

Map to standardized terminology

↓

Validate diagnosis

↓

Update problem list

↓

Trigger downstream clinical processes

↓

Store diagnosis

↓

Workflow completed

---

# 8. Detailed Process Steps

### Step 1

The clinician reviews all available clinical findings, including history, examination, investigations, and previous medical records.

---

### Step 2

The clinician determines one or more diagnoses.

Diagnosis categories may include:

- Provisional Diagnosis
    
- Differential Diagnosis
    
- Confirmed Diagnosis
    
- Working Diagnosis
    
- Chronic Condition
    
- Acute Condition
    
- Resolved Condition
    
- Secondary Diagnosis
    
- Comorbidity
    

---

### Step 3

The diagnosis is documented using structured terminology.

The Diagnosis Management Service maps diagnoses to recognized standards such as:

- ICD-10 / ICD-11
    
- SNOMED CT
    
- Local diagnosis catalogues
    

The clinician may also provide narrative clinical descriptions where necessary.

---

### Step 4

The diagnosis is classified.

Classification may include:

- Primary Diagnosis
    
- Secondary Diagnosis
    
- Chronic Disease
    
- Acute Disease
    
- Encounter Diagnosis
    
- Principal Diagnosis (where applicable)
    
- Problem List Entry
    

---

### Step 5

The Diagnosis Management Service validates the diagnosis.

Validation includes:

- Terminology verification
    
- Duplicate diagnosis detection
    
- Incompatible diagnosis identification
    
- Mandatory coding requirements
    
- Clinical consistency checks
    

---

### Step 6

The patient's longitudinal problem list is updated.

Actions may include:

- Add new diagnosis
    
- Update existing diagnosis
    
- Mark diagnosis as resolved
    
- Change diagnosis status
    
- Link diagnosis to previous encounters
    

---

### Step 7

Downstream workflows are notified.

Examples include:

- Prescription Management
    
- Order Management
    
- Care Plan Management
    
- Billing
    
- Insurance Claims
    
- Clinical Decision Support
    
- Disease Registries
    
- Quality Reporting
    

---

### Step 8

The diagnosis record is electronically signed, versioned, and stored as part of the patient's permanent longitudinal health record.

Workflow completed.

---

# 9. Decision Points

- Clinical evaluation completed?
    
- Diagnosis established?
    
- Multiple diagnoses identified?
    
- Differential diagnosis required?
    
- Standard terminology available?
    
- Duplicate diagnosis detected?
    
- Existing diagnosis updated?
    
- Coding validation successful?
    
- Problem list updated?
    

---

# 10. Business Rules

- Every diagnosis must be associated with an active clinical encounter and documented by an authorized clinician.
    
- Diagnoses must be classified according to organizational policy (for example, primary, secondary, chronic, acute, provisional, or confirmed).
    
- Standardized clinical terminology (such as ICD-10/11 and SNOMED CT) should be used whenever applicable while allowing clinically necessary narrative descriptions.
    
- Historical diagnoses must not be overwritten; changes in diagnosis status shall be managed through version-controlled updates.
    
- Diagnoses added to the longitudinal problem list must remain traceable across encounters until resolved or inactivated.
    
- Diagnosis changes must maintain complete audit history, including author, timestamp, and reason for modification.
    
- Structured diagnosis data must be available to downstream services including Clinical Decision Support, Order Management, Medication Management, Billing, and Quality Reporting.
    

---

# 11. Exception Scenarios

- Diagnosis cannot yet be determined.
    
- Multiple competing differential diagnoses exist.
    
- Required investigations pending.
    
- Diagnosis terminology unavailable.
    
- Duplicate diagnosis detected.
    
- Coding validation failure.
    
- Clinician revises diagnosis after additional evidence.
    
- System outage requiring manual documentation.
    
- Network interruption.
    
- Diagnosis entered in error requiring correction.
    

---

# 12. Outputs

Successful completion generates:

- Diagnosis Record
    
- Structured Diagnosis Code
    
- Updated Longitudinal Problem List
    
- Diagnosis Classification
    
- Diagnosis Audit Log
    

---

# 13. Systems Involved

- Diagnosis Management Service
    
- EMR/EHR
    
- Clinical Decision Support (CDS)
    
- Medical Terminology Service
    
- Coding Support Service
    
- Population Health Platform
    
- Billing System
    
- Insurance Management Service
    
- Audit Service
    

---

# 14. Documents Generated

- Diagnosis Record
    
- Updated Problem List
    
- Diagnosis Classification Record
    
- Diagnosis Audit Log
    

---

# 15. Notifications

### Physician

- Diagnosis Successfully Recorded
    
- Diagnosis Updated
    
- Coding Validation Warning (if applicable)
    

### Clinical Team

- Updated Problem List Available
    
- New Chronic Condition Notification
    
- Clinical Decision Support Triggered
    

### Coding Team

- Diagnosis Ready for Coding Review
    
- Coding Clarification Required (if applicable)
    

### Billing & Insurance

- Diagnosis Available for Claims Processing
    

---

# 16. KPIs

- Diagnosis Documentation Completion Rate
    
- Structured Coding Utilization Rate
    
- Coding Accuracy Rate
    
- Problem List Accuracy
    
- Duplicate Diagnosis Rate
    
- Average Time to Record Diagnosis
    
- Diagnosis Revision Rate
    
- Chronic Disease Registry Completeness
    
- Clinical Documentation–Coding Alignment Rate
    
- Diagnosis Availability for Downstream Systems
    

---

# 17. Pain Points (Current State)

- Diagnoses are often documented only as free text, making analytics and interoperability difficult.
    
- Problem lists become outdated because resolved or inactive conditions are not maintained properly.
    
- Inconsistent coding practices reduce billing accuracy and quality reporting.
    
- Duplicate diagnoses accumulate across multiple encounters.
    
- Clinicians spend additional time searching for the correct diagnosis codes.
    
- Changes to diagnoses may overwrite previous clinical history if version control is inadequate.
    
- Delayed diagnosis coding impacts reimbursement and regulatory reporting.
    

---

# 18. UX Opportunities

- Intelligent diagnosis search supporting both natural language and standardized terminology.
    
- Side-by-side display of current encounter diagnoses and the patient's longitudinal problem list.
    
- One-click actions to classify diagnoses as primary, secondary, chronic, acute, provisional, or resolved.
    
- AI-assisted code suggestions based on clinical documentation while keeping the clinician in control.
    
- Visual indicators distinguishing active, resolved, suspected, and chronic conditions.
    
- Inline alerts for duplicate or conflicting diagnoses.
    
- Timeline view showing diagnosis progression and status changes across encounters.
    
- Specialty-specific diagnosis templates and favorites for faster documentation.
    

---

# 19. Future Automation Opportunities

- AI-assisted extraction of diagnoses from clinical documentation, laboratory findings, imaging reports, and consultation notes.
    
- Automated mapping to ICD-11, SNOMED CT, and other standardized terminologies with clinician validation.
    
- Predictive Clinical Decision Support suggesting likely diagnoses based on symptoms, examination findings, investigations, and historical records.
    
- Intelligent maintenance of the longitudinal problem list by identifying inactive or resolved conditions.
    
- Automatic enrollment of eligible patients into disease registries and care management programs based on confirmed diagnoses.
    
- Real-time quality reporting and regulatory surveillance driven by structured diagnosis data.
    
- Population health analytics identifying disease trends, high-risk cohorts, and chronic disease burden across the healthcare network.
    
- AI-powered coding assistance to improve documentation quality and reimbursement accuracy.
    

---

# Enterprise Design Note

**Diagnosis Recording should be implemented as a dedicated capability within a centralized Diagnosis Management Service rather than being embedded within Physician Consultation or Clinical Documentation.** While consultation establishes the clinician's assessment and SOAP documentation records the clinical narrative, diagnosis management is responsible for maintaining structured, codified, and longitudinal clinical problems that drive downstream clinical and operational processes.

The Diagnosis Management Service should be responsible for:

- Managing the complete lifecycle of diagnoses, including provisional, differential, confirmed, chronic, acute, resolved, and historical conditions.
    
- Maintaining the enterprise longitudinal problem list as the authoritative source of patient diagnoses across all encounters.
    
- Integrating with Medical Terminology Services to map diagnoses to standards such as ICD-10/11 and SNOMED CT while preserving clinically relevant narrative descriptions.
    
- Coordinating with Clinical Decision Support, Medication Management, Order Management, Care Plan Management, Billing, Insurance, and Population Health platforms to enable diagnosis-driven workflows.
    
- Supporting diagnosis validation, version control, audit trails, electronic signatures, and regulatory compliance without overwriting historical clinical information.
    
- Providing structured diagnosis data for coding, reimbursement, disease registries, quality reporting, analytics, research, and public health reporting.
    

By implementing Diagnosis Recording as a dedicated enterprise capability within the Diagnosis Management Service, the healthcare ERP establishes a trusted, interoperable, and reusable source of diagnostic information that strengthens clinical decision-making, improves patient safety, enhances coding and reimbursement accuracy, supports longitudinal care management, and enables advanced analytics across the healthcare enterprise.