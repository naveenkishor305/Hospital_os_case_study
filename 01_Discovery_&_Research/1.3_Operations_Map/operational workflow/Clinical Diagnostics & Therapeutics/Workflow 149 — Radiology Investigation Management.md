## Capability Area: Clinical Diagnostics & Therapeutics

---

# 1. Workflow Overview

## Purpose

The **Radiology Investigation Management** workflow governs the complete lifecycle of diagnostic imaging services, from imaging request creation and clinical justification through scheduling, patient preparation, image acquisition, radiologist interpretation, reporting, distribution, and clinical decision-making.

It enables healthcare organizations to deliver safe, efficient, and accurate imaging diagnostics by connecting clinicians, radiology departments, imaging equipment, radiologists, patients, and downstream treatment workflows.

The workflow represents:

**Clinical Assessment → Imaging Request → Safety Validation → Scheduling → Image Acquisition → Interpretation → Report Delivery → Clinical Action**

---

# 2. Business Objectives

## Clinical Objectives

- Enable accurate diagnostic imaging.
    
- Support early disease detection.
    
- Improve diagnostic confidence.
    
- Support treatment planning.
    
- Enable image-based clinical decisions.
    

---

## Operational Objectives

- Optimize radiology resource utilization.
    
- Reduce imaging turnaround time.
    
- Improve scheduling efficiency.
    
- Reduce duplicate imaging.
    
- Improve communication between clinicians and radiologists.
    

---

## Patient Safety Objectives

- Prevent inappropriate imaging.
    
- Reduce unnecessary radiation exposure.
    
- Ensure contrast safety.
    
- Verify patient identity.
    
- Monitor adverse reactions.
    

---

## Quality & Governance Objectives

- Maintain imaging traceability.
    
- Support radiology accreditation.
    
- Improve reporting quality.
    
- Enable imaging analytics.
    
- Maintain audit compliance.
    

---

# 3. Workflow Trigger

The workflow begins when:

## Diagnostic Imaging Requirement

Examples:

- Suspected disease.
    
- Injury assessment.
    
- Treatment planning.
    

---

## Emergency Evaluation

Examples:

- Trauma.
    
- Stroke assessment.
    
- Acute abdomen.
    
- Cardiac emergency.
    

---

## Inpatient Monitoring

Examples:

- ICU imaging.
    
- Post-operative assessment.
    
- Disease progression monitoring.
    

---

## Specialist Request

Examples:

- Oncology staging.
    
- Surgical planning.
    
- Cardiology evaluation.
    

---

# 4. Actors

## Primary Actors

### Ordering Clinician

Responsibilities:

- Request imaging.
    
- Provide clinical indication.
    
- Review findings.
    

---

### Radiologist

Responsibilities:

- Interpret images.
    
- Generate reports.
    
- Communicate critical findings.
    

---

## Radiology Department Actors

### Radiology Technologist

Responsibilities:

- Patient preparation.
    
- Image acquisition.
    
- Equipment operation.
    

---

### Radiology Nurse

Responsibilities:

- Patient monitoring.
    
- Contrast administration support.
    

---

## Supporting Clinical Actors

- Surgeons.
    
- Emergency physicians.
    
- ICU physicians.
    
- Specialists.
    
- Nurses.
    
- Pharmacists.
    

---

## Operational Actors

- Radiology Scheduler.
    
- Transport Team.
    
- Insurance Authorization Team.
    
- Quality Management Team.
    

---

## Supporting Systems

- Radiology Information System (RIS)
    
- Picture Archiving and Communication System (PACS)
    
- EMR/EHR
    
- CPOE
    
- Clinical Decision Support System
    
- Scheduling System
    
- Contrast Management System
    
- Patient Portal
    
- AI Imaging Platform
    
- Analytics Platform
    
- Audit Service
    

---

# 5. Preconditions

Before radiology investigation:

- Patient registered.
    
- Imaging order created.
    
- Clinical indication documented.
    
