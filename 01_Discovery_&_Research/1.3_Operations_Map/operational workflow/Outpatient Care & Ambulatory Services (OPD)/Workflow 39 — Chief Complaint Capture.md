# 1. Workflow Overview

## Purpose

The Chief Complaint Capture workflow records the patient's primary reason for seeking medical care during an outpatient encounter. It captures the patient's symptoms, concerns, or health issues in a structured and standardized format while preserving the patient's own words when appropriate. The recorded chief complaint becomes the foundation for clinical assessment, physician consultation, diagnostic reasoning, treatment planning, and longitudinal clinical documentation.

---

# 2. Business Objectives

- Capture the patient's primary reason for the visit.
    
- Standardize symptom documentation.
    
- Support accurate clinical assessment.
    
- Improve physician efficiency.
    
- Enable Clinical Decision Support (CDS).
    
- Facilitate diagnosis and treatment planning.
    
- Improve clinical coding quality.
    
- Support longitudinal patient records.
    
- Reduce documentation variability.
    
- Enhance clinical analytics and reporting.
    

---

# 3. Workflow Trigger

The workflow begins when the patient enters the clinical assessment stage of an outpatient encounter.

Possible triggers include:

- Nurse assessment.
    
- Physician consultation.
    
- Walk-in consultation.
    
- Follow-up visit.
    
- Telemedicine consultation.
    
- Referral consultation.
    
- Emergency follow-up.
    
- Manual clinical documentation.
    

---

# 4. Actors

## Primary Actors

- Patient
    
- Authorized Caregiver
    

---

## Clinical Actors

- Staff Nurse
    
- Registered Nurse
    
- Physician
    
- Nurse Practitioner
    
- Physician Assistant
    

---

## Supporting Systems

- Clinical Documentation Service
    
- EMR/EHR
    
- Clinical Decision Support (CDS)
    
- Medical Terminology Service
    
- Coding Support Service
    
- Speech Recognition Service
    
- Notification Service
    

---

## Administrative Actors

- Clinical Administrator
    
- Medical Records Department
    

---

# 5. Preconditions

- Active clinical encounter exists.
    
- Patient identity has been verified.
    
- Clinical documentation session is active.
    
- Authorized clinician is available.
    
- Chief complaint template is configured.
    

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

- Patient-reported symptoms
    
- Duration of symptoms
    
- Onset
    
- Severity
    
- Associated symptoms
    
- Previous episodes
    
- Referral information
    
- Follow-up reason (if applicable)
    

---

## Documentation Information

- Assessment Time
    
- Documenting Clinician
    
- Documentation Method
    
- Language
    
- Source of Information
    

---

# 7. High-Level Workflow

Patient interview begins

↓

Verify encounter

↓

Capture chief complaint

↓

Structure clinical information

↓

Standardize terminology

↓

Validate documentation

↓

Store chief complaint

↓

Share with physician

↓

Workflow completed

---

# 8. Detailed Process Steps

### Step 1

The clinician begins the patient interview and confirms the active outpatient encounter.

---

### Step 2

The patient's primary concern is obtained using open-ended clinical questioning.

Examples include:

- "What brings you to the hospital today?"
    
- "What is your main concern?"
    
- "What symptoms are you experiencing?"
    

Whenever appropriate, the patient's own words are preserved as part of the clinical record.

---

### Step 3

The clinician records the chief complaint.

Information may include:

- Primary symptom
    
- Duration
    
- Onset
    
- Severity
    
- Location
    
- Frequency
    
- Progression
    
- Triggering factors
    
- Relieving factors
    

---

### Step 4

The Clinical Documentation Service structures the information using standardized medical terminology.

Where supported, the system maps symptoms to recognized vocabularies such as:

- SNOMED CT
    
- ICD symptom classifications
    
- Local clinical terminology
    

Free-text documentation is retained alongside structured clinical concepts.

---

### Step 5

Clinical Decision Support evaluates the documented complaint to identify possible high-risk presentations.

Examples include:

- Chest pain
    
- Stroke symptoms
    
- Severe abdominal pain
    
- Shortness of breath
    
- Altered mental status
    
- Suicidal ideation
    

If necessary, immediate alerts or escalation recommendations are generated.

---

### Step 6

The clinician reviews and confirms the documented chief complaint.

Electronic signature and timestamp are recorded according to organizational policies.

---

### Step 7

The chief complaint is stored as part of the encounter record and becomes immediately available for physician consultation, diagnosis, order entry, coding, and clinical analytics.

Workflow completed.

---

# 9. Decision Points

- Active encounter verified?
    
- Patient able to communicate?
    
- Caregiver providing information?
    
- Chief complaint documented?
    
- Structured terminology identified?
    
