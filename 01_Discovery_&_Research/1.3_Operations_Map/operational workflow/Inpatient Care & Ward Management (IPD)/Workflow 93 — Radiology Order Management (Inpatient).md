
# 1. Workflow Overview

## Purpose

The Radiology Order Management (Inpatient) workflow governs the lifecycle of diagnostic imaging requests for hospitalized patients. It enables clinicians to order imaging studies, validates requests through clinical decision support, coordinates scheduling and routing with the Radiology Information System (RIS), tracks imaging order progress, manages priority imaging requests, and delivers finalized radiology reports and imaging results into the patient's clinical record. The workflow ensures appropriate imaging utilization, timely diagnostics, patient safety, and seamless integration between inpatient care and radiology services.

---

# 2. Business Objectives

- Enable efficient inpatient imaging requests.
    
- Ensure appropriate and evidence-based imaging utilization.
    
- Reduce duplicate and unnecessary imaging studies.
    
- Coordinate imaging scheduling efficiently.
    
- Improve diagnostic turnaround time.
    
- Support multidisciplinary clinical decision-making.
    
- Maintain complete imaging order traceability.
    
- Enhance interoperability with RIS and PACS.
    
- Support regulatory compliance.
    
- Maintain complete auditability.
    

---

# 3. Workflow Trigger

The workflow begins when an authorized clinician orders one or more diagnostic imaging studies for an active inpatient encounter.

Typical triggers include:

- Admission physician assessment.
    
- Daily ward rounds.
    
- Clinical deterioration.
    
- Follow-up imaging.
    
- Post-procedure evaluation.
    
- Trauma reassessment.
    
- Infection monitoring.
    
- Oncology follow-up.
    
- Pre-operative evaluation.
    
- Post-operative assessment.
    

---

# 4. Actors

## Primary Actors

- Attending Physician
    
- Resident Physician
    

---

## Supporting Clinical Actors

- Registered Nurse
    
- Radiologist
    
- Radiology Technologist
    
- Patient Transport Team
    
- Consulting Specialists
    

---

## Supporting Systems

- Enterprise Order Management Service
    
- Radiology Information System (RIS)
    
- Picture Archiving and Communication System (PACS)
    
- Clinical Decision Support Service
    
- Inpatient Care & Ward Management Service
    
- Clinical Documentation Service
    
- Patient Transport Management Service
    
- EMR/EHR
    
- Notification Service
    
- Audit Service
    

---

# 5. Preconditions

- Active inpatient encounter exists.
    
- Authorized ordering clinician is authenticated.
    
- Patient identity has been verified.
    
- Imaging catalog and protocols are available.
    
- Radiology services are operational.
    

---

# 6. Inputs

## Patient Information

- UHID / MRN
    
- Demographics
    
- Current ward and bed location
    
- Admission diagnosis
    

---

## Clinical Information

- Active diagnoses
    
- Physician assessment
    
- Nursing assessment
    
- Laboratory results
    
- Previous imaging
    
- Vital signs
    
- Allergies
    
- Renal function
    
- Pregnancy status (where applicable)
    

---

## Imaging Order Information

- Imaging modality
    
- Body region
    
- Clinical indication
    
- Priority
    
- Contrast requirement
    
- Sedation requirement
    
- Portable imaging requirement
    
- Special instructions
    

---

## Organizational Information

- Imaging catalog
    
- Clinical pathways
    
- Imaging protocols
    
- Priority definitions
    

---

# 7. High-Level Workflow

Create imaging order

↓

Validate request

↓

Apply clinical decision support

↓

Approve order

↓

Route to RIS

↓

Schedule examination

↓

Track examination lifecycle

↓

Receive finalized report

↓

Update patient record

↓

Workflow completed

---

# 8. Detailed Process Steps

### Step 1

The clinician selects the required imaging investigation.

Orders may include:

- X-ray
    
- CT
    
- MRI
    
- Ultrasound
    
- Fluoroscopy
    
- Mammography
    
- Nuclear Medicine
    
- PET-CT
    
- Portable bedside imaging
    

Clinical indication, priority, contrast requirements, and additional instructions are documented.

---

### Step 2

The Enterprise Order Management Service validates the imaging order.

