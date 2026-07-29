
# 1. Workflow Overview

## Purpose

The **Long-Term Care & Home Care Coordination Management** workflow governs the assessment, planning, coordination, monitoring, and optimization of healthcare services delivered to patients requiring ongoing care outside the acute hospital environment. It ensures seamless coordination between hospitals, home healthcare agencies, long-term care facilities, skilled nursing facilities, rehabilitation providers, primary care physicians, community organizations, caregivers, and patients to provide continuous, safe, and patient-centered care.

The workflow supports patients with chronic diseases, disabilities, frailty, advanced age, post-surgical recovery, palliative care needs, complex rehabilitation requirements, long-term ventilator support, home infusion therapy, wound care, and other conditions requiring longitudinal care beyond hospitalization.

Long-Term Care & Home Care Coordination Management serves as the enterprise capability responsible for orchestrating healthcare services across home-based and institutional long-term care settings while maintaining continuity with the patient's longitudinal care record.

Unlike **Care Coordination & Transitional Care Management**, which focuses on managing care transitions between healthcare settings, Long-Term Care & Home Care Coordination Management focuses on **ongoing coordination, monitoring, scheduling, quality oversight, and optimization of longitudinal care delivered in home and long-term care environments**.

The workflow begins once a patient is enrolled in home care or long-term care services.

---

# 2. Business Objectives

- Ensure continuity of long-term patient care.
- Improve home healthcare coordination.
- Optimize long-term care planning.
- Reduce avoidable hospitalizations.
- Improve chronic disease management.
- Support aging-in-place initiatives.
- Enhance caregiver collaboration.
- Improve patient independence and quality of life.
- Coordinate multidisciplinary long-term care services.
- Ensure regulatory compliance for home and long-term care.

---

# 3. Workflow Trigger

The workflow begins after:

- Hospital discharge to home healthcare.
- Admission to long-term care facility.
- Skilled nursing facility transfer.
- Chronic disease management enrollment.
- Home healthcare referral accepted.
- Palliative home care initiated.
- Home infusion therapy initiated.
- Home rehabilitation program started.
- Long-term ventilator support initiated.
- Community physician requests ongoing home care.

Common care programs include:

- Home Nursing Care
- Skilled Nursing Services
- Chronic Disease Management
- Home Rehabilitation
- Wound Care
- Home Infusion Therapy
- Home Respiratory Care
- Long-Term Ventilator Support
- Palliative Home Care
- Geriatric Care
- Dementia Care
- Hospice Care
- Home Medication Management
- Home Monitoring Programs

---

# 4. Actors

## Primary Actors

- Home Care Coordinator
- Long-Term Care Coordinator

## Supporting Actors

- Physician
- Home Health Nurse
- Nurse Practitioner
- Rehabilitation Therapist
- Medical Social Worker
- Pharmacist
- Dietitian
- Care Coordinator
- Case Manager

## External Actors

- Patient
- Family Members
- Caregivers
- Home Healthcare Agencies
- Skilled Nursing Facilities
- Long-Term Care Facilities
- Community Physicians
- Medical Equipment Providers
- Pharmacies
- Community Organizations

---

## Supporting Systems

- Long-Term Care & Home Care Coordination Management Service
- Electronic Medical Record (EMR)
- Care Coordination & Transitional Care Management Service
- Scheduling & Workforce Management System
- Home Healthcare Management System
- Remote Patient Monitoring Platform
- Community Resource Management Service
- Clinical Decision Support System (CDSS)
- Notification Service
- Audit Service

---

# 5. Preconditions

- Patient enrolled in long-term or home care.
- Care plan established.
- Responsible care provider assigned.
- Required consents documented.
- Home care or long-term care provider available.
- Equipment and service requirements identified.

---

# 6. Inputs

## Patient Information

- Demographics
- Contact Information
- Emergency Contacts
- Caregiver Information
- Advance Care Directives
- Preferred Language

---

## Clinical Information

- Diagnoses
- Medication List
- Allergies
- Functional Status
- Care Plans
- Rehabilitation Status
- Nursing Requirements

---

## Home Care Information

- Home Environment Assessment
- Equipment Requirements
- Caregiver Availability
- Visit Frequency
- Therapy Schedule
- Remote Monitoring Enrollment

---

## Operational Information

- Provider Availability
- Visit Schedules
- Community Resources
- Insurance Coverage
- Service Authorizations

---

# 7. High-Level Workflow

```
Enroll patient into long-term/home care
                ↓
Assess ongoing care requirements
                ↓
Develop longitudinal care coordination plan
                ↓
Coordinate multidisciplinary home services
                ↓
Monitor patient condition and service delivery
                ↓
Review care plan periodically
                ↓
Adjust services as patient needs evolve
                ↓
Discharge or conclude long-term care episode
```

---

