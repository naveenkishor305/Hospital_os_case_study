
# 1. Workflow Overview

## Purpose

The Emergency Discharge Planning workflow enables clinicians to determine discharge readiness, prepare a comprehensive discharge plan, coordinate follow-up care, reconcile medications, provide patient education, and address barriers to safe discharge. It ensures patients transition safely from emergency care to home or other community settings while reducing avoidable readmissions and supporting continuity of care.

---

# 2. Business Objectives

- Ensure safe emergency discharge.
    
- Standardize discharge planning.
    
- Reduce avoidable readmissions.
    
- Improve continuity of care.
    
- Support medication safety.
    
- Improve patient understanding of care instructions.
    
- Coordinate follow-up services.
    
- Identify discharge risks.
    
- Improve patient outcomes.
    
- Maintain complete auditability.
    

---

# 3. Workflow Trigger

The workflow begins when the treating clinician determines that inpatient admission or continued observation is not required and the patient is clinically suitable for discharge.

Typical triggers include:

- Clinical improvement.
    
- Observation goals achieved.
    
- Specialist recommendation for discharge.
    
- Negative diagnostic workup.
    
- Successful treatment response.
    
- Completion of emergency procedures.
    
- Stable reassessment findings.
    

---

# 4. Actors

## Primary Actors

- Emergency Physician
    

---

## Supporting Clinical Actors

- Emergency Nurse
    
- Pharmacist
    
- Care Coordinator
    
- Case Manager
    
- Social Worker
    
- Consulting Specialist
    
- Discharge Coordinator
    

---

## Supporting Systems

- Discharge Planning & Care Transition Service
    
- EMR/EHR
    
- Medication Management Service
    
- Clinical Documentation Service
    
- Referral Management Service
    
- Appointment Scheduling Service
    
- Notification Service
    
- Patient Portal
    
- Audit Service
    

---

# 5. Preconditions

- Emergency encounter is active.
    
- Patient is clinically stable for discharge.
    
- Required investigations have been reviewed or appropriately addressed.
    
- Discharge criteria have been satisfied.
    

---

# 6. Inputs

## Patient Information

- UHID / MRN
    
- Encounter ID
    
- Demographics
    
- Contact Information
    

---

## Clinical Information

- Final Diagnosis
    
- Clinical Assessment
    
- Vital Signs
    
- Laboratory Results
    
- Imaging Results
    
- Procedures Performed
    
- Medication History
    
- Allergies
    

---

## Discharge Planning Information

- Discharge Criteria
    
- Medication Changes
    
- Follow-up Requirements
    
- Community Services
    
- Rehabilitation Needs
    
- Home Support Assessment
    
- Patient Education Requirements
    

---

## Enterprise Information

- Clinical Pathways
    
- Follow-up Protocols
    
- Community Resource Directory
    
- Organizational Discharge Policies
    

---

# 7. High-Level Workflow

Assess discharge readiness

↓

Identify discharge needs

↓

Reconcile medications

↓

Develop discharge plan

↓

Arrange follow-up care

↓

Prepare patient education

↓

Resolve discharge barriers

↓

Approve discharge readiness

↓

Workflow completed

---

# 8. Detailed Process Steps

### Step 1

The clinician confirms that discharge is clinically appropriate.

Assessment includes:

- Clinical stability.
    
- Resolution or acceptable improvement of presenting condition.
    
- Review of investigations.
    
- Risk of deterioration.
    
- Ability to continue care outside the hospital.
    

---

### Step 2

The Discharge Planning & Care Transition Service performs a structured discharge readiness assessment.

The assessment evaluates:

- Medical stability.
    
- Functional status.
    
- Cognitive status.
    
- Mobility.
    
- Social support.
    
- Transportation.
    
- Home environment.
    
- Ability to obtain medications.
    
- Need for caregiver assistance.
    

---

### Step 3

Medication reconciliation is completed.

The Medication Management Service verifies:

- Medications to continue.
    
