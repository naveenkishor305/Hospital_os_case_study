# 1. Workflow Overview

## Purpose

The Radiology Order Management workflow enables authorized clinicians to request diagnostic imaging during the emergency encounter by creating, validating, prioritizing, and routing imaging orders to the appropriate radiology services. It ensures imaging requests are clinically justified, accurately documented, prioritized according to patient acuity, and integrated with enterprise diagnostic workflows while providing complete lifecycle visibility from order creation until imaging execution begins.

---

# 2. Business Objectives

- Standardize radiology ordering.
    
- Improve diagnostic efficiency.
    
- Reduce inappropriate imaging.
    
- Prevent duplicate imaging orders.
    
- Prioritize emergency imaging.
    
- Improve turnaround time.
    
- Support evidence-based imaging.
    
- Improve patient safety.
    
- Optimize radiology resource utilization.
    
- Maintain complete auditability.
    

---

# 3. Workflow Trigger

The workflow begins whenever a clinician determines that diagnostic imaging is required.

Typical triggers include:

- Emergency Physician Assessment.
    
- Trauma protocols.
    
- Clinical Decision Support recommendations.
    
- Stroke pathway.
    
- Chest pain pathway.
    
- Sepsis evaluation.
    
- Specialist consultation.
    
- Follow-up imaging.
    
- Patient deterioration.
    

---

# 4. Actors

## Primary Actors

- Emergency Physician
    
- Trauma Surgeon
    

---

## Supporting Clinical Actors

- Emergency Nurse (protocol-driven orders where authorized)
    
- Resident Physician
    
- Consulting Physician
    
- Advanced Practice Provider
    

---

## Supporting Systems

- Enterprise Order Management Service
    
- EMR/EHR
    
- Clinical Decision Support Service
    
- Radiology Information System (RIS)
    
- PACS
    
- Clinical Documentation Service
    
- Notification Service
    
- Audit Service
    

---

# 5. Preconditions

- Emergency encounter is active.
    
- Patient identity or temporary identifier exists.
    
- Ordering clinician is authorized.
    
- Radiology catalog is available.
    
- Clinical indication is documented.
    

---

# 6. Inputs

## Patient Information

- UHID / MRN or Temporary Identifier
    
- Encounter ID
    
- Age
    
- Gender
    
- Pregnancy Status (where applicable)
    

---

## Clinical Information

- Chief Complaint
    
- Working Diagnosis
    
- Differential Diagnosis
    
- Vital Signs
    
- Clinical Assessment
    
- Allergies
    
- Previous Imaging
    
- Renal Function (if contrast may be required)
    

---

## Imaging Order Information

- Requested imaging study
    
- Body region
    
- Clinical indication
    
- Priority
    
- Contrast requirement
    
- Special preparation
    
- Ordering provider
    

---

## Enterprise Information

- Previous imaging studies
    
- Existing imaging orders
    
- Duplicate order checks
    
- Imaging appropriateness criteria
    
- Clinical pathways
    

---

# 7. High-Level Workflow

Determine imaging requirement

↓

Create imaging order

↓

Validate order

↓

Evaluate appropriateness

↓

Check duplicate imaging

↓

Assign priority

↓

Route order to RIS

↓

Track imaging order

↓

Notify care teams

↓

Workflow completed

---

# 8. Detailed Process Steps

### Step 1

The clinician determines that diagnostic imaging is required based on clinical findings, suspected diagnosis, trauma protocols, or Clinical Decision Support recommendations.

Examples include:

- Chest X-ray
    
- CT Brain
    
- CT Trauma Series
    
- CT Angiography
    
- MRI Brain
    
- MRI Spine
    
- Ultrasound Abdomen
    
- FAST Ultrasound
    
- Echocardiography
    
- Extremity X-rays
    

---

### Step 2

The imaging order is created using standardized imaging catalogs.

The order includes:

- Imaging study
    
- Anatomical region
    
- Clinical indication
    
- Priority
    
- Contrast requirements
    
- Relevant history
    
- Ordering clinician
    

---

### Step 3

The Enterprise Order Management Service validates the request.

Validation includes:

- Authorization verification.
    
- Required clinical indication.
    
- Duplicate imaging detection.
    
- Mandatory information.
    
- Organizational protocols.
    
- Clinical Decision Support recommendations.
    

---

### Step 4

The system evaluates imaging appropriateness.

This may include:

- Existing recent imaging.
    
- Radiation exposure considerations.
    
- Pregnancy precautions.
    
- Contrast contraindications.
    
- Renal function review.
    
- Evidence-based imaging guidelines.
    

Recommendations are advisory and do not replace clinician judgment.

---

### Step 5

The imaging priority is assigned.

Typical priorities include:

- Routine
    
- Urgent
    
- STAT
    
- Trauma
    
- Stroke Alert
    
- Code Brain
    
- Critical Care
    

Priority definitions are configurable.

---

### Step 6

Validated orders are electronically transmitted to the Radiology Information System.

The RIS acknowledges receipt and assumes responsibility for:

- Protocoling.
    
- Scheduling.
    
- Modality assignment.
    
- Technologist workflow.
    
- Image acquisition.
    
- Reporting.
    

---

### Step 7

The Enterprise Order Management Service continuously tracks the order lifecycle.

Typical statuses include:

- Ordered
    
- Accepted
    
- Protocoling
    
- Scheduled
    
- Patient Ready
    
- In Imaging
    
- Image Acquired
    
- Reporting
    
- Report Verified
    
- Completed
    
- Cancelled
    

---

### Step 8

Orders may be modified or cancelled according to organizational policy before imaging reaches defined workflow stages.

Workflow completed.

---

# 9. Decision Points

- Is imaging clinically indicated?
    
- Is duplicate imaging already available?
    
