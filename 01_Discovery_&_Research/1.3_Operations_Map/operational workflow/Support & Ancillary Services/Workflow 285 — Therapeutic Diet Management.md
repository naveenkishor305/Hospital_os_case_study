
# 1. Workflow Overview

## Purpose

The **Therapeutic Diet Management** workflow governs the prescribing, approval, modification, communication, execution, and monitoring of therapeutic diets prescribed as part of a patient's clinical treatment. It ensures that every patient receives nutritionally appropriate meals aligned with their medical condition, nutritional assessment, physician orders, allergies, food intolerances, religious and cultural preferences, and evidence-based clinical guidelines.

The workflow enables physicians, dietitians, nutritionists, nurses, food service personnel, and dietary operations to collaboratively manage the complete lifecycle of therapeutic diet orders—from prescription through meal production and ongoing monitoring—while minimizing dietary errors and ensuring patient safety.

Therapeutic Diet Management serves as the operational bridge between **Nutrition Assessment Management** and **Meal Planning & Production Management**, translating clinical nutrition recommendations into executable dietary orders for food services.

Unlike **Nutrition Assessment Management**, which evaluates nutritional status and develops nutrition care plans, Therapeutic Diet Management focuses on **prescribing, managing, implementing, and monitoring medically appropriate diets throughout the patient's episode of care**.

The workflow begins whenever a therapeutic diet is prescribed, modified, suspended, resumed, or discontinued.

---

# 2. Business Objectives

- Ensure medically appropriate nutrition therapy.
- Support evidence-based dietary interventions.
- Prevent diet-related clinical complications.
- Improve patient safety.
- Standardize therapeutic diet ordering.
- Support multidisciplinary nutrition care.
- Reduce dietary errors.
- Improve communication between clinical and dietary services.
- Ensure regulatory compliance.
- Maintain continuity of nutritional therapy.

---

# 3. Workflow Trigger

The workflow begins after:

- Physician prescribes a therapeutic diet.
- Nutrition assessment completed.
- Dietitian recommends dietary modification.
- Patient admitted.
- Clinical condition changes.
- Laboratory values indicate dietary adjustment.
- Allergy or intolerance identified.
- Surgical procedure scheduled or completed.
- Enteral or parenteral nutrition initiated or discontinued.
- Therapeutic diet reassessment required.

Common therapeutic diets include:

- Regular Diet
- Diabetic Diet
- Cardiac Diet
- Renal Diet
- Hepatic Diet
- Low Sodium Diet
- Low Fat Diet
- High Protein Diet
- High Calorie Diet
- Dysphagia Diet
- Clear Liquid Diet
- Full Liquid Diet
- Soft Diet
- NPO (Nil Per Os)
- Gluten-Free Diet
- Low Potassium Diet
- Fluid Restricted Diet
- Pediatric Therapeutic Diet
- Oncology Nutrition Diet

---

# 4. Actors

## Primary Actors

- Physician
- Clinical Dietitian

## Supporting Actors

- Nutritionist
- Nurse
- Food Service Manager
- Dietary Technician
- Clinical Pharmacist
- Speech Therapist
- Clinical Documentation Specialist

## External Actors

- Patient
- Family Members
- Caregivers

---

## Supporting Systems

- Therapeutic Diet Management Service
- Nutrition Assessment Management Service
- Electronic Medical Record (EMR)
- Food Service Management System
- Nursing Documentation System
- Pharmacy Information System
- Clinical Decision Support System (CDSS)
- Notification Service
- Audit Service

---

# 5. Preconditions

- Patient registered.
- Clinical encounter established.
- Nutrition assessment completed where applicable.
- Medical diagnosis documented.
- Allergies verified.
- Therapeutic diet catalog configured.

---

# 6. Inputs

## Patient Information

- Patient Demographics
- Diagnosis
- Clinical History
- Food Allergies
- Food Intolerances
- Religious Preferences
- Cultural Preferences

---

## Clinical Information

- Physician Orders
- Nutrition Assessment
- Laboratory Results
- Medication Profile
- Swallowing Assessment
- Fluid Restrictions

---

## Dietary Information

- Current Diet
- Previous Diet Orders
- Nutritional Requirements
- Calorie Targets
- Protein Requirements
- Feeding Route

---

## Operational Information

- Meal Schedule
- Kitchen Production Capacity
- Ward Location
- Meal Delivery Timing

---

# 7. High-Level Workflow

