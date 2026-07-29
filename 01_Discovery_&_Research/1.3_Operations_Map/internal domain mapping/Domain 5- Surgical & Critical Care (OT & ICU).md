This document maps the internal workings of the most resource-intensive, high-risk, and highly regulated domains in the facility.

### Department 5.1: Pre-Anesthesia Checkup (PAC) Clinic

**Purpose**

To systematically assess a patient’s medical history, current physiological status, and diagnostic reports to determine their fitness for undergoing anesthesia and surgery, thereby minimizing intra-operative risks.

**Responsibilities**

- Conducting pre-operative clinical assessments.
    
- Reviewing complex diagnostic reports (Cardiology, Pulmonology, Pathology).
    
- Obtaining informed anesthesia and surgical consents.
    
- Formulating the perioperative management plan (e.g., stopping blood thinners).
    
- Clearing patients for the final OT schedule.
    

**Daily Tasks**

- Evaluate elective surgery patients scheduled for the next 24-48 hours.
    
- Perform urgent bedside PACs for emergency trauma cases in the ER or Ward.
    
- Counsel patients and relatives on anesthesia risks.
    
- Coordinate with specialty consultants (e.g., Cardiologist) for specific clearances.
    

**Weekly Tasks**

- Review PAC rejection rates (surgeries cancelled due to medical unfitness).
    
- Update standard PAC protocols based on new clinical guidelines.
    

**Monthly Tasks**

- Audit consent form compliance (checking for missing signatures or dates).
    

**Inputs**

- "Advice for Surgery" order from the Surgeon.
    
- Patient's complete historical EMR and recent diagnostic reports.
    
- Specialty clearances (if requested).
    

**Outputs**

- PAC Fitness Status (Fit, Unfit, or Fit with High Risk).
    
- Pre-medication orders.
    
- Signed Anesthesia Consent Forms.
    

**Documents**

- PAC Assessment Form.
    
- Informed Consent for Anesthesia.
    
- High-Risk Consent Form (if applicable).
    

**Systems Used**

- HIS - PAC Module / Clinical EMR.
    
- PACS (to view cardiac or pulmonary imaging).
    
- OT Scheduling Board (read-only view).
    

**People (Actors)**

- Anesthesiologists.
    
- PAC Nurses.
    
- Surgeons.
    
- Patients and Next of Kin.
    

**Pain Points**

- **Missing Diagnostics:** The anesthesiologist sits down to do the PAC, but the patient's echo or blood reports aren't uploaded yet, requiring the patient to wait hours or come back the next day.
    
- **Paper Consent Bottlenecks:** Physical consent forms get lost between the PAC clinic, the ward, and the OT, causing last-minute surgery delays while duplicates are signed.
    

**KPIs**

- PAC Completion Rate (Target: >95% completed 24hrs before elective surgery).
    
- Case Cancellation Rate due to incomplete PAC.
    
- Average PAC Assessment Time.
    

**Dependencies**

- Critically relies on Diagnostics for complete, timely reports.
    
- Feeds directly into the OT Scheduler and Admission Desk.
    

### Department 5.2: Operating Theatres (OT) & CSSD

**Purpose**

To provide a highly controlled, sterile environment for executing surgical procedures while managing the complex logistics of scheduling, equipment, surgical implants, and intra-operative documentation.

**Responsibilities**

- Managing the dynamic OT schedule and resolving surgeon clashes.
    
- Executing surgical procedures (Time Out, Incision, Closure).
    
- Documenting intra-operative events, vitals, blood loss, and anesthesia notes.
    
- Tracking and billing high-value surgical implants and consumables.
    
- Sterilizing and packing surgical instruments (Central Sterile Services Department - CSSD).
    

**Daily Tasks**

- Finalize the OT list for the day and allocate specific theatres (e.g., OT 1 for Ortho, OT 2 for Neuro).
    
- Prepare instrument trolleys and check equipment (cautery, monitors, anesthesia workstations).
    
- Conduct the WHO Surgical Safety Checklist (Sign-in, Time-out, Sign-out).
    
- Record real-time consumable usage (sutures, meshes, implants) during the case.
    
- CSSD: Decontaminate, autoclave, and barcode-scan sterile trays for the next day.
    

**Weekly Tasks**

- OT fumigation and deep cleaning protocols.
    
- Audit high-value implant inventory (e.g., titanium plates, pacemakers).
    

**Monthly Tasks**

- Analyze Surgeon Utilization Rates (actual cut time vs. blocked time).
    
- Monitor Surgical Site Infection (SSI) rates.
    

**Inputs**

- PAC-cleared Patient.
    
- Blood products (from Blood Bank).
    
- Sterile Instrument Trays (from CSSD).
    
- High-value Implants (from Supply Chain/Vendors).
    

**Outputs**

- Post-Operative Patient (transferred to ICU or Recovery).
    
- Operative Notes & Anesthesia Record.
    
- Consumable/Implant Usage Log (for billing).
    
- Biopsy Samples (sent to Histopathology).
    