- Is contrast required?
    
- Is contrast safe?
    
- Is pregnancy screening required?
    
- Does the patient require immediate imaging?
    
- Can the order still be modified?
    
- Has the RIS accepted the order?
    

---

# 10. Business Rules

- Imaging orders shall be created only by authorized clinicians or approved protocol-driven workflows.
    
- All orders shall use standardized imaging catalogs and coding systems.
    
- Clinical indications shall be documented for every imaging request.
    
- Duplicate imaging detection shall occur before order submission.
    
- Radiation safety and contrast eligibility shall be evaluated where applicable.
    
- Imaging appropriateness recommendations shall support—but not replace—clinical judgment.
    
- The Enterprise Order Management Service shall manage the complete imaging order lifecycle independent of the Radiology Information System.
    
- All order creation, routing, modification, cancellation, and status changes shall be fully auditable.
    

---

# 11. Exception Scenarios

- Imaging modality unavailable.
    
- Duplicate imaging identified.
    
- Patient unstable for transport.
    
- Contrast allergy identified.
    
- Impaired renal function preventing contrast administration.
    
- Pregnancy requiring imaging modification.
    
- Emergency downtime requiring paper requisitions.
    
- Network failure preventing RIS communication.
    
- Order cancelled after patient transport.
    
- Mass casualty event requiring imaging prioritization.
    

---

# 12. Outputs

Successful completion generates:

- Radiology Order
    
- Electronic Imaging Requisition
    
- RIS Imaging Request
    
- Imaging Order Tracking Record
    
- Radiology Order Audit Log
    

---

# 13. Systems Involved

- Enterprise Order Management Service
    
- EMR/EHR
    
- Clinical Decision Support Service
    
- Radiology Information System (RIS)
    
- PACS
    
- Clinical Documentation Service
    
- Notification Service
    
- Audit Service
    

---

# 14. Documents Generated

- Radiology Order
    
- Electronic Imaging Requisition
    
- Imaging Order Confirmation
    
- Order Modification Record
    
- Cancellation Record (if applicable)
    
- Radiology Order Audit Log
    

---

# 15. Notifications

### Radiology Department

- New Imaging Order
    
- STAT Imaging Request
    
- Trauma Imaging Request
    
- Stroke Imaging Request
    

### Ordering Clinician

- Order Accepted
    
- Duplicate Imaging Warning
    
- Imaging Status Updates
    
- Order Rejected
    

### Emergency Nurse

- Patient Ready for Imaging
    
- Transport Required
    

### Radiologist

- High-Priority Interpretation Required
    

### Clinical Decision Support

- Imaging Order Submitted
    
- Imaging Guideline Compliance Status
    

---

# 16. KPIs

- Imaging Order Entry Time
    
- Order-to-Imaging Start Time
    
- STAT Imaging Response Time
    
- Duplicate Imaging Rate
    
- Imaging Order Accuracy
    
- Order Cancellation Rate
    
- Imaging Appropriateness Compliance
    
- Order Validation Failure Rate
    
- Report Turnaround Time
    
- Imaging Utilization Rate
    

---

# 17. Pain Points (Current State)

- Clinicians may unknowingly request duplicate imaging because prior studies or pending orders are not easily visible.
    
- Selecting the correct imaging study from large modality catalogs can be time-consuming during emergencies.
    
- Missing or vague clinical indications may delay protocoling and image interpretation.
    
- Contrast eligibility often requires manual review of allergies, renal function, and pregnancy status across multiple systems.
    
- Limited visibility into imaging workflow stages can lead to repeated follow-up calls to the radiology department.
    
- Changes to imaging orders after scheduling or patient transport may disrupt departmental workflows.
    
- Coordination between emergency, radiology, transport, and specialty teams becomes increasingly difficult during periods of high demand.
    

---

# 18. UX Opportunities

- Intelligent imaging search with synonyms, anatomical navigation, modality filters, and emergency favorites.
    
- One-click imaging order sets for trauma, stroke, chest pain, pulmonary embolism, abdominal pain, and other common emergency presentations.
    
- Inline display of prior imaging studies, pending orders, and recent reports to reduce unnecessary repeat examinations.
    
- Real-time checks for contrast allergy, renal function, pregnancy status, and radiation considerations presented during order entry.
    
- Unified imaging timeline showing order creation, protocoling, scheduling, transport, image acquisition, reporting, and verification.
    
- Embedded Clinical Decision Support with appropriateness guidance based on evidence-based imaging criteria.
    
- Visual indicators for expected turnaround times and current radiology workload to assist clinical prioritization.
    
- Simplified modification and cancellation workflows with clear visibility into whether the order has progressed beyond editable stages.
    

---

# 19. Future Automation Opportunities

- AI-assisted recommendation of the most appropriate imaging study based on symptoms, examination findings, laboratory results, and clinical guidelines while preserving clinician authority.
    
- Intelligent protocol selection that suggests contrast use, imaging parameters, and modality based on patient-specific factors and organizational standards.
    
- Predictive analytics estimating imaging urgency, transport requirements, scanner availability, and expected turnaround times.
    
- Automated coordination between emergency, transport, radiology, and inpatient services to reduce delays in patient movement.
    
- AI-assisted identification of potentially unnecessary repeat imaging by comparing current requests with recent examinations and clinical context.
    
- Enterprise analytics monitoring imaging utilization, protocol adherence, turnaround times, duplicate imaging, and operational efficiency.
    
- Integration with AI-enabled image triage systems that prioritize radiologist worklists after image acquisition for conditions such as intracranial hemorrhage or pneumothorax, subject to clinician oversight.
    
- Standards-based interoperability using HL7 FHIR **ServiceRequest**, **Task**, and **ImagingStudy** resources to support seamless enterprise imaging workflows.
    

---
