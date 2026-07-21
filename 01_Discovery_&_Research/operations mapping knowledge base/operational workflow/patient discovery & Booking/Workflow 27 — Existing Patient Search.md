# 1. Workflow Overview

## Purpose

The Existing Patient Search workflow enables healthcare staff and authorized systems to accurately identify whether a patient already exists within the hospital's Master Patient Index (MPI) before creating a new patient record. The workflow prevents duplicate registrations, supports a single source of patient identity, and enables seamless access to existing clinical and administrative information across the healthcare enterprise.

---

# 2. Business Objectives

- Prevent duplicate patient records.
    
- Ensure accurate patient identification.
    
- Maintain a single enterprise patient identity.
    
- Improve registration efficiency.
    
- Support continuity of care.
    
- Reduce patient registration time.
    
- Improve data quality.
    
- Enable enterprise-wide patient lookup.
    
- Support regulatory compliance.
    
- Improve operational efficiency.
    

---

# 3. Workflow Trigger

The workflow begins whenever patient identification is required before registration or service delivery.

Possible triggers include:

- Appointment booking.
    
- Walk-in registration.
    
- OPD registration.
    
- Emergency registration.
    
- Inpatient admission.
    
- Laboratory order.
    
- Radiology request.
    
- Pharmacy service.
    
- Telemedicine consultation.
    
- Home healthcare registration.
    
- CRM interaction.
    
- Insurance verification.
    

---

# 4. Actors

## Primary Actors

- Patient
    
- Authorized Caregiver
    

---

## Hospital Actors

- Receptionist
    
- Registration Officer
    
- Front Desk Executive
    
- Call Centre Executive
    
- Emergency Registration Staff
    
- Admission Officer
    

---

## Clinical Actors

- Doctor
    
- Nurse
    
- Care Coordinator
    

---

## Supporting Systems

- Master Patient Index (MPI)
    
- Enterprise Patient Identity Service
    
- Hospital Information System (HIS)
    
- EMR/EHR
    
- Appointment Management System
    
- CRM
    
- Billing System
    
- Laboratory Information System (LIS)
    
- Radiology Information System (RIS)
    
- Notification Service
    

---

## Administrative Actors

- Hospital Administrator
    
- Health Information Management (HIM) Team
    
- IT Administrator
    

---

# 5. Preconditions

- Master Patient Index is operational.
    
- Patient search permissions are configured.
    
- Identity matching rules are available.
    
- User authentication is complete.
    
- Required integrations are operational.
    

---

# 6. Inputs

## Patient Demographics

- UHID / MRN (if available)
    
- Full Name
    
- Date of Birth
    
- Gender
    
- Mobile Number
    
- Email Address
    
- National ID
    
- Passport Number
    
- Government Health ID
    
- Insurance ID
    

---

## Administrative Information

- Branch
    
- Facility
    
- Department
    
- Registration Channel
    

---

## Search Parameters

- Partial Name
    
- Phone Number
    
- Patient ID
    
- QR Code
    
- Barcode
    
- RFID Card
    
- Biometric Identifier (if supported)
    

---

# 7. High-Level Workflow

Patient identification initiated

↓

Capture search criteria

↓

Search Master Patient Index

↓

Evaluate matching records

↓

Display potential matches

↓

Select existing patient

↓

Load patient profile

↓

Continue downstream workflow

↓

Workflow completed

---

# 8. Detailed Process Steps

### Step 1

Patient identification is initiated through:

- Reception
    
- Call Centre
    
- Mobile App
    
- Patient Portal
    
- Self-Service Kiosk
    
- Emergency Registration
    
- Referral System
    
- Internal Clinical Module
    

---

### Step 2

The user enters one or more search criteria.

Examples include:

- UHID
    
- Mobile number
    
- Name
    
- Date of birth
    
- National ID
    
- Passport number
    
- Insurance ID
    

---

### Step 3

The Enterprise Patient Identity Service searches the Master Patient Index.

Matching techniques may include:

- Exact matching.
    
- Partial matching.
    
- Phonetic matching.
    
- Fuzzy matching.
    
- Configurable identity matching algorithms.
    

---

### Step 4

Potential matching records are ranked according to confidence scores.

---

### Step 5

The user reviews search results.

If a matching patient is identified, the existing record is selected.

---

### Step 6

The complete patient profile is retrieved.

Relevant information may include:

- Demographics
    
- Contact information
    
- Existing appointments
    
- Medical record number
    
- Active episodes of care
    
- Allergies
    
- Insurance information
    
- Preferred language
    

---

### Step 7

The selected patient identity is made available to the requesting workflow.

Examples include:

- Appointment booking
    
- Registration
    
- Billing
    
- Clinical consultation
    
- Laboratory order
    

---

### Step 8

Workflow completes without creating a duplicate patient record.

---

# 9. Decision Points

- Search criteria sufficient?
    
- Matching patient found?
    
- Multiple possible matches?
    
- High-confidence match?
    
- Manual verification required?
    
- Duplicate suspected?
    
- Identity verified?
    
- Continue with existing record?
    
- Create new patient record?
    

---

# 10. Business Rules

- Every patient search must be performed against the Master Patient Index before creating a new patient record.
    
