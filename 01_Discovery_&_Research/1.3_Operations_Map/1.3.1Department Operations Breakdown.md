```mermaid 
%%{init: {"flowchart": {"curve": "basis", "nodeSpacing": 35, "rankSpacing": 65}}}%%
flowchart LR

    ROOT["PATIENT ACCESS<br/>& AMBULATORY CARE"]

    D1["1 · PATIENT ACCESS<br/>& FRONT-OF-HOUSE"]
    D2["2 · OUTPATIENT CARE<br/>& AMBULATORY SERVICES"]

    ROOT --> D1
    ROOT --> D2

    D1 --> A11["1.1 Central Registration & ABHA Desk<br/>R: MRN • ABHA • identity verification<br/>A: Registration Clerks • Patient Executives<br/>I: ABDM • UIDAI • EMR"]

    D1 --> A12["1.2 Appointment & Scheduling Center<br/>R: Bookings • rosters • slots • queues<br/>A: Scheduling Coordinators • Call Center Agents<br/>I: Doctor Apps • Patient Portal • CRM"]

    D1 --> A13["1.3 Admission, Discharge & Transfer Desk<br/>R: Admissions • beds • room and ward transfers<br/>A: Admission Counselors • Bed Managers<br/>I: Nursing • Housekeeping • RCM"]

    D2 --> A21["2.1 General OPD — Triage & Vitals<br/>R: Vitals • complaints • doctor queue<br/>A: Triage Nurses • Medical Assistants<br/>I: Clinical baseline → Physician EMR"]

    D2 --> A22["2.2 Specialty Consultation Clinics<br/>R: SOAP notes • eRx • diagnostic orders<br/>A: Consultants • Specialists<br/>I: Pharmacy • Lab/Radiology • Billing"]

    D2 --> A23["2.3 Day-Care & Minor Procedures<br/>R: Observation • dialysis • minor procedures<br/>A: Duty Doctors • Specialty Nurses<br/>I: Inventory • Outpatient Billing"]

    classDef root fill:#102A43,stroke:#081A2A,color:#FFFFFF,stroke-width:3px,font-weight:bold;
    classDef domain fill:#2563EB,stroke:#1D4ED8,color:#FFFFFF,stroke-width:2px,font-weight:bold;
    classDef department fill:#EFF6FF,stroke:#60A5FA,color:#172554,stroke-width:1.5px;

    class ROOT root;
    class D1,D2 domain;
    class A11,A12,A13,A21,A22,A23 department;

    linkStyle default stroke:#94A3B8,stroke-width:1.5px;
```
```mermaid
%%{init: {"flowchart": {"curve": "basis", "nodeSpacing": 35, "rankSpacing": 65}}}%%
flowchart LR

    ROOT["ACUTE, INPATIENT<br/>& CRITICAL CARE"]

    D3["3 · EMERGENCY<br/>& TRAUMA SERVICES"]
    D4["4 · INPATIENT CARE<br/>& WARD MANAGEMENT"]
    D5["5 · SURGICAL<br/>& CRITICAL CARE"]

    ROOT --> D3
    ROOT --> D4
    ROOT --> D5

    D3 --> A31["3.1 ER Triage & Acute Resuscitation<br/>R: Triage • resuscitation • MLC documentation<br/>A: EMOs • Trauma Nurses • Police Liaison<br/>I: STAT Diagnostics • Blood Bank • Emergency EMR"]

    D3 --> A32["3.2 Ambulance Command Center<br/>R: ALS/BLS dispatch • GPS • telemetry<br/>A: Dispatchers • Paramedics<br/>I: GPS APIs • Emergency Networks"]

    D4 --> A41["4.1 Central Nursing Stations<br/>R: Monitoring • eMAR • I/O • handovers<br/>A: Ward Nurses • Supervisors • Duty Doctors<br/>I: Billing • Pharmacy • Clinical Alerts"]

    D4 --> A42["4.2 Clinical Dietetics & Nutrition<br/>R: Nutrition assessment • therapeutic diets<br/>A: Clinical Dieticians<br/>I: EMR Diagnosis • Kitchen/F&B"]

    D5 --> A51["5.1 Pre-Anesthesia Checkup Clinic<br/>R: Risk assessment • consent • surgical fitness<br/>A: Anesthesiologists<br/>I: Historical Reports • OT Scheduler"]

    D5 --> A52["5.2 Operating Theatres & CSSD<br/>R: OT schedules • surgery • implants • sterilization<br/>A: Surgeons • Scrub Nurses • Perfusionists • CSSD Techs<br/>I: Supply Chain • Blood Bank • ICU Billing"]

    D5 --> A53["5.3 Intensive Care Units<br/>R: Ventilators • invasive monitoring • critical care<br/>A: Intensivists • Critical Care Nurses<br/>I: IoT Monitors and Ventilators → EMR"]

    classDef root fill:#102A43,stroke:#081A2A,color:#FFFFFF,stroke-width:3px,font-weight:bold;
    classDef domain fill:#C2413B,stroke:#9F312C,color:#FFFFFF,stroke-width:2px,font-weight:bold;
    classDef department fill:#FFF1F0,stroke:#E58A84,color:#4A1815,stroke-width:1.5px;

    class ROOT root;
    class D3,D4,D5 domain;
    class A31,A32,A41,A42,A51,A52,A53 department;

    linkStyle default stroke:#94A3B8,stroke-width:1.5px;
```
```mermaid
%%{init: {"flowchart": {"curve": "basis", "nodeSpacing": 35, "rankSpacing": 65}}}%%
flowchart LR

    ROOT["CLINICAL ENABLEMENT<br/>& REVENUE OPERATIONS"]

    D6["6 · CLINICAL DIAGNOSTICS<br/>& THERAPEUTICS"]
    D7["7 · PHARMACY<br/>& MEDICAL DISPENSING"]
    D8["8 · FINANCIAL OPERATIONS<br/>& REVENUE CYCLE"]

    ROOT --> D6
    ROOT --> D7
    ROOT --> D8

    D6 --> A61["6.1 Pathology & Laboratory Medicine<br/>R: Samples • barcodes • analysis • validation<br/>A: Pathologists • Phlebotomists • Lab Technicians<br/>I: LIS • HL7/FHIR • Auto-Analyzers"]

    D6 --> A62["6.2 Radiology & Imaging<br/>R: X-ray • CT • MRI • ultrasound • reporting<br/>A: Radiologists • Radiographers<br/>I: PACS • RIS • EMR"]

    D7 --> A71["7.1 Inpatient & Clinical Pharmacy<br/>R: Prescription safety • indents • IVs • narcotics<br/>A: Clinical Pharmacists • Pharmacy Storekeepers<br/>I: Inventory • eMAR • Supply Chain"]

    D8 --> A81["8.1 Billing & Cashiering<br/>R: OP/IP bills • deposits • copays • clearance<br/>A: Billing Executives • Cashiers<br/>I: Charge Events from All Clinical Departments"]

    D8 --> A82["8.2 Insurance & TPA Desk<br/>R: Pre-auth • claims • queries • status tracking<br/>A: TPA Coordinators • Claim Analysts<br/>I: Payer Portals • NHA • Clinical Documents"]

    classDef root fill:#102A43,stroke:#081A2A,color:#FFFFFF,stroke-width:3px,font-weight:bold;
    classDef domain fill:#0F766E,stroke:#0B5D57,color:#FFFFFF,stroke-width:2px,font-weight:bold;
    classDef department fill:#F0FDFA,stroke:#5CC5B9,color:#123C38,stroke-width:1.5px;

    class ROOT root;
    class D6,D7,D8 domain;
    class A61,A62,A71,A81,A82 department;

    linkStyle default stroke:#94A3B8,stroke-width:1.5px;
```
```mermaid
%%{init: {"flowchart": {"curve": "basis", "nodeSpacing": 35, "rankSpacing": 65}}}%%
flowchart LR

    ROOT["ENTERPRISE SUPPORT<br/>& GOVERNANCE"]

    D9["9 · SUPPLY CHAIN,<br/>PROCUREMENT & INVENTORY"]
    D10["10 · SUPPORT<br/>& ANCILLARY SERVICES"]
    D11["11 · ADMINISTRATION,<br/>GOVERNANCE & COMPLIANCE"]

    ROOT --> D9
    ROOT --> D10
    ROOT --> D11

    D9 --> A91["9.1 Procurement & Purchase<br/>R: Vendors • POs • rates • CapEx<br/>A: Purchase Managers • Supply Chain Directors<br/>I: Finance/AP • ERP"]

    D9 --> A92["9.2 Central & Departmental Stores<br/>R: GRN • QC • batch/expiry • distribution<br/>A: Storekeepers • Inventory Auditors<br/>I: Clinical Consumption → Reorder Alerts"]

    D10 --> A101["10.1 Facility & Biomedical Management<br/>R: Calibration • utilities • breakdown management<br/>A: Biomedical Engineers • Facility Managers<br/>I: CMMS • Asset Registry"]

    D10 --> A102["10.2 Housekeeping & Infection Control<br/>R: Cleaning • bed turnaround • BMW • infection control<br/>A: Housekeeping Supervisors • Infection Control Nurses<br/>I: Mobile Bed Status → ADT Desk"]

    D11 --> A111["11.1 Medical Records Department & HIM<br/>R: Records • coding • audits • legal requests<br/>A: Medical Record Technicians • Clinical Coders<br/>I: EMR Audits • ICD-10/SNOMED • DPDP Masking"]

    D11 --> A112["11.2 Human Resources & Credentialing<br/>R: Onboarding • rosters • attendance • credentials<br/>A: HR Managers<br/>I: Payroll • AEBAS • RBAC"]

    classDef root fill:#102A43,stroke:#081A2A,color:#FFFFFF,stroke-width:3px,font-weight:bold;
    classDef domain fill:#7C3AED,stroke:#6425C7,color:#FFFFFF,stroke-width:2px,font-weight:bold;
    classDef department fill:#F5F3FF,stroke:#A78BFA,color:#31205D,stroke-width:1.5px;

    class ROOT root;
    class D9,D10,D11 domain;
    class A91,A92,A101,A102,A111,A112 department;

    linkStyle default stroke:#94A3B8,stroke-width:1.5px;
```
## Objective