- Required imaging modality available.
    
- Patient safety screening completed.
    

---

# 6. Inputs

## Patient Information

- Patient identity.
    
- Age.
    
- Medical history.
    
- Allergies.
    

---

## Clinical Information

- Symptoms.
    
- Diagnosis.
    
- Clinical question.
    
- Previous imaging.
    

---

## Imaging Order Information

Includes:

- Modality.
    
- Body region.
    
- Clinical indication.
    
- Priority.
    

---

## Safety Information

Includes:

- Contrast allergy.
    
- Kidney function.
    
- Pregnancy status.
    
- Implant/device information.
    

---

# 7. Radiology Investigation Categories

---

# A. X-Ray Imaging

## Purpose

Basic diagnostic imaging.

Applications:

- Bone injuries.
    
- Chest evaluation.
    
- Dental imaging.
    

---

# B. Computed Tomography (CT)

## Purpose

Detailed cross-sectional imaging.

Applications:

- Trauma.
    
- Stroke.
    
- Cancer staging.
    
- Internal injuries.
    

Considerations:

- Radiation exposure.
    
- Contrast safety.
    

---

# C. Magnetic Resonance Imaging (MRI)

## Purpose

High-resolution soft tissue imaging.

Applications:

- Brain.
    
- Spine.
    
- Joints.
    
- Tumor evaluation.
    

Safety checks:

- Metal implants.
    
- Device compatibility.
    

---

# D. Ultrasound Imaging

## Purpose

Real-time imaging without radiation.

Applications:

- Abdominal imaging.
    
- Pregnancy.
    
- Cardiac assessment.
    
- Vascular studies.
    

---

# E. Mammography

Applications:

- Breast cancer screening.
    
- Breast lesion evaluation.
    

---

# F. Nuclear Medicine Imaging

Applications:

- Functional imaging.
    
- PET scanning.
    
- Organ function assessment.
    

---

# G. Interventional Radiology Procedures

Includes:

- Image-guided biopsy.
    
- Drain placement.
    
- Vascular interventions.
    

---

# 8. High-Level Workflow

Receive imaging request

↓

Validate order

↓

Apply clinical decision support

↓

Perform safety screening

↓

Authorize and schedule

↓

Prepare patient

↓

Acquire images

↓

Process images

↓

Radiologist interpretation

↓

Generate report

↓

Critical finding notification

↓

Clinical review

↓

Complete investigation

---

# 9. Detailed Process Steps

---

# Step 1 — Receive Radiology Order

Order contains:

- Patient details.
    
- Imaging modality.
    
- Clinical indication.
    
- Priority.
    

Status:

**Created → Submitted → Received**

---

# Step 2 — Validate Imaging Request

Validation includes:

## Patient Verification

- Correct patient.
    
- Correct encounter.
    

---

## Clinical Review

Checks:

- Indication provided.
    
- Appropriate imaging selected.
    

---

## Safety Review

Checks:

- Contrast requirement.
    
- Radiation risk.
    
- MRI safety.
    

---

# Step 3 — Apply Clinical Decision Support

System evaluates:

## Appropriateness

Provides:

- Recommended modality.
    
- Alternative imaging options.
    

---

## Safety

Checks:

- Previous imaging.
    
- Contrast risk.
    
- Renal function.
    

---

# Step 4 — Authorization Management

For selected studies:

May require:

- Insurance approval.
    
- Clinical approval.
    

Examples:

- MRI.
    
- PET scan.
    
- Advanced CT.
    

---

# Step 5 — Schedule Imaging Appointment

Scheduling includes:

- Modality availability.
    
- Equipment availability.
    
- Radiologist availability.
    
- Patient timing.
    

Information provided:

- Appointment date.
    
- Location.
    
- Preparation instructions.
    

---

# Step 6 — Patient Preparation

Preparation may include:

## General

- Identity verification.
    
- Consent confirmation.
    

---

## Contrast Studies

Requirements:

- Allergy assessment.
    
