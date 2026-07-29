## Capability Area: Clinical Diagnostics & Therapeutics

---

# 1. Workflow Overview

## Purpose

The **Diagnostic Order Management** workflow governs the complete lifecycle of diagnostic investigation requests, from clinical decision-making and order creation through authorization, scheduling, execution, result availability, and clinical follow-up.

It ensures that diagnostic tests are ordered appropriately, performed efficiently, tracked accurately, and integrated into clinical decision-making.

The workflow connects clinicians, diagnostic departments, laboratory services, radiology services, pathology, and patients through a unified diagnostic ordering ecosystem.

The workflow represents:

**Clinical Assessment → Diagnostic Requirement Identification → Order Creation → Validation → Scheduling → Investigation Execution → Result Delivery → Clinical Action**

---

# 2. Business Objectives

## Clinical Objectives

- Enable accurate diagnostic decision-making.
    
- Ensure appropriate investigations are selected.
    
- Reduce diagnostic delays.
    
- Improve clinical outcomes.
    
- Support evidence-based care.
    

---

## Operational Objectives

- Standardize diagnostic ordering workflows.
    
- Reduce duplicate investigations.
    
- Improve diagnostic turnaround time.
    
- Optimize diagnostic resource utilization.
    
- Improve coordination between clinical and diagnostic departments.
    

---

## Patient Safety Objectives

- Prevent incorrect investigations.
    
- Reduce unnecessary exposure to radiation or invasive procedures.
    
- Ensure allergy and contraindication checks.
    
- Enable critical result escalation.
    

---

## Data & Governance Objectives

- Maintain complete diagnostic history.
    
- Support clinical analytics.
    
- Improve documentation quality.
    
- Enable audit and compliance tracking.
    

---

# 3. Workflow Trigger

The workflow begins when:

## New Clinical Assessment

Examples:

- Symptoms identified.
    
- Abnormal findings detected.
    

---

## Disease Evaluation

Examples:

- Suspected infection.
    
- Cancer investigation.
    
- Cardiac evaluation.
    

---

## Monitoring Requirement

Examples:

- Treatment response monitoring.
    
- Chronic disease follow-up.
    

---

## Emergency Situation

Examples:

- Trauma.
    
- Acute deterioration.
    
- ICU emergency.
    

---

## Specialist Consultation

- Diagnostic investigation recommended.
    

---

# 4. Actors

## Primary Actors

### Ordering Clinician

- Physician.
    
- Specialist.
    
- Intensivist.
    
- Surgeon.
    

Responsibilities:

- Select investigation.
    
- Provide clinical indication.
    
- Review results.
    

---

## Diagnostic Department Actors

### Laboratory Team

- Sample processing.
    
- Result validation.
    

### Radiology Team

- Imaging execution.
    
- Reporting.
    

### Pathology Team

- Specimen analysis.
    
- Diagnostic interpretation.
    

---

## Supporting Clinical Actors

- Nurses.
    
- Pharmacists.
    
- Allied health professionals.
    
- Clinical coordinators.
    

---

## Operational Actors

- Scheduling Team.
    
- Insurance Authorization Team.
    
- Patient Registration Team.
    
- Quality Team.
    

---

## Supporting Systems

- EMR/EHR
    
- Computerized Physician Order Entry (CPOE)
    
- Laboratory Information System (LIS)
    
- Radiology Information System (RIS)
    
- PACS
    
- Pathology Information System
    
- Clinical Decision Support System
    
- Appointment Scheduling System
    
- Billing System
    
- Patient Portal
    
- Audit Service
    

---

# 5. Preconditions

Before diagnostic ordering:

- Patient registered in healthcare system.
    
- Patient encounter created.
    
- Clinical assessment completed.
    
- Ordering provider authorized.
    
- Diagnostic catalog available.
    

---

# 6. Inputs

## Patient Information

- Patient identity.
    
- Demographics.
    
- Allergies.
    
- Medical history.
    

---

## Clinical Information

- Symptoms.
    
- Diagnosis.
    
- Clinical findings.
    
- Previous investigations.
    

---

## Diagnostic Requirement

Includes:

- Investigation type.
    
- Clinical indication.
    
- Priority.
    
- Required timing.
    

---

## Safety Information

Includes:

- Allergies.
    
- Pregnancy status.
    
- Renal function.
    
- Contrast risks.
    
- Previous reactions.
    

---

# 7. Diagnostic Order Categories

---

# A. Laboratory Orders

Examples:

## Hematology

- CBC.
    
- Coagulation profile.
    

## Biochemistry

- Electrolytes.
    
- Liver function.
    
- Kidney function.
    

## Microbiology

- Cultures.
    
- Sensitivity testing.
    

## Molecular Diagnostics

- PCR.
    
