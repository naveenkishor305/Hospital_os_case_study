**Objective**

Understand every operational process inside a hospital, how information flows, how departments collaborate, and where software, documents, and people interact.

By the end of this phase, you should know:

- Every department.
    
- Every workflow.
    
- Every actor.
    
- Every document.
    
- Every approval.
    
- Every software interaction.
    
- Every dependency.
    
- Every pain point.
    

Only then do you start designing.

---

# I would divide this into 12 major studies.

```text
Hospital Operations

│

├── 1. Operational Domains

├── 2. Department Operations

├── 3. Clinical Operations

├── 4. Administrative Operations

├── 5. Financial Operations

├── 6. Support Operations

├── 7. Cross Department Dependencies

├── 8. Information Flow

├── 9. Documents & Records Flow

├── 10. Exception & Emergency Scenarios

├── 11. Existing Software Touchpoints

└── 12. Opportunity Mapping
```

Notice that this isn't just "drawing flows."

This is reverse engineering the hospital.

---

# Step 1 — Operational Domains

First, divide the hospital into domains.

Don't start with departments.

Think like a systems architect.

Example:

```text
Patient Care

Clinical Services

Diagnostics

Medication

Hospital Administration

Finance

Human Resources

Supply Chain

Infrastructure

Compliance

Communication

Analytics

IT
```

These become your highest-level architecture.

---

# Step 2 — Department Operations

Now break every domain into departments.

Example

Patient Care

↓

Reception

↓

Registration

↓

Appointment Desk

↓

Emergency

↓

OPD

↓

IPD

↓

ICU

↓

Operation Theatre

↓

Discharge

Do this for every domain.

---

# Step 3 — Internal Department Mapping

Now treat every department like its own mini product.

For every department create the same template.

Purpose

Responsibilities

Daily Tasks

Weekly Tasks

Monthly Tasks

Inputs

Outputs

Documents

Systems Used

People

Pain Points

KPIs

Dependencies

Example

Laboratory

Purpose

Diagnostic testing.

Inputs

Doctor requests

Patient samples

Outputs

Lab reports

Dependencies

Reception

Doctor

Billing

Patient

Software

LIS

Billing

EMR

---

# Step 4 — Operational Workflows

This is probably the biggest section.

List every workflow.

Examples

Appointment Booking

Patient Registration

Walk-in Consultation

Emergency Admission

Insurance Verification

Cash Payment

Corporate Billing

Admission

Bed Allocation

Doctor Assignment

Nurse Assignment

Lab Request

Sample Collection

Sample Processing

Report Approval

Radiology

Prescription

Medication Dispensing

Operation Scheduling

Operation Theatre Preparation

Discharge

Refund

Inventory Requisition

Purchase Order

Maintenance Request

Biomedical Repair

Staff Leave

Recruitment

Payroll

Complaint Resolution

Patient Feedback

Vendor Payment

Equipment Calibration

Housekeeping Request

Ambulance Dispatch

Don't draw them yet.

First make the inventory.

---

# Step 5 — Micro Process Mapping

Every workflow should be decomposed.

Instead of

Admission

Break it into

Patient arrives

↓

Reception receives

↓

Search patient

↓

Create patient

↓

Insurance check

↓

Doctor assigned

↓

Room assigned

↓

Consent

↓

Deposit

↓

Admission order

↓

Nurse notified

↓

Bed occupied

↓

Patient moved

↓

Vitals

↓

Treatment starts

That level.

---

# Step 6 — Actor Mapping

For every workflow identify

Primary Actor

Secondary Actor

System

Approver

Observer

Example

Lab Report

Primary

Lab Technician

Secondary

Doctor

Approver

Pathologist

Observer

Patient

System

LIS

---

# Step 7 — Information Flow

Probably one of the strongest diagrams.

Instead of people

Track data.

Patient Details

↓

Registration

↓

EMR

↓

Doctor

↓

Lab

↓

Billing

↓

Insurance

↓

Discharge

↓

Analytics

Ask

Where is data created?

Where is it edited?

Who reads it?

Who owns it?

Who approves it?

---

# Step 8 — Document Flow

Most UX case studies ignore this.

