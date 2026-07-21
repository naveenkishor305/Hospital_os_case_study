``` mermaid 
%%{init: {"flowchart": {"curve": "basis", "nodeSpacing": 28, "rankSpacing": 70}}}%%
flowchart LR

    HOS["HOSPITAL OPERATING SYSTEM<br/>11 Functional Domains<br/>Modular • Enterprise-grade • Scalable"]

    A["A · PATIENT ENTRY<br/>AND ACCESS"]
    B["B · CORE<br/>CLINICAL CARE"]
    C["C · CLINICAL<br/>ENABLEMENT"]
    D["D · ENTERPRISE<br/>BACKBONE"]

    HOS --> A
    HOS --> B
    HOS --> C
    HOS --> D

    A --> D1["01 · Patient Access<br/>Identity • appointments • routing"]
    A --> D2["02 · Outpatient Care<br/>Consultations • tests • same-day care"]
    A --> D3["03 · Emergency & Trauma<br/>Triage • stabilization • urgent care"]

    B --> D4["04 · Inpatient Care<br/>ADT • beds • ongoing treatment"]
    B --> D5["05 · Surgical & Critical Care<br/>Operating theatre • ICU • life support"]

    C --> D6["06 · Clinical Diagnostics<br/>Laboratory • imaging • reports"]
    C --> D7["07 · Pharmacy<br/>Medication • storage • dispensing"]

    D --> D8["08 · Revenue Cycle Management<br/>Billing • insurance • claims"]
    D --> D9["09 · Supply Chain<br/>Procurement • inventory • distribution"]
    D --> D10["10 · Support Services<br/>Facilities • hygiene • nutrition"]
    D --> D11["11 · Governance & Compliance<br/>People • IT • quality • regulation"]

    classDef hub fill:#102A43,stroke:#081A2A,color:#FFFFFF,stroke-width:3px,font-weight:bold;
    
    classDef entryHead fill:#2563EB,stroke:#1D4ED8,color:#FFFFFF,stroke-width:2px,font-weight:bold;
    classDef entry fill:#EFF6FF,stroke:#60A5FA,color:#172554,stroke-width:1.5px;

    classDef careHead fill:#C2413B,stroke:#9F312C,color:#FFFFFF,stroke-width:2px,font-weight:bold;
    classDef care fill:#FFF1F0,stroke:#E58A84,color:#4A1815,stroke-width:1.5px;

    classDef enableHead fill:#0F766E,stroke:#0B5D57,color:#FFFFFF,stroke-width:2px,font-weight:bold;
    classDef enable fill:#F0FDFA,stroke:#5CC5B9,color:#123C38,stroke-width:1.5px;

    classDef enterpriseHead fill:#7C3AED,stroke:#6425C7,color:#FFFFFF,stroke-width:2px,font-weight:bold;
    classDef enterprise fill:#F5F3FF,stroke:#A78BFA,color:#31205D,stroke-width:1.5px;

    class HOS hub;

    class A entryHead;
    class D1,D2,D3 entry;

    class B careHead;
    class D4,D5 care;

    class C enableHead;
    class D6,D7 enable;

    class D enterpriseHead;
    class D8,D9,D10,D11 enterprise;

    linkStyle default stroke:#94A3B8,stroke-width:1.5px;
```


## Objective

To map the highest-level architectural pillars of a healthcare facility. These domains represent functional clusters rather than physical departments. Understanding these domains is crucial for designing a modular, enterprise-grade Hospital Operating System that can scale across different facility sizes and types.

## The 11 Core Operational Domains

### 1. Patient Access & Front-of-House Architecture

This is the primary physical and digital gateway of the facility, managing the patient's immediate relationship with the hospital.

- **Core Purpose:** Converting physical arrivals into legally compliant, unique digital identities and routing them to the correct clinical or administrative pathway.  
    
- **Key Operations:** Patient registration, appointment scheduling, identity verification (e.g., Aadhaar/ABHA creation via ABDM), initial triage routing, visitor management, and queue management.  
    
- **Primary Actors:** Receptionists, Registration Clerks, Appointment Coordinators, Triage Nurses.  
    
- **Critical Intersections:** Feeds directly into Revenue Cycle Management (for billing/insurance capture) and Outpatient/Inpatient Care.  
    

### 2. Outpatient Care & Ambulatory Services (OPD)

The high-volume, fast-turnaround engine of the hospital where patients receive consultations and leave the same day.

- **Core Purpose:** Delivering episodic clinical care, diagnostic evaluations, and minor procedures without admitting the patient to a ward.  
    
- **Key Operations:** Doctor consultations, vitals recording, e-prescriptions, ordering lab/radiology tests, scheduling follow-ups, and managing specialized day-care clinics (e.g., dental, eye, dialysis).  
    
- **Primary Actors:** Consulting Physicians, OPD Nurses, Medical Assistants.  
    
- **Critical Intersections:** Heavy dependency on Diagnostics (for test results) and Pharmacy (for dispensing medications).  
    

### 3. Emergency & Trauma Services (ER)

The unpredictable, time-critical domain where clinical stabilization supersedes administrative protocols.

- **Core Purpose:** Immediate triage, stabilization, and life-saving interventions for acute trauma and medical emergencies.  
    
- **Key Operations:** Triage categorization (Red/Yellow/Green), trauma resuscitation, medico-legal case (MLC) documentation, emergency admissions, and ambulance coordination.  
    
- **Primary Actors:** Emergency Medical Officers (EMOs), Trauma Surgeons, Triage Nurses, Paramedics.  
    
- **Critical Intersections:** Bypasses standard Front-of-House workflows; directly triggers urgent Diagnostic orders, Blood Bank requests, and fast-tracked Inpatient/ICU admissions.  
    