To decompose the 11 high-level Operational Domains into granular, functional departments. This breakdown maps the specific responsibilities, key actors, and system integration points required for each department, providing a scalable blueprint for enterprise-grade Hospital Operating Systems.

## 1. Patient Access & Front-of-House

_The gateway for patient entry, identity management, and routing._

### 1.1 Central Registration & ABHA Desk

- **Responsibilities:** Capturing patient demographics, generating unique MRNs (Medical Record Numbers), creating/linking ABHA IDs (Ayushman Bharat Health Account), and demographic verification.
    
- **Key Actors:** Registration Clerks, Patient Executives.
    
- **System Integration:** Direct API integration with ABDM (NDHM), UIDAI (Aadhaar), and core EMR databases.
    

### 1.2 Appointment & Scheduling Center

- **Responsibilities:** Managing multi-channel bookings (walk-in, app, call center, aggregator portals), doctor roster management, slot allocation, and queue management.
    
- **Key Actors:** Scheduling Coordinators, Call Center Agents.
    
- **System Integration:** Real-time sync with Doctor Apps, Patient Portals, and CRM modules.
    

### 1.3 Admission, Discharge & Transfer (ADT) Desk

- **Responsibilities:** Converting OPD recommendations to IPD admissions, allocating beds, upgrading/downgrading room categories, and managing physical ward transfers.
    
