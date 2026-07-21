
This document maps the strategic and regulatory brain of the organization. This domain doesn't touch patients directly, but it manages the workforce, secures the data, and ensures the hospital isn't shut down by regulators.

### Department 11.1: Medical Records Department (MRD) & HIM

**Purpose**

To ensure the integrity, privacy, accessibility, and legal compliance of all patient health information, translating clinical narratives into standardized medical codes for analytics and billing.

**Responsibilities**

- Archiving, retrieving, and digitizing physical and electronic medical records (EMR).
    
- Reviewing discharged patient files for completeness (missing signatures, missing discharge summaries).
    
- Assigning clinical codes (ICD-10, SNOMED-CT, CPT) to diagnoses and procedures.
    
- Managing legal requests for medical records (police cases, insurance audits, patient requests).
    
- Ensuring data privacy compliance (e.g., DPDP Act, HIPAA).
    

**Daily Tasks**

- Receive physical files from wards after patient discharges.
    
- Perform quantitative audits (e.g., "Did the surgeon sign the operative note?").
    
- Read discharge summaries and assign precise ICD-10 codes for hospital morbidity statistics and insurance processing.
    
- Process patient requests for copies of their records (Release of Information).
    

**Weekly Tasks**

- Follow up with doctors who have a backlog of unsigned files (Deficiency Tracking).
    
- Manage the secure physical storage library (for legacy paper records).
    

**Monthly Tasks**

- Generate hospital morbidity and mortality statistics for the Ministry of Health.
    
- Conduct DPDP/privacy audits (tracking who accessed VIP patient files).
    

**Inputs**

- Completed Clinical Encounters (EMR).
    
- Physical Ward Files.
    
- Information Release Requests.
    

**Outputs**

- Coded Medical Records.
    
- Audited & Archived Files.
    
- Released Information (securely shared).
    
- Compliance Reports.
    

**Documents**

- Medical Record Audit Form.
    
- Release of Information Consent.
    
- Death Certificate (coordinated with local municipal bodies).
    

**Systems Used**

- EMR / Document Management System (DMS).
    
- Computer-Assisted Coding (CAC) Software.
    
- Audit Trail / Access Log Dashboards.
    

**People (Actors)**

- Medical Record Technicians (MRTs).
    
- Clinical Coders.
    
- Privacy Officers / Legal Liaison.
    

**Pain Points**

- **Deficiency Chasing:** Doctors hate doing paperwork. MRTs spend hours chasing doctors to sign off on 2-week-old discharge summaries, delaying final insurance claims and creating legal vulnerabilities.
    
- **Manual Coding:** Reading a complex 4-page clinical note to find the correct ICD-10 code manually is slow and leads to code mismatches, which causes insurance claim rejections.
    
- **Data Silos:** Legacy paper records exist in a basement, while new records are in the EMR. A doctor in the ER cannot quickly view a patient's historical paper chart at 2 AM.
    

**KPIs**

- Medical Record Deficiency Rate (Percentage of incomplete files).
    
- Coding Turnaround Time.
    
- ROI (Release of Information) processing time.
    

**Dependencies**

- Depends heavily on Doctors for accurate and timely documentation.
    
- Feeds critical coded data to the RCM (Billing/Insurance) teams.
    

### Department 11.2: Human Resources & Credentialing

**Purpose**

To manage the lifecycle of the hospital's workforce, ensure adequate staffing levels across complex 24/7 shifts, and strictly verify the legal credentials of all clinical practitioners.

**Responsibilities**

- Recruitment, onboarding, and offboarding of all staff.
    
- Managing complex, rotating 24/7 duty rosters for doctors, nurses, and technicians.
    
- Tracking biometric attendance (e.g., AEBAS integration for NMC compliance).
    
- Credentialing and privileging (verifying medical degrees and licenses with state medical councils).
    
- Managing payroll inputs, leaves, and grievances.
    

**Daily Tasks**

- Review biometric attendance logs and flag absentees to department heads.
    
- Manage emergency shift replacements for staff who call in sick.
    
- Update Role-Based Access Control (RBAC) in the HIS (giving new users passwords, revoking access for departing staff).
    

**Weekly Tasks**

- Finalize departmental duty rosters for the upcoming week.
    
- Track expiring medical council registrations and send reminders to doctors.
    

**Monthly Tasks**

- Process payroll, calculating complex variables (overtime, night-shift allowances, doctor revenue-sharing cuts).
    
- Conduct staff training and compliance drills (e.g., Fire Safety, Patient Privacy).
    

**Inputs**

- Staff applications and credentials.
    
- Biometric attendance punches.
    
- Leave requests.
    
- Departmental staffing requirements.
    

**Outputs**

- Verified Employee Profiles.
    
- Published Duty Rosters.
    
- Payroll Data.
    
- Active System User Accounts.
    

**Documents**

- Employee Contract.
    
- Medical License Verification Report.
    
- Duty Roster Sheet.
    
- Leave Application Form.
    

**Systems Used**

- HRMS (Human Resources Management System).
    
- Biometric / Facial Recognition Attendance Hardware (AEBAS).
    
- Identity and Access Management (IAM) module of the HIS.
    

**People (Actors)**

- HR Managers / Recruiters.
    
- Credentialing Specialists.
    
- Department Heads (approving rosters).
    
- All Hospital Employees.
    

**Pain Points**

- **The Roster Chaos:** A nursing supervisor makes a roster on Excel. Two nurses swap shifts verbally. The HR system doesn't know, payroll calculates overtime incorrectly, and the system audits show the "wrong" nurse administered a medication.
    
- **Credentialing Risks:** If HR fails to notice a surgeon's medical license expired last month, any surgery they perform becomes a massive legal and medical malpractice liability.
    
- **Onboarding Lag:** A new doctor joins, but it takes IT and HR three days to set up their HIS profile, preventing them from writing digital prescriptions or seeing patients.
    

**KPIs**

- Time to Fill (Vacant positions).
    
- Staff Turnover Rate.
    
- Credentialing Compliance Rate (Target: 100%).
    
- Attendance vs. Roster Variance.
    

**Dependencies**

- Impacts every department by dictating staffing availability.
    
- Interfaces closely with IT for system access and Finance for payroll.