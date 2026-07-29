


This document maps the internal workings of the Patient Access and Front-of-House domain. We treat each department as a "mini-product" with specific inputs, outputs, systems, and pain points to inform our system architecture and UI/UX decisions.

### Department 1.1: Central Registration & ABHA Desk

**Purpose**

To serve as the first physical and digital touchpoint for a patient, converting physical arrivals into legally compliant, unique digital identities (MRNs) within the hospital ecosystem, while ensuring compliance with national digital health frameworks (ABDM).

**Responsibilities**

- Capturing accurate patient demographics.
    
- Generating and de-duplicating Medical Record Numbers (MRNs).
    
- Assisting with the creation or linking of Ayushman Bharat Health Accounts (ABHA).
    
- Collecting baseline legal consents (General Consent for Treatment, DPDP Act data privacy consent).
    
- Guiding patients to the correct clinical queues.
    

**Daily Tasks**

- Scan Aadhaar or ABHA QR codes for fast-track demographic entry.
    
- Manually register walk-in patients without digital IDs.
    
- Take patient photographs for the EMR profile.
    
- Print physical registration/hospital ID cards.
    
- Route patients to specific OPD waiting areas.
    

**Weekly Tasks**

- Audit the system for potential duplicate MRNs and merge records.
    
- Follow up on failed ABHA API linkages due to server timeouts.
    

**Monthly Tasks**

- Generate demographic data quality reports.
    
- Audit DPDP (Data Privacy) consent compliance rates.
    

**Inputs**

- Patient physical arrival.
    
- Identity documents (Aadhaar, Voter ID, Passport).
    
- Registered mobile numbers (for OTP verification).
    
- Old physical medical records (if previously unregistered).
    

**Outputs**

- Unique Medical Record Number (MRN).
    
- Linked ABHA ID.
    
- Printed Registration Card / Digital Patient Profile.
    
- Baseline Consent Document (digitally signed or scanned).
    

**Documents**

- Patient Registration Form.
    
- Identity Proof (scanned copy).
    
- General Consent for Treatment Form.
    
- DPDP Privacy Consent Form.
    

**Systems Used**

- Core HIS (Hospital Information System) - Patient Registration Module.
    
- ABDM Gateway (NDHM integration for ABHA).
    
- UIDAI API (Aadhaar OTP/Biometric verification).
    
- Self-service Kiosk Software / Tablet Apps.
    

**People (Actors)**

- Registration Clerks.
    
- Patient Experience Executives / Greeters.
    
- Patients and Next of Kin (NOK).
    

**Pain Points**

- **Duplicate Records:** Typographical errors lead to the creation of multiple MRNs for the same patient, fragmenting clinical history.
    
- **Server Timeouts:** Government API endpoints (UIDAI/ABHA) occasionally time out, causing massive bottlenecks at the registration desk.
    
- **Manual Data Entry:** Typing out addresses and demographics is slow and prone to errors.
    
- **Queue Congestion:** Long lines form during morning peak hours (9 AM - 11 AM).
    

**KPIs**

- Average Registration Turnaround Time (TAT) (Target: < 2 minutes).
    
- Percentage of patients with successfully linked ABHA IDs.
    
- Duplicate MRN Creation Rate (Target: < 1%).
    

**Dependencies**

- Depends heavily on external government APIs (UIDAI, ABDM).
    
- Output is a prerequisite for _every_ other department (Billing, OPD, Labs).
    

### Department 1.2: Appointment & Scheduling Center

**Purpose**

To efficiently match patient demand for consultations and procedures with the hospital's clinical supply (doctor availability, rooms, and equipment) across all booking channels.

**Responsibilities**

- Managing multi-channel bookings (Walk-in, App, Call Center, Web Portals, Aggregators).
    
- Managing complex doctor rosters, leaves, and substitution logic.
    
- Real-time queue management in waiting areas.
    
- Automated patient communication (reminders, delays).
    

**Daily Tasks**

- Book, reschedule, and cancel appointments.
    
- Update digital signage/queue displays in OPD waiting rooms.
    
- Call patients to inform them if a doctor is delayed (e.g., stuck in surgery).
    
- Block out slots for doctors who call in sick or have emergency OT duties.
    

**Weekly Tasks**

- Receive and input next week's doctor rosters from HR/Department Heads.
    
- Analyze no-show rates from the previous week.
    

**Monthly Tasks**

- Reconcile appointments booked through third-party aggregators (Practo, Tata 1mg) with actual arrivals.
    
- Adjust standard slot durations based on actual consultation times (e.g., changing Cardiology slots from 15 mins to 20 mins).
    

**Inputs**

- Patient booking requests (Phone, App, In-person).
    
- Doctor duty rosters and leave applications.
    
- Referrals from other doctors.
    

**Outputs**

- Confirmed appointment slots.
    
- Waiting list updates.
    