- Kidney function review.
    
- IV access.
    

---

## MRI

Checks:

- Metal implants.
    
- Devices.
    
- Safety questionnaire.
    

---

# Step 7 — Patient Transport and Reception

Activities:

- Patient arrival.
    
- Identity verification.
    
- Clinical confirmation.
    

---

# Step 8 — Image Acquisition

Radiology technologist performs:

- Positioning.
    
- Imaging protocol selection.
    
- Image capture.
    

Records:

- Equipment used.
    
- Parameters.
    
- Contrast details.
    

---

# Step 9 — Image Processing and Storage

Activities:

- Image reconstruction.
    
- Quality checks.
    
- PACS storage.
    

Status:

**Acquired → Processed → Available**

---

# Step 10 — Radiologist Interpretation

Radiologist reviews:

- Images.
    
- Clinical history.
    
- Previous studies.
    

Assessment:

- Findings.
    
- Impression.
    
- Recommendations.
    

---

# Step 11 — Generate Radiology Report

Report includes:

## Patient Information

- Identity.
    
- Encounter.
    

## Clinical Information

- Indication.
    

## Findings

- Imaging observations.
    

## Impression

- Diagnostic conclusion.
    

## Recommendations

- Further evaluation if required.
    

---

# Step 12 — Critical Finding Management

Critical findings include:

- Stroke.
    
- Pulmonary embolism.
    
- Internal bleeding.
    
- Malignancy requiring urgent action.
    

Actions:

- Immediate clinician notification.
    
- Communication documentation.
    
- Escalation tracking.
    

---

# Step 13 — Clinical Review

Ordering clinician evaluates:

- Imaging findings.
    
- Patient condition.
    
- Previous results.
    

Actions:

- Confirm diagnosis.
    
- Modify treatment.
    
- Request additional investigations.
    

---

# Step 14 — Follow-Up Imaging Management

Tracks:

- Repeat imaging.
    
- Disease progression.
    
- Treatment response.
    

---

# Step 15 — Investigation Closure

Final status:

- Completed.
    
- Reviewed.
    
- Clinical action recorded.
    

---

# 10. Decision Points

- Is imaging clinically required?
    
- Is selected modality appropriate?
    
- Is contrast safe?
    
- Is urgent imaging required?
    
- Are images diagnostically adequate?
    
- Are findings critical?
    
- Is additional imaging required?
    

---

# 11. Business Rules

- Imaging orders require clinical justification.
    
- Patient identity must be verified before imaging.
    
- Radiation exposure should be minimized.
    
- Contrast safety checks are mandatory.
    
- MRI safety screening is required.
    
- Images must be linked to correct patient records.
    
- Critical findings require documented communication.
    
- Reports must maintain audit history.
    

---

# 12. Exception Scenarios

- Incorrect patient preparation.
    
- Contrast reaction.
    
- Equipment failure.
    
- Patient unable to complete imaging.
    
- Poor image quality.
    
- Emergency imaging priority conflict.
    
- Missing clinical information.
    
- Critical result communication failure.
    

---

# 13. Outputs

Successful completion generates:

- Imaging Order Record
    
- Scheduling Record
    
- Patient Preparation Record
    
- Imaging Procedure Record
    
- Image Dataset
    
- Radiology Report
    
- Critical Finding Alert
    
- Clinical Review Record
    
- Follow-Up Plan
    
- Audit Trail
    

---

# 14. Systems Involved

- Radiology Information System (RIS)
    
- PACS
    
- EMR/EHR
    
- CPOE
    
- Clinical Decision Support System
    
- Scheduling System
    
- Contrast Management System
    
- Patient Portal
    
- AI Imaging Platform
    
- Analytics Platform
    
- Audit Service
    

---

# 15. Documents Generated

- Radiology Request Form
    
- Imaging Consent Record
    
- Safety Screening Form
    
- Radiology Report
    
- Critical Result Communication Note
    
- Imaging Procedure Record
    