- **Key Actors:** Admission Counselors, Bed Managers.
    
- **System Integration:** Heavy integration with Ward Nursing Stations, Housekeeping (for bed cleaning status), and RCM (for room charges).
    

## 2. Outpatient Care & Ambulatory Services (OPD)

_The fast-paced environment for episodic care and consultations._

### 2.1 General OPD (Triage & Vitals)

- **Responsibilities:** Initial nursing assessment, recording vitals (BP, BMI, SpO2, Temperature), capturing chief complaints, and queueing patients for doctors.
    
- **Key Actors:** Triage Nurses, Medical Assistants.
    
- **System Integration:** Pushes clinical baseline data directly to the physician's EMR view before the consultation begins.
    

### 2.2 Specialty Consultation Clinics

- **Responsibilities:** Physician evaluations, clinical note-taking (SOAP notes), e-prescribing, and ordering diagnostic tests.
    
- **Key Actors:** Consultants, Specialists.
    
- **System Integration:** Bidirectional data flow with Pharmacy (eRx), Laboratory/Radiology (CPOE - Computerized Provider Order Entry), and Billing.
    

### 2.3 Day-Care & Minor Procedures

- **Responsibilities:** Managing patients requiring short observation or minor interventions (e.g., dialysis, chemotherapy, minor suturing) without an overnight stay.
    
