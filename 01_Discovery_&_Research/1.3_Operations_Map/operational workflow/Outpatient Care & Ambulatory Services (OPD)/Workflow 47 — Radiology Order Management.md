# 1. Workflow Overview

## Purpose

The Radiology Order Management workflow enables authorized clinicians to request, validate, manage, and track diagnostic imaging investigations during a patient's clinical encounter. It ensures imaging requests are clinically appropriate, standardized, electronically transmitted, and coordinated with radiology services while supporting patient safety, resource utilization, regulatory compliance, and efficient imaging operations.

---

# 2. Business Objectives

- Standardize radiology ordering.
    
- Improve diagnostic accuracy.
    
- Reduce unnecessary imaging.
    
- Improve patient safety.
    
- Support evidence-based imaging practices.
    
- Optimize radiology resource utilization.
    
- Reduce duplicate imaging studies.
    
- Enable interoperability.
    
- Support regulatory compliance.
    
- Improve imaging turnaround time.
    

---

# 3. Workflow Trigger

The workflow begins whenever a clinician determines that diagnostic imaging is required.

Possible triggers include:

- Physician consultation.
    
- Specialist consultation.
    
- Emergency assessment.
    
- Follow-up visit.
    
- Clinical Decision Support recommendation.
    
- Chronic disease monitoring.
    
- Trauma evaluation.
    
- Pre-operative assessment.
    
- Post-procedure evaluation.
    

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

- Radiologist (protocol review where applicable)
    
- Nurse
    
- Radiology Technologist
    

---

## Supporting Systems

- Order Management Service
    
- Radiology Information System (RIS)
    
- Picture Archiving and Communication System (PACS)
    
- EMR/EHR
    
- Clinical Decision Support (CDS)
    
- Billing System
    
- Insurance Management Service
    
- Medical Terminology Service
    
- Notification Service
    

---

## Administrative Actors

- Radiology Administrator
    
- Scheduling Coordinator
    
- Billing Department
    
- Health Information Management (HIM)
    

---

# 5. Preconditions

- Active clinical encounter exists.
    
- Patient identity has been verified.
    
- Authorized ordering clinician is available.
    
- Imaging catalog is configured.
    
- Radiology services are available.
    
- Contrast allergy status has been verified (when applicable).
    
- Required insurance or authorization rules are available.
    

---

# 6. Inputs

## Patient Information

- UHID / MRN
    
- Patient Name
    
- Age
    
- Gender
    
- Date of Birth
    
- Pregnancy Status (where applicable)
    

---

## Encounter Information

- Encounter ID
    
- Visit Type
    
- Department
    
- Specialty
    
- Ordering Physician
    

---

## Clinical Information

- Chief Complaint
    
- Diagnoses
    
- Clinical Notes
    
- Vital Signs
    
- Previous Imaging Studies
    
- Laboratory Results
    
- Medication History
    
- Allergy Profile
    

---

## Imaging Order Information

- Requested Imaging Study
    
- Body Region
    
- Imaging Modality
    
- Clinical Indication
    
- Priority
    
- Contrast Requirement
    
- Sedation Requirement
    
- Patient Preparation Instructions
    
- Special Clinical Notes
    

---

# 7. High-Level Workflow

Determine imaging requirement

↓

Select imaging study

↓

Document clinical indication

↓

Validate imaging request

↓

Perform clinical safety checks

↓

Obtain approvals (if required)

↓

Generate radiology order

↓

Transmit order to RIS

↓

Track order lifecycle

↓

Workflow completed

---

# 8. Detailed Process Steps

### Step 1

The clinician determines that diagnostic imaging is clinically indicated based on patient assessment.

---

### Step 2

The clinician selects the required imaging investigation from the enterprise imaging catalog.

Examples include:

- X-ray
    
- CT Scan
    
- MRI
    
- Ultrasound
    
- Mammography
    
- Fluoroscopy
    
- PET-CT
    
- Bone Density Scan
    
- Nuclear Medicine Study
    

Specialty-specific imaging order sets may also be selected.

---

### Step 3

The clinician documents the clinical indication supporting the imaging request.

Examples include:

- Suspected fracture
    
- Stroke evaluation
    
- Tumor staging
    
