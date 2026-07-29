
# 1. Workflow Overview

## Purpose

The **Nutrition Assessment Management** workflow governs the comprehensive assessment, documentation, monitoring, and management of patients' nutritional status across the healthcare enterprise. It enables dietitians, nutritionists, physicians, nurses, and multidisciplinary care teams to identify nutritional risks, assess dietary requirements, diagnose nutrition-related conditions, and develop individualized nutrition care plans that support clinical treatment and recovery.

The workflow supports standardized nutritional screening, detailed nutritional assessment, anthropometric evaluation, biochemical interpretation, dietary intake analysis, nutrition diagnosis, intervention planning, reassessment, and outcome monitoring for inpatient, outpatient, emergency, critical care, pediatric, obstetric, oncology, renal, and long-term care patients.

Nutrition Assessment Management serves as the clinical nutrition foundation for therapeutic diet planning, meal management, nutrition interventions, and rehabilitation services while integrating with Electronic Medical Records (EMR), Pharmacy, Laboratory, Nursing, Clinical Documentation, and Food Service systems.

Unlike **Therapeutic Diet Management**, which governs the implementation of prescribed diets, Nutrition Assessment Management focuses on **evaluating the patient's nutritional condition and determining individualized nutritional requirements and interventions**.

The workflow begins whenever a patient is identified as requiring nutritional evaluation or reassessment.

---

# 2. Business Objectives

- Identify patients at nutritional risk early.
- Standardize nutrition assessment practices.
- Support evidence-based nutrition care.
- Improve patient recovery and clinical outcomes.
- Prevent malnutrition and nutrition-related complications.
- Support individualized nutrition planning.
- Enhance multidisciplinary collaboration.
- Improve documentation quality.
- Ensure regulatory compliance.
- Maintain continuity of nutritional care.

---

# 3. Workflow Trigger

The workflow begins after:

- Patient admission.
- Physician nutrition referral.
- Nursing nutrition screening identifies risk.
- Dietitian consultation requested.
- Significant clinical condition changes.
- Surgical planning initiated.
- Chronic disease management initiated.
- ICU admission.
- Pediatric growth concern identified.
- Scheduled nutritional reassessment due.

Common assessment populations include:

- Medical Inpatients
- Surgical Patients
- ICU Patients
- Pediatric Patients
- Neonatal Patients
- Oncology Patients
- Renal Patients
- Diabetic Patients
- Bariatric Patients
- Geriatric Patients
- Obstetric Patients
- Outpatients

---

# 4. Actors

## Primary Actors

- Clinical Dietitian
- Nutritionist

## Supporting Actors

- Physician
- Nurse
- Clinical Pharmacist
- Speech Therapist
- Occupational Therapist
- Physiotherapist
- Care Coordinator
- Clinical Documentation Specialist

## External Actors

- Patient
- Family Members
- Caregivers
- Community Nutrition Services

---

## Supporting Systems

- Nutrition Assessment Management Service
- Electronic Medical Record (EMR)
- Laboratory Information System (LIS)
- Pharmacy Information System
- Nursing Documentation System
- Therapeutic Diet Management Service
- Clinical Decision Support System (CDSS)
- Notification Service
- Audit Service

---

# 5. Preconditions

- Patient registered.
- Clinical encounter established.
- Medical record available.
- Patient identification verified.
- Laboratory data accessible where applicable.
- Nutrition assessment templates configured.

---

# 6. Inputs

## Patient Information

- Patient Demographics
- Medical History
- Diagnosis
- Allergies
- Food Preferences
- Cultural Requirements

---

## Clinical Information

- Current Diagnosis
- Medications
- Vital Signs
- Comorbidities
- Clinical Progress

---

## Anthropometric Data

- Height
- Weight
- BMI
- Weight History
- Growth Charts (Pediatrics)
- Body Composition

---

## Laboratory Data

- Albumin
- Prealbumin
- Hemoglobin
- Electrolytes
- Blood Glucose
- Renal Function
- Liver Function
- Vitamin Levels

---

## Dietary Information

- Dietary Intake
- Appetite Assessment
- Feeding Method
- Swallowing Status
- Food Allergies
- Food Intolerances

---

# 7. High-Level Workflow

```
Receive nutrition assessment request
             ↓
Collect patient nutrition data
             ↓
Perform nutritional assessment
             ↓
Identify nutritional diagnosis
             ↓
Develop nutrition care plan
             ↓
Document assessment
             ↓
Schedule reassessment
             ↓
Monitor nutritional outcomes
```

