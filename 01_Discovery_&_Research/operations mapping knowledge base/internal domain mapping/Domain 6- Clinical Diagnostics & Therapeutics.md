This document maps the investigative backbone of the hospital. Diagnostics are the highest-volume transaction engines in the facility; speed and accuracy here dictate the pace of care everywhere else.

### Department 6.1: Pathology & Laboratory Medicine

**Purpose**

To collect, process, and analyze biological samples to provide clinicians with the accurate biochemical, microbiological, and histological data required for medical decision-making.

**Responsibilities**

- Safe phlebotomy and sample collection.
    
- Generating and applying unique barcodes to link samples to patients.
    
- Operating complex automated lab analyzers.
    
- Validating abnormal results (Pathologist sign-off).
    
- Immediately alerting clinical teams of "Critical Values" (e.g., dangerously low potassium).
    

**Daily Tasks**

- Draw blood from OPD walk-ins and IPD morning rounds.
    
- Centrifuge and aliquot samples for different testing benches (Hematology, Biochemistry, etc.).
    
- Run internal quality control (QC) samples on machines before starting patient batches.
    
- Process samples through bi-directional analyzer interfaces.
    
- Review and digitally sign off on test results.
    
- Dispatch reports to the EMR, patient portals, and WhatsApp.
    

**Weekly Tasks**

- Re-calibrate machines and run external quality assurance (EQAS) tests.
    
- Manage the inventory of reagents and test kits (strict cold chain maintenance).
    

**Monthly Tasks**

- Analyze Turnaround Time (TAT) for STAT (urgent) vs. Routine tests.
    
- Audit sample rejection rates.
    

**Inputs**

- CPOE Lab Order (from Doctor).
    
- Biological Sample (Blood, Urine, Tissue).
    
- Reagents and Consumables.
    

**Outputs**

- Validated Laboratory Report.
    
- Critical Value Alerts (SMS/System pop-up).
    
- Consumed inventory data (for reordering).
    

**Documents**

- Lab Request Requisition.
    
- Final Pathology Report.
    
- Specimen Rejection Log.
    
- Critical Value Intimation Register.
    

**Systems Used**

- LIS (Laboratory Information System).
    
- Middleware (Interfacing LIS with hardware analyzers).
    
- Phlebotomy Queuing and Barcoding System.
    

**People (Actors)**

- Pathologists / Microbiologists.
    
- Lab Technicians.
    
- Phlebotomists.
    
- Patients.
    

**Pain Points**

- **Pre-Analytical Errors:** A nurse in the ICU puts the wrong barcode sticker on a blood tube. The lab processes it, and the results are attached to the wrong patient, potentially causing a fatal clinical error.
    
- **Interface Failures:** The software bridge between the $100,000 analyzer and the HIS goes down. Technicians must print results on paper and manually type them into the computer, causing massive delays and typo risks.
    
- **Reagent Wastage:** Lab reagents have very short expiry dates once opened. Poor inventory tracking leads to expired reagents being thrown away, costing the hospital thousands of dollars.
    

**KPIs**

- STAT Turnaround Time (Target: < 1 hour).
    
- Routine Turnaround Time (Target: < 4 hours).
    
- Sample Rejection Rate (due to hemolysis, wrong tube, etc.).
    
- Analyzer Uptime.
    

**Dependencies**

- Relies on Doctors (OPD/IPD/ER) for orders.
    
- Output is the primary dependency for all clinical decision-making.
    

### Department 6.2: Radiology & Imaging

**Purpose**

To acquire, archive, and interpret medical images safely and efficiently, aiding in the diagnosis and treatment of structural and physiological abnormalities.

**Responsibilities**

- Scheduling complex imaging modalities (MRI, CT, PET scans) to maximize machine utilization.
    
- Ensuring radiation safety and administering contrast dyes.
    
- Capturing high-quality DICOM images.
    
- Archiving images securely (PACS).
    
- Interpreting images and dictating radiological reports.
    

**Daily Tasks**

- Screen patients for contraindications (e.g., metal implants before MRI, kidney function before contrast CT).
    
- Position patients and execute imaging protocols.
    
- Push images from the modality (machine) to the PACS server.
    
- Radiologists review images on high-resolution diagnostic monitors.
    
- Dictate findings using voice-recognition software and finalize reports.
    

**Weekly Tasks**

- Radiation dosimeter badge checks for staff.
    
- Modality maintenance and calibration (e.g., QA on CT tube).
    

**Monthly Tasks**

- Peer review of radiology reports (quality assurance).
    
- Analyze machine utilization rates (ROI on capital equipment).
    

**Inputs**

- CPOE Radiology Order with Clinical History.
    
- Patient (prepared for the specific scan).
    
- Previous imaging studies (for comparison).
    

**Outputs**

- DICOM Images (accessible hospital-wide).
    
- Finalized Radiology Report.
    
- Radiation Dose Logs.
    

**Documents**

- Radiology Request Form.
    
- Contrast Consent Form / Pregnancy Declaration.
    
- Final Diagnostic Report.
    

**Systems Used**

- RIS (Radiology Information System - for scheduling and workflow).
    
- PACS (Picture Archiving and Communication System - for image storage and viewing).
    
- VNA (Vendor Neutral Archive).
    
- Voice Dictation Software.
    

**People (Actors)**

- Radiologists.
    
- Radiographers / X-Ray Technicians.
    
- Nursing Staff (for contrast administration).
    
- Patients.
    

**Pain Points**

- **Missing Clinical Context:** A doctor orders an "MRI Brain" but leaves the clinical history field blank. The radiologist doesn't know if they are looking for a tumor, a stroke, or multiple sclerosis, significantly slowing down the diagnosis.
    
- **The "CD Burning" Legacy:** Patients being discharged or referred outside request their scans on physical CDs or films, which is time-consuming, expensive, and easily damaged, rather than having a secure cloud-sharing link.
    
- **Scheduling Blackholes:** An IPD patient is scheduled for a CT scan at 2 PM, but the ward nurses aren't notified. The CT machine sits idle while the technicians call the ward to locate the patient.
    

**KPIs**

- Report Turnaround Time (Time from image capture to finalized report).
    
- Machine Utilization Rate (Hours active vs. Hours idle).
    
- Peer Review Discrepancy Rate.
    

**Dependencies**

- Depends on Ward/OPD for preparing the patient correctly (e.g., fasting).
    
- Entire hospital relies on PACS uptime to view images.