Validation includes:

- Patient identity
    
- Active encounter
    
- Order completeness
    
- Duplicate imaging detection
    
- Authorization
    
- Imaging availability
    

---

### Step 3

The Clinical Decision Support Service evaluates the imaging request.

Evaluation includes:

- Duplicate imaging
    
- Appropriate imaging recommendations
    
- Clinical guideline compliance
    
- Contrast contraindications
    
- Radiation exposure considerations
    
- Pregnancy precautions
    
- Previous imaging availability
    

Clinicians may override recommendations according to organizational policy.

---

### Step 4

The validated order is transmitted electronically to the Radiology Information System.

The RIS assumes responsibility for:

- Scheduling.
    
- Protocol assignment.
    
- Radiologist assignment.
    
- Modality worklists.
    
- Patient preparation.
    
- Technologist workflow.
    
- Examination execution.
    
- Reporting.
    

---

### Step 5

The Enterprise Order Management Service tracks the imaging order lifecycle.

Typical statuses include:

- Ordered
    
- Scheduled
    
- Patient Preparation
    
- Transport Requested
    
- Patient Arrived
    
- Examination In Progress
    
- Image Acquisition Completed
    
- Interpretation Pending
    
- Report Finalized
    
- Completed
    
- Cancelled
    

---

### Step 6

Finalized radiology reports are returned from the RIS.

Images are archived in PACS.

Reports become immediately available within:

- Physician workspace
    
- Nursing workspace
    
- Clinical Documentation
    
- Care Plan Management
    
- Clinical Decision Support
    

Critical imaging findings follow the organization's critical result notification policy.

---

### Step 7

The imaging order lifecycle concludes when the requested examination has been:

- Completed with a finalized report.
    
- Cancelled.
    
- Replaced.
    
- Expired according to organizational policy.
    

Workflow completed.

---

# 9. Decision Points

- Is the imaging request clinically appropriate?
    
- Has similar imaging recently been performed?
    
- Is contrast administration appropriate?
    
- Is special patient preparation required?
    
- Does the examination require urgent scheduling?
    
- Has the examination been completed?
    
- Are critical findings identified?
    
- Is repeat imaging required?
    

---

# 10. Business Rules

- All inpatient imaging studies shall be ordered through the Enterprise Order Management Service unless approved downtime procedures apply.
    
- Imaging requests shall undergo clinical and administrative validation before transmission to the RIS.
    
- Duplicate imaging and inappropriate utilization shall be identified using configurable clinical decision support rules.
    
- Order status shall remain synchronized between the Enterprise Order Management Service and the RIS throughout the imaging lifecycle.
    
- Critical imaging findings shall be communicated according to organizational critical result notification policies.
    
- Imaging orders may be modified or cancelled only according to organizational authorization policies and examination status.
    
- All order creation, validation, scheduling, transport requests, status changes, overrides, cancellations, report acknowledgments, and critical communications shall be fully auditable.
    

---

# 11. Exception Scenarios

- Duplicate imaging request detected.
    
- Patient unsuitable for contrast administration.
    
- Patient unable to undergo imaging because of clinical instability.
    
- MRI contraindications identified.
    
- Imaging equipment unavailable or under maintenance.
    
- Examination postponed due to emergency imaging cases.
    
- Critical radiological findings identified requiring immediate escalation.
    
- System outage requiring manual imaging requisitions.
    

---

# 12. Outputs

Successful completion generates:

- Imaging Order
    
- Imaging Order Status Record
    
- Scheduling Record
    
- Transport Request
    
- Radiology Report
    
- PACS Image Reference
    
- Critical Finding Notification Record (if applicable)
    
- Radiology Order Audit Log
    

---

# 13. Systems Involved

- Enterprise Order Management Service
    
- Radiology Information System (RIS)
    
- Picture Archiving and Communication System (PACS)
    
- Clinical Decision Support Service
    
- Inpatient Care & Ward Management Service
    
- Clinical Documentation Service
    
- Patient Transport Management Service
    
- EMR/EHR
    
- Notification Service
    
- Audit Service
    

---

# 14. Documents Generated

- Imaging Order
    
- Radiology Requisition
    
- Imaging Preparation Instructions
    