---

# 8. Detailed Process Steps

## Step 1

A nutrition assessment request is initiated.

Triggers may include:

- Admission screening
- Physician referral
- Nursing referral
- High nutrition risk screening
- Chronic disease management
- Routine reassessment

The assessment case is created.

---

## Step 2

Patient information is reviewed.

The clinician evaluates:

- Medical history
- Current diagnosis
- Medication profile
- Clinical condition
- Previous nutrition assessments
- Laboratory investigations

Clinical context is established.

---

## Step 3

Comprehensive nutritional assessment is performed.

Assessment includes:

- Anthropometric evaluation
- Dietary intake analysis
- Nutrition-focused physical examination
- Functional assessment
- Hydration assessment
- Gastrointestinal symptoms
- Appetite evaluation
- Feeding ability

Nutrition status is determined.

---

## Step 4

Nutritional diagnosis is established.

Examples include:

- Malnutrition
- Risk of malnutrition
- Obesity
- Protein-energy deficiency
- Micronutrient deficiency
- Excess nutrient intake
- Inadequate oral intake
- Increased nutritional requirements

Nutrition problems are prioritized.

---

## Step 5

Nutrition care plan is developed.

The plan may include:

- Caloric requirements
- Protein requirements
- Fluid requirements
- Micronutrient supplementation
- Enteral nutrition
- Parenteral nutrition
- Therapeutic diet recommendation
- Patient education

Recommendations are documented.

---

## Step 6

Nutrition assessment is documented.

Documentation includes:

- Assessment findings
- Nutrition diagnosis
- Care plan
- Clinical rationale
- Goals
- Monitoring parameters

The multidisciplinary team can access the assessment.

---

## Step 7

Reassessment schedule is established.

Frequency depends on:

- Clinical severity
- Nutrition risk
- Care setting
- Treatment progress
- Disease condition

Future assessments are planned.

---

## Step 8

Nutrition outcomes are monitored.

Monitoring includes:

- Weight changes
- Dietary intake
- Laboratory markers
- Functional improvements
- Goal achievement
- Nutrition intervention effectiveness

Adjustments are made as required.

---

## Step 9

Assessment history is archived.

Historical records support:

- Continuity of care
- Clinical audits
- Quality improvement
- Research
- Nutrition analytics

Workflow completed.

---

# 9. Decision Points

- Is the patient at nutritional risk?
- Is comprehensive assessment required?
- Does the patient require urgent nutritional intervention?
- Is enteral or parenteral nutrition indicated?
- Is therapeutic diet modification required?
- Has nutritional status improved?
- Is reassessment required sooner?
- Should multidisciplinary consultation be initiated?

---

# 10. Business Rules

- Every admitted patient shall undergo nutrition screening according to organizational policy.
- Patients identified as high nutritional risk shall receive a comprehensive nutrition assessment within the defined clinical timeframe.
- Nutrition assessments shall follow standardized evidence-based assessment protocols.
- Nutrition diagnoses shall be documented using approved clinical terminology where applicable.
- Nutrition care plans shall align with the patient's overall clinical management plan.
- Significant nutritional changes shall trigger reassessment.
- Nutrition documentation shall become part of the permanent clinical record.
- Every nutrition assessment activity shall be fully auditable.

---

# 11. Exception Scenarios

- Patient refuses assessment.
- Patient unable to participate.
- Incomplete clinical information.
- Missing laboratory results.
- Inaccurate anthropometric measurements.
- Emergency condition prevents assessment.
- Severe cognitive impairment.
- Data synchronization failure.
- Clinical documentation unavailable.
- Enterprise integration failure.

---

# 12. Outputs

- Nutrition Assessment Report
- Nutrition Diagnosis
- Nutrition Care Plan
- Nutrition Risk Score
- Therapeutic Diet Recommendation
- Follow-up Schedule
- Audit Record

---

# 13. Systems Involved

- Nutrition Assessment Management Service
- Electronic Medical Record (EMR)
- Laboratory Information System (LIS)
- Pharmacy Information System
- Nursing Documentation System
- Therapeutic Diet Management Service
- Clinical Decision Support System (CDSS)
- Notification Service
- Audit Service

---

# 14. Documents Generated

- Nutrition Assessment Report
- Nutrition Care Plan
- Nutrition Diagnosis Record
- Nutrition Monitoring Record
- Patient Nutrition Education Record
- Reassessment Report
- Nutrition Assessment Audit Log