- High-risk symptom detected?
    
- Clinical escalation required?
    
- Documentation completed successfully?
    

---

# 10. Business Rules

- Every outpatient encounter must include at least one documented chief complaint unless the visit type is explicitly exempt.
    
- The patient's own words should be preserved whenever clinically appropriate, in addition to structured clinical terminology.
    
- Chief complaints must be linked to the active encounter and associated with the documenting clinician.
    
- Structured terminology mapping should supplement, not replace, the original clinical narrative.
    
- High-risk symptoms identified during documentation must trigger configurable Clinical Decision Support alerts.
    
- Changes to the chief complaint after physician review must be version controlled and fully auditable.
    
- The chief complaint becomes part of the permanent longitudinal clinical record.
    

---

# 11. Exception Scenarios

- Patient unable to communicate.
    
- Caregiver unavailable.
    
- Language barrier requiring interpreter.
    
- Patient refuses to provide information.
    
- Incomplete symptom description.
    
- High-risk symptoms requiring immediate escalation.
    
- Clinical documentation system unavailable.
    
- Terminology mapping failure.
    
- Network interruption.
    
- Manual documentation required.
    

---

# 12. Outputs

Successful completion generates:

- Chief Complaint Record
    
- Structured Symptom Record
    
- Clinical Narrative
    
- Terminology Mapping
    
- Clinical Alert (if applicable)
    
- Documentation Audit Log
    

---

# 13. Systems Involved

- Clinical Documentation Service
    
- EMR/EHR
    
- Clinical Decision Support (CDS)
    
- Medical Terminology Service
    
- Coding Support Service
    
- Speech Recognition Service
    
- Notification Service
    
- Audit Service
    

---

# 14. Documents Generated

- Chief Complaint Record
    
- Clinical Documentation Entry
    
- Structured Symptom Record
    
- Documentation Audit Log
    

---

# 15. Notifications

### Physician

- Chief Complaint Available
    
- High-Risk Symptom Alert (if applicable)
    
- Clinical Documentation Updated
    

### Nursing Staff

- Chief Complaint Successfully Recorded
    
- Escalation Notification (if applicable)
    

### Clinical Team

- CDS Alert for High-Risk Presentation
    
- Documentation Status Update
    

---

# 16. KPIs

- Chief Complaint Documentation Completion Rate
    
- Average Documentation Time
    
- Structured Terminology Mapping Rate
    
- High-Risk Symptom Detection Rate
    
- Documentation Accuracy Rate
    
- Physician Review Time
    
- Clinical Documentation Completeness
    
- CDS Alert Response Time
    
- Documentation Error Rate
    
- Patient Encounter Readiness Time
    

---

# 17. Pain Points (Current State)

- Chief complaints are often entered as unstructured free text, making searching and analytics difficult.
    
- Different clinicians may document the same symptom using inconsistent terminology.
    
- Important contextual details, such as symptom duration or severity, may be omitted.
    
- High-risk presentations can be missed without automated clinical decision support.
    
- Duplicate questioning occurs when information is not shared effectively between nurses and physicians.
    
- Language barriers and poor documentation quality reduce clinical efficiency.
    
- Manual coding from free-text complaints increases administrative effort.
    

---

# 18. UX Opportunities

- Guided interview templates that prompt clinicians for key symptom attributes such as onset, duration, location, severity, and associated symptoms.
    
- Structured symptom entry with autocomplete powered by standardized medical terminology while preserving the patient's own words.
    
- Specialty-specific complaint templates for cardiology, pediatrics, orthopedics, dermatology, and other clinical areas.
    
- Voice recognition with AI-assisted conversion of conversations into structured documentation.
    
- Real-time prompts highlighting missing clinical information or potential red-flag symptoms.
    
- Timeline view showing chief complaints from previous encounters to support continuity of care.
    
- Multilingual patient interview support with integrated medical interpretation tools.
    
- Quick-access shortcuts for common complaints and follow-up visit reasons.
    

---

# 19. Future Automation Opportunities

- AI-assisted clinical scribing that automatically extracts chief complaints from clinician-patient conversations.
    
- Natural language processing to identify symptoms, duration, severity, and associated findings from free-text narratives.
    
- Intelligent mapping to SNOMED CT, ICD, and other clinical terminology standards.
    
- Predictive Clinical Decision Support suggesting possible differential diagnoses and recommended assessment pathways based on the documented complaint.
    
- Patient-entered chief complaints through mobile applications or patient portals before arrival, with clinician review during the visit.
    
- Automated identification of missing symptom details and contextual prompts during documentation.
    
- Population health analytics identifying trends in presenting complaints across facilities and regions.
    
- AI-generated summaries that provide physicians with concise clinical overviews before consultation.
    
