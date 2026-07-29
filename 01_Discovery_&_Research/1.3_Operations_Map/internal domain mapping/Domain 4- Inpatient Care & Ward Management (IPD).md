This document maps the internal workings of the Inpatient Wards. This is the continuous, 24/7 care engine of the hospital where long-term recovery, daily monitoring, and intensive resource coordination take place.

### Department 4.1: Central Nursing Stations

**Purpose**

To serve as the operational and clinical hub of a hospital floor, coordinating 24/7 patient monitoring, medication administration, and communication between doctors and support staff.

**Responsibilities**

- Executing physician orders.
    
- Administering scheduled and PRN (as-needed) medications (eMAR).
    
- Recording periodic vitals and Input/Output (I/O) charts.
    
- Managing shift handovers.
    
- Capturing all billable consumables used on the ward.
    

**Daily Tasks**

- Conduct nursing shift handovers (morning, afternoon, night).
    
- Dispense medications at exact scheduled times (e.g., 8 AM, 12 PM, 8 PM).
    
- Accompany Consultants on daily ward rounds; note down new orders.
    
- Indent (order) drugs from the central pharmacy for the next 24 hours.
    
- Record nursing progress notes.
    
- Draw blood for morning lab tests.
    

**Weekly Tasks**

- Ward inventory audits (checking crash cart and floor stock).
    
- Audit patient files for missing doctor signatures.
    

**Monthly Tasks**

- Medication error reporting and analysis.
    
- Nursing utilization and overtime analysis.
    

**Inputs**

- Admitted Patient.
    
- Doctor's Orders (CPOE).
    
- Dispensed Drugs (from Pharmacy).
    

**Outputs**

- Nursing Progress Notes.
    
- Administered Medication Log (eMAR).
    
- Vitals & I/O Flowsheets.
    
- Discharge Summaries (Drafted by Duty Doctors).
    

**Documents**

- Inpatient Case Sheet.
    
- eMAR (Electronic Medication Administration Record).
    
- Consent for Blood Transfusion.
    
- Shift Handover Log.
    

**Systems Used**

- Ward Dashboard / HIS IPD Module.
    
- eMAR Interface (often via tablet/mobile).
    
- Pneumatic Tube System (for sending blood samples to the lab).
    
- Nurse Call System.
    

**People (Actors)**

- Ward Nurses.
    
- Nursing Supervisors.
    
- Duty Medical Officers (DMOs).
    
- Consultants (on rounds).
    

**Pain Points**

- **Transcription Errors:** Doctors write orders on paper; nurses misread them and indent the wrong drug.
    
- **The eMAR Disconnect:** Nurses administer a drug but forget to click "Administered" in the system until the end of their shift, making the system data stale.
    
- **Hectic Handovers:** Shift changes involve chaotic verbal sharing of information for 30 patients, leading to forgotten critical updates.
    
- **Discharge Delays:** Waiting for the consultant to write the final discharge summary keeps the patient in the bed for hours after they are clinically cleared to leave.
    

**KPIs**

- Medication Administration Time Accuracy (Target: 100% on time).
    
- Nurse-to-Patient Ratio compliance.
    
- Inpatient Fall Rate / Pressure Ulcer Rate.
    
- Time to initiate Discharge Summary.
    

**Dependencies**

- Completely dependent on Pharmacy for timely drug delivery.
    
- Relies on Diagnostics for morning round reports.
    
- Feeds directly into IPD Billing for daily room and consumable charges.
    

### Department 4.2: Clinical Dietetics & Nutrition

**Purpose**

To assess, prescribe, and provide therapeutic nutrition tailored to the specific clinical needs, allergies, and cultural preferences of admitted patients.

**Responsibilities**

- Conducting nutritional assessments on newly admitted patients.
    
- Formulating specialized diets (e.g., Diabetic, Renal, Ryle's Tube feeding).
    
- Translating clinical diet orders into kitchen production sheets.
    
- Monitoring patient food intake and adjusting as necessary.
    

**Daily Tasks**

- Review the ADT list for new admissions.
    
- Visit patients to record dietary history and allergies.
    
- Check EMR for new clinical diagnoses (e.g., a patient suddenly diagnosed with hypertension needs a low-sodium diet).
    
- Send meal indents (Breakfast, Lunch, Dinner, Snacks) to the F&B/Kitchen department.
    

**Weekly Tasks**

- Coordinate with the kitchen on ingredient procurement based on the ward census.
    
- Provide nutritional counseling to patients preparing for discharge.
    

**Monthly Tasks**

- Audit kitchen hygiene and food safety standards.
    
- Analyze food wastage.
    

**Inputs**

- Patient Admission Data.
    
- Doctor's Dietary Orders (e.g., "NPO - Nothing by mouth", "Clear Liquids", "Diabetic Diet").
    
- Patient food allergies.
    

**Outputs**

- Nutritional Assessment Note.
    
- Kitchen Meal Indent.
    
- Patient Diet Chart.
    

**Documents**

- Nutritional Assessment Form.
    
- Diet Prescription Sheet.
    
- Daily Kitchen Production Log.
    

**Systems Used**

- Dietary Management Module (HIS).
    
- F&B (Food & Beverage) / Kitchen Interface.
    

**People (Actors)**

- Clinical Dieticians.
    
- F&B Managers / Chefs.
    
- Ward Boys / F&B Stewards (for delivery).
    

**Pain Points**

- **The "NPO" Miss:** A doctor orders a patient to be NPO (Nothing by mouth) for an upcoming surgery, but the system doesn't sync with the kitchen in real-time, resulting in a meal being delivered and the patient mistakenly eating it, forcing the surgery to be canceled.
    
- **Manual Aggregation:** Dieticians manually counting how many "Diabetic Lunches" vs "Renal Lunches" to tell the kitchen, leading to food waste or shortages.
    

**KPIs**

- Nutritional Assessment Completion Rate (Target: 100% within 24hrs of admission).
    
- Diet Order Accuracy.
    
- Food Wastage Percentage.
    

**Dependencies**

- Depends on Doctors for clinical diet instructions.
    
- Relies heavily on the Kitchen/F&B department for execution.