Research every document.

Registration Form

Consent

Insurance

Lab Order

Prescription

Operation Consent

Discharge Summary

Invoices

Refund

Purchase Order

Attendance

Leave

Vendor Contract

Maintenance Request

Death Certificate

Birth Certificate

Track

Who creates it?

Who signs?

Who stores?

Who edits?

Who accesses?

When archived?

Digital version?

Paper version?

---

# Step 9 — Dependency Mapping

This is where enterprise thinking starts.

Example

Billing depends on

↓

Lab

↓

Radiology

↓

Pharmacy

↓

Nursing

↓

Doctor

↓

Admission

↓

Insurance

If Lab delays

↓

Billing delays

↓

Discharge delays

↓

Patient dissatisfaction

This becomes your Service Blueprint foundation.

---

# Step 10 — Decision Mapping

Hospitals constantly make decisions.

Admission Approved?

↓

Insurance Eligible?

↓

Bed Available?

↓

Doctor Available?

↓

OT Available?

↓

Medicine Available?

↓

Blood Available?

↓

Discharge Approved?

↓

Refund Approved?

↓

Purchase Approved?

↓

Vendor Approved?

Map every decision.

---

# Step 11 — Exception Mapping

Almost every portfolio ignores this.

Hospitals are full of exceptions.

Examples

Patient dies

Doctor unavailable

Insurance rejected

Machine failure

Power outage

Medicine unavailable

Duplicate patient

Wrong prescription

Critical emergency

Blood unavailable

VIP patient

Mass casualty

System offline

Bed unavailable

Refund dispute

Cancelled surgery

Rejected lab sample

What happens then?

Enterprise software must support exceptions.

---

# Step 12 — Opportunity Mapping

Finally ask

Which steps are

Manual?

Repeated?

Error-prone?

Paper-based?

Dependent?

Delayed?

Confusing?

Can AI help?

Can automation help?

Can OCR help?

Can workflow engine help?

Can notifications help?

Can role-based access help?

Can dashboards help?

This directly feeds your feature prioritization later.

---

# Deliverables

By the end of Phase 1.3, I would expect a comprehensive set of artifacts rather than just a few flowcharts:

|Deliverable|Purpose|
|---|---|
|Hospital Operations Architecture|Defines the major operational domains of the hospital|
|Department Inventory|Lists every department with its responsibilities|
|Department Profiles|Documents each department's inputs, outputs, tasks, systems, and dependencies|
|Workflow Inventory|Catalogues every operational workflow in the hospital|
|Detailed Process Maps|Breaks major workflows into step-by-step activities|
|Actor Matrix (RACI-style)|Identifies who performs, approves, supports, or observes each workflow|
|Information Flow Maps|Tracks how data is created, updated, and consumed across departments|
|Document Flow Maps|Maps every important form, record, and approval document|
|Dependency Matrix|Shows how departments rely on one another|
|Decision Trees|Captures operational decision points and branching logic|
|Exception Catalogue|Documents non-happy-path scenarios the system must handle|
|Opportunity Map|Connects operational pain points to design opportunities|

---

## One additional recommendation

I would add a **13th study** specifically for your project:

### System Event Inventory

Enterprise applications are fundamentally event-driven. Instead of thinking only in screens or workflows, list every event that can occur in the hospital.

Examples include:

- Patient registered
    
- Appointment booked
    
- Appointment cancelled
    
- Patient checked in
    
- Consultation started
    
- Consultation completed
    
- Lab test ordered
    
- Sample collected
    
- Report approved
    
- Medicine dispensed
    
- Admission created
    
- Bed allocated
    
- Surgery scheduled
    
- Invoice generated
    
- Payment received
    
- Claim submitted
    
- Purchase request raised
    
- Stock below threshold
    
- Equipment maintenance due
    
- Staff checked in
    
- Shift changed
    
- Complaint raised
    
- Feedback submitted
    

Every one of these events can trigger notifications, approvals, automations, audit logs, analytics updates, and integrations with other modules. Building this inventory early will make later phases—workflow automation, system architecture, and information architecture—far more coherent and will distinguish your case study as one that was designed from a systems perspective rather than just an interface perspective.