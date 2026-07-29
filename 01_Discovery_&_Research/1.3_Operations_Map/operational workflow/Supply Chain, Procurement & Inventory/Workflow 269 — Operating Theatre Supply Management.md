
# 1. Workflow Overview

## Purpose

The **Operating Theatre (OT) Supply Management** workflow governs the planning, allocation, preparation, delivery, utilization, reconciliation, replenishment, and traceability of all inventory required for surgical procedures across the healthcare enterprise. It ensures that every operating theatre has the right instruments, implants, medications, sterile supplies, consumables, equipment, and emergency inventory available at the right time while maintaining patient safety, operational efficiency, regulatory compliance, and complete inventory traceability.

The workflow integrates surgical scheduling, procedure preference cards, inventory allocation, sterile processing, implant tracking, batch and serial number management, post-operative inventory reconciliation, and automatic replenishment to support uninterrupted surgical operations.

Operating Theatre Supply Management is one of the most critical inventory workflows because inventory shortages or incorrect supplies can directly impact patient safety, surgical outcomes, and operating room utilization.

Unlike **Department Inventory Management**, which governs general departmental inventory, Operating Theatre Supply Management governs **procedure-specific, patient-specific, and surgery-specific inventory orchestration**.

The workflow begins when a surgical procedure is scheduled or when an emergency surgical case is initiated.

---

# 2. Business Objectives

- Ensure uninterrupted surgical procedures.
    
- Maintain complete surgical inventory availability.
    
- Improve patient safety.
    
- Optimize OT inventory utilization.
    
- Reduce surgery delays caused by inventory shortages.
    
- Maintain implant and consumable traceability.
    
- Improve operating theatre efficiency.
    
- Reduce surgical inventory waste.
    
- Support regulatory compliance.
    
- Maintain complete auditability.
    

---

# 3. Workflow Trigger

The workflow begins after:

- Surgical procedure scheduled.
    
- Emergency surgery initiated.
    
- Operating theatre schedule updated.
    
- Procedure preference card selected.
    
- Implant requested.
    
- Sterile instrument set requested.
    
- Surgical case rescheduled.
    
- Inventory shortage detected.
    
- Surgery completed.
    
- Executive OT utilization review initiated.
    

Common supply categories include:

- Surgical Instrument Sets
    
- Sterile Packs
    
- Sutures
    
- Surgical Implants
    
- Orthopedic Implants
    
- Cardiac Devices
    
- Surgical Consumables
    
- Medications
    
- Blood Products
    
- Laboratory Specimens
    
- PPE
    
- Emergency Surgical Supplies
    

---

# 4. Actors

## Primary Actors

- Operating Theatre Nurse
    
- OT Inventory Coordinator
    
- Surgical Technician
    

## Supporting Actors

- Surgeon
    
- Anesthesiologist
    
- Sterile Processing Department Staff
    
- Warehouse Manager
    
- Pharmacy Manager
    
- Biomedical Engineering Manager
    
- Materials Management Team
    
- Quality Assurance Officer
    

## External Actors

- Implant Vendors
    
- Medical Device Suppliers
    

---

## Supporting Systems

- Operating Theatre Supply Management Service
    
- Surgical Scheduling Service
    
- Enterprise Inventory Management Service
    
- Inventory Allocation Management Service
    
- Warehouse Inventory Management Service
    
- Sterile Processing Management Service
    
- Batch, Lot & Serial Number Management Service
    
- Department Inventory Management Service
    
- Notification Service
    
- Audit Service
    

---

# 5. Preconditions

- Surgical case scheduled.
    
- Procedure preference card available.
    
- Required inventory catalog configured.
    
- Operating theatre assigned.
    
- Inventory available or replenishment initiated.
    
- Authorized personnel assigned.
    

---

# 6. Inputs

## Surgical Information

- Surgery ID
    
- Patient ID
    
- Procedure Type
    
- Scheduled Time
    
- Operating Theatre
    
- Surgeon
    

---

## Inventory Information

- Required Supplies
    
- Instrument Sets
    
- Implant List
    
- Consumables
    
- Medications
    
- Equipment Requirements
    

---

## Traceability Information

- Batch Number
    
- Lot Number
    
- Serial Number
    
- Expiry Date
    
- Implant Identifier
    

---

## Operational Information

- Theatre Schedule
    
- Sterile Status
    
- Inventory Availability
    
- Emergency Status
    

---

## Clinical Information

- Procedure Preference Card
    
- Clinical Protocols
    
- Special Equipment Requirements
    
- Blood Requirements
    

---

# 7. High-Level Workflow