# 8. Detailed Process Steps

## Step 1

The patient is enrolled into a home care or long-term care program.

Enrollment includes:

- Reviewing referral
- Confirming eligibility
- Identifying responsible providers
- Establishing care episode
- Assigning coordinator

The care episode begins.

---

## Step 2

A comprehensive assessment is completed.

Assessment includes:

- Functional ability
- Home safety
- Clinical stability
- Medication needs
- Caregiver capability
- Equipment requirements
- Nutrition
- Rehabilitation requirements

Care needs are documented.

---

## Step 3

A longitudinal care coordination plan is developed.

The plan defines:

- Nursing visits
- Physician reviews
- Therapy schedules
- Medication management
- Remote monitoring
- Caregiver education
- Emergency escalation plan
- Outcome goals

The care plan is approved.

---

## Step 4

Home care services are coordinated.

Coordination includes:

- Nursing visits
- Therapy sessions
- Equipment delivery
- Medication supply
- Home laboratory services
- Community support

Schedules are confirmed.

---

## Step 5

Care delivery is monitored.

Monitoring includes:

- Home visit completion
- Patient condition
- Medication adherence
- Vital signs
- Functional status
- Caregiver concerns
- Equipment functioning

Issues are escalated as required.

---

## Step 6

Periodic multidisciplinary reviews occur.

The care team evaluates:

- Clinical progress
- Functional improvement
- Goal achievement
- Service utilization
- Caregiver burden
- New healthcare needs

The care plan is updated.

---

## Step 7

Changes in patient status are managed.

Possible actions include:

- Increased visit frequency
- Reduced services
- Specialist referral
- Hospital readmission
- Hospice transition
- Rehabilitation re-enrollment

Care is adjusted accordingly.

---

## Step 8

The care episode concludes.

Reasons include:

- Goals achieved
- Transition to independent living
- Long-term facility admission
- Hospice enrollment
- Death
- Patient request

Closure documentation is completed.

---

## Step 9

Longitudinal records are archived.

Data supports:

- Population health
- Chronic disease analytics
- Quality improvement
- Regulatory reporting
- Future care planning

Workflow completed.

---

# 9. Decision Points

- Is home care clinically appropriate?
- Does the patient require long-term institutional care?
- Is the home environment safe?
- Are caregivers adequately prepared?
- Are additional community services required?
- Should visit frequency change?
- Is hospital readmission necessary?
- Can the care episode be concluded?

---

# 10. Business Rules

- Every enrolled patient shall have an approved longitudinal care plan.
- Home safety assessments shall be completed before initiating home services when required.
- Medication reconciliation shall be maintained throughout the care episode.
- Care plans shall be reviewed at predefined intervals or following significant clinical changes.
- Caregiver education shall be documented.
- Remote monitoring alerts shall follow approved escalation protocols.
- Care coordination shall remain active until formal episode closure.
- Every coordination activity shall be fully auditable.

---

# 11. Exception Scenarios

- Patient refuses home care.
- Unsafe home environment.
- Caregiver unavailable.
- Home equipment failure.
- Home visit missed.
- Sudden clinical deterioration.
- Community provider unavailable.
- Insurance authorization expires.
- Hospital readmission required.
- Enterprise integration failure.

---

# 12. Outputs

- Long-Term Care Plan
- Home Care Coordination Plan
- Home Visit Schedule
- Caregiver Education Record
- Remote Monitoring Enrollment
- Longitudinal Care Summary
- Episode Closure Summary
- Audit Record

---

# 13. Systems Involved

- Long-Term Care & Home Care Coordination Management Service
- Electronic Medical Record (EMR)
- Care Coordination & Transitional Care Management Service
- Scheduling & Workforce Management System
- Home Healthcare Management System
- Remote Patient Monitoring Platform
- Community Resource Management Service
- Clinical Decision Support System (CDSS)
- Notification Service
- Audit Service

---

# 14. Documents Generated

- Long-Term Care Plan
- Home Care Assessment
- Home Safety Assessment
- Visit Schedule
- Caregiver Education Record
- Home Care Progress Notes
- Longitudinal Care Summary
- Long-Term Care Audit Log

---

# 15. Notifications

### Internal

- Home Care Enrollment Completed
- Home Visit Scheduled
- Missed Home Visit Alert
- Remote Monitoring Alert
- Care Plan Updated
- Clinical Escalation Required
- Episode Review Due
- Care Episode Closed

### External

- Patient Appointment Reminder
- Caregiver Education Notification
- Home Healthcare Provider Assignment
- Equipment Delivery Confirmation
- Community Provider Update
- Follow-up Reminder

---

# 16. KPIs

### Clinical Performance

- Hospital Readmission Rate
- Chronic Disease Stability
- Functional Independence Improvement
- Medication Adherence Rate

### Operational Performance