- Abdominal pain
    
- Chronic back pain
    
- Follow-up imaging
    
- Trauma assessment
    

---

### Step 4

The Order Management Service validates the imaging request.

Validation includes:

- Imaging availability
    
- Duplicate imaging detection
    
- Required clinical indication
    
- Body part consistency
    
- Modality compatibility
    
- Order completeness
    

---

### Step 5

Clinical Decision Support evaluates the order.

Examples include:

- Imaging appropriateness guidelines
    
- Duplicate imaging warnings
    
- Radiation exposure recommendations
    
- Contrast safety checks
    
- Pregnancy safety alerts
    
- Required prerequisite investigations
    

---

### Step 6

Where required, approvals or authorizations are obtained.

Examples include:

- Insurance authorization
    
- High-cost imaging approval
    
- Radiologist protocol review
    
- Organizational approval policies
    

---

### Step 7

The validated imaging order is electronically transmitted to the Radiology Information System (RIS).

The transmitted information includes:

- Patient identifiers
    
- Clinical indication
    
- Requested study
    
- Priority
    
- Contrast requirements
    
- Preparation instructions
    
- Ordering physician
    

---

### Step 8

The imaging order enters the enterprise order lifecycle.

Typical statuses include:

- Ordered
    
- Awaiting Scheduling
    
- Scheduled
    
- Patient Arrived
    
- In Progress
    
- Completed
    
- Report Pending
    
- Report Finalized
    
- Cancelled
    

Workflow completed.

---

# 9. Decision Points

- Active encounter verified?
    
- Imaging study available?
    
- Clinical indication documented?
    
- Duplicate imaging detected?
    
- Contrast required?
    
- Pregnancy safety check required?
    
- Insurance approval required?
    
- Radiologist protocol approval required?
    
- Order successfully transmitted to RIS?
    

---

# 10. Business Rules

- Every radiology order must be associated with an active clinical encounter and an authorized ordering clinician.
    
- Imaging studies shall be selected from the organization's standardized imaging catalog.
    
- Clinical indications must be documented whenever required by organizational policy or regulatory standards.
    
- Clinical Decision Support shall evaluate imaging appropriateness, duplicate imaging, radiation exposure, and contrast-related risks before order submission.
    
- Contrast-enhanced imaging requires documented allergy verification and any required renal function assessment according to organizational policy.
    
- Every imaging order shall maintain a complete lifecycle with traceable status transitions until completion or cancellation.
    
- All radiology orders, approvals, modifications, and cancellations must be fully auditable.
    

---

# 11. Exception Scenarios

- Requested imaging modality unavailable.
    
- Duplicate imaging detected.
    
- Pregnancy contraindication identified.
    
- Contrast allergy detected.
    
- Abnormal renal function preventing contrast administration.
    
- Insurance authorization denied.
    
- RIS communication failure.
    
- Order rejected by RIS.
    
- Clinician cancels the order.
    
- Network interruption requiring manual requisition.
    

---

# 12. Outputs

Successful completion generates:

- Radiology Order
    
- Electronic Imaging Requisition
    
- Imaging Order Status Record
    
- Radiology Order Audit Log
    

---

# 13. Systems Involved

- Order Management Service
    
- Radiology Information System (RIS)
    
- Picture Archiving and Communication System (PACS)
    
- EMR/EHR
    
- Clinical Decision Support (CDS)
    
- Billing System
    
- Insurance Management Service
    
- Medical Terminology Service
    
- Notification Service
    
- Audit Service
    

---

# 14. Documents Generated

- Radiology Order
    
- Imaging Requisition
    
- Imaging Order Status Record
    
- Radiology Order Audit Log
    

---

# 15. Notifications

### Patient

- Imaging Order Created
    
- Preparation Instructions
    
- Appointment Details (if scheduled)
    
- Contrast Preparation Instructions (if applicable)
    

### Radiology Department

- New Imaging Order
    
- STAT Imaging Notification
    
- Special Preparation Requirements
    

### Physician

- Imaging Order Accepted
    
- Order Rejected
    
- Imaging Order Cancelled
    

### Scheduling Team

- Imaging Scheduling Request
    
- Resource Allocation Required
    

---

# 16. KPIs

- Radiology Order Completion Rate
    