### 4. Inpatient Care & Ward Management (IPD)

The continuous care engine of the hospital, where patients reside for extended periods for observation, treatment, and recovery.

- **Core Purpose:** Managing the longitudinal care, physical accommodation, and daily clinical monitoring of admitted patients.  
    
- **Key Operations:** Admission, Discharge, and Transfer (ADT) workflows, bed allocation, daily doctor rounds, nursing vitals tracking, medication administration (eMAR), diet planning, and discharge planning.  
    
- **Primary Actors:** Duty Doctors, Ward Nurses, Ward Managers, Dieticians.  
    
- **Critical Intersections:** Constantly interacts with Pharmacy (indenting), Diagnostics, Support Services (Housekeeping/Dietary), and Revenue Cycle (daily bed charges).  
    

### 5. Surgical & Critical Care (OT & ICU)

The most resource-intensive, high-risk, and highly regulated domain in the facility.

- **Core Purpose:** Executing complex surgical procedures and providing life-sustaining care for critically ill patients.  
    
- **Key Operations:** Operating Theatre (OT) scheduling, pre-anesthesia checkups (PAC), surgical consent management, surgical notes, post-op recovery tracking, ventilator management, and high-frequency intensive monitoring.  
    
- **Primary Actors:** Surgeons, Anesthesiologists, Intensivists, Scrub Nurses, Perfusionists.  
    
- **Critical Intersections:** Relies heavily on Supply Chain for surgical implants/consumables, Blood Bank for transfusions, and specialized biomedical equipment.  
    

### 6. Clinical Diagnostics & Therapeutics

The investigative backbone that provides the data required for clinical decision-making.

- **Core Purpose:** Processing biological samples and performing imaging studies to diagnose physiological conditions.  
    
- **Key Operations:** Sample collection (phlebotomy), barcode tracking, laboratory analysis (pathology, biochemistry, microbiology), radiological imaging (X-ray, MRI, CT), report generation, and critical value alerts.  
    
- **Primary Actors:** Pathologists, Radiologists, Lab Technicians, Radiographers.  
    
- **Critical Intersections:** Receives orders from OPD/IPD/ER; pushes results back to Electronic Medical Records (EMR); triggers billing events.  
    

### 7. Pharmacy & Medical Dispensing

The clinical-retail hybrid domain responsible for the safe distribution of therapeutic drugs.

- **Core Purpose:** Managing the procurement, storage, dispensing, and tracking of pharmaceutical products.  
    
- **Key Operations:** Outpatient dispensing (retail), inpatient ward indenting, narcotic drug tracking, formulation compounding, expiry management, and drug-allergy interaction checking.  
    
- **Primary Actors:** Chief Pharmacists, Clinical Pharmacists, Dispensing Clerks.  
    
- **Critical Intersections:** Sits between Supply Chain (procurement) and Clinical Care (prescription execution); major contributor to hospital revenue.  
    

### 8. Financial Operations & Revenue Cycle Management (RCM)

The economic engine ensuring the hospital is compensated for the care provided.

- **Core Purpose:** Capturing all billable events, managing payer relationships, and ensuring the timely conversion of services into cash.  
    
- **Key Operations:** Outpatient cash billing, inpatient estimation, insurance pre-authorization, TPA desk management, claims submission (e.g., PM-JAY, Corporate), payment reconciliation, and bad-debt management.  
    
- **Primary Actors:** Billing Executives, TPA Coordinators, Financial Controllers, Cashiers.  
    
- **Critical Intersections:** Touches absolutely every clinical domain; relies on accurate documentation from doctors and nurses to prevent claim denials.  
    

### 9. Supply Chain, Procurement & Inventory

The logistical backbone that ensures the physical availability of all medical and non-medical goods.

- **Core Purpose:** Sourcing, purchasing, storing, and distributing materials while minimizing wastage and stockouts.  
    
- **Key Operations:** Vendor management, Purchase Order (PO) creation, Goods Receipt Note (GRN) processing, inventory valuation (FIFO/LIFO), tracking lot/expiry dates, and capital equipment procurement.  
    
- **Primary Actors:** Procurement Managers, Store Keepers, Inventory Analysts.  
    
- **Critical Intersections:** Dictates the availability of supplies for Pharmacy, OT, and Wards; directly impacts Financial Operations via accounts payable.  
    

### 10. Support & Ancillary Services

The hidden infrastructure that keeps the physical hospital running safely and hygienically.

- **Core Purpose:** Maintaining facility hygiene, patient nutrition, physical security, and equipment functionality.  
    
- **Key Operations:** Dietary meal planning, biomedical equipment maintenance/calibration, housekeeping and infection control, laundry services, and bio-medical waste (BMW) management.  
    
- **Primary Actors:** Facility Managers, Biomedical Engineers, Dieticians, Housekeeping Staff.  
    
- **Critical Intersections:** Essential for IPD/Ward turnarounds (cleaning beds) and OT functionality (sterilization).  
    

### 11. Administration, Governance & Compliance

The brain of the organization, responsible for overarching strategy, human resources, and legal safety.

- **Core Purpose:** Ensuring the hospital operates within legal frameworks (NMC, DPDP, IPHS), manages its workforce, and maintains quality standards (NABH/JCI).  
    
- **Key Operations:** Human resource management (rosters, payroll, credentialing), IT infrastructure management, medical records archiving, quality audits, marketing, and executive analytics.  
    
- **Primary Actors:** Hospital CEO/Administrators, HR Managers, Medical Superintendents, IT Admins, Quality Officers.  
    
- **Critical Intersections:** Oversees all domains via executive dashboards and audit logs.