- Follow-Up Recommendation
    

---

# 16. Notifications

## Ordering Clinician

- Imaging completion.
    
- Critical findings.
    

## Radiology Team

- New imaging requests.
    

## Patient

- Appointment details.
    
- Preparation instructions.
    
- Result availability.
    

## Emergency/ICU Team

- Urgent imaging findings.
    

## Specialist Team

- Relevant diagnostic results.
    

---

# 17. KPIs

## Clinical Performance

- Diagnostic accuracy.
    
- Report turnaround time.
    
- Critical result communication time.
    

---

## Operational Performance

- Imaging utilization.
    
- Appointment wait time.
    
- Equipment utilization.
    
- Cancellation rate.
    

---

## Quality Performance

- Repeat imaging rate.
    
- Reporting error rate.
    
- Contrast reaction rate.
    
- Patient safety incidents.
    

---

# 18. Pain Points (Current State)

- Imaging requests lack clinical context.
    
- Scheduling delays impact treatment.
    
- Duplicate imaging increases cost.
    
- Reports may not reach clinicians quickly.
    
- Image data exists separately from clinical records.
    
- Critical findings require manual escalation.
    
- Radiology workload balancing is difficult.
    

---

# 19. UX Opportunities

## Radiology Command Dashboard

Displays:

- Pending imaging requests.
    
- Scheduled studies.
    
- Reporting status.
    
- Critical findings.
    

---

## Intelligent Imaging Ordering Assistant

Provides:

- Appropriate modality recommendations.
    
- Previous imaging comparison.
    
- Duplicate imaging alerts.
    

---

## Imaging Timeline

Shows:

- Ordered.
    
- Scheduled.
    
- Performed.
    
- Reported.
    
- Reviewed.
    

---

## AI Radiology Assistance

Supports:

- Image analysis.
    
- Abnormality detection.
    
- Report assistance.
    

---

## Patient Imaging Portal

Provides:

- Appointment details.
    
- Preparation instructions.
    
- Reports.
    
- Image access.
    

---

# 20. Future Automation Opportunities

- AI-assisted image interpretation.
    
- Automated abnormality detection.
    
- Predictive imaging recommendations.
    
- Automated report generation support.
    
- Smart scheduling optimization.
    
- Radiation dose optimization.
    
- Critical finding automation.
    
- Image-based clinical decision support.
    
- Predictive disease detection.
    

---

# Interoperability Standards

HL7 FHIR resources:

- **ServiceRequest**
    
- **ImagingStudy**
    
- **DiagnosticReport**
    
- **Observation**
    
- **Procedure**
    
- **Patient**
    
- **Encounter**
    
- **Condition**
    
- **Task**
    
- **Communication**
    
- **Device**
    
- **Provenance**
    

---

# Enterprise Design Note

**Radiology Investigation Management should function as the imaging intelligence backbone of Clinical Diagnostics & Therapeutics, transforming clinical questions into actionable diagnostic insights through safe, efficient, and integrated imaging workflows.**

The service should govern:

- Imaging ordering.
    
- Clinical validation.
    
- Patient preparation.
    
- Image acquisition.
    
- Image management.
    
- Radiologist interpretation.
    
- Critical result communication.
    
- Clinical integration.
    

It should integrate with:

- Diagnostic Order Management.
    
- Laboratory Investigation Management.
    
- Clinical Decision Support.
    
- Surgical Planning.
    
- Emergency Care.
    
- ICU Management.
    
- Oncology Care.
    

A mature radiology capability enables precision diagnosis by combining advanced imaging technology, AI-assisted interpretation, structured reporting, and seamless clinical integration.

By leveraging HL7 FHIR resources such as **ServiceRequest**, **ImagingStudy**, **DiagnosticReport**, **Observation**, **Procedure**, **Patient**, **Encounter**, **Condition**, **Task**, **Communication**, **Device**, and **Provenance**, this capability provides a scalable, interoperable, and governance-driven framework for enterprise radiology investigation management.