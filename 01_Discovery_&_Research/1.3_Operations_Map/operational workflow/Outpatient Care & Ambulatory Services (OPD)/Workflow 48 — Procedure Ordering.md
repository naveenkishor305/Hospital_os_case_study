# 1. Workflow Overview

## Purpose

The Procedure Ordering workflow enables authorized clinicians to request, validate, manage, and track diagnostic, therapeutic, and interventional procedures during a patient's clinical encounter. It ensures that procedure requests are clinically appropriate, standardized, electronically transmitted, and coordinated with procedural departments while supporting patient safety, regulatory compliance, resource planning, and efficient procedural care.

---

# 2. Business Objectives

- Standardize procedure ordering.
    
- Improve patient safety.
    
- Support evidence-based procedural care.
    
- Reduce inappropriate procedures.
    
- Optimize procedural resource utilization.
    
- Improve interdisciplinary coordination.
    
- Reduce duplicate procedure requests.
    
- Enable electronic interoperability.
    
- Support regulatory compliance.
    
- Improve procedural turnaround time.
    

---

# 3. Workflow Trigger

The workflow begins whenever a clinician determines that a patient requires a diagnostic or therapeutic procedure.

Possible triggers include:

- Physician consultation.
    
- Specialist consultation.
    
- Clinical Decision Support recommendation.
    
- Follow-up visit.
    
- Hospital admission.
    
- Emergency assessment.
    
- Chronic disease management.
    
- Post-diagnostic evaluation.
    
- Pre-operative planning.
    

---

# 4. Actors

## Primary Actors

- Physician
    
- Specialist Physician
    
- Surgeon
    
- Interventional Radiologist
    
- Cardiologist
    
- Gastroenterologist
    
- Nurse Practitioner
    
- Physician Assistant
    

---

## Supporting Clinical Actors

- Procedure Nurse
    
- Anesthesiologist (where applicable)
    
- Procedural Specialist
    
- Operating Theatre Coordinator
    
- Endoscopy Coordinator
    

---

## Supporting Systems

- Order Management Service
    
- Procedure Management Service
    
- EMR/EHR
    
- Clinical Decision Support (CDS)
    
- Scheduling Service
    
- Billing System
    
- Insurance Management Service
    
- Consent Management Service
    
- Notification Service
    

---

## Administrative Actors

- Procedure Coordinator
    
- Scheduling Administrator
    
- Billing Department
    
- Health Information Management (HIM)
    

---

# 5. Preconditions

- Active clinical encounter exists.
    
- Patient identity has been verified.
    
- Authorized clinician is available.
    
- Procedure catalog is configured.
    
- Required procedural services are available.
    
- Clinical indication is documented.
    
- Required insurance or authorization rules are available.
    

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
    
- Ordering Clinician
    

---

## Clinical Information

- Chief Complaint
    
- Diagnoses
    
- Clinical Notes
    
- Vital Signs
    
- Laboratory Results
    
- Imaging Results
    
- Medication History
    
- Allergy Profile
    
- Previous Procedures
    
- Relevant Comorbidities
    

---

## Procedure Order Information

- Requested Procedure
    
- Clinical Indication
    
- Procedure Priority
    
- Laterality (if applicable)
    
- Anesthesia Requirement
    
- Sedation Requirement
    
- Patient Preparation Requirements
    
- Special Equipment Requirements
    
- Special Clinical Notes
    

---

# 7. High-Level Workflow

Determine procedural need

↓

Select procedure

↓

Document clinical indication

↓

Validate procedure request

↓

Perform clinical safety checks

↓

Obtain required approvals

↓

Generate procedure order

↓

Transmit to Procedure Management Service

↓

Track procedure order lifecycle

↓

Workflow completed

---

# 8. Detailed Process Steps

### Step 1

The clinician determines that a diagnostic or therapeutic procedure is clinically indicated based on the patient's evaluation.

---

### Step 2

The clinician selects the required procedure from the enterprise procedure catalog.

Examples include:

- Colonoscopy
    
- Upper GI Endoscopy
    
- Bronchoscopy
    
- Cardiac Catheterization
    
- Dialysis
    
- Bone Marrow Biopsy
    
- Skin Biopsy
    
- Lumbar Puncture
    
- Blood Transfusion
    
- Joint Injection
    
- Central Venous Catheter Insertion
    