- **Key Actors:** Duty Doctors, Specialty Nurses.
    
- **System Integration:** Interfaces with Inventory (for consumables used) and Outpatient Billing.
    

## 3. Emergency & Trauma Services (ER)

_The high-stakes zone prioritizing stabilization over administrative process._

### 3.1 ER Triage & Acute Resuscitation

- **Responsibilities:** Rapid categorization of arrivals (Red/Yellow/Green), immediate life-saving interventions, and Medico-Legal Case (MLC) documentation.
    
- **Key Actors:** Emergency Medical Officers (EMOs), Trauma Nurses, Police Liaison.
    
- **System Integration:** Triggers "Stat" (urgent) orders to Diagnostics and Blood Bank; bypasses standard front-desk registration for immediate EMR access.
    

### 3.2 Ambulance Command Center

- **Responsibilities:** Dispatching ALS/BLS ambulances, tracking incoming trauma vectors, and en-route telemetry monitoring.
    
- **Key Actors:** Dispatchers, Paramedics.
    
- **System Integration:** GPS tracking APIs, external emergency response networks.
    

## 4. Inpatient Care & Ward Management (IPD)

_The continuous, longitudinal care hub._

### 4.1 Central Nursing Stations

- **Responsibilities:** 24/7 patient monitoring, administering medications (eMAR), capturing round notes, tracking input/output, and shift handovers.
    
- **Key Actors:** Ward Nurses, Nursing Supervisors, Duty Medical Officers.
    
- **System Integration:** Feeds consumable usage to billing, interacts with Pharmacy for drug indents, and alerts doctors to critical vitals.
    

### 4.2 Clinical Dietetics & Nutrition

- **Responsibilities:** Assessing patient nutritional needs, planning therapeutic diets based on clinical diagnoses (e.g., diabetic, renal diets), and coordinating with the kitchen.
    
- **Key Actors:** Clinical Dieticians.
    
- **System Integration:** Pulls diagnosis data from EMR; pushes meal requirements to F&B/Kitchen systems.
    

## 5. Surgical & Critical Care (OT & ICU)

_Resource-intensive, high-risk environments._

### 5.1 Pre-Anesthesia Checkup (PAC) Clinic

- **Responsibilities:** Assessing patient surgical risk, obtaining surgical/anesthesia consents, and optimizing patients for surgery.
    
- **Key Actors:** Anesthesiologists.
    
- **System Integration:** Accesses all historical diagnostic reports and pushes fit-for-surgery statuses to the OT Scheduler.
    

### 5.2 Operating Theatres (OT) & CSSD

- **Responsibilities:** Managing surgical schedules, documenting intra-operative events (implant usage, blood loss, surgical notes), and sterilizing surgical instruments (CSSD).
    
- **Key Actors:** Surgeons, Scrub Nurses, Perfusionists, CSSD Technicians.
    
- **System Integration:** Complex integration with Supply Chain (for high-value implants), Blood Bank, and intensive care billing.
    

### 5.3 Intensive Care Units (MICU/SICU/NICU)

- **Responsibilities:** Providing life-sustaining care, managing ventilators and invasive lines, and continuous 1:1 or 1:2 nursing care.
    
- **Key Actors:** Intensivists, Critical Care Nurses.
    
- **System Integration:** Device integration (IoT) with physiological monitors and ventilators to stream data directly into the EMR.
    

## 6. Clinical Diagnostics & Therapeutics

_The investigative data engines of the hospital._

### 6.1 Pathology & Laboratory Medicine

- **Responsibilities:** Sample collection (phlebotomy), barcode generation, biochemical/microbiological analysis, and result validation.
    
- **Key Actors:** Pathologists, Phlebotomists, Lab Technicians.
    
- **System Integration:** Relies on Laboratory Information Systems (LIS) which must interface with the main EMR via HL7/FHIR and laboratory auto-analyzers.
    