**Documents**

- WHO Surgical Safety Checklist.
    
- Surgeon's Operative Note.
    
- Anesthesia Record (Intra-op flowsheet).
    
- Implant usage barcode stickers/invoices.
    
- CSSD Sterilization Log.
    

**Systems Used**

- HIS - OT Management System.
    
- Anesthesia Information Management System (AIMS - often IoT integrated).
    
- CSSD Barcode Tracking System.
    
- Inventory / ERP module.
    

**People (Actors)**

- Surgeons.
    
- Anesthesiologists.
    
- Scrub Nurses & Circulating Nurses.
    
- OT Technicians & Perfusionists.
    
- CSSD Technicians.
    

**Pain Points**

- **Scheduling Tetris:** Surgeons demand specific slots, cases run overtime, and emergency cases crash the elective list, requiring constant, chaotic manual rescheduling via phone calls.
    
- **Inventory Leakage:** During a massive trauma case, nurses rip open dozens of sutures and gauze packs. After the surgery, they forget to log them all into the HIS, resulting in massive revenue loss.
    
- **Transcription Errors:** The surgeon verbally dictates the operative note to a junior doctor who types it poorly, leading to insurance claim denials due to insufficient clinical detail.
    

**KPIs**

- OT Turnaround Time (Time between one patient rolling out and the next rolling in).
    
- First Case On-Time Start (FCOTS) percentage.
    
- OT Utilization Rate (Target: 75-85%).
    
- Inventory Variance (Actual vs. Billed).
    

**Dependencies**

- Depends on Supply Chain for implants and CSSD for instruments.
    
- Depends on Blood Bank for cross-matched blood.
    
- Dictates the workload for the ICU (post-op recovery).
    

### Department 5.3: Intensive Care Units (MICU/SICU/NICU)

**Purpose**

To provide life-sustaining medical care, continuous invasive monitoring, and complex pharmacological support for critically ill or unstable patients.

**Responsibilities**

- Continuous 1:1 or 1:2 patient monitoring.
    
- Managing life-support equipment (ventilators, ECMO, dialysis machines).
    
- Administering complex, titrated intravenous (IV) infusions (e.g., inotropes, sedatives).
    
- Conducting multidisciplinary clinical rounds.
    
- Coordinating end-of-life care and organ donation protocols.
    

**Daily Tasks**

- Record high-frequency vitals (e.g., every 15 to 60 minutes).
    
- Calculate and adjust IV drip rates based on real-time blood pressure.
    
- Perform bedside procedures (central lines, intubation).
    
- Indent emergency drugs and specialized nutrition.
    
- Counsel highly stressed family members during designated visiting hours.
    

**Weekly Tasks**

- Audit central line and catheter days to prevent hospital-acquired infections (CLABSI, CAUTI).
    
- Check calibration of all syringe pumps and monitors.
    

**Monthly Tasks**

- Analyze ICU Mortality Rates (APACHE II / SOFA scores).
    
- Review Average Length of Stay (ALOS) in the ICU.
    

**Inputs**

- Critically ill patient (from ER, OT, or Ward deterioration).
    
- Continuous data streams from biomedical monitors.
    
- High-frequency STAT lab results (e.g., Arterial Blood Gases - ABG).
    

**Outputs**

- Stabilized Patient (transferred to Ward).
    
- Detailed ICU Flowsheets and Progress Notes.
    
- Death Summaries (if applicable).
    

**Documents**

- ICU Daily Flowsheet (24-hour grid of vitals, I/O, meds).
    
- Central Line / Invasive Procedure Consents.
    
- DNR (Do Not Resuscitate) Orders.
    
- Brain Death Declaration Forms.
    

**Systems Used**

- Clinical Information System (CIS) / Specialized ICU EMR.
    
- Device Integration Middleware (IoT connecting monitors to EMR).
    
- eMAR (with complex titration capabilities).
    

**People (Actors)**

- Intensivists / Critical Care Specialists.
    
- Critical Care Nurses.
    
- Respiratory Therapists.
    
- Clinical Pharmacists.
    

**Pain Points**

- **Data Overload & Manual Entry:** A nurse spends 20 minutes every hour copying numbers from a ventilator screen onto a paper flowsheet or typing them into an EMR, introducing errors and taking time away from patient care.
    
- **Alarm Fatigue:** Monitors beep constantly for non-critical reasons, leading staff to ignore them, which risks missing a genuine life-threatening event.
    
- **Complex Billing:** ICU billing is heavily itemized (hourly monitor charges, ventilator charges, syringe pump charges). If a nurse forgets to log when a ventilator was taken off, the patient is overbilled, leading to disputes.
    

**KPIs**

- ICU Length of Stay.
    
- Ventilator-Associated Pneumonia (VAP) Rate.
    
- Unplanned Extubation Rate.
    
- Device Integration Uptime.
    

**Dependencies**

- Relies on ER/OT for incoming patients.
    
- Heavily dependent on STAT Diagnostics (Labs/Radiology) and Pharmacy.