# 1. Workflow Overview

## Purpose

The Emergency Registration workflow establishes or reconciles the patient's identity, creates the emergency encounter record, captures essential demographic and administrative information appropriate to the patient's clinical condition, and supports rapid continuation of emergency care without delaying treatment. It accommodates minimal registration for critical patients, full registration for stable patients, and subsequent identity reconciliation while maintaining patient safety, regulatory compliance, and accurate longitudinal health records.

---

# 2. Business Objectives

- Register emergency patients rapidly.
    
- Never delay emergency treatment because of administrative activities.
    
- Support temporary patient identities.
    
- Prevent duplicate patient records.
    
- Ensure accurate patient identification.
    
- Support medico-legal documentation.
    
- Enable insurance and billing processes.
    
- Improve continuity of care.
    
- Maintain regulatory compliance.
    
- Preserve a complete longitudinal patient record.
    

---

# 3. Workflow Trigger

The workflow begins after an Emergency Arrival event has been recorded or when emergency personnel determine that patient registration is required.

Possible triggers include:

- Walk-in emergency patient.
    
- Ambulance arrival.
    
- Trauma patient.
    
- Unknown or unconscious patient.
    
- Inter-facility transfer.
    
- Disaster or mass casualty patient.
    
- Identity reconciliation after stabilization.
    

---

# 4. Actors

## Primary Actors

- Registration Officer
    
- Emergency Registration Clerk
    
- Emergency Nurse
    

---

## Supporting Clinical Actors

- Emergency Physician
    
- Triage Nurse
    
- Care Coordinator
    

---

## Supporting Systems

- Patient Registration Service
    
- Identity Management Service
    
- Encounter Management Service
    
- Emergency Management Service
    
- Insurance Management Service
    
- Notification Service
    
- Audit Service
    

---

## External Actors

- Ambulance Service
    
- Police
    
- Referring Hospital
    
- Insurance Provider
    

---

# 5. Preconditions

- Emergency Arrival has been recorded.
    
- Emergency Department encounter has been initiated.
    
- Registration personnel are authorized.
    
- Identity Management Service is available.
    

---

# 6. Inputs

## Patient Identification

- UHID / MRN (if available)
    
- National ID (if available)
    
- Passport (if available)
    
- Temporary Emergency Identifier
    
- Biometric Identifier (if supported)
    

---

## Demographic Information

- Patient Name
    
- Date of Birth
    
- Age
    
- Gender
    
- Address
    
- Contact Information
    
- Emergency Contact
    

---

## Administrative Information

- Arrival Mode
    
- Arrival Source
    
- Referral Source
    
- Insurance Information
    
- Employer (if applicable)
    

---

## Emergency Information

- Chief Complaint
    
- Trauma Indicator
    
- Medico-Legal Case (MLC)
    
- Police Case
    
- Unknown Patient Indicator
    

---

# 7. High-Level Workflow

Receive registration request

↓

Search existing patient

↓

Existing patient found?

↓

Yes → Verify identity

↓

No → Create new patient or temporary identity

↓

Capture minimum required information

↓

Create emergency encounter

↓

Capture administrative information

↓

Complete or defer registration

↓

Proceed to Emergency Triage

↓

Workflow completed

---

# 8. Detailed Process Steps

### Step 1

The Registration Officer initiates emergency registration following the patient's arrival.

---

### Step 2

The Patient Registration Service searches for an existing patient using available identifiers.

Search methods may include:

- UHID / MRN
    
- National ID
    
- Passport
    
- Mobile Number
    
- Name and Date of Birth
    
- Biometric matching (if available)
    

---

### Step 3

If an existing patient is identified, the patient's identity is verified and the existing longitudinal record is reused.

If no match is found, one of the following occurs:

- A new patient record is created.
    
- A temporary emergency identity is assigned for unknown or unconscious patients.
    
- Identity reconciliation is deferred until additional information becomes available.
    

---

### Step 4

The system captures the minimum information required to support emergency care.

Examples include:

- Temporary or permanent identifier
    
- Estimated age (if unknown)
    
- Gender
    
- Arrival details
    
- Emergency contact (if available)
    
- MLC indicator
    
- Police involvement
    
- Referring organization
    

Critical patients may proceed with only minimal registration according to organizational policy.

---

### Step 5

The Encounter Management Service creates or links the emergency encounter to the patient's record.

Administrative information such as insurance, payer details, or guarantor information may be completed immediately or deferred until the patient is stabilized.

---

### Step 6

If a temporary identity was assigned, the Identity Management Service maintains a reconciliation workflow to merge the temporary record with the verified patient identity once confirmed.

---

### Step 7

Registration is finalized according to the patient's condition, and the patient proceeds to Emergency Triage.

Workflow completed.

---

# 9. Decision Points

- Existing patient identified?
    
- Identity verified?
    
- Temporary identifier required?
    
- Patient stable enough for full registration?
    
- Insurance information available?
    
- Medico-legal case?
    
- Identity reconciliation required?
    
- Registration completed or deferred?
    

---

# 10. Business Rules