---

# 15. Notifications

### Internal

- Nutrition Assessment Requested
- Nutrition Assessment Completed
- High Nutritional Risk Identified
- Nutrition Care Plan Available
- Therapeutic Diet Recommendation Issued
- Reassessment Due
- Nutrition Goal Achieved
- Nutrition Intervention Updated

### External

- Patient Nutrition Education Available
- Community Nutrition Referral (where applicable)

---

# 16. KPIs

### Clinical Performance

- Nutrition Screening Completion Rate
- Comprehensive Assessment Completion Rate
- High-Risk Patient Assessment Time
- Malnutrition Detection Rate

### Operational Performance

- Assessment Turnaround Time
- Dietitian Productivity
- Reassessment Compliance
- Documentation Completeness

### Patient Outcomes

- Improvement in Nutritional Status
- Weight Stabilization Rate
- Nutrition Goal Achievement
- Nutrition-Related Readmission Rate

### Quality Performance

- Evidence-Based Assessment Compliance
- Care Plan Completion Rate
- Clinical Documentation Accuracy
- Patient Education Completion Rate

### Governance

- Audit Compliance
- Regulatory Compliance
- Clinical Guideline Compliance
- Nutrition Assessment SLA Compliance

---

# 17. Pain Points (Current State)

- Nutrition screening and comprehensive assessments are often documented separately, resulting in fragmented nutritional records.
- Dietitians spend significant time manually collecting laboratory results, anthropometric measurements, medication profiles, and dietary histories from multiple systems.
- Delays in nutrition referrals can postpone interventions for patients at high risk of malnutrition.
- Nutrition assessments may vary between clinicians due to inconsistent documentation templates and assessment methodologies.
- Reassessment schedules are frequently tracked manually, increasing the risk of missed follow-up evaluations.
- Therapeutic diet recommendations are sometimes delayed because assessment findings are not immediately integrated with dietary services.
- Nutrition-related clinical outcomes are difficult to measure because assessment data, interventions, and patient progress are dispersed across different applications.
- Communication between physicians, nurses, pharmacists, speech therapists, and dietitians often relies on manual coordination.
- Regulatory audits require extensive review of nutrition documentation to demonstrate compliance with clinical nutrition standards.
- Leadership has limited visibility into malnutrition prevalence, nutrition intervention effectiveness, and service performance across the organization.

---

# 18. UX Opportunities

- **Nutrition Assessment Workspace** presenting patient history, laboratory results, medications, anthropometric data, dietary intake, allergies, and previous nutrition assessments within a single clinical interface.
- **Dietitian Worklist Dashboard** prioritizing high-risk patients, pending consultations, reassessments, and urgent nutrition referrals.
- **Nutrition Risk Dashboard** visualizing malnutrition prevalence, nutritional risk categories, intervention status, and reassessment compliance across departments.
- **Nutrition Care Planning Workspace** supporting structured documentation, standardized nutrition diagnoses, intervention planning, goal setting, and multidisciplinary collaboration.
- **Growth & Nutrition Charts** displaying weight trends, BMI, pediatric growth curves, laboratory markers, and nutritional progress over time.
- **Clinical Decision Support Panel** recommending evidence-based nutrition interventions, caloric requirements, protein calculations, and therapeutic diet options.
- **Executive Nutrition Analytics Dashboard** summarizing assessment volumes, malnutrition rates, intervention outcomes, productivity, and quality indicators.
- **Nutrition Timeline** presenting assessments, interventions, therapeutic diet changes, laboratory trends, and clinical outcomes chronologically.
- **Patient Nutrition Education Portal** providing personalized educational materials, dietary recommendations, and follow-up guidance.
- **Enterprise Search** supporting retrieval by patient, diagnosis, nutrition risk level, dietitian, assessment date, nutrition diagnosis, or therapeutic diet.

---

# 19. Future Automation Opportunities