### 6.2 Radiology & Imaging

- **Responsibilities:** Conducting imaging studies (X-ray, CT, MRI, Ultrasound), image archiving, and diagnostic reporting.
    
- **Key Actors:** Radiologists, Radiographers.
    
- **System Integration:** Requires Picture Archiving and Communication Systems (PACS) and Radiology Information Systems (RIS) integration.
    

## 7. Pharmacy & Medical Dispensing

_The controlled distribution of therapeutic drugs._

### 7.1 Inpatient & Clinical Pharmacy

- **Responsibilities:** Reviewing doctor prescriptions for contraindications, dispensing ward indents, preparing IV admixtures, and managing narcotics (NDPS).
    
- **Key Actors:** Clinical Pharmacists, Pharmacy Storekeepers.
    
- **System Integration:** Real-time inventory deduction, interaction with eMAR (electronic Medication Administration Record), and integration with wholesale supply chain.
    

## 8. Financial Operations & Revenue Cycle Management (RCM)

_The economic lifeline of the institution._

### 8.1 Billing & Cashiering

- **Responsibilities:** Generating OP/IP invoices, processing copays, managing advance deposits, and executing discharge billing clearances.
    
- **Key Actors:** Billing Executives, Cashiers.
    
- **System Integration:** Must consume events from _every_ clinical department to automatically compile the final bill without manual data entry.
    

### 8.2 Insurance & TPA Desk

- **Responsibilities:** Filing pre-authorization requests, managing query resolutions with insurers, submitting final claims (cashless, corporate, PM-JAY), and tracking claim statuses.
    
- **Key Actors:** TPA Coordinators, Claim Analysts.
    
- **System Integration:** External API integrations with payer portals, National Health Authority (NHA) gateways, and internal clinical documentation for proof of care.
    

## 9. Supply Chain, Procurement & Inventory

_The logistical backbone managing goods._

### 9.1 Procurement & Purchase

- **Responsibilities:** Vendor empanelment, generating Purchase Orders (POs), negotiating rates, and managing capital expenditure (CapEx) requests.
    
- **Key Actors:** Purchase Managers, Supply Chain Directors.
    
- **System Integration:** Interfaces with Finance (Accounts Payable) and ERP systems.
    

### 9.2 Central & Departmental Stores

- **Responsibilities:** Goods Receipt Note (GRN) processing, quality checks, tracking lot/batch/expiry dates, and distributing goods to sub-stores (wards, OT).
    
- **Key Actors:** Store Keepers, Inventory Auditors.
    
- **System Integration:** Automated re-order level (ROL) alerts triggered by consumption in clinical departments.
    

## 10. Support & Ancillary Services

_The infrastructure keeping the facility safe and running._

### 10.1 Facility & Biomedical Management

- **Responsibilities:** Calibrating life-saving equipment (ventilators, defibrillators), managing HVAC/power, and handling breakdown tickets.
    
- **Key Actors:** Biomedical Engineers, Facility Managers.
    
- **System Integration:** CMMS (Computerized Maintenance Management System) integrated with asset registries.
    

### 10.2 Housekeeping & Infection Control

- **Responsibilities:** Ward cleaning, bed turnarounds, Bio-Medical Waste (BMW) segregation, and sterilization protocols.
    
- **Key Actors:** Housekeeping Supervisors, Infection Control Nurses.
    
- **System Integration:** Mobile-friendly interfaces to update bed statuses from "Dirty" to "Clean", instantly updating the ADT desk's bed matrix.
    

## 11. Administration, Governance & Compliance

_The strategic and regulatory brain._

### 11.1 Medical Records Department (MRD) & HIM

- **Responsibilities:** Archiving physical/digital records, ensuring ICD-10/SNOMED-CT coding accuracy, and managing legal data requests.
    
- **Key Actors:** Medical Record Technicians, Clinical Coders.
    
- **System Integration:** Unified EMR audits, data privacy masking (DPDP Act compliance).
    

### 11.2 Human Resources & Credentialing

- **Responsibilities:** Staff onboarding, duty rostering, managing biometric attendance (AEBAS), and verifying doctor credentials (NMC).
    
- **Key Actors:** HR Managers.
    
- **System Integration:** Connects with payroll modules and role-based access control (RBAC) in the core software.