Procedure bundles and specialty-specific order sets may also be selected.

---

### Step 3

The clinician documents the clinical indication supporting the procedure request.

Examples include:

- Diagnostic evaluation
    
- Therapeutic intervention
    
- Disease monitoring
    
- Cancer staging
    
- Symptom relief
    
- Follow-up treatment
    

---

### Step 4

The Order Management Service validates the procedure request.

Validation includes:

- Procedure availability
    
- Duplicate procedure detection
    
- Clinical indication completeness
    
- Required prerequisites
    
- Equipment availability (where applicable)
    
- Order completeness
    

---

### Step 5

Clinical Decision Support evaluates the requested procedure.

Examples include:

- Guideline compliance
    
- Duplicate procedure alerts
    
- Contraindications
    
- Medication-related risks
    
- Anticoagulation review
    
- Allergy considerations
    
- Required laboratory prerequisites
    
- Required imaging prerequisites
    

---

### Step 6

Required organizational workflows are initiated where applicable.

These may include:

- Insurance authorization
    
- Procedure approval
    
- Pre-procedure consent
    
- Anesthesia assessment
    
- Pre-operative evaluation
    
- Infection screening
    
- Blood availability checks
    

---

### Step 7

The validated procedure order is electronically transmitted to the Procedure Management Service.

The transmitted order includes:

- Patient identifiers
    
- Clinical indication
    
- Requested procedure
    
- Priority
    
- Preparation requirements
    
- Special equipment requests
    
- Ordering clinician
    

---

### Step 8

The procedure order enters the enterprise lifecycle.

Typical statuses include:

- Ordered
    
- Awaiting Approval
    
- Awaiting Scheduling
    
- Scheduled
    
- Patient Prepared
    
- Ready for Procedure
    
- In Progress
    
- Completed
    
- Cancelled
    

Workflow completed.

---

# 9. Decision Points

- Active encounter verified?
    
- Procedure available?
    
- Clinical indication documented?
    
- Duplicate procedure detected?
    
- Consent required?
    
- Anesthesia required?
    
- Insurance authorization required?
    
- Clinical prerequisites completed?
    
- Order successfully transmitted?
    

---

# 10. Business Rules

- Every procedure order must be associated with an active clinical encounter and an authorized ordering clinician.
    
- Procedures shall be selected from the organization's standardized procedure catalog.
    
- Clinical indications must be documented before procedure submission.
    
- Clinical Decision Support shall evaluate procedure appropriateness, contraindications, medication-related risks, and prerequisite requirements before order approval.
    
- Procedures requiring informed consent, anesthesia, or specialized preparation shall not progress to scheduling until prerequisite workflows are completed.
    
- Every procedure order shall maintain a complete lifecycle with traceable status transitions from creation through completion or cancellation.
    
- All procedure orders, approvals, modifications, and cancellations must be fully auditable.
    

---

# 11. Exception Scenarios

- Requested procedure unavailable.
    
- Duplicate procedure detected.
    
- Clinical indication missing.
    
- Insurance authorization denied.
    
- Consent declined by the patient.
    
- Required laboratory or imaging prerequisites incomplete.
    
- Procedure service temporarily unavailable.
    
- Communication failure between systems.
    
- Clinician cancels the procedure.
    
- Emergency procedure bypasses routine approval workflow according to organizational policy.
    

---

# 12. Outputs

Successful completion generates:

- Procedure Order
    
- Electronic Procedure Requisition
    
- Procedure Order Status Record
    
- Procedure Order Audit Log
    

---

# 13. Systems Involved

- Order Management Service
    
- Procedure Management Service
    
- EMR/EHR
    
- Clinical Decision Support (CDS)
    
- Scheduling Service
    
- Consent Management Service
    
- Billing System
    
- Insurance Management Service
    
- Notification Service
    
- Audit Service
    

---

# 14. Documents Generated

- Procedure Order
    
- Procedure Requisition
    
- Procedure Preparation Instructions
    
- Procedure Order Audit Log
    

---

# 15. Notifications

### Patient

- Procedure Ordered
    
- Preparation Instructions
    
- Consent Required
    
- Procedure Appointment Details (after scheduling)
    

### Procedure Department

- New Procedure Request
    
- STAT Procedure Notification
    
- Special Equipment or Preparation Requirements
    

### Physician

- Procedure Order Accepted
    
- Procedure Order Rejected
    
