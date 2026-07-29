

This document maps the internal workings of the Outpatient Care domain, focusing on the high-volume, episodic clinical encounters that do not require overnight admission.

### Department 2.1: General OPD (Triage & Vitals)

**Purpose**

To act as the clinical filter for the outpatient department, gathering baseline physiological data and chief complaints before the patient sees the specialist, thereby saving the doctor's time.

**Responsibilities**

- Initial nursing assessment.
    
- Recording vital signs (Blood Pressure, Heart Rate, SpO2, Temperature, BMI).
    
- Capturing the primary chief complaint.
    
- Queueing and routing patients to the correct consultation room.
    

**Daily Tasks**

- Call patients from the waiting area based on token/appointment sequence.
    
- Measure and log vitals into the EMR.
    
- Flag abnormal vitals (e.g., severe hypertension) for immediate doctor attention.
    
- Manage crowd control outside consultation rooms.
    

**Weekly Tasks**

- Calibrate weighing scales and BP monitors.
    
- Restock triage consumables (thermometer covers, sanitizers, gloves).
    

**Monthly Tasks**

- Audit the percentage of patients who had vitals recorded prior to consultation.
    

**Inputs**

- Registered patient arrival from the Front Desk.
    
- Token/Queue Number.
    

**Outputs**

- Baseline Clinical Data (Vitals & Chief Complaint) saved to EMR.
    
- Patient queued in the Doctor's digital waiting list.
    

**Documents**

- Nursing Assessment Sheet (if paper fallback).
    
- Vitals Flowsheet.
    

**Systems Used**

- HIS - Clinical Triage Module.
    
- Queue Management System (QMS) displays.
    
- Integrated Medical Devices (IoT BP machines - optional).
    

**People (Actors)**

- OPD Triage Nurses.
    
- Medical Assistants.
    
- Patients.
    

**Pain Points**

- **Double Entry:** Nurses write vitals on a slip of paper and type them into the system later, increasing error rates.
    
- **Queue Blindness:** Doctors inside the room cannot see how many patients are waiting outside, leading to poor time management.
    
- **Language Barriers:** Capturing accurate chief complaints rapidly when there is a language gap.
    

**KPIs**

- Average Triage Time per Patient (Target: < 3 mins).
    
- Vitals Capture Rate (Target: 100% of patients).
    

**Dependencies**

- Depends on Front Desk for timely registration.
    
- Pushes data directly to the Specialty Consultation EMR.
    

### Department 2.2: Specialty Consultation Clinics

**Purpose**

The core revenue and diagnostic engine of the outpatient workflow, where physicians evaluate, diagnose, and prescribe treatment plans.

**Responsibilities**

- Reviewing patient history and baseline vitals.
    
- Conducting clinical examinations.
    
- Writing SOAP notes (Subjective, Objective, Assessment, Plan).
    
- Generating e-prescriptions (eRx) and ordering diagnostic tests (CPOE).
    
- Advising on admissions or follow-up schedules.
    

**Daily Tasks**

- Review the daily appointment roster.
    
- Read previous encounter notes and historical lab results.
    
- Type or dictate clinical notes.
    
- E-prescribe medications with correct dosages and durations.
    
- Order X-rays, MRIs, or blood panels directly from the interface.
    

**Weekly Tasks**

- Review pending diagnostic reports for patients seen earlier in the week.
    
- Finalize any drafted/unsigned clinical notes.
    

**Monthly Tasks**

- Departmental clinical audits (peer review of EMR notes).
    

**Inputs**

- Patient with baseline vitals from Triage.
    
- Historical Medical Records (EMR).
    
- Diagnostic Reports (from LIS/PACS).
    

**Outputs**

- Completed Clinical Encounter Note.
    
- E-Prescription.
    
- Diagnostic Orders.
    
- Advice for Admission (if needed).
    

**Documents**

- OPD Consultation Report.
    
- Medical Certificate (Sick Leave).
    
- Referral Letter.
    

**Systems Used**

- EMR (Electronic Medical Record) / Physician Dashboard.
    
- CPOE (Computerized Provider Order Entry).
    
- Voice-to-Text Dictation Software.
    

**People (Actors)**

- Consultants / Specialists.
    
- Resident Doctors.
    
- Medical Scribes (in high-volume clinics).
    

**Pain Points**

- **Click Fatigue:** EMRs require too many clicks to order a simple paracetamol or complete a routine note, slowing the doctor down.
    
- **Context Switching:** Doctors have to open multiple tabs to see past lab results while writing a current prescription.
    
- **Illegible Writing:** (If using paper) leads to massive medication errors at the pharmacy.
    

**KPIs**

- Average Consultation Time.
    
- E-prescription adoption rate (Target: > 90%).
    
- Order Entry Turnaround Time.
    

**Dependencies**

- Receives inputs from Triage and Diagnostics.
    
- Pushes outputs to Pharmacy, Diagnostics, and RCM (Billing).
    

### Department 2.3: Day-Care & Minor Procedures

**Purpose**

To provide a space for short-term treatments (e.g., dialysis, chemotherapy, minor suturing, IV fluids) that require clinical observation but not an overnight inpatient stay.

**Responsibilities**

- Managing the day-care bed/chair inventory.
    
- Administering procedural treatments.
    
- Tracking consumables used during the procedure.
    
- Discharging the patient on the same day.
    

**Daily Tasks**

- Prepare procedure trays.
    
- Administer IV medications or perform minor surgical procedures.
    
- Record procedural notes and post-procedure vitals.
    
- Log all syringes, drugs, and consumables used for billing.
    

**Weekly Tasks**

- Indent standard procedure kits from Central Stores.
    
- Audit day-care medication stock.
    

**Monthly Tasks**

- Analyze day-care capacity utilization.
    

**Inputs**

- Procedure Order (from Consultant).
    
- Day-care admission ticket.
    

**Outputs**

- Procedure Note.
    
- Consumable Usage Log (sent to billing).
    
- Day-care Discharge Summary.
    

**Documents**

- Minor Procedure Consent Form.
    
- Day-Care Record Sheet.
    

**Systems Used**

- HIS - Day-Care Management Module.
    
- Pharmacy/Inventory Indenting System.
    

**People (Actors)**

- Duty Doctors.
    
- Day-care Nurses.
    
- Patients.
    

**Pain Points**

- **Lost Revenue (Consumables):** Nurses often forget to log every single syringe, gauze, or IV fluid bag used, leading to unbilled inventory leakage.
    
- **Bed Blocking:** Patients stay in the day-care chair longer than clinically necessary because they are waiting for the final bill to be generated.
    

**KPIs**

- Day-care Bed Turnover Rate.
    
- Inventory Variance (Actual vs. Billed consumables).
    

**Dependencies**

- Depends on Consultants for procedure orders.
    
- Critically depends on Pharmacy for immediate drug dispatch and Billing for fast checkout.