
# 1. Workflow Overview

## Purpose

The **Mortuary Admission Management** workflow governs the secure, legally compliant, and traceable admission of deceased individuals into the healthcare organization's mortuary services. It ensures accurate identification, chain of custody, legal documentation, storage allocation, preservation requirements, family coordination, forensic compliance, and operational governance throughout the admission process.

The workflow begins immediately after a death has been certified and authorization for mortuary transfer has been granted. It coordinates activities across clinical departments, nursing, pathology, forensic medicine, security, transport services, bereavement services, police authorities (where applicable), and funeral service providers.

Mortuary Admission Management serves as the enterprise capability responsible for governing the intake and initial custody of deceased individuals within the healthcare enterprise.

Unlike **Patient Admission Management**, which governs living patient care episodes, this workflow manages the **post-mortem operational admission, legal custody, and preservation of deceased persons** until release or further forensic or pathological processing.

The workflow begins when a deceased individual is approved for transfer to the mortuary.

---

# 2. Business Objectives

- Ensure dignified handling of deceased individuals.
- Maintain positive identification.
- Preserve complete chain of custody.
- Support legal and forensic requirements.
- Optimize mortuary capacity.
- Reduce admission errors.
- Improve family communication.
- Support regulatory compliance.
- Enable enterprise mortuary operations.
- Improve operational transparency.

---

# 3. Workflow Trigger

The workflow begins after:

- Death certified by authorized clinician.
- Emergency Department death.
- Inpatient death.
- ICU death.
- Operating Theatre death.
- Stillbirth requiring mortuary admission.
- Medical Examiner referral.
- Coroner/Forensic referral.
- Unknown deceased received.
- External deceased transferred to hospital mortuary.

Common admission categories include:

- Natural Death
- Hospital Death
- Emergency Department Death
- ICU Death
- Surgical Death
- Coroner Case
- Medico-Legal Case
- Unknown Identity
- Infectious Disease Case
- Organ Donation Completion
- Stillbirth
- Fetal Remains
- External Referral
- Disaster Victim
- Mass Casualty Admission

---

# 4. Actors

## Primary Actors

- Mortuary Officer
- Mortuary Administrator

## Supporting Actors

- Attending Physician
- Nurse
- Patient Transport Team
- Pathologist
- Forensic Medical Officer
- Bereavement Services Coordinator
- Security Officer
- Infection Prevention Team
- Health Information Management Staff

## External Actors

- Coroner / Medical Examiner
- Police
- Funeral Director
- Organ Procurement Organization
- Public Health Authority
- Family Representative

---

## Supporting Systems

- Mortuary Admission Management Service
- Hospital Information System (HIS)
- Mortuary Management System
- Laboratory Information System (LIS)
- Pathology Information System
- Security Management System
- Internal Patient Transport Management Service
- Bed Management System
- Notification Service
- Audit Service

---

# 5. Preconditions

- Death officially certified.
- Identity verification completed or documented as unknown.
- Required legal documentation available.
- Mortuary storage capacity available.
- Mortuary admission policies established.
- Chain-of-custody procedures defined.

---

# 6. Inputs

## Deceased Information

- Deceased Identifier
- Patient Identifier (if applicable)
- Name
- Age
- Gender
- Date and Time of Death
- Identity Verification Status

---

## Clinical Information

- Cause of Death (if available)
- Certifying Physician
- Clinical Summary
- Infectious Disease Status
- Organ Donation Status

---

## Admission Information

- Admission Time
- Origin Department
- Transport Team
- Receiving Mortuary Officer
- Storage Requirements

---

## Legal Information

- Death Certificate Status
- Coroner Referral
- Police Case Number
- Medical Examiner Status
- Consent Documentation

---

# 7. High-Level Workflow

```
Death certified
        ↓
Verify identity and documentation
        ↓
Authorize mortuary admission
        ↓
Assign storage location
        ↓
Receive deceased into mortuary
        ↓
Verify chain of custody
        ↓
Record storage status
        ↓
Update enterprise mortuary dashboard
```

