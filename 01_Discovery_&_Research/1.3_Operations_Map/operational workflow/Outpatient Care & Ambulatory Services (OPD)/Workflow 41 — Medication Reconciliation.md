# 1. Workflow Overview

## Purpose

The Medication Reconciliation workflow verifies, compares, and reconciles a patient's current medication regimen against medications documented in the electronic health record during an active clinical encounter. It identifies discrepancies, prevents medication errors, supports safe prescribing, and ensures an accurate longitudinal medication history across the continuum of care.

---

# 2. Business Objectives

- Maintain an accurate medication history.
    
- Prevent medication errors.
    
- Reduce duplicate therapy.
    
- Identify drug omissions.
    
- Detect medication discrepancies.
    
- Improve prescribing safety.
    
- Support Clinical Decision Support (CDS).
    
- Improve continuity of care.
    
- Ensure regulatory compliance.
    
- Enhance patient safety.
    

---

# 3. Workflow Trigger

The workflow begins whenever a patient's medication history must be verified during a clinical encounter.

Possible triggers include:

- Nurse assessment.
    
- Physician consultation.
    
- OPD follow-up visit.
    
- Hospital admission.
    
- Emergency visit.
    
- Hospital discharge.
    
- Referral consultation.
    
- Telemedicine consultation.
    
- Medication review request.
    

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
    
- Clinical Pharmacist
    
- Nurse Practitioner
    
- Physician Assistant
    

---

## Supporting Systems

- Medication Management Service
    
- EMR/EHR
    
- Pharmacy Information System
    
- Clinical Decision Support (CDS)
    
- e-Prescribing Service
    
- Medication Knowledge Base
    
- Notification Service
    

---

## Administrative Actors

- Pharmacy Administrator
    
- Clinical Administrator
    
- Medical Records Department
    

---

# 5. Preconditions

- Active clinical encounter exists.
    
- Patient identity has been verified.
    
- Medication history is available or can be obtained.
    
- Medication reconciliation template is configured.
    
- Authorized clinician is available.
    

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

## Medication Information

- Current Prescription Medications
    
- Over-the-Counter (OTC) Medications
    
- Herbal Medicines
    
- Dietary Supplements
    
- Vitamins
    
- Traditional Medicines
    
- Recently Discontinued Medications
    
- Medication Allergies (reference)
    
- Previous Medication History
    

---

## Medication Details

- Drug Name
    
- Strength
    
- Dosage
    
- Route
    
- Frequency
    
- Duration
    
- Start Date
    
- Stop Date
    
- Prescribing Physician
    
- Patient Adherence
    
- Source of Information
    

---

# 7. High-Level Workflow

Retrieve medication history

↓

Interview patient/caregiver

↓

Review current medications

↓

Compare with medical record

↓

Identify discrepancies

↓

Resolve discrepancies

↓

Update medication list

↓

Trigger safety checks

↓

Finalize reconciliation

↓

Workflow completed

---

# 8. Detailed Process Steps

### Step 1

The clinician retrieves the patient's existing medication history from the Medication Management Service and EMR.

Sources may include:

- Previous prescriptions
    
- Pharmacy dispensing records
    
- Previous encounters
    
- Shared health records
    
- Patient portal submissions
    

---

### Step 2

The patient or caregiver is interviewed to identify all medications currently being taken.

The review includes:

- Prescription medications
    
- OTC medicines
    
- Herbal products
    
- Vitamins
    
- Supplements
    
- Traditional medicines
    
- Recently discontinued drugs
    

---

### Step 3

Each reported medication is compared against the existing medication record.

The comparison verifies:

- Drug name
    
- Dose
    
- Frequency
    
- Route
    
- Duration
    
- Prescriber
    
- Current usage status
    

---

### Step 4

Medication discrepancies are identified.

Examples include:

- Missing medications
    
- Duplicate medications
    
- Incorrect dosage
    
- Incorrect frequency
    