```
Receive therapeutic diet request
            ↓
Review clinical information
            ↓
Determine therapeutic diet
            ↓
Approve and validate diet order
            ↓
Publish diet order to food services
            ↓
Monitor diet compliance
            ↓
Modify diet as clinical status changes
            ↓
Archive diet history
```

---

# 8. Detailed Process Steps

## Step 1

A therapeutic diet order is initiated.

The request may originate from:

- Physician
- Clinical Dietitian
- Nutrition reassessment
- Clinical protocol
- Surgical workflow

The diet order is created.

---

## Step 2

Clinical information is reviewed.

The care team evaluates:

- Medical diagnosis
- Nutrition assessment
- Laboratory findings
- Allergies
- Medication interactions
- Swallowing ability
- Clinical restrictions

Diet suitability is confirmed.

---

## Step 3

The therapeutic diet is determined.

The selected diet may include:

- Specific caloric requirements
- Nutrient modifications
- Texture modifications
- Fluid restrictions
- Feeding schedules
- Supplement prescriptions
- Meal frequency adjustments

Clinical appropriateness is validated.

---

## Step 4

The diet order undergoes validation.

Validation includes:

- Allergy verification
- Drug–food interaction checks
- Clinical guideline compliance
- Nutrition protocol compliance
- Duplicate order detection
- Diet conflict identification

Approved orders proceed.

---

## Step 5

The therapeutic diet order is published.

The Food Service Management System receives:

- Diet type
- Meal modifications
- Allergies
- Special instructions
- Meal timing
- Feeding route

Meal production planning begins.

---

## Step 6

Diet implementation is monitored.

Monitoring includes:

- Meal delivery accuracy
- Patient adherence
- Clinical tolerance
- Nutritional intake
- Feeding complications
- Diet compliance

Issues are escalated.

---

## Step 7

Diet modifications occur when required.

Triggers include:

- Clinical improvement
- Laboratory changes
- New diagnosis
- Surgical recovery
- Nutrition reassessment
- Patient intolerance

Updated orders replace previous instructions.

---

## Step 8

Diet effectiveness is evaluated.

Evaluation includes:

- Nutritional progress
- Laboratory trends
- Clinical response
- Patient satisfaction
- Therapeutic goal achievement

Recommendations are updated.

---

## Step 9

Diet history is archived.

Historical information supports:

- Continuity of care
- Nutrition analytics
- Quality improvement
- Regulatory audits
- Clinical research

Workflow completed.

---

# 9. Decision Points

- Is a therapeutic diet clinically indicated?
- Does the patient have dietary allergies or intolerances?
- Is swallowing assessment required?
- Does the prescribed diet conflict with medications?
- Is enteral or parenteral nutrition required?
- Should the diet be modified?
- Has the therapeutic goal been achieved?
- Should the therapeutic diet be discontinued?

---

# 10. Business Rules

- Therapeutic diets shall be prescribed only by authorized clinicians or according to approved organizational policies.
- Every therapeutic diet order shall be validated against documented allergies and food intolerances.
- Diet prescriptions shall align with the latest nutrition assessment and clinical diagnosis.
- Changes to therapeutic diets shall immediately update downstream food service operations.
- Therapeutic diet orders shall remain active until modified, discontinued, or patient discharge.
- Significant clinical changes shall trigger therapeutic diet review.
- Every therapeutic diet order shall become part of the permanent clinical record.
- Every therapeutic diet activity shall be fully auditable.

---

# 11. Exception Scenarios

- Patient refuses prescribed diet.
- Allergy information unavailable.
- Diet conflicts with medication.
- Food service unable to prepare specialized meal.
- Emergency clinical status change.
- Incorrect diet delivered.
- Diet order synchronization failure.
- Patient transferred before meal service.
- Clinical documentation unavailable.
- Enterprise integration failure.

---

# 12. Outputs

- Therapeutic Diet Order
- Dietary Restrictions
- Meal Production Instructions
- Nutrition Intervention Record
- Diet Modification Record
- Patient Diet History
- Audit Record

---

# 13. Systems Involved

- Therapeutic Diet Management Service
- Nutrition Assessment Management Service
- Electronic Medical Record (EMR)
- Food Service Management System
- Nursing Documentation System
- Pharmacy Information System
- Clinical Decision Support System (CDSS)
- Notification Service
- Audit Service

---

# 14. Documents Generated

