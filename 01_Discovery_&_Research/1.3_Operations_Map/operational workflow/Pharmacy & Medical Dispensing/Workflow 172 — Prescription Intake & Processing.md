
## Capability Area: Pharmacy & Medical Dispensing

---

# 1. Workflow Overview

## Purpose

The **Prescription Intake & Processing** workflow manages the complete lifecycle of receiving, capturing, validating, prioritizing, and preparing medication prescriptions for pharmacy review and dispensing.

It ensures that every prescription entering the pharmacy ecosystem is accurately captured, linked to the correct patient, verified for completeness, and routed through appropriate clinical and operational workflows before medication dispensing.

The workflow represents:

**Prescription Creation → Prescription Receipt → Data Capture → Validation → Prioritization → Clinical Review Routing → Dispensing Preparation**

---

# 2. Business Objectives

## Patient Safety Objectives

- Ensure prescriptions are accurately captured.
    
- Prevent wrong-patient medication processing.
    
- Reduce transcription errors.
    
- Detect incomplete prescriptions early.
    
- Prevent unauthorized medication dispensing.
    

---

## Clinical Objectives

- Ensure prescribed therapy information is complete.
    
- Enable pharmacist clinical review.
    
- Support safe medication decision-making.
    
- Preserve prescription intent.
    

---

## Operational Objectives

- Improve prescription processing efficiency.
    
- Reduce pharmacy turnaround time.
    
- Standardize prescription workflows.
    
- Enable workload prioritization.
    
- Improve pharmacy service quality.
    

---

## Governance Objectives

- Maintain prescription traceability.
    
- Support legal compliance.
    
- Maintain prescription history.
    
- Enable audit and reporting.
    

---

# 3. Workflow Trigger

The workflow begins when:

## Electronic Prescription Received

Sources:

- Physician order entry.
    
- EMR/EHR.
    
- CPOE system.
    
- Patient portal.
    
- E-prescribing network.
    

---

## Manual Prescription Submitted

Sources:

- Paper prescription.
    
- Scanned prescription.
    
- External referral prescription.
    

---

## Discharge Medication Prescription Created

Examples:

- Hospital discharge medications.
    
- Follow-up prescriptions.
    

---

## Refill Request Received

Sources:

- Patient request.
    
- Pharmacy request.
    
- Automated refill system.
    

---

## Transfer Prescription Received

Examples:

- Inter-facility transfer.
    
- External pharmacy transfer.
    

---

# 4. Actors

## Primary Actors

---

# Prescribing Physician

Responsibilities:

- Create prescription.
    
- Specify medication instructions.
    
- Provide clinical indication.
    

---

# Pharmacist

Responsibilities:

- Receive prescription.
    
- Validate prescription completeness.
    
- Perform clinical review.
    
- Approve processing.
    

---

# Pharmacy Technician

Responsibilities:

- Enter prescription data.
    
- Prepare medication workflow.
    
- Manage operational processing.
    

---

# Supporting Clinical Actors

- Nurse.
    
- Care coordinator.
    
- Specialist physician.
    
- Clinical pharmacist.
    

---

# Operational Actors

- Pharmacy manager.
    
- Billing team.
    
- Insurance coordinator.
    
- Inventory team.
    

---

# Supporting Systems

- Pharmacy Information System (PIS)
    
- EMR/EHR
    
- CPOE System
    
- e-Prescribing Platform
    
- Patient Management System
    
- Medication Database
    
- Clinical Decision Support System
    
- Insurance System
    
- Inventory Management System
    
- Audit System
    

---

# 5. Preconditions

Before prescription intake:

- Patient identity exists or can be created.
    
- Prescription source is authorized.
    
- Medication information is available.
    
- Pharmacy system is operational.
    

---

# 6. Inputs

## Patient Information

Includes:

- Patient identity.
    
- Age.
    
- Gender.
    
- Contact information.
    
- Allergies.
    
- Medical record number.
    

---

## Prescriber Information

Includes:

- Provider identity.
    
- License information.
    
- Department.
    
- Contact details.
    

---

## Prescription Details

Includes:

- Prescription date.
    
- Medication name.
    
- Strength.
    
- Dose.
    
- Route.
    
- Frequency.
    
- Duration.
    
- Quantity.
    
- Refills.
    

---

## Clinical Information

Includes:

- Diagnosis.
    
- Treatment indication.
    
- Patient conditions.
    
- Relevant notes.
    

---

## Insurance Information

Includes:

- Coverage details.
    
- Authorization requirements.
    
- Payment information.
    

---

# 7. Prescription Intake Sources

---

# A. Electronic Prescription Intake

## Sources

- CPOE.
    
- EMR.
    
- eRx networks.
    

Advantages:

- Structured data.
    
- Reduced errors.
    
- Faster processing.
    

---

# B. Paper Prescription Intake

Includes:

- Manual review.
    
- Data entry.
    
- Document scanning.
    

---

# C. Discharge Prescription Intake