- SMS / WhatsApp confirmation and reminder messages.
    

**Documents**

- Doctor Duty Roster / Master Schedule.
    
- Appointment Confirmation Slip.
    
- Daily OPD Schedule Printouts (for nurses).
    

**Systems Used**

- HIS Scheduling Module.
    
- CRM (Customer Relationship Management) system.
    
- Telephony / Call Center VoIP Software.
    
- WhatsApp Business API / SMS Gateway.
    

**People (Actors)**

- Scheduling Coordinators.
    
- Call Center Agents.
    
- Walk-in Patients.
    
- Doctors (providing availability).
    

**Pain Points**

- **High No-Show Rates:** Patients book but don't arrive, leaving revenue-generating slots empty.
    
- **Doctor Delays:** Doctors delayed in surgery or rounds cause massive cascading delays in the OPD, resulting in angry patients.
    
- **Disconnected Systems:** Appointments booked on external aggregators sometimes clash with walk-in bookings if the systems don't sync in real-time (Double Booking).
    
- **Unpredictable Durations:** A 15-minute slot might take 45 minutes for a complex case, ruining the schedule.
    

**KPIs**

- Patient No-Show Rate.
    
- Average Patient Waiting Time in Queue.
    
- Slot Utilization Percentage (Booked slots vs. Available slots).
    

**Dependencies**

- Depends on HR and Clinical Heads for accurate doctor rosters.
    
- Feeds directly into OPD operations and Outpatient Billing.
    

### Department 1.3: Admission, Discharge & Transfer (ADT) Desk

**Purpose**

To manage the physical and administrative movement of patients into, within, and out of the hospital's inpatient wards, acting as the central command for bed inventory.

**Responsibilities**

- Converting OPD/ER recommendations into active inpatient admissions.
    
- Allocating the correct bed type (General, Semi-Private, Private, ICU) based on clinical need and patient preference/affordability.
    
- Managing physical room upgrades or downgrades during a stay.
    
- Coordinating the final discharge handover process.
    

**Daily Tasks**

- Review doctor "Advice for Admission" requests in the system.
    
- Check real-time bed matrix for available, dirty, and occupied beds.
    
- Perform financial counseling (estimating total cost of stay) before admission.
    
- Assign beds and generate inpatient (IP) files.
    
- Coordinate with Housekeeping to rush cleaning on high-demand beds.
    
- Process physical transfer requests (e.g., moving a patient from ICU to a normal ward).
    

**Weekly Tasks**

- Forecast bed utilization for upcoming scheduled surgeries.
    
- Follow up on long-stay patients to clear blocked beds.
    

**Monthly Tasks**

- Analyze Average Length of Stay (ALOS) by department.
    
- Review bed turnover rates.
    

**Inputs**

- Admission Advice (from ER, OPD, or PAC).
    
- Real-time Bed Status Updates (from Housekeeping/Wards).
    
- Financial Clearance / Insurance Approvals (from RCM/TPA Desk).
    
- Discharge Summaries (from Ward Doctors).
    

**Outputs**

- Allocated Bed Number.
    
- Active Inpatient Record (IP Record).
    
- Physical Ward Transfer Notes.
    
- Final Discharge Pass (allowing the patient to leave the premises).
    

**Documents**

- Inpatient Admission Form.
    
- Financial Estimate & Counseling Acknowledgment.
    
- Room Transfer Request Form.
    
- Final Discharge Clearance Pass (No Dues Certificate).
    

**Systems Used**

- HIS ADT (Admission, Discharge, Transfer) Module.
    
- Visual Bed Matrix / Dashboard.
    
- Housekeeping Management Interface (for cleaning triggers).
    

**People (Actors)**

- Admission Counselors.
    
- Bed Managers / Floor Coordinators.
    
- Patients and Relatives.
    
- Housekeeping Supervisors.
    

**Pain Points**

- **The "Dirty Bed" Lag:** A patient leaves, but the system isn't updated, or housekeeping isn't notified immediately, resulting in a clean bed sitting empty while patients wait in the lobby.
    
- **Discharge Bottlenecks:** Discharges take 4-6 hours (waiting for doctors to write summaries, pharmacy to audit drugs, and billing to finalize), causing massive delays for new admissions.
    
- **Misaligned Expectations:** Patients want a private room, but only semi-private is available, requiring complex waitlisting and transfer workflows.
    

**KPIs**

- Bed Turnaround Time (TAT) (Time from patient leaving to bed being ready for next patient).
    
- Admission Processing TAT.
    
- Discharge TAT (Time from doctor saying "discharge" to patient walking out).
    
- Bed Occupancy Rate.
    

**Dependencies**

- Critically depends on **Housekeeping** for physical bed readiness.
    
- Critically depends on the **Insurance/TPA Desk** and **Billing** for financial clearances.
    
- Critically depends on **Wards/ICU** for creating the discharge summaries.