---

# 8. Detailed Process Steps

## Step 1

Mortuary admission is initiated.

Requests may originate from:

- Inpatient Ward
- ICU
- Emergency Department
- Operating Theatre
- Labor & Delivery
- External Healthcare Facility

An admission request is recorded.

---

## Step 2

Identity verification is performed.

Verification includes:

- Patient wristband
- Identification tag
- Medical record verification
- Death certificate matching
- Unknown person documentation
- Multiple-person verification

Identity status is confirmed.

---

## Step 3

Admission documentation is reviewed.

Verification includes:

- Death certification
- Coroner notification
- Police notification
- Organ donation status
- Infection status
- Religious or cultural considerations

Admission authorization is completed.

---

## Step 4

Storage allocation is determined.

Assignment considers:

- Refrigerated storage availability
- Forensic holding areas
- Isolation requirements
- Bariatric capacity
- Organ preservation requirements
- Disaster surge capacity

Storage location is assigned.

---

## Step 5

Transport and admission occur.

Activities include:

- Secure transport
- Identity verification upon arrival
- Barcode/RFID verification
- Chain-of-custody confirmation
- Personal effects verification
- Storage placement

Admission is completed.

---

## Step 6

Chain of custody is established.

Activities include:

- Custody transfer documentation
- Time recording
- Responsible personnel recording
- Storage verification
- Security verification

Custody responsibility is accepted.

---

## Step 7

Mortuary inventory is updated.

Updates include:

- Occupancy
- Available capacity
- Refrigeration utilization
- Forensic case counts
- Isolation occupancy

Operational visibility is maintained.

---

## Step 8

Enterprise governance is completed.

Admission records,  
capacity dashboards,  
chain-of-custody logs,  
compliance reports,  
and operational analytics are updated.

---

# 9. Decision Points

- Has death been legally certified?
- Has identity been confirmed?
- Is this a medico-legal case?
- Is coroner approval required?
- Does the deceased require isolation storage?
- Is specialized preservation required?
- Is storage capacity available?
- Can admission be completed?

---

# 10. Business Rules

- Every deceased individual shall receive a unique mortuary admission identifier.
- Identity shall be verified before admission whenever possible.
- Chain of custody shall be maintained throughout admission.
- Legal documentation shall be completed before release from the originating department unless emergency exceptions apply.
- Personal belongings shall be documented.
- Infection prevention precautions shall be followed.
- Storage assignments shall comply with preservation requirements.
- Every admission activity shall be fully auditable.

---

# 11. Exception Scenarios

- Unknown identity.
- Missing legal documentation.
- Mortuary at full capacity.
- Identity discrepancy.
- Refrigeration failure.
- Disaster surge admissions.
- Infectious disease requiring isolation.
- Coroner hold initiated.
- Security incident.
- Enterprise integration failure.

---

# 12. Outputs

- Mortuary Admission Record
- Chain-of-Custody Record
- Storage Assignment
- Personal Effects Inventory
- Admission Confirmation
- Capacity Update
- Audit Record

---

# 13. Systems Involved

- Mortuary Admission Management Service
- Hospital Information System (HIS)
- Mortuary Management System
- Laboratory Information System (LIS)
- Pathology Information System
- Security Management System
- Internal Patient Transport Management Service
- Bed Management System
- Notification Service
- Audit Service

---

# 14. Documents Generated

- Mortuary Admission Form
- Chain-of-Custody Log
- Storage Assignment Record
- Personal Effects Inventory
- Death Documentation Checklist
- Capacity Report
- Compliance Report
- Mortuary Admission Audit Log

---

# 15. Notifications

### Internal

- Mortuary Admission Requested
- Mortuary Admission Approved
- Deceased Received
- Storage Assigned
- Coroner Hold Applied
- Isolation Admission Alert
- Capacity Threshold Reached
- Admission Completed

### External

- Coroner Notification
- Police Notification
- Funeral Home Coordination Request
- Organ Procurement Notification
- Bereavement Services Notification

---

# 16. KPIs