```text
Schedule surgery
        ↓
Determine required supplies
        ↓
Allocate surgical inventory
        ↓
Prepare and deliver supplies
        ↓
Verify inventory before surgery
        ↓
Record intraoperative consumption
        ↓
Reconcile remaining inventory
        ↓
Replenish OT inventory
```

---

# 8. Detailed Process Steps

## Step 1

A surgical case is scheduled.

The Surgical Scheduling Service provides:

- Procedure details
    
- Scheduled date and time
    
- Operating theatre
    
- Assigned surgeon
    
- Clinical requirements
    

The supply planning process begins.

---

## Step 2

Required inventory is identified.

Requirements are determined using:

- Procedure preference cards
    
- Surgeon preferences
    
- Clinical protocols
    
- Historical utilization
    
- Implant requirements
    
- Patient-specific needs
    

A complete surgical supply list is generated.

---

## Step 3

Inventory Allocation Management reserves required inventory.

Allocation considers:

- Inventory availability
    
- Implant reservations
    
- FEFO policies
    
- Sterility status
    
- Emergency inventory requirements
    
- Scheduled surgical priorities
    

Reserved inventory is committed to the surgical case.

---

## Step 4

Operating theatre supplies are prepared.

Preparation includes:

- Instrument sets
    
- Sterile packs
    
- Consumables
    
- Implants
    
- Medications
    
- Blood products
    
- Emergency backup inventory
    

Supplies are assembled into a surgical case cart.

---

## Step 5

Pre-operative verification is performed.

Verification confirms:

- Correct patient
    
- Correct procedure
    
- Correct implant
    
- Correct instrument sets
    
- Sterility confirmation
    
- Batch and serial verification
    
- Expiry validation
    

Clinical readiness is confirmed.

---

## Step 6

During surgery, inventory consumption is recorded.

Consumable tracking includes:

- Implants used
    
- Sutures
    
- Medications
    
- Disposable supplies
    
- Blood products
    
- Additional inventory requests
    

Batch and serial traceability is preserved.

---

## Step 7

Post-operative reconciliation is completed.

Activities include:

- Unused inventory return
    
- Implant verification
    
- Instrument count reconciliation
    
- Consumable reconciliation
    
- Waste recording
    
- Inventory adjustments where necessary
    

Inventory balances are synchronized.

---

## Step 8

Department inventory is replenished.

Replenishment considers:

- Inventory consumed
    
- Emergency stock levels
    
- Scheduled surgeries
    
- Par levels
    
- Upcoming operating lists
    

Replenishment workflows are initiated automatically where applicable.

---

## Step 9

Complete surgical inventory history is archived.

Historical records support:

- Clinical documentation
    
- Implant traceability
    
- Financial reconciliation
    
- Regulatory reporting
    
- Surgical analytics
    
- Patient safety investigations
    

Workflow completed.

---

# 9. Decision Points

- Is required inventory available?
    
- Are sterile supplies available?
    
- Are implants available?
    
- Is emergency inventory required?
    
- Has inventory been verified?
    
- Were additional supplies required during surgery?
    
- Should inventory be replenished?
    
- Can the surgical inventory case be closed?
    

---

# 10. Business Rules

- Every scheduled surgery shall have required inventory reserved before the procedure whenever possible.
    
- Sterile supplies shall only be issued if sterility is confirmed.
    
- Implantable devices shall maintain complete batch and serial traceability from receipt through patient implantation.
    
- FEFO policies shall apply to consumables and medications where clinically appropriate.
    
- Inventory consumed during surgery shall be recorded immediately after use or before case closure.
    
- Instrument reconciliation shall be completed before operating theatre closure.
    
- Unused inventory shall be returned following approved inventory handling policies.
    
- Every operating theatre inventory activity shall be fully auditable.
    

---

# 11. Exception Scenarios

- Required implant unavailable.
    
- Sterile instrument unavailable.
    
- Emergency surgery overrides scheduled allocation.
    
- Additional implant required during surgery.
    
- Inventory shortage identified intraoperatively.
    
- Expired inventory detected.
    
- Instrument count discrepancy.
    
- Batch verification failure.
    
- Vendor implant delivery delayed.
    
- System synchronization failure.
    

---

# 12. Outputs

- Surgical Supply Plan
    
- Inventory Allocation Record
    
- Surgical Case Cart Record
    
- Implant Traceability Record
    
- Inventory Consumption Record
    
- Operating Theatre Replenishment Request
    
- Audit Record
    

---

# 13. Systems Involved

- Operating Theatre Supply Management Service
    
- Surgical Scheduling Service
    
- Enterprise Inventory Management Service
    
- Inventory Allocation Management Service
    
- Warehouse Inventory Management Service
    
- Sterile Processing Management Service
    
- Batch, Lot & Serial Number Management Service
    
- Department Inventory Management Service
    