- Exact matches should be returned immediately, while potential duplicate records should be ranked by configurable confidence scores.
    
- Multiple patient identifiers may be used to improve matching accuracy.
    
- Users may only access patient records according to role-based access controls.
    
- Duplicate patient records must not be created without completing duplicate verification procedures.
    
- All patient searches must be logged for security and audit purposes.
    
- Identity matching algorithms should be configurable to support organizational policies and regional regulations.
    

---

# 11. Exception Scenarios

- No matching patient found.
    
- Multiple high-confidence matches.
    
- Duplicate patient records detected.
    
- Incomplete search criteria.
    
- MPI unavailable.
    
- Identity verification failure.
    
- User lacks permission to access patient information.
    
- Search timeout.
    
- Network interruption during search.
    
- Corrupted patient identifier.
    

---

# 12. Outputs

Successful completion generates:

- Existing Patient Identification
    
- Selected Patient Record
    
- Patient Context Session
    
- Search Audit Log
    
- Duplicate Detection Alert (if applicable)
    

---

# 13. Systems Involved

- Enterprise Patient Identity Service
    
- Master Patient Index (MPI)
    
- Hospital Information System (HIS)
    
- EMR/EHR
    
- Appointment Management System
    
- CRM
    
- Billing System
    
- LIS
    
- RIS
    
- Audit Service
    

---

# 14. Documents Generated

- Patient Search Audit Record
    
- Duplicate Detection Report (if applicable)
    
- Identity Verification Log
    

---

# 15. Notifications

### Hospital Staff

- Potential Duplicate Alert
    
- Identity Verification Required
    
- Search Completion Confirmation
    

### HIM Team

- Duplicate Investigation Notification
    
- Identity Merge Review Alert (if applicable)
    

---

# 16. KPIs

- Patient Search Response Time
    
- Duplicate Detection Rate
    
- Duplicate Record Prevention Rate
    
- Search Success Rate
    
- Average Registration Lookup Time
    
- Identity Match Accuracy
    
- False Match Rate
    
- False Negative Match Rate
    
- MPI Availability
    
- User Search Efficiency
    

---

# 17. Pain Points (Current State)

- Duplicate patient records created due to inconsistent search practices.
    
- Variations in spelling, abbreviations, or name order reduce search accuracy.
    
- Multiple identifiers across departments lead to fragmented patient identities.
    
- Manual searches are slow during peak registration periods.
    
- Staff may create new records instead of resolving potential duplicates.
    
- Limited visibility into historical visits across facilities.
    
- Poor identity matching impacts downstream clinical and billing workflows.
    

---

# 18. UX Opportunities

- Universal enterprise patient search available from every major module.
    
- Intelligent search supporting partial names, phonetic matching, transliteration, and typo tolerance.
    
- Confidence scores and highlighted matching fields to help staff distinguish similar records.
    
- Side-by-side comparison of potential matches before selection.
    
- Instant duplicate warnings before allowing new patient registration.
    
- Recent patient search history for frequently accessed records (subject to security policies).
    
- Filters by branch, date of birth, phone number, or identifier to quickly narrow results.
    
- Privacy-aware search results that display only the minimum necessary information until the user has appropriate authorization.
    
- Keyboard-first workflow with barcode, QR code, smart card, or biometric support for rapid patient identification.
    

---

# 19. Future Automation Opportunities

- AI-powered identity resolution combining demographic, biometric, and historical interaction data to improve match accuracy.
    
- Automatic duplicate detection with recommendations for record merge or manual review.
    
- Integration with national health ID systems for real-time identity verification.
    
- Facial recognition or biometric authentication where legally permitted and organizationally approved.
    
- Voice-assisted patient search for contact center and accessibility use cases.
    
- Predictive search that surfaces likely patient matches as demographic information is entered.
    
- Cross-network patient identity federation enabling secure identification across affiliated hospitals.
    
- Continuous identity quality monitoring with analytics on duplicate trends, match confidence, and data quality improvements.
    

---

# Enterprise Design Note

**Existing Patient Search should be implemented as part of a centralized Enterprise Patient Identity Service backed by a Master Patient Index (MPI), rather than within the Appointment Management or Registration modules.** The MPI acts as the authoritative source of patient identity across the healthcare ecosystem.

The Enterprise Patient Identity Service should be responsible for:

- Maintaining a single enterprise identity for every patient across all facilities and care settings.
    
- Providing high-performance search using exact, partial, phonetic, and fuzzy matching algorithms.
    
- Detecting and preventing duplicate patient records through configurable identity resolution rules.
    
- Supplying verified patient context to downstream systems such as Registration, Appointment Management, EMR/EHR, Billing, Laboratory, Radiology, Pharmacy, CRM, and Telemedicine.
    
- Enforcing role-based access control, privacy policies, and comprehensive audit logging for all identity searches.
    
- Supporting integration with external identity providers, national health identifiers, biometric systems, and enterprise authentication services.
    

By implementing Existing Patient Search as a reusable Enterprise Patient Identity capability, the healthcare ERP establishes a trusted, organization-wide patient identity foundation that improves data quality, enhances patient safety, prevents duplicate records, and enables consistent patient experiences across every clinical and administrative workflow.