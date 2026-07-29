
This document maps the hidden infrastructure of the hospital. These teams do not provide clinical care, but without them, the hospital physically cannot function safely or hygienically.

### Department 10.1: Facility & Biomedical Management

**Purpose**

To ensure continuous, safe operation of the hospital's physical infrastructure (HVAC, power, gases) and the precise calibration and functionality of all life-saving medical equipment.

**Responsibilities**

- Managing the central medical gas pipeline (Oxygen, Vacuum, Air).
    
- Ensuring 100% uptime of backup generators and HVAC (crucial for OT sterility).
    
- Performing Preventative Maintenance (PM) and calibration on medical devices (Ventilators, Defibrillators, MRI).
    
- Managing reactive breakdown tickets from clinical departments.
    
- Tracking the lifecycle and depreciation of capital assets.
    

**Daily Tasks**

- Monitor BMS (Building Management System) for temperature/pressure anomalies in isolation rooms and OTs.
    
- Check central oxygen manifold pressures.
    
- Respond to urgent breakdown tickets (e.g., "Syringe pump in ICU-2 is malfunctioning").
    
- Coordinate with external OEM (Original Equipment Manufacturer) vendors for specialized repairs.
    

**Weekly Tasks**

- Execute scheduled preventative maintenance routines on ward equipment.
    
- Audit fire safety systems and water treatment plants.
    

**Monthly Tasks**

- Review MTTR (Mean Time to Repair) for critical assets.
    
- Process AMC/CMC (Annual Maintenance Contract) renewals for high-value equipment.
    

**Inputs**

- Breakdown / Helpdesk Tickets (from Ward Nurses or Doctors).
    
- Preventative Maintenance Schedules.
    
- IoT Sensor Data (from equipment).
    

**Outputs**

- Repaired / Calibrated Equipment.
    
- Maintenance Service Reports.
    
- Equipment Condemnation Recommendations (when too expensive to fix).
    

**Documents**

- Asset Register.
    
- Breakdown Ticket / Service Request.
    
- Preventative Maintenance Checklist.
    
- Calibration Certificate.
    

**Systems Used**

- CMMS (Computerized Maintenance Management System).
    
- BMS (Building Management System).
    
- Enterprise Asset Management (EAM) / Helpdesk Software.
    

**People (Actors)**

- Biomedical Engineers.
    
- Facility Managers / Electricians / Plumbers.
    
- Clinical Staff (Reporting issues).
    

**Pain Points**

- **Hidden Downtime:** An ultrasound machine breaks down. The technician logs a ticket, but the scheduling desk doesn't know, so they keep booking patients for scans, resulting in angry patients.
    
- **Missed Preventative Maintenance:** PM schedules are tracked on Excel. A defibrillator misses its calibration date; when it fails during a cardiac arrest, it becomes a massive medico-legal liability.
    
- **Where is the equipment?:** Nurses spend 20 minutes searching across three floors for an available infusion pump because there is no asset tracking (RFID) system.
    

**KPIs**

- Mean Time to Repair (MTTR).
    
- Preventative Maintenance (PM) Completion Rate (Target: 100%).
    
- Critical Equipment Uptime Percentage.
    

**Dependencies**

- Relies on Clinical Staff to report issues promptly.
    
- Heavily impacts OT scheduling, Diagnostics, and ICU care delivery.
    

### Department 10.2: Housekeeping & Infection Control

**Purpose**

To maintain absolute environmental hygiene, prevent Healthcare-Associated Infections (HAIs), ensure rapid bed turnarounds, and manage hazardous bio-medical waste legally.

**Responsibilities**

- Deep cleaning and sanitizing patient rooms, OTs, and public areas.
    
- Executing terminal cleaning protocols after a patient with an infectious disease is discharged.
    
- Segregating, weighing, and disposing of Bio-Medical Waste (BMW) according to strict government regulations.
    
- Managing hospital laundry (scrubs, bedsheets, blankets).
    

**Daily Tasks**

- Check the ADT dashboard for discharged patients to trigger room cleaning.
    
- Follow color-coded cleaning protocols (different mops/cloths for different zones).
    
- Collect color-coded BMW bags (Red, Yellow, Blue, White) from wards, weigh them, and scan barcodes for the pollution control board manifest.
    
- Transport dirty linen to the laundry and restock wards with clean linen.
    

**Weekly Tasks**

- Conduct ATP swab testing on surfaces to scientifically verify cleanliness.
    
- Fumigate operating theatres and high-risk zones.
    

**Monthly Tasks**

- Infection control audits (hand hygiene compliance tracking).
    
- Report BMW generation metrics to state environmental agencies.
    

**Inputs**

- Discharge triggers from the ADT desk.
    
- Spills or urgent cleaning requests from wards.
    
- Dirty Linen and Medical Waste.
    

**Outputs**

- Clinically Clean Beds (status updated to ADT).
    
- Sterilized Linen.
    
- Safely Disposed Waste.
    

**Documents**

- Room Cleaning Checklist.
    
- BMW Handover Manifest (Legal Document).
    
- Laundry Wash Log.
    

**Systems Used**

- Housekeeping Task Management App (Mobile).
    
- BMW Tracking System (often integrated with state regulatory portals).
    
- ADT Bed Management Dashboard.
    

**People (Actors)**

- Housekeeping Supervisors / Janitorial Staff.
    
- Infection Control Nurses (ICN).
    
- Laundry Operators.
    
- External Waste Management Contractors.
    

**Pain Points**

- **The Communication Void:** Housekeeping cleans a room, but doesn't have a mobile app to update the system. They have to walk down to the nursing station to tell the clerk, who forgets to update the HIS. The bed sits empty on the system for hours.
    
- **Waste Tracking Liability:** Weighing and logging bio-medical waste on paper registers is highly prone to errors; discrepancies during government audits lead to massive fines.
    
- **Linen Shrinkage:** High-quality bed sheets frequently "disappear" (stolen or thrown away by accident). Lack of RFID tracking on linen makes accountability impossible.
    

**KPIs**

- Bed Turnaround Time (Target: < 30 minutes from discharge to clean status).
    
- Hospital-Acquired Infection (HAI) Rate.
    
- Bio-Medical Waste Segregation Accuracy.
    

**Dependencies**

- Triggered constantly by ADT (Admissions/Discharges).
    
- Directly dictates the hospital's ability to admit new patients.