- Expired medications
    
- Patient stopped medication
    
- Medication added by another provider
    
- Non-adherence
    

---

### Step 5

The clinician reviews each discrepancy and determines the appropriate action.

Possible actions include:

- Continue medication
    
- Discontinue medication
    
- Modify dosage
    
- Correct medication details
    
- Mark medication as completed
    
- Escalate for pharmacist review
    

---

### Step 6

The Clinical Decision Support system evaluates the reconciled medication list.

Safety checks include:

- Drug-drug interactions
    
- Drug-allergy interactions
    
- Duplicate therapy
    
- Contraindications
    
- Dose appropriateness
    
- Age-specific warnings
    
- Pregnancy warnings
    
- Renal or hepatic dosing alerts
    

---

### Step 7

The reconciled medication list is reviewed, electronically signed, and stored as the current active medication profile.

The updated medication profile becomes immediately available for prescribing and other clinical workflows.

Workflow completed.

---

# 9. Decision Points

- Patient identity verified?
    
- Medication history available?
    
- Patient able to provide medication information?
    
- Discrepancies identified?
    
- Pharmacist review required?
    
- Drug interaction detected?
    
- Medication allergy detected?
    
- Reconciliation completed?
    
- Medication profile updated?
    

---

# 10. Business Rules

- Medication reconciliation must be completed before new medications are prescribed whenever organizational policy or clinical context requires.
    
- Every active medication must include standardized details such as drug name, strength, dosage, route, frequency, and status.
    
- Medication reconciliation shall include prescription medications, OTC products, herbal medicines, supplements, and traditional medicines whenever applicable.
    
- All identified discrepancies must be reviewed and resolved by an authorized clinician before reconciliation is finalized.
    
- Clinical Decision Support safety checks must be performed using the reconciled medication profile before prescribing or medication administration.
    
- Historical medication records shall be preserved with complete version history and audit trails.
    
- The reconciled medication profile becomes the organization's current source of truth for active medications until updated by a subsequent reconciliation.
    

---

# 11. Exception Scenarios

- Patient unable to recall medications.
    
- Caregiver unavailable.
    
- Medication history unavailable.
    
- Conflicting medication information.
    
- Duplicate medication detected.
    
- Serious drug interaction identified.
    
- Allergy conflict detected.
    
- Pharmacy system unavailable.
    
- Network interruption.
    
- Manual medication verification required.
    

---

# 12. Outputs

Successful completion generates:

- Reconciled Medication List
    
- Medication Reconciliation Record
    
- Medication Discrepancy Report
    
- Clinical Safety Alerts (if applicable)
    
- Medication Audit Log
    

---

# 13. Systems Involved

- Medication Management Service
    
- EMR/EHR
    
- Pharmacy Information System
    
- Clinical Decision Support (CDS)
    
- e-Prescribing Service
    
- Medication Knowledge Base
    
- Notification Service
    
- Audit Service
    

---

# 14. Documents Generated

- Medication Reconciliation Record
    
- Updated Active Medication List
    
- Medication Discrepancy Report
    
- Medication Audit Log
    

---

# 15. Notifications

### Physician

- Medication Reconciliation Completed
    
- Drug Interaction Alert
    
- Medication Discrepancy Notification
    
- Updated Medication Profile
    

### Nursing Staff

- Medication List Updated
    
- Reconciliation Completed
    

### Pharmacy

- Medication Profile Updated
    
- Pharmacist Review Required
    
- Drug Safety Alert
    

### Clinical Team

- High-Risk Medication Alert
    
- Duplicate Therapy Warning
    
- Contraindication Notification
    

---

# 16. KPIs

- Medication Reconciliation Completion Rate
    
- Medication Discrepancy Detection Rate
    
- Medication Error Prevention Rate
    
- Drug Interaction Detection Rate
    
- Duplicate Therapy Detection Rate
    
- Average Reconciliation Time
    
