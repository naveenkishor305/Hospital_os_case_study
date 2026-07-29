# 1. Workflow Overview

## Purpose

The Emergency Triage workflow rapidly assesses a patient's clinical condition upon arrival, determines the severity and urgency of care required, assigns an evidence-based triage category, directs the patient to the appropriate treatment area, and initiates priority-specific emergency care pathways. It ensures that limited emergency resources are allocated according to clinical need while supporting patient safety, operational efficiency, and standardized emergency care.

---

# 2. Business Objectives

- Prioritize patients according to clinical urgency.
    
- Ensure critically ill patients receive immediate care.
    
- Standardize emergency prioritization.
    
- Reduce preventable delays in treatment.
    
- Optimize emergency resource utilization.
    
- Support evidence-based triage protocols.
    
- Improve emergency department throughput.
    
- Enhance patient safety.
    
- Support disaster and surge management.
    
- Maintain complete triage documentation.
    

---

# 3. Workflow Trigger

The workflow begins immediately after Emergency Registration or directly after Emergency Arrival for patients requiring immediate assessment.

Possible triggers include:

- Walk-in patient.
    
- Ambulance arrival.
    
- Trauma patient.
    
- Pediatric emergency.
    
- Medical emergency.
    
- Psychiatric emergency.
    
- Disaster response.
    
- Mass casualty incident.
    

---

# 4. Actors

## Primary Actors

- Triage Nurse
    
- Emergency Nurse
    

---

## Supporting Clinical Actors

- Emergency Physician
    
- Trauma Team
    
- Emergency Medical Technician (EMT)
    
- Care Coordinator
    

---

## Supporting Systems

- Triage Management Service
    
- Emergency Management Service
    
- EMR/EHR
    
- Clinical Decision Support (CDS)
    
- Notification Service
    
- Bed Management Service
    
- Audit Service
    

---

# 5. Preconditions

- Emergency Arrival has been recorded.
    
- Emergency encounter exists.
    
- Patient identity has been verified or a temporary identifier has been assigned.
    
- Triage personnel are authorized.
    

---

# 6. Inputs

## Patient Information

- UHID / MRN or Temporary Identifier
    
- Name (if available)
    
- Age
    
- Gender
    

---

## Arrival Information

- Arrival Time
    
- Mode of Arrival
    
- Arrival Source
    
- Ambulance Handover Information
    

---

## Clinical Information

- Chief Complaint
    
- Presenting Symptoms
    
- Mechanism of Injury (if applicable)
    
- Initial Vital Signs
    
- Pain Score
    
- Mental Status
    
- Known Allergies
    
- Current Medications
    
- Relevant Medical History
    

---

## Operational Information

- Available Treatment Areas
    
- Resuscitation Bay Status
    
- Isolation Requirements
    
- Disaster Mode Status
    

---

# 7. High-Level Workflow

Receive patient

↓

Rapid clinical assessment

↓

Record presenting complaint

↓

Assess vital signs

↓

Evaluate acuity using triage protocol

↓

Assign triage category

↓

Determine treatment priority

↓

Assign treatment location

↓

Trigger emergency pathway (if required)

↓

Proceed to Emergency Nursing Assessment or immediate treatment

↓

Workflow completed

---

# 8. Detailed Process Steps

### Step 1

The triage clinician performs an immediate focused assessment upon patient arrival.

The objective is to rapidly identify life-threatening conditions rather than establish a definitive diagnosis.

---

### Step 2

Essential clinical information is collected.

This includes:

- Chief complaint
    
- Presenting symptoms
    
- Mechanism of injury (for trauma)
    
- Mental status
    
- Airway, breathing, and circulation assessment
    
- Initial pain assessment
    
- Initial vital signs (if clinically appropriate)
    

---

### Step 3

The patient's condition is evaluated using the organization's approved triage methodology.

Examples include:

- Emergency Severity Index (ESI)
    
- Canadian Triage and Acuity Scale (CTAS)
    
- Manchester Triage System (MTS)
    
- Australasian Triage Scale (ATS)
    
- Locally approved protocols
    

---

### Step 4

A triage category and target treatment timeframe are assigned.

Example (ESI):

- **Level 1** – Immediate life-saving intervention required.
    
- **Level 2** – High risk, severe distress, or altered mental status.
    
- **Level 3** – Stable but requiring multiple resources.
    
- **Level 4** – Stable, requiring one resource.
    
- **Level 5** – Stable, requiring minimal or no resources.
    

---

### Step 5

The patient is directed to the appropriate treatment area.

Examples include:

- Resuscitation Bay
    
- Trauma Bay
    
- Emergency Treatment Room
    
- Fast Track
    
- Pediatric Emergency Area
    
- Psychiatric Assessment Area
    
- Isolation Room
    
- Observation Unit
    

---

### Step 6

The Triage Management Service activates any required emergency pathways.

Examples include:

- Trauma activation
    
- STEMI pathway
    
- Stroke pathway
    
- Sepsis pathway
    
- Pediatric emergency pathway
    
- Behavioral health pathway
    
- Isolation precautions
    

---

### Step 7

The assigned triage category, clinical observations, and routing decisions are documented.

Patients awaiting treatment remain under triage oversight and are reassessed according to organizational policy, especially if their condition changes or waiting times exceed defined thresholds.

Workflow completed.

---

# 9. Decision Points

- Is the patient clinically stable?
    
