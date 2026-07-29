This document maps the internal workings of the Emergency Department, an area where time is critical, workflows bypass standard administrative rules, and systems must prioritize speed over comprehensive data entry.

### Department 3.1: ER Triage & Acute Resuscitation

**Purpose**

To provide immediate, life-saving intervention and stabilization for acute medical and trauma cases, categorizing patients by severity rather than arrival time.

**Responsibilities**

- Rapid triage categorization (Red: Resuscitation, Yellow: Urgent, Green: Non-Urgent).
    
- Immediate clinical stabilization (Airway, Breathing, Circulation).
    
- Rapid ordering and execution of "Stat" (urgent) diagnostics.
    
- Medico-Legal Case (MLC) documentation and police liaison.
    

**Daily Tasks**

- Receive patient from ambulance or walk-in.
    
- Perform 30-second primary survey and color-code the patient.
    
- Bypass standard registration by creating an "Unknown Trauma" temporary MRN to allow immediate ordering of blood and labs.
    
- Administer emergency drugs (e.g., Adrenaline, Atropine).
    
- Coordinate urgent transfers to OT or ICU.
    

**Weekly Tasks**

- Check and seal the "Crash Cart" (emergency drug trolley).
    
- Test defibrillators and portable ventilators.
    

**Monthly Tasks**

- Audit MLC compliance and documentation.
    
- Review Door-to-Needle times for stroke/heart attack cases.
    

**Inputs**

- Patient arrival (often unconscious or in distress).
    
- Paramedic handover notes.
    

**Outputs**

- Stabilized Patient.
    
- Triage Category.
    
- ER Clinical Notes.
    
- Decision to Admit (to ICU/Ward), Transfer, or Discharge.
    
- Medico-Legal Police Intimation (if applicable).
    

**Documents**

- ER Triage Sheet.
    
- Medico-Legal Case (MLC) Register / Police Intimation Form.
    
- ER Death Certificate (if applicable).
    

**Systems Used**

- ER Fast-Track Module (EMR).
    
- CPOE (with "STAT" priority overrides).
    
- PACs (for viewing immediate portable X-rays).
    

**People (Actors)**

- Emergency Medical Officers (EMOs).
    
- Triage Nurses.
    
- Trauma Surgeons / On-call Specialists.
    
- Police Personnel.
    

**Pain Points**

- **System Lockouts:** Traditional HIS systems refuse to let doctors order a CT scan until the patient is registered and a deposit is paid. In the ER, this administrative block can cost a life.
    
- **Identity Merging:** "Unknown Male 01" needs to be merged with "John Doe" later, but poorly designed systems duplicate the data or lose the ER clinical notes during the merge.
    
- **Communication Chaos:** Calling the Blood Bank or on-call Cardiologist via phone is slow and lacks an audit trail.
    

**KPIs**

- Door-to-Doctor Time (Target: < 5 mins for Red category).
    
- Door-to-CT Time (for trauma/stroke).
    
- Left Without Being Seen (LWBS) Rate.
    

**Dependencies**

- Depends heavily on Diagnostics (Lab/Rad) returning STAT results instantly.
    
- Depends on ADT for fast-tracking ICU beds.
    

### Department 3.2: Ambulance Command Center

**Purpose**

To manage the dispatch, tracking, and en-route clinical communication for the hospital's fleet of Basic Life Support (BLS) and Advanced Life Support (ALS) ambulances.

**Responsibilities**

- Receiving emergency calls and dispatching the appropriate vehicle.
    
- Providing pre-hospital care guidance over the phone.
    
- Tracking ambulance GPS locations.
    
- Receiving telemetry (ECG, vitals) from the ambulance before arrival.
    

**Daily Tasks**

- Log incoming emergency calls.
    
- Dispatch drivers and paramedics.
    
- Inform the ER triage team of incoming trauma vectors (e.g., "ETA 5 minutes, severe hemorrhage").
    
- Ensure ambulances are restocked after every run.
    

**Weekly Tasks**

- Audit ambulance fuel logs and maintenance schedules.
    
- Review paramedic run-sheets.
    

**Monthly Tasks**

- Response time analysis across different city zones.
    

**Inputs**

- Emergency Phone Calls / App Requests.
    
- En-route telemetry data.
    

**Outputs**

- Dispatched Ambulance.
    
- Pre-arrival Alert to ER.
    
- Ambulance Run-Sheet (clinical events during transit).
    

**Documents**

- Paramedic Handover Sheet.
    
- Ambulance Log Book.
    

**Systems Used**

- Computer-Aided Dispatch (CAD) System.
    
- GPS Fleet Tracking Software.
    
- Telemetry Integration (streaming ECG to ER monitors).
    

**People (Actors)**

- Dispatchers.
    
- Paramedics / EMTs.
    
- Ambulance Drivers.
    

**Pain Points**

- **Information Silos:** The paramedic notes things on paper; when they arrive, they verbally tell the ER nurse, who writes it down again. The EMR has no record of what happened in the ambulance.
    
- **Unpredictable ETAs:** Traffic causes delays, and the ER team is left waiting blindly without real-time tracking integration on their dashboard.
    

**KPIs**

- Call-to-Dispatch Time (Target: < 2 mins).
    
- Average Response Time (Target: < 15 mins).
    
- Vehicle Uptime.
    

**Dependencies**

- Feeds directly into the ER Triage team.
    
- Relies on Fleet Maintenance (Support Services).