Includes:

- Medication reconciliation.
    
- Discharge medication list.
    
- Patient counseling preparation.
    

---

# D. Refill Prescription Intake

Includes:

- Previous prescription review.
    
- Refill eligibility.
    
- Provider authorization.
    

---

# E. External Prescription Intake

Includes:

- Outside providers.
    
- Transfer pharmacies.
    
- Referral prescriptions.
    

---

# 8. High-Level Workflow

Receive prescription

↓

Identify patient

↓

Capture prescription details

↓

Validate prescription completeness

↓

Check prescription authenticity

↓

Classify priority

↓

Route for pharmacist review

↓

Prepare dispensing workflow

---

# 9. Detailed Process Steps

---

# Step 1 — Receive Prescription

System captures:

## Source

Examples:

- Physician.
    
- Patient.
    
- External pharmacy.
    

---

## Timestamp

Records:

- Date.
    
- Time received.
    

---

## Submission Method

Examples:

- Electronic.
    
- Manual.
    
- Scanned.
    

---

# Step 2 — Authenticate Prescription Source

Verification includes:

- Prescriber identity.
    
- Authorization status.
    
- Prescription validity.
    
- Digital signature verification.
    

---

# Step 3 — Identify Patient

Patient matching includes:

- Name.
    
- Date of birth.
    
- Medical record number.
    
- Contact information.
    

---

## Duplicate Patient Detection

Checks:

- Existing patient records.
    
- Duplicate profiles.
    

---

# Step 4 — Capture Prescription Data

Data entry includes:

## Medication Information

- Drug name.
    
- Formulation.
    
- Strength.
    

---

## Administration Instructions

- Dose.
    
- Route.
    
- Frequency.
    
- Duration.
    

---

## Supply Information

- Quantity.
    
- Refills.
    

---

# Step 5 — Validate Prescription Completeness

System checks:

## Required Fields

- Patient details.
    
- Prescriber details.
    
- Medication.
    
- Dose.
    
- Instructions.
    

---

## Clinical Completeness

Checks:

- Missing dosage.
    
- Invalid frequency.
    
- Missing duration.
    

---

# Step 6 — Verify Medication Information

System validates:

- Drug existence.
    
- Formulation.
    
- Strength.
    
- Availability.
    

---

# Step 7 — Classify Prescription Priority

Priority levels:

---

## Emergency

Examples:

- ICU medications.
    
- Emergency department orders.
    

---

## Urgent

Examples:

- Same-day treatment.
    

---

## Routine

Examples:

- Chronic medications.
    

---

## Scheduled

Examples:

- Future prescriptions.
    

---

# Step 8 — Check Prescription Status

Possible statuses:

- Received.
    
- Pending validation.
    
- In review.
    
- Approved.
    
- Rejected.
    
- On hold.
    
- Cancelled.
    
- Completed.
    

---

# Step 9 — Route for Clinical Review

Prescription forwarded to:

- Pharmacist.
    
- Clinical pharmacist.
    
- Specialist pharmacist.
    

Triggers:

- High-risk medication.
    
- Controlled drug.
    
- Pediatric medication.
    
- Oncology medication.
    
- Drug interaction risk.
    

---

# Step 10 — Insurance and Authorization Check

Checks:

- Coverage.
    
- Prior authorization.
    
- Formulary restrictions.
    

---

# Step 11 — Inventory Availability Check

Checks:

- Stock availability.
    
- Alternative medications.
    
- Procurement requirement.
    

---

# Step 12 — Prepare Dispensing Queue

Creates:

- Dispensing task.
    
- Priority.
    
- Assigned pharmacy staff.
    

---

# Step 13 — Notify Relevant Teams

Notifications:

## Pharmacist

- Prescription awaiting review.
    

## Pharmacy Technician

- Preparation required.
    

## Physician

- Clarification needed.
    

## Patient

- Prescription status.
    

---

# Step 14 — Maintain Prescription Record

Stores:

- Original prescription.
    
- Processing history.
    
- Actions performed.
    
- User activity.
    

---

# 10. Decision Points

- Is prescription valid?
    
- Is patient correctly identified?
    
- Is prescription complete?
    
- Is pharmacist review required?
    
- Is authorization required?
    
- Is medication available?
    
- Can prescription proceed to dispensing?
    

---

# 11. Business Rules

- Every prescription must have identifiable patient and prescriber information.
    
- Medication details must be complete before processing.
    
- Controlled substances require additional verification.
    
- High-risk medications require pharmacist review.
    
- Prescription modifications require documentation.
    
- All prescription activities require audit tracking.
    
- Duplicate prescriptions must be identified.
    

---

# 12. Exception Scenarios

## Missing Prescription Information

Examples:

- Missing dose.
    
- Missing frequency.
    
- Missing duration.
    

Action:

- Hold prescription.
    
- Request clarification.
    

---

## Invalid Prescriber

Action:

- Reject prescription.
    