- Notification Service
    
- Audit Service
    

---

# 14. Documents Generated

- Surgical Supply Checklist
    
- Surgical Case Cart Manifest
    
- Implant Traceability Report
    
- Operating Theatre Inventory Report
    
- Surgical Consumption Report
    
- Post-operative Inventory Reconciliation Report
    
- Operating Theatre Supply Audit Log
    

---

# 15. Notifications

### Internal

- Surgical Supply Preparation Started
    
- Inventory Reserved
    
- Surgical Case Cart Ready
    
- Inventory Shortage Alert
    
- Emergency Supply Request
    
- Implant Verification Completed
    
- Post-operative Reconciliation Completed
    
- Operating Theatre Replenishment Initiated
    

### External

- Implant Vendor Notification
    
- Emergency Supplier Notification (if applicable)
    

---

# 16. KPIs

### Surgical Performance

- Surgery Delay Due to Inventory
    
- Surgical Case Readiness Rate
    
- On-Time Supply Availability
    
- Emergency Supply Response Time
    

### Inventory Performance

- OT Inventory Availability
    
- Implant Traceability Compliance
    
- Inventory Utilization Rate
    
- Surgical Inventory Waste Rate
    

### Operational Performance

- Surgical Case Cart Accuracy
    
- Replenishment Cycle Time
    
- Inventory Picking Accuracy
    
- Instrument Reconciliation Accuracy
    

### Financial Performance

- Inventory Cost per Procedure
    
- Implant Cost Variance
    
- Inventory Waste Cost
    
- Inventory Recovery Value
    

### Governance

- Traceability Compliance
    
- Sterility Compliance
    
- Regulatory Compliance
    
- Audit Readiness
    

---

# 17. Pain Points (Current State)

- Surgical teams often discover missing supplies only after the patient has entered the operating theatre, resulting in procedure delays.
    
- Procedure preference cards are frequently outdated and do not accurately reflect current surgeon preferences or clinical protocols.
    
- Implant availability is difficult to verify across multiple facilities, leading to last-minute procurement or surgery rescheduling.
    
- Manual documentation of implants, consumables, and medications increases the risk of incomplete patient traceability.
    
- Instrument reconciliation is time-consuming and susceptible to counting errors, increasing patient safety risks.
    
- Emergency surgeries frequently disrupt planned inventory allocations, requiring urgent manual coordination.
    
- Communication between operating theatres, sterile processing, warehouses, and pharmacies is fragmented, causing supply delays.
    
- Inventory consumption is often recorded after surgery, reducing the accuracy of real-time inventory visibility.
    
- Financial reconciliation for high-value implants and consumables requires significant manual effort.
    
- Executive leadership has limited visibility into operating theatre inventory utilization, waste, and supply chain performance.
    

---

# 18. UX Opportunities

- **Operating Theatre Command Center** displaying scheduled surgeries, case readiness, inventory availability, implant reservations, and supply preparation status.
    
- **Digital Procedure Preference Card Manager** supporting version control, surgeon-specific preferences, and AI-assisted optimization based on historical procedure data.
    
- **Mobile OT Supply Application** enabling barcode/RFID scanning, implant verification, instrument reconciliation, and real-time inventory consumption recording.
    
- **Interactive Surgical Case Cart Workspace** showing all required supplies, missing items, substitutions, and preparation progress.
    
- **Executive Surgical Supply Dashboard** summarizing surgery readiness, inventory utilization, implant costs, waste, and operating theatre efficiency.
    
- **Real-time Exception Console** consolidating shortages, delayed vendor deliveries, missing sterile instruments, and emergency supply requests.
    
- **Implant Traceability Timeline** linking manufacturer information, batch, serial number, patient implantation, and warranty information.
    
- **Sterile Instrument Tracking Dashboard** monitoring sterilization status, instrument availability, maintenance, and utilization.
    
- **Predictive Supply Planner** recommending inventory adjustments based on future surgery schedules and historical consumption.
    
- **Enterprise Search** supporting retrieval by surgical case, patient, implant, instrument set, surgeon, batch number, serial number, or operating theatre.
    

---

# 19. Future Automation Opportunities

- AI-powered surgical supply planning automatically generating optimized case carts based on surgeon preferences, patient characteristics, and historical utilization.
    
- Autonomous robotic inventory preparation assembling surgical case carts with barcode and RFID verification.
    
- Computer vision monitoring instrument tables during surgery to automatically record inventory usage and detect missing instruments.
    
- IoT-enabled smart surgical cabinets continuously tracking implants, consumables, and sterile inventory in real time.
    
- Machine learning models predicting surgical supply demand based on operating schedules, seasonal trends, and procedure complexity.
    