- Home Visit Completion Rate
- Care Plan Review Compliance
- Visit Scheduling Efficiency
- Service Response Time

### Patient Outcomes

- Patient Satisfaction
- Caregiver Satisfaction
- Quality of Life Improvement
- Successful Aging-in-Place Rate

### Quality Performance

- Home Safety Assessment Completion
- Care Documentation Completeness
- Remote Monitoring Compliance
- Care Plan Goal Achievement

### Governance

- Audit Compliance
- Regulatory Compliance
- Home Care Accreditation Compliance
- Long-Term Care SLA Compliance

---

# 17. Pain Points (Current State)

- Home healthcare, long-term care facilities, hospitals, and community providers frequently operate using separate information systems with limited interoperability.
- Home visit scheduling, clinical documentation, and care coordination are often managed through disconnected workflows.
- Remote patient monitoring data may not be integrated into the longitudinal clinical record in real time.
- Caregivers often receive inconsistent education and limited visibility into evolving care plans.
- Medication management across multiple providers is prone to duplication, omissions, and reconciliation issues.
- Community providers frequently communicate using phone calls, paper records, or email, delaying care coordination.
- Changes in patient condition may not be communicated promptly across the multidisciplinary care team.
- Leadership lacks enterprise visibility into long-term care outcomes, service utilization, home visit performance, and population health trends.
- Outcome measurement is frequently focused on service delivery rather than long-term patient independence and quality of life.
- Regulatory audits require consolidating documentation from multiple organizations and external providers.

---

# 18. UX Opportunities

- **Long-Term Care Coordination Workspace** providing a unified view of longitudinal care plans, home visits, multidisciplinary activities, remote monitoring, and patient outcomes.
- **Home Care Dashboard** presenting upcoming visits, completed services, medication adherence, equipment status, and patient alerts.
- **Longitudinal Care Timeline** visualizing transitions, home visits, therapy sessions, remote monitoring events, hospitalizations, and care plan revisions.
- **Remote Monitoring Console** displaying real-time physiological data, alerts, trend analysis, and escalation recommendations.
- **Caregiver Portal** supporting care plans, medication schedules, educational materials, appointment reminders, secure messaging, and emergency guidance.
- **Community Provider Workspace** enabling secure collaboration among hospitals, home healthcare agencies, long-term care facilities, primary care providers, and rehabilitation teams.
- **Executive Population Health Dashboard** summarizing chronic disease outcomes, readmissions, service utilization, home visit compliance, and operational KPIs.
- **Resource Coordination Dashboard** optimizing workforce allocation, geographic routing, home visit scheduling, and equipment logistics.
- **Outcome Analytics Dashboard** correlating home care interventions with independence, hospitalization avoidance, patient satisfaction, and quality of life.
- **Enterprise Search** supporting retrieval by patient, care episode, home care provider, care coordinator, visit schedule, remote monitoring status, or outcome measure.

---

# 19. Future Automation Opportunities

- AI-powered predictive models identifying patients at risk of hospitalization, functional decline, caregiver burnout, or worsening chronic disease.
- Intelligent scheduling engines optimizing clinician routing, travel time, workforce utilization, visit frequency, and resource allocation.
- AI copilots assisting home care coordinators by generating visit summaries, identifying care gaps, recommending interventions, and prioritizing high-risk patients.
- Continuous remote monitoring integrated with predictive analytics to detect early signs of deterioration and trigger proactive interventions.
- Generative AI producing longitudinal care summaries, caregiver education materials, home visit documentation, and multidisciplinary progress reports.
- Digital care companions supporting medication reminders, symptom reporting, rehabilitation exercises, and patient education at home.
- Predictive resource planning forecasting home care demand, workforce requirements, equipment utilization, and community service capacity.
- Automated interoperability with home healthcare agencies and long-term care facilities enabling real-time exchange of care plans, visit outcomes, and monitoring data.
- Enterprise analytics correlating home care interventions with quality of life, hospital utilization, chronic disease outcomes, and value-based care performance.
- **Enterprise Intelligent Long-Term Care Platform** integrating home healthcare, long-term care coordination, remote patient monitoring, predictive analytics, AI-assisted care navigation, community services, caregiver engagement, and longitudinal population health management into a unified enterprise care ecosystem.

---

# 20. Enterprise Design Note

**Long-Term Care & Home Care Coordination Management** is an **enterprise Longitudinal Care Delivery Coordination capability** responsible for coordinating ongoing home healthcare and long-term care services after patients transition from acute care. It owns enrollment into home and long-term care programs, longitudinal care coordination plans, multidisciplinary service scheduling, home care oversight, remote monitoring coordination, caregiver engagement, periodic care reviews, and long-term care episode management. It **does not** own acute care transitions, inpatient clinical treatment, home healthcare agency operations, remote monitoring device management, or specialty-specific clinical documentation.