- Notify pharmacy supervisor.
    

---

## Duplicate Prescription

Action:

- Flag for review.
    

---

## Medication Unavailable

Action:

- Suggest alternative.
    
- Initiate procurement.
    

---

## Insurance Authorization Failure

Action:

- Notify patient/provider.
    

---

# 13. Outputs

Successful completion generates:

- Prescription Intake Record
    
- Verified Prescription Record
    
- Patient Medication Request
    
- Pharmacy Processing Task
    
- Authorization Request
    
- Clarification Request
    
- Dispensing Queue Entry
    
- Audit Trail
    

---

# 14. Systems Involved

- Pharmacy Information System
    
- EMR/EHR
    
- CPOE
    
- e-Prescribing Platform
    
- Clinical Decision Support System
    
- Medication Database
    
- Insurance System
    
- Inventory Management System
    
- Patient Portal
    
- Audit System
    

---

# 15. Documents Generated

- Prescription Receipt Record
    
- Prescription Verification Note
    
- Prescription Clarification Request
    
- Authorization Documentation
    
- Processing History Report
    

---

# 16. Notifications

## Pharmacist

- New prescription received.
    
- Review required.
    

---

## Physician

- Prescription clarification needed.
    
- Authorization issue.
    

---

## Patient

- Prescription received.
    
- Processing status.
    

---

## Pharmacy Manager

- Priority prescription.
    
- Workflow delay.
    

---

# 17. KPIs

## Safety KPIs

- Prescription error rate.
    
- Incorrect patient match rate.
    
- Verification compliance.
    

---

## Operational KPIs

- Prescription processing time.
    
- Queue waiting time.
    
- Turnaround time.
    

---

## Clinical KPIs

- Pharmacist review completion.
    
- Clarification rate.
    
- High-risk prescription identification.
    

---

## Patient Experience KPIs

- Prescription fulfillment time.
    
- Status communication.
    
- Patient satisfaction.
    

---

# 18. Pain Points (Current State)

- Manual prescription entry causes errors.
    
- Prescription sources are fragmented.
    
- Missing information delays dispensing.
    
- Verification depends heavily on manual review.
    
- Patients lack prescription visibility.
    
- Pharmacy workload balancing is difficult.
    

---

# 19. UX Opportunities

## Prescription Processing Dashboard

Displays:

- Incoming prescriptions.
    
- Priority.
    
- Status.
    
- Pending actions.
    

---

## Pharmacist Review Workspace

Displays:

- Patient history.
    
- Current medications.
    
- Allergies.
    
- Prescription details.
    

---

## AI Prescription Assistant

Supports:

- Data extraction.
    
- Error detection.
    
- Missing information identification.
    
- Risk prioritization.
    

---

## Patient Prescription Tracking Portal

Provides:

- Prescription status.
    
- Estimated completion.
    
- Communication.
    

---

## Smart Pharmacy Queue Management

Supports:

- Priority routing.
    
- Workload balancing.
    
- Turnaround optimization.
    

---

# 20. Future Automation Opportunities

- AI prescription data extraction.
    
- Automated prescription validation.
    
- Smart patient matching.
    
- Predictive workload management.
    
- Automated authorization processing.
    
- Intelligent prescription prioritization.
    
- Voice-based prescription entry.
    
- Digital prescription verification.
    

---

# Interoperability Standards

HL7 FHIR Resources:

- **MedicationRequest**
    
- **Medication**
    
- **Patient**
    
- **Practitioner**
    
- **Organization**
    
- **PractitionerRole**
    
- **Encounter**
    
- **Coverage**
    
- **Claim**
    
- **Task**
    
- **DetectedIssue**
    
- **Communication**
    
- **Provenance**
    

---

# Enterprise Design Note

**Prescription Intake & Processing should function as the entry and orchestration layer of Pharmacy & Medical Dispensing, ensuring every medication request is accurately captured, validated, prioritized, and safely transitioned into dispensing workflows.**

The service should govern:

- Prescription receipt.
    
- Data capture.
    
- Patient identification.
    
- Prescription validation.
    
- Authorization handling.
    
- Pharmacy routing.
    
- Processing traceability.
    

It should integrate with:

- Medication Prescription Management.
    
- Medication Verification & Safety Checking.
    
- Medication Dispensing Management.
    
- Medication Reconciliation.
    
- Inventory Management.
    
- Clinical Decision Support.
    

A mature prescription intake capability transforms pharmacy operations from manual order handling into an intelligent medication processing ecosystem by combining structured prescription capture, automated validation, clinical intelligence, and end-to-end traceability.

By leveraging HL7 FHIR resources such as **MedicationRequest**, **Medication**, **Patient**, **Practitioner**, **Organization**, **PractitionerRole**, **Encounter**, **Coverage**, **Claim**, **Task**, **DetectedIssue**, **Communication**, and **Provenance**, this capability provides a scalable, interoperable, and governance-driven framework for enterprise prescription intake and processing.