- AI-powered nutrition assistants automatically analyzing laboratory results, diagnoses, medications, and dietary intake to identify nutritional risks.
- Machine learning models predicting malnutrition risk, weight loss, readmission risk, and nutrition-related complications before clinical deterioration occurs.
- Computer vision technologies assisting with nutrition-focused physical examinations and body composition analysis.
- Generative AI producing structured nutrition assessments, patient education materials, care plans, and multidisciplinary progress summaries.
- Intelligent clinical decision support recommending individualized nutritional interventions based on diagnoses, laboratory values, medications, and clinical guidelines.
- Continuous nutritional monitoring using wearable devices, smart scales, and connected clinical equipment.
- Digital nutrition twins simulating nutritional interventions and predicting expected patient outcomes before implementation.
- AI-assisted dietary intake analysis using image recognition of meals and automated calorie estimation.
- Predictive reassessment scheduling dynamically adjusting follow-up intervals based on patient risk and clinical progress.
- **Enterprise Clinical Nutrition Intelligence Platform** integrating nutrition assessment, therapeutic diet management, laboratory analytics, pharmacy, nursing, rehabilitation, AI-powered clinical decision support, predictive nutrition analytics, and patient engagement into a unified nutrition care ecosystem.

---

# 20. Enterprise Design Note

**Nutrition Assessment Management** is an **enterprise Clinical Nutrition Assessment capability** responsible for evaluating patients' nutritional status, identifying nutrition-related problems, documenting nutrition diagnoses, developing nutrition care plans, and monitoring nutritional outcomes. It owns nutritional assessment workflows, anthropometric evaluation, dietary assessment, nutrition diagnosis, nutrition care planning, reassessment scheduling, and nutrition outcome monitoring. It **does not** own therapeutic diet execution, food production, meal delivery, medication management, laboratory testing, or overall clinical treatment planning.

Ownership is intentionally separated across enterprise services:

- **Nutrition Assessment Management Service** owns nutrition screening, comprehensive nutrition assessments, nutrition diagnoses, individualized nutrition care plans, reassessment scheduling, and nutrition outcome monitoring.
- **Therapeutic Diet Management Service** owns therapeutic diet prescription management, diet order lifecycle, dietary modifications, and communication of dietary requirements to food service operations.
- **Electronic Medical Record (EMR)** owns the patient's longitudinal clinical record, diagnoses, encounter documentation, and multidisciplinary clinical information.
- **Laboratory Information System (LIS)** owns laboratory orders, specimen processing, laboratory results, and biochemical data supporting nutrition assessments.
- **Pharmacy Information System** owns medication management, medication profiles, nutritional supplements, and drug–nutrition interaction information.
- **Nursing Documentation System** owns nursing assessments, nutrition screening results, intake/output records, feeding documentation, and bedside nutritional observations.
- **Clinical Decision Support System (CDSS)** owns evidence-based clinical guidance, nutrition calculation support, clinical alerts, and best-practice recommendations.
- **Notification Service** owns nutrition consultation requests, reassessment reminders, multidisciplinary alerts, and clinical communications.
- **Audit Service** owns immutable audit trails, nutrition assessment history, documentation changes, approvals, and regulatory compliance evidence.

### FHIR Resources

Nutrition Assessment Management is a clinical assessment capability that interoperates with multiple healthcare domains through HL7 FHIR resources:

- **Patient** – Represents the individual receiving nutritional assessment and ongoing nutrition care.
- **Encounter** – Represents the inpatient, outpatient, emergency, or community encounter during which nutrition assessments are performed.
- **NutritionIntake** – Records dietary intake, enteral nutrition, parenteral nutrition, oral supplementation, feeding methods, and nutritional consumption history.
- **NutritionOrder** – Represents recommended dietary requirements and serves as the transition point to Therapeutic Diet Management after assessment.
- **Observation** – Represents anthropometric measurements, BMI, weight trends, nutritional screening scores, laboratory-derived nutritional indicators, and physical assessment findings.
- **Condition** – Represents nutrition-related diagnoses such as malnutrition, obesity, cachexia, micronutrient deficiencies, and other nutrition-associated clinical conditions.
- **CarePlan** – Represents individualized nutrition care plans, intervention goals, monitoring strategies, and multidisciplinary nutrition management.
- **ServiceRequest** – Represents referrals for dietitian consultations, nutrition assessments, reassessments, and specialized nutrition services.
- **DocumentReference** – Stores nutrition assessment reports, nutrition education materials, reassessment documentation, and supporting clinical documents.
- **Communication** – Supports nutrition consultation notifications, multidisciplinary communications, patient education, and follow-up reminders.
- **Provenance** – Provides a complete audit trail for nutrition assessments, documentation updates, care plan modifications, approvals, and clinical governance activities.
- **Identifier** – Represents nutrition assessment identifiers, nutrition care plan identifiers, referral identifiers, nutrition screening identifiers, reassessment identifiers, and enterprise nutrition workflow tracking identifiers supporting complete end-to-end traceability.