- Therapeutic Diet Order
- Diet Modification Record
- Nutrition Intervention Record
- Meal Instruction Sheet
- Diet Compliance Report
- Patient Diet Summary
- Therapeutic Diet Audit Log

---

# 15. Notifications

### Internal

- Therapeutic Diet Ordered
- Diet Order Updated
- Meal Production Ready
- Allergy Conflict Detected
- Diet Modification Required
- Diet Discontinued
- Meal Delivery Exception
- Therapeutic Diet Completed

### External

- Patient Diet Education Available
- Caregiver Dietary Instructions (where applicable)

---

# 16. KPIs

### Clinical Performance

- Therapeutic Diet Compliance Rate
- Diet Order Accuracy
- Allergy-Related Diet Error Rate
- Nutrition Intervention Success Rate

### Operational Performance

- Diet Order Turnaround Time
- Meal Preparation Accuracy
- Meal Delivery Accuracy
- Diet Modification Processing Time

### Patient Outcomes

- Therapeutic Goal Achievement
- Patient Diet Adherence
- Nutrition Improvement Rate
- Patient Satisfaction with Meals

### Quality Performance

- Clinical Guideline Compliance
- Documentation Completeness
- Diet Order Validation Rate
- Dietary Error Reduction

### Governance

- Audit Compliance
- Regulatory Compliance
- Therapeutic Diet SLA Compliance
- Clinical Documentation Compliance

---

# 17. Pain Points (Current State)

- Therapeutic diet orders are frequently communicated manually between clinicians and dietary services, increasing the risk of transcription errors.
- Changes in patient condition may not immediately reach food service operations, resulting in incorrect meal preparation.
- Allergy, intolerance, medication, and therapeutic diet information often resides in different systems, making validation difficult.
- Multiple versions of diet orders can create confusion during shift changes or patient transfers.
- Specialized diets require extensive manual coordination between physicians, dietitians, nurses, and kitchen staff.
- Monitoring actual patient adherence and meal consumption is often performed manually and inconsistently.
- Food production teams have limited visibility into future diet changes, reducing production efficiency.
- Auditing therapeutic diet compliance requires reviewing multiple clinical and dietary records.
- Nutrition-related incidents are difficult to trace across assessment, prescription, production, delivery, and consumption workflows.
- Leadership has limited enterprise visibility into therapeutic diet utilization, compliance, and operational performance.

---

# 18. UX Opportunities

- **Therapeutic Diet Workspace** presenting nutrition assessments, diagnoses, allergies, laboratory values, medications, and current diet orders in a unified clinical interface.
- **Diet Order Composer** supporting evidence-based therapeutic diet selection with embedded clinical guidelines and decision support.
- **Food Service Dashboard** displaying active diet orders, special dietary modifications, allergies, production priorities, and meal schedules.
- **Diet Change Timeline** visualizing every therapeutic diet modification throughout the patient's episode of care.
- **Clinical Alert Panel** notifying clinicians of allergy conflicts, duplicate orders, contraindicated diets, and pending diet reviews.
- **Meal Compliance Dashboard** tracking meal delivery, patient consumption, refusals, and nutritional intake trends.
- **Executive Nutrition Dashboard** summarizing therapeutic diet utilization, compliance, dietary incidents, patient outcomes, and operational efficiency.
- **Patient Nutrition Portal** allowing patients to view prescribed diets, dietary education, meal schedules, and approved meal options.
- **Kitchen Production Planner** automatically grouping therapeutic meals by preparation requirements, delivery routes, and timing.
- **Enterprise Search** supporting retrieval by patient, therapeutic diet, allergy, diagnosis, physician, dietitian, meal period, or clinical unit.

---

# 19. Future Automation Opportunities

- AI-powered diet recommendation engines automatically proposing therapeutic diets based on diagnoses, laboratory values, medications, allergies, and nutrition assessments.
- Machine learning models predicting diet intolerance, poor adherence, aspiration risk, and nutrition-related complications before they occur.
- Real-time interoperability with smart kitchen systems enabling automated meal production immediately following approved diet changes.
- Computer vision systems estimating meal consumption and nutritional intake using bedside image analysis.
- Generative AI producing personalized dietary education, discharge meal plans, and caregiver guidance.
- Intelligent decision support continuously evaluating laboratory trends and recommending dynamic diet adjustments.
- Voice-enabled bedside diet management allowing clinicians to prescribe or modify diets through secure clinical voice assistants.
- Predictive meal planning optimizing kitchen production based on anticipated admissions, clinical changes, and discharge patterns.
- Autonomous dietary workflow orchestration synchronizing therapeutic diet changes across EMR, nursing, pharmacy, and food service systems without manual intervention.
- **Enterprise Clinical Nutrition Management Platform** integrating nutrition assessment, therapeutic diet management, food production, meal distribution, pharmacy, laboratory, AI decision support, patient engagement, and predictive nutrition analytics into a unified clinical nutrition ecosystem.