- Intelligent implant substitution recommendations identifying clinically approved alternatives during supply shortages.
    
- Generative AI producing surgical inventory summaries, implant documentation, reconciliation reports, and regulatory submissions.
    
- Digital operating theatre twins simulating surgical workflows to optimize inventory placement, case cart design, and replenishment strategies.
    
- Predictive analytics identifying recurring causes of surgery delays, inventory waste, and operating theatre supply bottlenecks.
    
- **Enterprise Surgical Supply Intelligence Platform** integrating surgical scheduling, operating theatre inventory, sterile processing, pharmacy, biomedical engineering, implant traceability, warehouse operations, and AI-driven perioperative supply optimization into a unified surgical supply ecosystem.
    

---

# 20. Enterprise Design Note

**Operating Theatre Supply Management** is an **enterprise Perioperative Inventory Orchestration capability** responsible for planning, reserving, preparing, delivering, tracking, reconciling, and replenishing inventory required for surgical procedures. It owns surgical supply planning, procedure-specific inventory requirements, surgical case cart management, implant coordination, intraoperative inventory consumption tracking, post-operative reconciliation, and OT inventory analytics. It **does not** own enterprise inventory balances, warehouse inventory operations, surgical scheduling, sterilization processing, or implant lifecycle governance.

Ownership is intentionally separated across enterprise services:

- **Operating Theatre Supply Management Service** owns procedure-specific supply planning, surgical case carts, OT inventory readiness, perioperative consumption tracking, post-operative reconciliation, and OT inventory reporting.
    
- **Surgical Scheduling Service** owns operating theatre scheduling, procedure calendars, surgeon assignments, and case sequencing that trigger OT supply workflows.
    
- **Enterprise Inventory Management Service** owns enterprise inventory balances, inventory synchronization, inventory master data, and enterprise inventory governance.
    
- **Inventory Allocation Management Service** owns reservation, prioritization, and commitment of inventory for scheduled and emergency surgical cases.
    
- **Warehouse Inventory Management Service** owns inventory storage, picking, dispatch, warehouse fulfillment, and physical inventory handling.
    
- **Sterile Processing Management Service** owns sterilization, instrument processing, sterile inventory lifecycle, and sterile instrument availability.
    
- **Batch, Lot & Serial Number Management Service** owns implant, device, medication, and consumable traceability, including batch, lot, and serial number lifecycle management.
    
- **Department Inventory Management Service** owns operating theatre departmental inventory balances, par levels, and replenishment after surgical consumption.
    
- **Notification Service** owns surgical readiness alerts, shortage notifications, emergency supply requests, vendor communications, and operational messaging.
    
- **Audit Service** owns immutable audit trails, implant traceability history, surgical inventory governance, regulatory reporting, and compliance evidence.
    

### FHIR Resources

Operating Theatre Supply Management is an ERP, Perioperative Operations, and Clinical Supply Chain capability supporting safe surgical care. The following HL7 FHIR resources enable interoperability:

- **Procedure** – Represents scheduled and completed surgical procedures that drive supply planning and inventory consumption.
    
- **InventoryItem** – Represents implants, surgical consumables, sterile supplies, medications, instrument sets, and inventory required for surgical procedures.
    
- **SupplyRequest** – Represents requests for surgical inventory, implants, sterile supplies, emergency supplies, and procedure-specific materials.
    
- **SupplyDelivery** – Represents delivery of surgical case carts, implants, sterile instrument sets, medications, blood products, and consumables to operating theatres.
    
- **Device** – Represents implantable devices, surgical equipment, and serialized medical devices requiring complete lifecycle traceability.
    
- **Task** – Represents case cart preparation, inventory verification, instrument reconciliation, implant verification, replenishment, and perioperative supply management tasks.
    
- **Location** – Represents operating theatres, sterile processing departments, warehouses, pharmacies, operating suites, storage rooms, and perioperative inventory locations.
    
- **Organization** – Represents hospitals, surgical departments, perioperative services, sterile processing teams, suppliers, and clinical organizations involved in surgical supply management.
    
- **DocumentReference** – Stores procedure preference cards, surgical supply checklists, implant documentation, reconciliation reports, regulatory submissions, and audit evidence.
    
- **Communication** – Supports surgical readiness notifications, shortage alerts, implant availability updates, emergency supply requests, and perioperative operational messaging.
    
- **Provenance** – Provides a complete audit trail for surgical inventory reservations, implant usage, supply preparation, intraoperative consumption, reconciliation, and governance activities.
    
- **Identifier** – Represents surgical case identifiers, implant identifiers, batch numbers, lot numbers, serial numbers, case cart identifiers, supply request numbers, operating theatre identifiers, and enterprise perioperative inventory tracking identifiers supporting complete end-to-end traceability.