- Radiology Report
    
- Critical Result Communication Record
    
- Radiology Order Audit Log
    

---

# 15. Notifications

### Radiology Department

- New Imaging Order
    
- Priority Imaging Request
    

### Nursing Team

- Patient Preparation Required
    
- Transport Scheduled
    

### Patient Transport Team

- Transport Request Generated
    

### Attending Physician

- Imaging Report Available
    
- Critical Radiology Finding Notification
    

### Clinical Decision Support

- Critical Imaging Finding Trigger
    
- Follow-up Imaging Recommendation
    

---

# 16. KPIs

- Imaging Order Turnaround Time
    
- Scheduling Turnaround Time
    
- Examination Completion Time
    
- Report Turnaround Time
    
- Duplicate Imaging Rate
    
- Imaging Cancellation Rate
    
- Critical Result Notification Time
    
- Imaging Order Completion Rate
    
- Appropriate Imaging Utilization Rate
    
- Radiology Order Audit Compliance
    

---

# 17. Pain Points (Current State)

- Imaging requests often require clinicians to navigate multiple systems, separating order entry, scheduling, image viewing, and report review.
    
- Duplicate imaging may occur because previous studies or pending examinations are not clearly visible during order entry.
    
- Scheduling delays, patient transport issues, or equipment availability can postpone diagnostic imaging and delay treatment decisions.
    
- Clinicians frequently lack visibility into the current status of imaging requests, making it difficult to determine whether the patient has been scheduled, transported, or examined.
    
- Contrast safety assessments and preparation requirements are often managed manually, increasing the risk of incomplete preparation or delays.
    
- Critical radiology findings may rely on manual communication, resulting in delayed acknowledgment and intervention.
    
- Limited integration between RIS, PACS, and the EMR can delay access to finalized reports and diagnostic images within routine clinical workflows.
    

---

# 18. UX Opportunities

- Unified imaging ordering workspace presenting previous imaging, pending studies, clinical indications, guideline recommendations, and diagnosis-specific order sets in a single interface.
    
- Intelligent imaging search supporting modalities, anatomical regions, clinical pathways, specialty protocols, and commonly used favorites.
    
- Real-time imaging order timeline displaying scheduling, patient preparation, transport, examination progress, interpretation, and report availability.
    
- Interactive patient preparation checklist automatically generated for contrast studies, fasting requirements, sedation, or renal function verification.
    
- Embedded PACS viewer allowing clinicians to access diagnostic images and reports directly from the inpatient workspace without switching applications.
    
- Context-aware alerts for duplicate imaging, contrast contraindications, pregnancy precautions, radiation exposure, and overdue examinations.
    
- Mobile transport coordination interface synchronizing ward staff, transport teams, and radiology departments to reduce patient movement delays.
    
- Integrated acknowledgment workflow for critical imaging findings with automatic documentation of clinician notification and follow-up actions.
    

---

# 19. Future Automation Opportunities

- AI-assisted imaging recommendations based on diagnoses, symptoms, laboratory findings, previous imaging, and evidence-based clinical guidelines while preserving clinician oversight.
    
- Predictive scheduling algorithms that optimize scanner utilization, inpatient transport, examination priority, and radiologist workload to reduce waiting times.
    
- Intelligent identification of unnecessary repeat imaging through longitudinal analysis of previous studies and current clinical context.
    
- Automated patient preparation verification ensuring required laboratory values, fasting status, contrast safety checks, and consent are complete before scheduled examinations.
    
- AI-assisted prioritization of imaging requests by combining patient acuity, Early Warning Scores, suspected diagnoses, and expected clinical impact.
    
- Enterprise analytics monitoring imaging utilization, turnaround times, scheduling efficiency, diagnostic stewardship, equipment utilization, and reporting performance across inpatient services.
    
- AI-assisted interpretation support highlighting potentially significant imaging findings for radiologist review without replacing clinical judgment.
    
- Standards-based interoperability using HL7 FHIR **ServiceRequest**, **Task**, **ImagingStudy**, **DiagnosticReport**, **Observation**, **Encounter**, **Communication**, and **Provenance** resources to support comprehensive inpatient radiology order management across enterprise healthcare ecosystems.
    

---