- Emergency treatment shall never be delayed because of incomplete registration.
    
- Every emergency encounter shall be associated with either a verified patient identity or a unique temporary emergency identifier.
    
- Temporary identifiers shall be reconciled with the patient's permanent identity as soon as sufficient information becomes available.
    
- Duplicate patient records shall be prevented through enterprise identity matching and reconciliation processes.
    
- Minimum required registration data shall be configurable according to organizational policy and patient acuity.
    
- Medico-legal and police cases shall be appropriately flagged and documented during registration.
    
- All registration activities, identity changes, and reconciliation events shall be fully auditable.
    

---

# 11. Exception Scenarios

- Unknown or unconscious patient.
    
- Duplicate patient identified after registration.
    
- Temporary identity cannot be reconciled immediately.
    
- Multiple patients arrive simultaneously during a disaster.
    
- Patient refuses to provide demographic information.
    
- Insurance information unavailable.
    
- System outage requiring paper registration.
    
- Incorrect identity assigned.
    
- Patient leaves before registration is completed.
    

---

# 12. Outputs

Successful completion generates:

- Emergency Registration Record
    
- Emergency Encounter Record
    
- Patient Identity Record
    
- Temporary Identity Record (if applicable)
    
- Identity Reconciliation Task (if applicable)
    
- Registration Audit Log
    

---

# 13. Systems Involved

- Patient Registration Service
    
- Identity Management Service
    
- Encounter Management Service
    
- Emergency Management Service
    
- Insurance Management Service
    
- Notification Service
    
- Audit Service
    

---

# 14. Documents Generated

- Emergency Registration Record
    
- Emergency Encounter Record
    
- Temporary Identity Record
    
- Identity Reconciliation Record
    
- Medico-Legal Registration Record (if applicable)
    
- Registration Audit Log
    

---

# 15. Notifications

### Emergency Triage Team

- Patient Registered
    
- Registration Deferred
    
- Temporary Identity Assigned
    

### Registration Team

- Identity Reconciliation Required
    
- Duplicate Patient Review Required
    

### Billing / Insurance Team

- Insurance Information Pending
    
- Registration Completed
    

### Health Information Management (HIM)

- Identity Merge Pending
    
- Registration Quality Review
    

---

# 16. KPIs

- Emergency Registration Time
    
- Door-to-Registration Time
    
- Percentage of Minimal Registrations
    
- Identity Reconciliation Time
    
- Duplicate Patient Rate
    
- Registration Completion Rate
    
- Registration Accuracy Rate
    
- Temporary Identity Utilization Rate
    
- Medico-Legal Registration Accuracy
    
- Registration Documentation Completeness
    

---

# 17. Pain Points (Current State)

- Administrative registration may compete with urgent clinical priorities, creating delays if workflows are not designed appropriately.
    
- Unknown or unconscious patients increase the risk of duplicate or fragmented patient records.
    
- Manual identity reconciliation can be time-consuming and prone to errors, especially after mass casualty events.
    
- Incomplete demographic or insurance information often requires repeated follow-up after stabilization.
    
- Differences between emergency and standard registration workflows may lead to inconsistent data quality.
    
- Simultaneous arrival of multiple emergency patients can overwhelm registration staff during surge events.
    
- Medico-legal documentation requirements add complexity while time-sensitive care is underway.
    

---

# 18. UX Opportunities

- **Minimal Registration Mode** that captures only essential information for critically ill patients, with progressive completion after stabilization.
    
- Intelligent patient search combining multiple identifiers with duplicate detection and confidence scoring.
    
- One-click temporary emergency identifier creation with clear visual indicators distinguishing temporary and verified identities.
    
- Guided identity reconciliation workflows that safely merge temporary and permanent records while preserving audit history.
    
- Dynamic registration forms that expand as additional information becomes available rather than requiring all fields upfront.
    
- Integration with ambulance pre-arrival data to automatically populate known demographic and clinical information.
    
- Real-time alerts for potential duplicate records or conflicting demographic information.
    
- Registration dashboards highlighting incomplete registrations, pending identity reconciliations, and medico-legal cases.
    

---

# 19. Future Automation Opportunities

- AI-assisted enterprise identity matching using probabilistic algorithms across demographic data, biometrics, and historical records to reduce duplicate patients.
    
- Automatic population of registration fields from ambulance electronic patient care reports (ePCR), national identity systems, or trusted health information exchanges where permitted.
    
- Computer vision and biometric technologies to assist in patient identification for unconscious or unidentified individuals while adhering to privacy regulations.
    
- Intelligent registration prioritization that adapts administrative requirements based on patient acuity and emergency department workload.
    
- Automated insurance eligibility checks initiated once sufficient patient information becomes available.
    
- Predictive analytics identifying registration bottlenecks during peak emergency demand and recommending staffing adjustments.
    
- AI-assisted quality monitoring that identifies incomplete or inconsistent registration records before downstream processes are affected.
    
- Enterprise dashboards tracking registration efficiency, identity reconciliation performance, and duplicate record trends across all emergency encounters.
    