- Duplicate Imaging Prevention Rate
    
- Imaging Appropriateness Compliance
    
- Average Order Entry Time
    
- Order Transmission Success Rate
    
- Order-to-Scheduling Time
    
- Order-to-Examination Time
    
- STAT Imaging Response Time
    
- Order Rejection Rate
    
- Imaging Turnaround Time (Order to Final Report)
    

---

# 17. Pain Points (Current State)

- Duplicate imaging studies increase costs, radiation exposure, and patient inconvenience.
    
- Inadequate clinical indications may delay protocoling and image interpretation.
    
- Contrast allergies or renal impairment may not be identified until late in the workflow.
    
- Manual imaging requisitions increase transcription errors and scheduling delays.
    
- Limited visibility into imaging order status results in unnecessary follow-up calls.
    
- Prior authorization requirements interrupt clinician workflows and delay patient care.
    
- Lack of integration between the EMR, RIS, and PACS leads to fragmented imaging workflows.
    

---

# 18. UX Opportunities

- Intelligent imaging search supporting natural language, abbreviations, synonyms, and specialty-specific favorites.
    
- Evidence-based imaging order sets aligned with clinical guidelines and common diagnostic pathways.
    
- Inline display of previous imaging studies and examination dates to reduce unnecessary repeat imaging.
    
- Context-aware Clinical Decision Support showing appropriateness criteria, radiation considerations, and contrast safety recommendations.
    
- Dynamic forms that automatically request only the preparation information relevant to the selected modality.
    
- Visual order lifecycle tracking from **Ordered** through **Report Finalized**.
    
- Integrated patient preparation guidance with printable and multilingual instructions.
    
- Mobile-friendly ordering workflow supporting bedside, emergency, and telemedicine scenarios.
    

---

# 19. Future Automation Opportunities

- AI-assisted imaging recommendations based on symptoms, diagnoses, laboratory findings, and evidence-based appropriateness criteria.
    
- Automatic comparison with historical imaging to recommend follow-up intervals or identify unnecessary repeat examinations.
    
- Intelligent protocol selection and routing to the appropriate imaging modality based on clinical presentation.
    
- Predictive scheduling optimizing scanner utilization, appointment availability, and examination priority.
    
- Automated verification of contrast eligibility using allergy records and recent renal function results.
    
- AI-powered prioritization of imaging requests according to patient acuity and suspected critical findings.
    
- Enterprise analytics monitoring imaging utilization, radiation exposure, turnaround times, and diagnostic effectiveness.
    
- Integration with AI-assisted image interpretation platforms to streamline downstream reporting workflows.
    

---

# Enterprise Design Note

**Radiology Order Management should be implemented as a dedicated capability within the centralized Enterprise Order Management Service rather than within Physician Consultation or the Radiology Information System (RIS).** The Order Management Service governs the lifecycle of imaging requests, while the RIS manages radiology operations and the PACS manages image storage and retrieval.

The Enterprise Order Management Service should be responsible for:

- Managing the complete lifecycle of radiology orders from creation, validation, authorization, transmission, tracking, modification, and cancellation.
    
- Providing a standardized enterprise imaging catalog with configurable imaging studies, order sets, preparation requirements, priorities, and protocol options.
    
- Integrating with Clinical Decision Support to evaluate imaging appropriateness, duplicate studies, radiation safety, pregnancy considerations, contrast eligibility, and organizational policies before order submission.
    
- Coordinating with Billing, Insurance, Authorization, Scheduling, and Radiology services to ensure compliant and efficient imaging workflows.
    
- Transmitting validated imaging orders to the Radiology Information System and synchronizing lifecycle status with the EMR/EHR and Picture Archiving and Communication System (PACS).
    
- Maintaining comprehensive audit trails, version history, electronic signatures, and interoperability across all enterprise clinical systems.
    

By implementing Radiology Order Management as a dedicated enterprise capability within the Enterprise Order Management Service, the healthcare ERP establishes a standardized, interoperable, and scalable imaging ordering framework that improves diagnostic quality, enhances patient safety, optimizes radiology resource utilization, reduces unnecessary imaging, and provides a strong foundation for AI-assisted diagnostic imaging across the healthcare enterprise.