- New prescriptions.
    
- Medications to discontinue.
    
- Dosage changes.
    
- Drug interactions.
    
- Allergy considerations.
    

---

### Step 4

A personalized discharge care plan is developed.

The plan may include:

- Home care instructions.
    
- Activity recommendations.
    
- Dietary advice.
    
- Wound care.
    
- Medical device instructions.
    
- Warning signs requiring urgent medical attention.
    
- Return-to-ED instructions.
    

---

### Step 5

Follow-up care is coordinated.

Activities may include:

- Primary care appointment.
    
- Specialist follow-up.
    
- Diagnostic testing.
    
- Rehabilitation referral.
    
- Home healthcare services.
    
- Community nursing.
    
- Social support services.
    

---

### Step 6

Patient and caregiver education is planned.

Education topics include:

- Diagnosis.
    
- Treatment received.
    
- Medication instructions.
    
- Follow-up schedule.
    
- Self-care.
    
- Emergency warning signs.
    
- Contact information for assistance.
    

The education plan should account for language preferences, health literacy, cognitive status, and accessibility needs.

---

### Step 7

Potential discharge barriers are identified and addressed.

Examples include:

- Transportation difficulties.
    
- Medication affordability.
    
- Lack of caregiver support.
    
- Housing instability.
    
- Limited health literacy.
    
- Need for medical equipment.
    
- Insurance or authorization issues.
    

---

### Step 8

The clinician reviews the completed discharge plan and confirms discharge readiness.

The patient is marked as **Ready for Discharge**, and responsibility transitions to the Emergency Discharge workflow for execution.

Workflow completed.

---

# 9. Decision Points

- Is the patient medically stable for discharge?
    
- Have discharge criteria been met?
    
- Are medications reconciled?
    
- Are follow-up services required?
    
- Does the patient understand the discharge plan?
    
- Are discharge barriers resolved?
    
- Is additional observation or admission required?
    
- Is discharge safe based on clinical and social factors?
    

---

# 10. Business Rules

- Discharge planning shall begin as early as clinically appropriate and continue throughout the emergency encounter.
    
- Discharge readiness shall include evaluation of medical, functional, social, and environmental factors.
    
- Medication reconciliation shall be completed before discharge planning is finalized.
    
- Follow-up requirements shall be documented and communicated to the patient and, where appropriate, the next care provider.
    
- Patient education shall be tailored to the individual's language, health literacy, cognitive ability, and accessibility needs.
    
- Unresolved discharge barriers shall be addressed or documented with an appropriate mitigation plan before discharge proceeds.
    
- All discharge planning activities, assessments, education, referrals, and readiness decisions shall be fully auditable.
    

---

# 11. Exception Scenarios

- New abnormal investigation results become available after discharge planning begins.
    
- Patient deteriorates and no longer meets discharge criteria.
    
- Required follow-up services cannot be arranged.
    
- Medication reconciliation identifies unresolved safety concerns.
    
- Patient declines recommended follow-up or discharge instructions.
    
- Social or environmental risks prevent safe discharge.
    
- Interpreter or caregiver unavailable for education.
    
- System outage requiring manual discharge planning documentation.
    

---

# 12. Outputs

Successful completion generates:

- Discharge Readiness Assessment
    
- Emergency Discharge Plan
    
- Medication Reconciliation Record
    
- Follow-up Care Plan
    
- Patient Education Plan
    
- Discharge Planning Audit Log
    

---

# 13. Systems Involved

- Discharge Planning & Care Transition Service
    
- EMR/EHR
    
- Medication Management Service
    
- Clinical Documentation Service
    
- Referral Management Service
    
- Appointment Scheduling Service
    
- Notification Service
    
- Patient Portal
    
- Audit Service
    

---

# 14. Documents Generated

- Emergency Discharge Plan
    
- Medication Reconciliation Record
    
- Follow-up Plan
    
- Referral Documentation
    
- Patient Education Record
    