- Genetic testing.
    

---

# B. Radiology Orders

Examples:

- X-Ray.
    
- CT.
    
- MRI.
    
- Ultrasound.
    
- PET scan.
    

---

# C. Pathology Orders

Examples:

- Biopsy.
    
- Histopathology.
    
- Cytology.
    

---

# D. Functional Diagnostic Orders

Examples:

- ECG.
    
- EEG.
    
- Pulmonary function testing.
    
- Cardiac stress testing.
    

---

# E. Point-of-Care Diagnostics

Examples:

- Bedside glucose.
    
- Blood gas analysis.
    
- Rapid tests.
    

---

# 8. High-Level Workflow

Identify diagnostic requirement

↓

Select investigation

↓

Create diagnostic order

↓

Validate order

↓

Apply clinical decision support

↓

Authorize / approve if required

↓

Schedule investigation

↓

Perform diagnostic procedure

↓

Generate result

↓

Notify clinician

↓

Review and act

↓

Close diagnostic order

---

# 9. Detailed Process Steps

---

# Step 1 — Identify Diagnostic Need

The clinician evaluates:

- Patient symptoms.
    
- Clinical findings.
    
- Disease risk.
    
- Treatment monitoring requirements.
    

Output:

Diagnostic requirement identified.

---

# Step 2 — Select Appropriate Investigation

Clinician selects:

- Test type.
    
- Diagnostic service.
    
- Priority.
    

Considerations:

- Clinical indication.
    
- Guidelines.
    
- Previous results.
    
- Patient condition.
    

---

# Step 3 — Create Diagnostic Order

Order contains:

## Patient Details

- Patient identifier.
    
- Encounter information.
    

---

## Investigation Details

- Test name.
    
- Diagnostic category.
    
- Required date.
    

---

## Clinical Information

- Diagnosis.
    
- Symptoms.
    
- Clinical question.
    

---

## Priority

Examples:

- Routine.
    
- Urgent.
    
- STAT.
    
- Emergency.
    

---

# Step 4 — Apply Clinical Decision Support

System evaluates:

## Appropriateness

Checks:

- Is this test clinically indicated?
    
- Is similar testing already available?
    

---

## Safety

Checks:

- Contrast allergy.
    
- Renal impairment.
    
- Pregnancy risk.
    
- Medication interaction.
    

---

## Guideline Compliance

Provides:

- Recommended tests.
    
- Alternative investigations.
    

---

# Step 5 — Order Validation

Validation checks:

- Correct patient.
    
- Correct investigation.
    
- Correct priority.
    
- Required information completed.
    

---

# Step 6 — Authorization Management

For selected investigations:

May require:

- Insurance approval.
    
- Clinical approval.
    
- Specialist approval.
    

Examples:

- Advanced imaging.
    
- High-cost molecular tests.
    

---

# Step 7 — Schedule Diagnostic Investigation

Scheduling includes:

- Appointment allocation.
    
- Resource availability.
    
- Patient preparation.
    

Information provided:

- Date/time.
    
- Preparation instructions.
    
- Location.
    

---

# Step 8 — Patient Preparation

Preparation may include:

## Laboratory

- Fasting requirement.
    
- Sample preparation.
    

## Imaging

- Contrast preparation.
    
- Safety screening.
    

## Procedures

- Consent.
    
- Medication review.
    

---

# Step 9 — Perform Diagnostic Investigation

Diagnostic department:

- Receives order.
    
- Performs test.
    
- Records procedure details.
    

Status tracking:

**Ordered → Scheduled → In Progress → Completed**

---

# Step 10 — Manage Order Status

Possible statuses:

- Draft.
    
- Pending.
    
- Submitted.
    
- Approved.
    
- Scheduled.
    
- Collected.
    
- Processing.
    
- Completed.
    
- Cancelled.
    
- Rejected.
    

---

# Step 11 — Receive Diagnostic Results

Results linked to:

- Patient record.
    
- Encounter.
    
- Original order.
    

Examples:

- Laboratory report.
    
- Imaging report.
    
- Pathology report.
    

---

# Step 12 — Critical Result Management

System identifies:

- Life-threatening findings.
    
- Urgent abnormalities.
    

Actions:

- Alert responsible clinician.
    
- Record acknowledgment.
    
- Document response.
    

---

# Step 13 — Clinical Review

Clinician reviews:

- Results.
    
- Previous findings.
    
- Clinical condition.
    

Decision:

- Confirm diagnosis.
    
- Order additional tests.
    
- Modify treatment.
    

---

# Step 14 — Update Patient Care Plan

Based on results:

Actions:

- Medication changes.
    
- Procedures.
    
- Referral.
    
- Monitoring.
    

---

# Step 15 — Complete Diagnostic Order Closure