### Admission Performance

- Average Admission Processing Time
- Admission Documentation Completion Rate
- Identity Verification Compliance
- Chain-of-Custody Compliance

### Capacity

- Mortuary Occupancy Rate
- Refrigerated Storage Utilization
- Isolation Storage Utilization
- Surge Capacity Availability

### Operational Performance

- Admission Accuracy
- Documentation Error Rate
- Personal Effects Documentation Compliance
- Medico-Legal Case Processing Time

### Governance

- Audit Compliance
- Regulatory Compliance Rate
- Chain-of-Custody Integrity
- Mortuary Operations Maturity Score

---

# 17. Pain Points (Current State)

- Mortuary admissions often rely on paper-based forms and manual signatures, increasing administrative burden and the risk of documentation errors.
- Identity verification may require reconciliation across multiple systems, particularly for emergency or unknown persons.
- Chain-of-custody documentation is frequently maintained separately by clinical, security, pathology, and mortuary departments.
- Mortuary storage capacity is often monitored manually, making surge planning difficult.
- Personal belongings documentation may be inconsistent during departmental handovers.
- Coroner cases require coordination with multiple external agencies through disconnected communication channels.
- Infection control requirements for deceased individuals with communicable diseases are not always visible to all operational teams.
- Disaster or mass casualty incidents can overwhelm manual admission workflows.
- Executive leadership lacks real-time visibility into mortuary occupancy, forensic workload, and operational readiness.
- Regulatory audits require extensive manual reconstruction of admission histories.

---

# 18. UX Opportunities

- **Enterprise Mortuary Operations Dashboard** displaying admissions, occupancy, refrigeration capacity, forensic cases, and pending releases.
- **Digital Admission Workspace** supporting guided admission workflows, identity verification, legal documentation, and storage assignment.
- **Barcode/RFID Admission Interface** enabling rapid identity confirmation, storage tracking, and chain-of-custody verification.
- **Mortuary Capacity Dashboard** visualizing available storage, isolation compartments, bariatric spaces, and surge capacity.
- **Personal Effects Management Workspace** recording belongings with photographs, electronic signatures, and custody history.
- **Forensic Case Coordination Dashboard** tracking coroner referrals, police holds, pathology requests, and legal documentation.
- **Executive Mortuary Analytics Dashboard** presenting occupancy trends, admission volumes, turnaround times, and regulatory compliance.
- **Mass Casualty Admission Workspace** supporting rapid intake, temporary identifiers, and coordinated disaster management.
- **Family & Bereavement Coordination Panel** tracking communication milestones and authorized representatives.
- **Enterprise Search** supporting retrieval by deceased identifier, patient ID, mortuary admission number, storage location, coroner case number, or admission status.

---

# 19. Future Automation Opportunities

- AI-powered admission assistants automatically validating documentation, identity consistency, legal prerequisites, and storage recommendations.
- Computer vision verifying identification tags, body bags, barcode placement, and chain-of-custody checkpoints during admission.
- IoT-enabled refrigerated storage continuously monitoring compartment occupancy, temperature, door access, and environmental conditions.
- RTLS automatically tracking movement of deceased individuals from clinical departments to mortuary facilities.
- Predictive analytics forecasting mortuary occupancy using hospital census, ICU utilization, seasonal trends, and emergency events.
- AI copilots generating admission summaries, regulatory reports, forensic documentation, and occupancy forecasts.
- Digital twins simulating mortuary capacity during pandemics, disasters, or mass casualty incidents to optimize surge planning.
- Enterprise interoperability automatically coordinating admissions with pathology, forensic medicine, bereavement services, security, and public health systems.
- Biometric or secure digital identity verification reducing misidentification risks while maintaining legal compliance.
- **Enterprise Intelligent Mortuary Operations Platform** integrating AI validation, RTLS, IoT-enabled storage monitoring, digital twins, predictive analytics, and automated chain-of-custody management into a unified mortuary governance ecosystem.

---

# 20. Enterprise Design Note