- Pharmacist Intervention Rate
    
- Medication Profile Accuracy
    
- CDS Alert Response Time
    
- Medication-Related Patient Safety Event Rate
    

---

# 17. Pain Points (Current State)

- Patients frequently forget to mention medications prescribed by other providers or purchased over the counter.
    
- Medication histories become outdated when records from multiple healthcare organizations are not synchronized.
    
- Duplicate therapies and conflicting prescriptions may go unnoticed without structured reconciliation.
    
- Manual comparison of medication lists is time-consuming and prone to human error.
    
- Clinicians may not distinguish between medications the patient was prescribed and those they are actively taking.
    
- Inconsistent medication naming conventions complicate reconciliation and interoperability.
    
- Lack of pharmacist involvement in complex cases increases medication-related risks.
    

---

# 18. UX Opportunities

- Side-by-side comparison of the existing medication list and patient-reported medications with clear visual highlighting of discrepancies.
    
- One-click actions to **Continue**, **Modify**, **Discontinue**, or **Add** medications while preserving audit history.
    
- Automatic grouping of medications by therapeutic class, chronic condition, or prescribing provider.
    
- Integrated medication timeline showing when medications were started, modified, or discontinued.
    
- Visual indicators for high-risk medications, duplicate therapies, expired prescriptions, and adherence concerns.
    
- Barcode or QR-code scanning of medication packaging to reduce manual entry.
    
- Mobile-friendly reconciliation workflow supporting bedside, outpatient, and telemedicine encounters.
    
- Pharmacist collaboration tools allowing shared review and electronic recommendations before finalizing reconciliation.
    

---

# 19. Future Automation Opportunities

- AI-assisted extraction of medication information from historical records, discharge summaries, referral letters, and scanned prescriptions.
    
- Integration with national e-prescription networks and pharmacy dispensing systems to automatically retrieve recent medication histories.
    
- Intelligent matching of patient-reported medications to standardized drug dictionaries despite spelling variations or brand names.
    
- AI-powered adherence analysis using refill history, wearable devices, and patient-reported outcomes.
    
- Predictive Clinical Decision Support identifying patients at high risk for adverse drug events based on medication combinations and clinical conditions.
    
- Automatic reconciliation suggestions during hospital admission, transfer, and discharge transitions.
    
- Patient portal integration enabling patients to review and update medication lists before appointments, subject to clinician verification.
    
- Enterprise analytics monitoring medication discrepancies, reconciliation compliance, and medication safety performance across the healthcare network.
    

---

# Enterprise Design Note

**Medication Reconciliation should be implemented as a dedicated capability within a centralized Medication Management Service rather than within Nurse Assessment, Physician Consultation, or Pharmacy workflows.** Medication reconciliation is a longitudinal patient safety process that ensures the accuracy of the patient's active medication profile before clinical decisions are made.

The Medication Management Service should be responsible for:

- Maintaining the organization's authoritative longitudinal medication profile across all care settings.
    
- Comparing patient-reported medications with historical prescriptions, pharmacy records, and previous encounters to identify discrepancies.
    
- Managing structured medication records, including active, discontinued, completed, and historical therapies.
    
- Integrating with Clinical Decision Support, Allergy Management, Pharmacy Information Systems, and e-Prescribing services to perform comprehensive medication safety checks.
    
- Synchronizing reconciled medication profiles with the EMR/EHR and making updates immediately available for prescribing, dispensing, administration, and care transitions.
    
- Maintaining complete audit trails, version history, electronic signatures, and standardized medication terminology to support regulatory compliance and interoperability.
    

By implementing Medication Reconciliation as a dedicated enterprise capability within the Medication Management Service, the healthcare ERP establishes a trusted longitudinal medication record, reduces preventable medication errors, improves prescribing safety, strengthens continuity of care, and enables intelligent clinical decision support across outpatient, inpatient, emergency, pharmacy, and home healthcare environments.