Closure includes:

- Final result available.
    
- Clinical review completed.
    
- Follow-up action documented.
    

---

# 10. Decision Points

- Is diagnostic testing required?
    
- Is the selected test appropriate?
    
- Is urgent processing required?
    
- Is authorization required?
    
- Are safety risks identified?
    
- Are results clinically significant?
    
- Is additional investigation needed?
    

---

# 11. Business Rules

- Diagnostic orders must include clinical justification.
    
- Only authorized providers can place orders.
    
- Duplicate testing should be minimized.
    
- Critical findings require escalation.
    
- Patient identity must be verified.
    
- Diagnostic results must be linked to the correct encounter.
    
- Cancelled orders must retain audit history.
    
- All diagnostic activities must be traceable.
    

---

# 12. Exception Scenarios

- Incorrect patient selection.
    
- Duplicate order.
    
- Missing clinical information.
    
- Insurance authorization failure.
    
- Patient unavailable.
    
- Test cancellation.
    
- Equipment failure.
    
- Critical result communication failure.
    

---

# 13. Outputs

Successful completion generates:

- Diagnostic Order Record
    
- Investigation Request
    
- Authorization Record
    
- Scheduling Record
    
- Preparation Instructions
    
- Diagnostic Report
    
- Critical Alert Record
    
- Clinical Review Note
    
- Follow-up Action Plan
    
- Audit Trail
    

---

# 14. Systems Involved

- EMR/EHR
    
- CPOE System
    
- Laboratory Information System
    
- Radiology Information System
    
- PACS
    
- Pathology Information System
    
- Clinical Decision Support System
    
- Scheduling System
    
- Billing System
    
- Patient Portal
    
- Analytics Platform
    
- Audit Service
    

---

# 15. Documents Generated

- Diagnostic Request Form
    
- Laboratory Request
    
- Radiology Request
    
- Pathology Request
    
- Authorization Document
    
- Investigation Report
    
- Clinical Review Note
    
- Diagnostic Completion Record
    

---

# 16. Notifications

## Ordering Physician

- Order completion.
    
- Critical result alert.
    

## Patient

- Appointment details.
    
- Preparation instructions.
    
- Results availability.
    

## Laboratory/Radiology Team

- New investigation request.
    

## Insurance Team

- Authorization requirement.
    

## Care Team

- Important diagnostic findings.
    

---

# 17. KPIs

## Clinical Performance

- Diagnostic turnaround time.
    
- Critical result response time.
    
- Appropriate test utilization.
    

---

## Operational Performance

- Order completion rate.
    
- Scheduling efficiency.
    
- Cancellation rate.
    
- Authorization turnaround time.
    

---

## Quality Performance

- Duplicate test rate.
    
- Diagnostic delay incidents.
    
- Result acknowledgment compliance.
    
- Documentation completeness.
    

---

# 18. Pain Points (Current State)

- Diagnostic ordering is fragmented across systems.
    
- Duplicate investigations occur frequently.
    
- Clinical indications may be incomplete.
    
- Authorization delays impact care.
    
- Results may not reach clinicians quickly.
    
- Tracking pending investigations is difficult.
    
- Manual workflows increase errors.
    

---

# 19. UX Opportunities

## Unified Diagnostic Order Dashboard

Displays:

- Pending orders.
    
- Completed tests.
    
- Critical results.
    
- Delayed investigations.
    

---

## Smart Ordering Assistant

Provides:

- Recommended investigations.
    
- Duplicate test warnings.
    
- Guideline-based suggestions.
    

---

## Diagnostic Timeline

Shows:

- Ordered.
    
- Scheduled.
    
- Completed.
    
- Result reviewed.
    

---

## Patient Preparation Portal

Provides:

- Instructions.
    
- Appointment details.
    
- Safety requirements.
    

---

## Clinical Intelligence Layer

Supports:

- Diagnostic prioritization.
    
- Risk alerts.
    
- Predictive recommendations.
    

---

# 20. Future Automation Opportunities

- AI-assisted diagnostic recommendations.
    
- Predictive test selection.
    
- Automated duplicate test detection.
    
- Intelligent diagnostic prioritization.
    
- AI interpretation support.
    
- Automated critical result escalation.
    
- Predictive turnaround monitoring.
    
- Natural language clinical indication extraction.
    
- Diagnostic workflow automation.
    

---

# Interoperability Standards

HL7 FHIR resources:

- **ServiceRequest**
    
- **DiagnosticReport**
    
- **Observation**
    
- **Specimen**
    
- **ImagingStudy**
    
- **Procedure**
    
- **Patient**
    
- **Encounter**
    
- **Condition**
    
- **Task**
    
- **Communication**
    
- **CarePlan**
    
- **Provenance**
    

---