**Mortuary Admission Management** is an **enterprise Mortuary Intake & Custody Management capability** responsible for governing the admission, identification, custody acceptance, storage allocation, and operational registration of deceased individuals entering the mortuary. It owns mortuary admission workflows, identity verification during admission, storage assignments, admission chain of custody, occupancy management, and admission analytics. It **does not** own death certification, autopsy execution, forensic investigation, mortuary release, funeral arrangements, or pathology reporting, although it collaborates closely with those services.

Ownership is intentionally separated across enterprise services:

- **Mortuary Admission Management Service** owns admission requests, intake workflows, identity verification at admission, storage allocation, custody acceptance, occupancy tracking, and admission analytics.
- **Hospital Information System (HIS)** owns patient demographics, encounters, death documentation, clinical history, and demographic records referenced during admission.
- **Mortuary Management System** owns mortuary inventory, compartment management, storage status, occupancy records, operational workflows, and lifecycle management after admission.
- **Laboratory Information System (LIS)** owns laboratory investigations related to the deceased and supports specimen traceability when applicable.
- **Pathology Information System** owns autopsy requests, pathology workflows, post-mortem examinations, and pathology reporting.
- **Security Management System** owns physical access to mortuary facilities, surveillance, restricted-area security, and security event monitoring.
- **Internal Patient Transport Management Service** owns transportation of the deceased from hospital departments to the mortuary while maintaining operational movement records.
- **Bed Management System** owns patient bed status updates after death and supports downstream operational capacity management.
- **Notification Service** owns admission alerts, coroner notifications, pathology notifications, bereavement coordination alerts, and operational communications.
- **Audit Service** owns immutable audit trails, admission records, identity verification history, chain-of-custody logs, storage assignments, approvals, and governance evidence.

### FHIR Resources

Mortuary Admission Management interoperates with clinical and operational healthcare systems using HL7 FHIR resources while maintaining legal traceability and organizational governance.

- **Patient** – Represents the deceased individual's healthcare identity established during life and referenced for admission, identification, and historical linkage.
- **Encounter** – Represents the final hospitalization, emergency visit, or clinical encounter associated with the death and mortuary admission.
- **Location** – Represents hospital wards, emergency departments, ICUs, operating theatres, mortuary intake areas, refrigerated storage compartments, forensic holding areas, and isolation storage locations.
- **Task** – Represents mortuary admission requests, transport activities, identity verification, storage assignment, custody transfer, and operational admission tasks.
- **Practitioner** – Represents physicians, nurses, mortuary officers, pathologists, forensic medical officers, security personnel, and bereavement staff involved in admission.
- **PractitionerRole** – Represents mortuary administration, pathology, forensic medicine, nursing, transport, security, and clinical leadership roles participating in the admission workflow.
- **RelatedPerson** – Represents authorized next of kin, legal guardians, or designated family representatives involved in identification and bereavement coordination.
- **Observation** – Represents identification observations, infection risk indicators, preservation requirements, and operational assessments relevant to mortuary admission.
- **Communication** – Supports notifications to pathology, bereavement services, security, coroners, police, and operational stakeholders.
- **DocumentReference** – Stores admission forms, chain-of-custody records, death documentation, personal effects inventories, legal documents, and admission reports.
- **Measure** – Represents mortuary operational KPIs including admission turnaround time, occupancy, chain-of-custody compliance, storage utilization, and documentation completeness.
- **MeasureReport** – Represents executive mortuary dashboards, operational scorecards, occupancy reports, regulatory compliance summaries, and capacity analyses.
- **Organization** – Represents hospitals, pathology departments, coroner offices, law enforcement agencies, funeral service providers, and public health authorities involved in the admission process.
- **Provenance** – Provides a complete audit trail for identity verification, custody transfers, storage assignments, documentation approvals, notifications, and governance activities.
- **Identifier** – Represents mortuary admission identifiers, storage identifiers, chain-of-custody identifiers, coroner case identifiers, deceased identifiers, transport identifiers, and enterprise mortuary identifiers supporting complete end-to-end traceability.