Ownership is intentionally separated across enterprise services:

- **Long-Term Care & Home Care Coordination Management Service** owns longitudinal care enrollment, ongoing coordination plans, multidisciplinary service orchestration, home visit coordination, long-term follow-up, caregiver engagement, and care episode governance.
- **Care Coordination & Transitional Care Management Service** owns transitions between care settings, discharge coordination, provider handoffs, and short-term post-discharge continuity.
- **Home Healthcare Management System** owns operational management of home healthcare visits, field clinician documentation, agency workforce management, and agency-specific operational workflows.
- **Remote Patient Monitoring Platform** owns connected medical devices, physiological data acquisition, alert generation, and device management.
- **Electronic Medical Record (EMR)** owns the longitudinal clinical record, diagnoses, medications, laboratory results, physician documentation, encounter history, and supporting clinical information.
- **Scheduling & Workforce Management System** owns workforce scheduling, clinician calendars, route optimization, visit assignments, and operational logistics.
- **Community Resource Management Service** owns community service coordination, external support programs, and non-clinical community resource integration.
- **Clinical Decision Support System (CDSS)** owns chronic disease management guidance, deterioration prediction models, home care recommendations, evidence-based care pathways, and escalation decision support.
- **Notification Service** owns visit reminders, caregiver communications, remote monitoring alerts, clinician notifications, appointment reminders, and escalation alerts.
- **Audit Service** owns immutable audit trails, care coordination history, care plan revisions, visit history, monitoring events, documentation changes, and regulatory compliance evidence.

### FHIR Resources

Long-Term Care & Home Care Coordination Management is an enterprise longitudinal care coordination capability supporting standardized interoperability through HL7 FHIR resources.

- **Patient** – Represents the individual receiving long-term care or home healthcare services.
- **EpisodeOfCare** – Represents the longitudinal home care or long-term care episode spanning ongoing services beyond acute care.
- **Encounter** – Represents home visits, long-term care encounters, telehealth visits, rehabilitation visits, nursing encounters, and periodic physician reviews.
- **CarePlan** – Represents the longitudinal home care or long-term care coordination plan, including multidisciplinary services, monitoring schedules, caregiver activities, and ongoing goals.
- **Goal** – Represents long-term clinical, functional, rehabilitation, chronic disease, quality-of-life, and independence goals monitored throughout the care episode.
- **ServiceRequest** – Represents requests for home nursing, rehabilitation, laboratory services, home infusion, equipment delivery, specialist consultation, or community support services.
- **Task** – Represents care coordination activities, visit scheduling, equipment delivery, caregiver education, follow-up tasks, and multidisciplinary coordination activities.
- **Observation** – Represents home assessments, functional status evaluations, remote monitoring measurements, chronic disease indicators, medication adherence observations, and patient-reported outcomes.
- **Condition** – Represents chronic diseases, disabilities, rehabilitation conditions, and other health conditions requiring ongoing coordinated care.
- **MedicationRequest** – Represents active medication therapy managed throughout long-term or home care.
- **MedicationAdministration** – Represents medications administered by home healthcare providers or long-term care staff when applicable.
- **Appointment** – Represents scheduled home visits, therapy appointments, telehealth reviews, physician follow-ups, and multidisciplinary care reviews.
- **Device** – Represents home medical equipment, remote monitoring devices, oxygen therapy equipment, infusion pumps, ventilators, mobility devices, and other clinical devices supporting home care.
- **Practitioner** – Represents physicians, nurses, therapists, pharmacists, dietitians, social workers, care coordinators, and other professionals participating in long-term care delivery.
- **PractitionerRole** – Represents organizational responsibilities and home care roles supporting longitudinal patient management.
- **Organization** – Represents hospitals, home healthcare agencies, long-term care facilities, skilled nursing facilities, community organizations, pharmacies, and partner healthcare providers participating in coordinated care.
- **Location** – Represents patient homes, long-term care facilities, skilled nursing facilities, outpatient clinics, rehabilitation centers, and community care locations where services are delivered.
- **DocumentReference** – Stores home care assessments, care plans, visit summaries, caregiver education records, home safety assessments, monitoring reports, and longitudinal care summaries.
- **Communication** – Supports patient communications, caregiver engagement, multidisciplinary collaboration, community provider communications, appointment reminders, and care coordination messaging.
- **Provenance** – Provides a complete audit trail for enrollment, care plan creation, visit coordination, monitoring events, documentation revisions, approvals, care transitions within the episode, and governance activities.
- **Identifier** – Represents long-term care episode identifiers, home care identifiers, visit identifiers, monitoring identifiers, caregiver coordination identifiers, equipment coordination identifiers, care plan identifiers, and enterprise longitudinal care tracking identifiers supporting complete end-to-end traceability.