- Authorization Status
    
- Procedure Cancellation Confirmation
    

### Scheduling Team

- Procedure Scheduling Request
    
- Resource Allocation Required
    

---

# 16. KPIs

- Procedure Order Completion Rate
    
- Duplicate Procedure Prevention Rate
    
- Average Procedure Order Entry Time
    
- Order Transmission Success Rate
    
- Order-to-Scheduling Time
    
- Order-to-Procedure Time
    
- Procedure Cancellation Rate
    
- Authorization Turnaround Time
    
- STAT Procedure Response Time
    
- Procedure Order Accuracy Rate
    

---

# 17. Pain Points (Current State)

- Procedure requests often lack sufficient clinical justification, delaying review and scheduling.
    
- Required prerequisites such as laboratory tests, imaging, consent, or anticoagulation management may be identified too late.
    
- Manual coordination between clinicians, scheduling teams, and procedural departments leads to delays.
    
- Duplicate procedure requests increase costs and patient inconvenience.
    
- Limited visibility into procedure order status results in repeated follow-up communications.
    
- Insurance authorization and administrative approvals interrupt clinical workflows.
    
- Inconsistent procedure catalogs across departments create ordering confusion.
    

---

# 18. UX Opportunities

- Intelligent procedure search supporting natural language, abbreviations, synonyms, and specialty-specific favorites.
    
- Specialty-specific procedure order sets and evidence-based clinical pathways.
    
- Dynamic order forms that request only the information relevant to the selected procedure.
    
- Inline display of prerequisite requirements such as laboratory tests, imaging, anticoagulation management, fasting instructions, and consent status.
    
- Visual order lifecycle tracking from **Ordered** through **Completed**.
    
- Integrated preparation checklists for clinicians and patients.
    
- One-click initiation of related workflows such as consent, anesthesia evaluation, or pre-procedure testing.
    
- Mobile-friendly ordering interface for inpatient, outpatient, and emergency settings.
    

---

# 19. Future Automation Opportunities

- AI-assisted procedure recommendations based on diagnoses, symptoms, imaging findings, laboratory results, and evidence-based clinical pathways.
    
- Intelligent identification of missing prerequisites before order submission.
    
- Automatic generation of personalized patient preparation instructions based on the ordered procedure.
    
- Predictive scheduling using procedure duration, equipment availability, clinician availability, and patient priority.
    
- AI-powered prioritization of urgent procedures based on clinical acuity.
    
- Integration with robotic surgery, interventional suites, and smart operating room platforms for seamless workflow orchestration.
    
- Enterprise analytics monitoring procedure utilization, waiting times, cancellation reasons, outcomes, and resource utilization.
    
- Predictive models identifying patients at increased procedural risk to support early multidisciplinary planning.
    

---

# Enterprise Design Note

**Procedure Ordering should be implemented as a dedicated capability within the centralized Enterprise Order Management Service rather than within Physician Consultation or the Procedure Management Service.** The Enterprise Order Management Service governs the ordering lifecycle, while the Procedure Management Service is responsible for scheduling, preparation, execution, documentation, and post-procedure coordination.

The Enterprise Order Management Service should be responsible for:

- Managing the complete lifecycle of procedure orders from creation, validation, authorization, transmission, tracking, modification, and cancellation.
    
- Providing a standardized enterprise procedure catalog with configurable order sets, priorities, preparation requirements, and specialty-specific workflows.
    
- Integrating with Clinical Decision Support to evaluate procedure appropriateness, contraindications, prerequisite investigations, medication risks, and organizational policies before order submission.
    
- Coordinating with Consent Management, Scheduling, Anesthesia, Billing, Insurance, and Procedure Management services to ensure all prerequisite workflows are completed before execution.
    
- Transmitting validated procedure orders to the Procedure Management Service and synchronizing order status with the EMR/EHR throughout the procedure lifecycle.
    
- Maintaining comprehensive audit trails, electronic signatures, version history, and interoperability across all enterprise clinical systems.
    

By implementing Procedure Ordering as a dedicated enterprise capability within the Enterprise Order Management Service, the healthcare ERP establishes a standardized, interoperable, and scalable framework for procedural care that improves patient safety, streamlines multidisciplinary coordination, optimizes procedural resource utilization, reduces delays, and provides a strong foundation for future AI-assisted procedural planning and workflow automation.