---

# 20. Enterprise Design Note

**Therapeutic Diet Management** is an **enterprise Clinical Nutrition Therapy capability** responsible for prescribing, validating, managing, communicating, monitoring, and maintaining therapeutic diet orders throughout a patient's episode of care. It owns the lifecycle of therapeutic diet prescriptions, dietary restrictions, clinical diet validation, diet modifications, and communication of approved dietary requirements to downstream food service operations. It **does not** own nutrition assessments, food production, meal preparation, meal delivery, medication management, or laboratory testing.

Ownership is intentionally separated across enterprise services:

- **Therapeutic Diet Management Service** owns therapeutic diet orders, diet prescription lifecycle, diet modifications, dietary restrictions, clinical validation, and communication of dietary instructions.
- **Nutrition Assessment Management Service** owns nutritional screening, comprehensive nutrition assessments, nutrition diagnoses, nutrition care planning, and recommendations that inform therapeutic diet decisions.
- **Food Service Management Service** owns menu planning, meal production, kitchen operations, meal packaging, meal distribution, and food service execution based on approved therapeutic diet orders.
- **Electronic Medical Record (EMR)** owns patient encounters, diagnoses, physician orders, clinical documentation, allergies, and the longitudinal patient record.
- **Nursing Documentation System** owns bedside feeding records, intake monitoring, meal consumption documentation, swallowing observations, and nursing interventions.
- **Pharmacy Information System** owns medication management, drug–food interaction knowledge, nutritional supplements, and medication safety information.
- **Clinical Decision Support System (CDSS)** owns evidence-based dietary guidance, allergy checking, clinical alerts, interaction analysis, and therapeutic recommendations.
- **Notification Service** owns diet order notifications, modification alerts, kitchen communications, reassessment reminders, and multidisciplinary messaging.
- **Audit Service** owns immutable audit trails, therapeutic diet history, order modifications, approvals, compliance records, and governance evidence.

### FHIR Resources

Therapeutic Diet Management is a clinical nutrition ordering capability that interoperates with healthcare clinical and dietary systems using HL7 FHIR resources:

- **Patient** – Represents the individual receiving therapeutic nutrition therapy.
- **Encounter** – Represents the clinical encounter during which therapeutic diet orders are prescribed and managed.
- **NutritionOrder** – Represents therapeutic diet prescriptions, oral diets, enteral nutrition, parenteral nutrition, supplements, texture modifications, and feeding instructions.
- **NutritionIntake** – Records meal consumption, nutritional intake, feeding compliance, enteral feeding, parenteral nutrition, and dietary adherence.
- **CarePlan** – Represents the multidisciplinary nutrition care plan supporting therapeutic diet interventions and monitoring goals.
- **Observation** – Represents nutritional monitoring parameters including weight, BMI, laboratory indicators, fluid balance, swallowing assessments, and diet response.
- **Condition** – Represents medical conditions influencing therapeutic diet selection, such as diabetes, chronic kidney disease, heart failure, dysphagia, malnutrition, and food allergies.
- **AllergyIntolerance** – Represents food allergies and intolerances that must be validated before therapeutic diet approval.
- **ServiceRequest** – Represents referrals for dietitian consultation, nutrition review, swallowing evaluation, or specialized nutrition services.
- **DocumentReference** – Stores therapeutic diet orders, dietary education materials, nutrition protocols, meal instructions, and supporting clinical documentation.
- **Communication** – Supports notifications between clinicians, dietitians, nursing staff, kitchen services, patients, and caregivers regarding therapeutic diet changes.
- **Provenance** – Provides a complete audit trail for therapeutic diet orders, modifications, approvals, validations, meal instruction updates, and governance activities.
- **Identifier** – Represents therapeutic diet order identifiers, nutrition order identifiers, meal instruction identifiers, care plan identifiers, reassessment identifiers, and enterprise nutrition workflow tracking identifiers supporting complete end-to-end traceability.