- Discharge Planning Audit Log
    

---

# 15. Notifications

### Patient / Caregiver

- Discharge Plan Ready
    
- Follow-up Requirements
    
- Education Available
    

### Primary Care Provider (where applicable)

- Emergency Visit Summary
    
- Follow-up Recommendation
    

### Specialist

- Follow-up Referral Generated
    
- Review Requested
    

### Pharmacy

- Prescription Ready
    
- Medication Reconciliation Completed
    

### Care Coordination Team

- Community Services Required
    
- Home Care Referral Initiated
    

---

# 16. KPIs

- Discharge Planning Completion Rate
    
- Medication Reconciliation Completion Rate
    
- Follow-up Appointment Scheduling Rate
    
- Patient Education Completion Rate
    
- Average Time from Discharge Decision to Discharge Readiness
    
- Unplanned ED Return Within 72 Hours
    
- 30-Day Readmission Rate
    
- Discharge Barrier Resolution Rate
    
- Referral Completion Rate
    
- Patient Understanding/Teach-Back Compliance Rate
    

---

# 17. Pain Points (Current State)

- Discharge planning is often initiated too late, resulting in prolonged emergency department stays.
    
- Medication reconciliation may be incomplete, increasing the risk of adverse drug events after discharge.
    
- Follow-up appointments and community services are frequently arranged manually, leading to delays or missed continuity of care.
    
- Patients with limited health literacy, language barriers, or cognitive impairment may not fully understand discharge instructions.
    
- Social determinants of health, such as transportation, housing instability, or financial limitations, can prevent safe discharge but are inconsistently assessed.
    
- Emergency clinicians often lack visibility into whether follow-up recommendations are successfully completed after discharge.
    
- Documentation of patient education and caregiver understanding may be inconsistent across providers.
    

---

# 18. UX Opportunities

- Discharge readiness dashboard displaying clinical stability, pending investigations, medication reconciliation status, follow-up tasks, and unresolved discharge barriers.
    
- Interactive discharge planning checklist that adapts based on diagnosis, age, risk factors, and organizational care pathways.
    
- Integrated medication reconciliation interface highlighting new, changed, continued, and discontinued medications with safety alerts.
    
- Patient education builder generating personalized multilingual instructions with diagnosis-specific guidance, warning signs, and self-care recommendations.
    
- Follow-up coordination workspace integrating appointment scheduling, referrals, community services, and home healthcare requests.
    
- Teach-back documentation tools allowing clinicians to record patient understanding and caregiver participation.
    
- Visual risk indicators for patients at increased risk of readmission, medication non-adherence, or post-discharge complications.
    
- Mobile-friendly patient portal integration enabling access to discharge plans, medications, appointments, educational materials, and secure messaging.
    

---

# 19. Future Automation Opportunities

- AI-assisted discharge readiness assessment combining clinical status, investigations, medications, functional assessment, and social determinants to identify patients who may require additional planning before discharge.
    
- Predictive models estimating the risk of emergency department return, hospital readmission, medication non-adherence, or post-discharge complications to support targeted interventions.
    
- Automated generation of personalized discharge plans using structured clinical data while allowing clinician review and modification.
    
- Intelligent follow-up scheduling that coordinates appointments, diagnostic testing, referrals, and community services based on organizational pathways and patient preferences.
    
- AI-powered patient education that adapts instructions to language, literacy level, cognitive status, and accessibility requirements.
    
- Enterprise analytics evaluating discharge efficiency, follow-up completion, readmissions, patient education effectiveness, and post-discharge outcomes.
    
- Integration with remote patient monitoring and digital health platforms to support ongoing follow-up for high-risk patients after emergency discharge.
    
- Standards-based interoperability using HL7 FHIR **CarePlan**, **MedicationRequest**, **MedicationStatement**, **Appointment**, **ServiceRequest**, **Communication**, and **Task** resources to support coordinated discharge planning across the healthcare ecosystem.
    

---