- Is immediate resuscitation required?
    
- Which triage protocol applies?
    
- What triage category should be assigned?
    
- Is trauma activation required?
    
- Is a specialty pathway required?
    
- Does the patient require isolation?
    
- Is reassessment required while waiting?
    

---

# 10. Business Rules

- Every emergency patient shall undergo triage unless immediate life-saving intervention necessitates simultaneous assessment and treatment.
    
- Triage shall be performed using an approved, standardized methodology configured by the organization.
    
- Triage categories shall determine treatment priority rather than arrival order.
    
- Patients waiting for treatment shall be reassessed at intervals defined by organizational policy or sooner if their condition changes.
    
- Changes in clinical condition may result in triage category escalation or de-escalation with appropriate documentation.
    
- Specialized emergency pathways (e.g., trauma, stroke, STEMI, sepsis) shall be activated when clinical criteria are met.
    
- All triage assessments, category assignments, reassessments, and pathway activations shall be fully auditable.
    

---

# 11. Exception Scenarios

- Patient requires immediate resuscitation before formal triage.
    
- Unknown or unconscious patient.
    
- Multiple simultaneous critical arrivals.
    
- Mass casualty incident requiring disaster triage.
    
- Patient leaves before triage is completed.
    
- Aggressive or violent patient requiring security intervention.
    
- Communication barriers requiring interpreter services.
    
- Pediatric or geriatric patients requiring specialized triage protocols.
    
- System outage requiring paper-based triage.
    

---

# 12. Outputs

Successful completion generates:

- Emergency Triage Record
    
- Triage Category Assignment
    
- Treatment Priority
    
- Treatment Area Assignment
    
- Activated Clinical Pathways
    
- Triage Audit Log
    

---

# 13. Systems Involved

- Triage Management Service
    
- Emergency Management Service
    
- EMR/EHR
    
- Clinical Decision Support (CDS)
    
- Bed Management Service
    
- Notification Service
    
- Audit Service
    

---

# 14. Documents Generated

- Emergency Triage Record
    
- Triage Assessment
    
- Acuity Classification
    
- Clinical Pathway Activation Record
    
- Triage Reassessment Record
    
- Triage Audit Log
    

---

# 15. Notifications

### Emergency Physician

- High-Acuity Patient Alert
    
- Critical Triage Assignment
    
- Activated Emergency Pathway
    

### Nursing Team

- Treatment Area Assignment
    
- Reassessment Due Alert
    
- Isolation Requirement
    

### Trauma Team / Specialty Teams

- Trauma Activation
    
- Stroke Alert
    
- STEMI Alert
    
- Sepsis Alert
    

### Bed Management

- Resuscitation Bay Occupancy
    
- Isolation Room Requirement
    
- Observation Unit Request
    

---

# 16. KPIs

- Door-to-Triage Time
    
- Triage Completion Time
    
- Triage Accuracy Rate
    
- Time to Provider by Triage Category
    
- Percentage of Patients Requiring Re-triage
    
- Door-to-Resuscitation Time
    
- Door-to-STEMI Activation Time
    
- Door-to-Stroke Activation Time
    
- Left Without Being Seen (LWBS) Rate
    
- Emergency Department Throughput by Acuity Level
    

---

# 17. Pain Points (Current State)

- High patient volumes can delay triage, increasing risk for critically ill patients.
    
- Inconsistent application of triage protocols may lead to inappropriate prioritization.
    
- Failure to reassess waiting patients can result in deterioration going unrecognized.
    
- Manual activation of emergency pathways may delay time-sensitive interventions.
    
- Limited visibility into treatment area capacity can hinder appropriate patient routing.
    
- Disaster situations and mass casualty incidents place exceptional pressure on triage teams.
    
- Documentation burden may distract clinicians from rapid patient assessment.
    

---

# 18. UX Opportunities

- Guided triage workflows tailored to the selected triage methodology (e.g., ESI, CTAS, MTS, ATS).
    
- Color-coded acuity indicators with automatic countdown timers showing target treatment times.
    
- Real-time emergency department map displaying treatment area occupancy and patient distribution by triage level.
    
- One-screen triage interface optimized for rapid data entry during high-pressure situations.
    
- Automatic prompts for mandatory reassessment based on waiting time and assigned acuity.
    
- Integrated activation buttons for trauma, stroke, STEMI, sepsis, pediatric, psychiatric, and isolation pathways.
    
- Tablet-based triage applications allowing bedside assessment at the point of arrival.
    
- Dashboards highlighting patients approaching or exceeding target treatment times.
    

---

# 19. Future Automation Opportunities

- AI-assisted triage support that analyzes presenting symptoms, vital signs, pre-hospital data, and historical records to recommend—but not assign—an appropriate triage category for clinician review.
    
- Continuous monitoring integration that automatically alerts clinicians when waiting patients show signs of clinical deterioration.
    
- Predictive emergency department load balancing using real-time patient acuity, staffing, and bed availability.
    
- Natural language processing to summarize ambulance handover reports and pre-populate triage documentation.
    
- Intelligent routing recommendations based on treatment area capacity, specialty availability, and infection control requirements.
    
- Computer-assisted reassessment reminders prioritized by clinical risk rather than elapsed time alone.
    
- Population analytics identifying trends in triage accuracy, waiting times, and emergency pathway utilization.
    
- Integration with regional emergency systems to receive pre-arrival acuity estimates from ambulance services.
    