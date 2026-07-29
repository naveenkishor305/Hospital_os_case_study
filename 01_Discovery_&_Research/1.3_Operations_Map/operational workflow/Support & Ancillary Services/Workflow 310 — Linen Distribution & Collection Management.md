
# 1. Workflow Overview

## Purpose

The **Linen Distribution & Collection Management** workflow governs the planning, scheduling, distribution, exchange, collection, transportation, tracking, and reconciliation of clean and soiled linen throughout the healthcare enterprise. It ensures that every clinical and non-clinical department receives the appropriate quantity and type of clean linen while ensuring timely collection of used linen for processing.

The workflow coordinates the operational movement of linen between central linen stores, laundry facilities, warehouses, nursing units, operating rooms, emergency departments, outpatient clinics, laboratories, specialty care units, and external laundry providers. It provides end-to-end traceability of linen movements while supporting inventory optimization, infection prevention, operational efficiency, and uninterrupted patient care.

Linen Distribution & Collection Management serves as the enterprise logistics capability responsible for managing the operational flow of linen across the healthcare organization.

Unlike **Laundry Processing Management**, which governs washing, decontamination, inspection, and processing of reusable textiles, Linen Distribution & Collection Management focuses on **the transportation, delivery, exchange, collection, movement tracking, and operational logistics of linen throughout the enterprise**.

The workflow begins when clean linen is scheduled for distribution or soiled linen is scheduled for collection.

---

# 2. Business Objectives

- Ensure uninterrupted availability of clean linen.
- Standardize enterprise linen logistics.
- Optimize linen distribution routes.
- Ensure timely collection of soiled linen.
- Reduce linen shortages and excess inventory.
- Improve linen traceability.
- Support infection prevention through proper transport and segregation.
- Improve workforce productivity.
- Reduce transportation costs.
- Maintain complete chain-of-custody for linen movements.

---

# 3. Workflow Trigger

The workflow begins after:

- Scheduled linen distribution cycle.
- Department linen replenishment request.
- Emergency linen request.
- Scheduled soiled linen collection.
- Operating room turnover.
- Patient discharge.
- Laundry processing completed.
- Inventory replenishment initiated.
- Disaster response activation.
- Inter-facility linen transfer request.

Common distribution and collection activities include:

- Routine Linen Distribution
- Emergency Linen Delivery
- Department Exchange Cart Replenishment
- Operating Room Linen Delivery
- ICU Linen Distribution
- Isolation Linen Collection
- Soiled Linen Collection
- Inter-Facility Linen Transfer
- Clean Linen Redistribution
- Emergency Reserve Deployment

---

# 4. Actors

## Primary Actors

- Linen Distribution Technician
- Linen Collection Technician

## Supporting Actors

- Linen Services Supervisor
- Warehouse Coordinator
- Environmental Services Supervisor
- Nursing Unit Manager
- Operating Room Coordinator
- Infection Prevention Officer
- Inventory Coordinator
- Logistics Manager

## External Actors

- Contract Laundry Provider
- Third-Party Logistics Provider
- External Healthcare Facilities (for shared linen programs)

---

## Supporting Systems

- Linen Distribution & Collection Management Service
- Linen Inventory Management Service
- Laundry Processing Management Service
- Warehouse Management System
- Inventory Management System
- Environmental Services Management System
- Transport Management System
- Enterprise Resource Planning (ERP) System
- Notification Service
- Audit Service

---

# 5. Preconditions

- Clean linen inventory available.
- Distribution schedules established.
- Collection routes configured.
- Delivery carts available.
- Transportation resources available.
- Destination departments operational.

---

# 6. Inputs

## Linen Information

- Linen Type
- Quantity
- Inventory Status
- Batch Number
- Packaging Status
- Distribution Priority

---

## Operational Information

- Delivery Schedule
- Collection Schedule
- Destination Department
- Pickup Location
- Delivery Route
- Transportation Resource

---

## Inventory Information

- Department Stock Levels
- Reorder Thresholds
- Exchange Cart Status
- Emergency Reserve Levels

---

## Logistics Information

- Vehicle Assignment
- Collection Cart
- Delivery Cart
- Driver Assignment
- Delivery Confirmation

---

# 7. High-Level Workflow

```
Prepare clean linen orders
          ↓
Assign delivery routes
          ↓
Distribute clean linen
          ↓
Collect soiled linen
          ↓
Transport to laundry
          ↓
Confirm deliveries and collections
          ↓
Update inventory records
          ↓
Close logistics cycle
```

---

# 8. Detailed Process Steps

## Step 1

Distribution and collection schedules are generated.

Planning considers:

- Department demand
- Occupancy
- Surgical schedules
- Emergency requirements
- Inventory levels
- Route optimization

Daily logistics plans are finalized.

---

## Step 2

Clean linen orders are prepared.

Preparation includes:

- Picking inventory
- Cart loading
- Quantity verification
- Packaging inspection
- Route sequencing
- Delivery documentation

Orders are verified.

---

## Step 3

Clean linen is delivered.

Delivery includes:

- Department verification
- Exchange cart replenishment
- Emergency deliveries
- Operating room deliveries
- Inventory confirmation

Delivery confirmation is recorded.

---

## Step 4

Soiled linen is collected.

Collection activities include:

- Cart exchange
- Soiled bag collection
- Isolation linen segregation
- Weight recording
- Container verification
- Safe transportation

Collection is documented.

---

## Step 5

Transportation is completed.

Transport includes:

- Secure handling
- Infection prevention compliance
- Route monitoring
- Delivery tracking
- Chain-of-custody updates

Laundry receives collected linen.

---

## Step 6

Inventory is reconciled.

Updates include:

- Department stock
- Central inventory
- Laundry intake
- Exchange balances
- Inventory variances

Inventory records are synchronized.

---

## Step 7

Operational performance is monitored.

Monitoring includes:

- Delivery timeliness
- Collection compliance
- Route efficiency
- Emergency response
- Inventory availability

Operational KPIs are updated.

---

## Step 8

The logistics cycle is completed.

Delivery records,  
collection records,  
inventory updates,  
and audit logs are finalized.

---

# 9. Decision Points

- Is sufficient clean linen available?
- Does the department require emergency replenishment?
- Is isolation linen present?
- Has delivery been confirmed?
- Has all scheduled linen been collected?
- Are inventory variances acceptable?
- Is redistribution required?
- Can the logistics cycle be closed?

---

# 10. Business Rules

- Every linen movement shall be recorded.
- Clean and soiled linen shall never be transported together unless organizational policy permits fully segregated transport within the same vehicle.
- Isolation linen shall follow dedicated handling procedures.
- Department inventory shall be updated immediately after delivery.
- Collection routes shall comply with infection prevention requirements.
- Emergency requests shall receive higher operational priority.
- Inventory discrepancies shall trigger reconciliation.
- Every distribution and collection activity shall be fully auditable.

---

# 11. Exception Scenarios

- Department unavailable for delivery.
- Emergency linen shortage.
- Delivery route disruption.
- Transportation vehicle failure.
- Missing linen carts.
- Inventory discrepancy.
- Isolation contamination incident.
- Delayed laundry pickup.
- Barcode/RFID scan failure.
- Enterprise integration failure.

---

# 12. Outputs

- Linen Distribution Record
- Linen Collection Record
- Delivery Confirmation
- Collection Manifest
- Inventory Update
- Logistics Performance Report
- Chain-of-Custody Record
- Audit Record

---

# 13. Systems Involved

- Linen Distribution & Collection Management Service
- Linen Inventory Management Service
- Laundry Processing Management Service
- Warehouse Management System
- Inventory Management System
- Environmental Services Management System
- Transport Management System
- Enterprise Resource Planning (ERP) System
- Notification Service
- Audit Service

---

# 14. Documents Generated

- Distribution Manifest
- Collection Manifest
- Delivery Confirmation
- Route Sheet
- Inventory Transfer Record
- Linen Exchange Log
- Logistics Performance Report
- Linen Distribution Audit Log

---

# 15. Notifications

### Internal

- Linen Delivery Scheduled
- Emergency Linen Request
- Collection Route Started
- Delivery Completed
- Collection Completed
- Inventory Shortage Alert
- Distribution Delay Alert
- Route Completed

### External

- Laundry Pickup Notification
- Inter-Facility Transfer Notification
- Third-Party Logistics Dispatch Notification

---

# 16. KPIs

### Logistics Performance

- On-Time Delivery Rate
- On-Time Collection Rate
- Average Delivery Time
- Route Completion Rate

### Inventory Performance

- Department Linen Availability
- Emergency Fulfillment Rate
- Inventory Accuracy
- Distribution Accuracy

### Operational Performance

- Collection Compliance Rate
- Delivery Productivity
- Route Efficiency
- Exchange Cart Utilization

### Infection Prevention

- Clean/Soiled Transport Compliance
- Isolation Linen Handling Compliance
- Transport Incident Rate
- Chain-of-Custody Compliance

### Governance

- SLA Compliance
- Audit Compliance
- Inventory Reconciliation Accuracy
- Logistics Documentation Compliance

---

# 17. Pain Points (Current State)

- Linen deliveries and soiled linen collections are frequently coordinated through paper route sheets or manual communication.
- Clinical departments often experience linen shortages because replenishment schedules are based on fixed intervals rather than actual demand.
- Delivery staff have limited visibility into real-time departmental inventory levels before distribution.
- Soiled linen collection delays can result in overflowing storage areas and infection prevention concerns.
- Exchange carts are difficult to track, leading to misplaced carts and inventory discrepancies.
- Manual reconciliation between delivered, collected, processed, and inventoried linen is time-consuming and error-prone.
- Emergency requests frequently disrupt planned distribution routes and reduce operational efficiency.
- Contract laundry providers often have limited integration with hospital logistics systems, affecting end-to-end visibility.
- Leadership lacks enterprise-wide visibility into linen movement, transportation performance, and departmental consumption patterns.
- Auditing chain-of-custody for linen movement requires reconstruction from multiple operational records.

---

# 18. UX Opportunities

- **Enterprise Linen Logistics Command Center** displaying live delivery routes, collection progress, inventory availability, and transportation status across all facilities.
- **Route Optimization Dashboard** providing optimized delivery and collection sequences based on department demand, traffic, workload, and priority.
- **Department Linen Dashboard** showing current inventory, expected deliveries, pending collections, emergency requests, and consumption trends.
- **Mobile Logistics Application** supporting barcode/RFID scanning, proof of delivery, proof of collection, digital signatures, and route navigation.
- **Exchange Cart Tracking Dashboard** providing real-time visibility into cart locations, utilization, maintenance status, and turnaround times.
- **Laundry Coordination Dashboard** synchronizing soiled linen collections with laundry intake capacity and clean linen production schedules.
- **Executive Logistics Dashboard** presenting transportation efficiency, delivery compliance, inventory availability, operational costs, and SLA performance.
- **Exception Management Workspace** highlighting missed deliveries, delayed collections, route disruptions, inventory shortages, and reconciliation variances.
- **Operational Heat Map** visualizing linen demand, shortages, and logistics performance across buildings, departments, and facilities.
- **Enterprise Search** supporting retrieval by route, linen batch, department, delivery, collection, cart, inventory movement, or logistics status.

---

# 19. Future Automation Opportunities

- AI-powered route optimization dynamically adjusting delivery and collection schedules based on occupancy, admissions, surgeries, and emergency demand.
- RFID-enabled real-time tracking of linen carts, containers, and reusable textiles across the healthcare campus.
- IoT-enabled smart exchange carts automatically reporting inventory levels and triggering replenishment requests.
- Machine learning models forecasting departmental linen demand using census, seasonal trends, operating room schedules, and historical consumption.
- Autonomous mobile robots transporting clean and soiled linen between central stores, laundry facilities, and clinical departments.
- AI copilots assisting logistics managers by optimizing routes, balancing workloads, predicting shortages, and recommending inventory redistribution.
- Predictive analytics identifying bottlenecks, transportation delays, and opportunities for logistics optimization.
- Automated interoperability with Laundry Processing and Linen Inventory services enabling continuous synchronization of processing, inventory, and distribution activities.
- Digital twins simulating enterprise linen logistics to optimize transportation, staffing, inventory placement, and operational efficiency.
- **Enterprise Intelligent Linen Logistics Platform** integrating RFID tracking, IoT-enabled carts, autonomous transport, predictive logistics, AI-assisted route optimization, enterprise inventory synchronization, and operational intelligence into a unified linen movement ecosystem.

---

# 20. Enterprise Design Note

**Linen Distribution & Collection Management** is an **enterprise Linen Logistics capability** responsible for coordinating the operational movement of clean and soiled linen throughout the healthcare enterprise. It owns delivery schedules, collection schedules, transportation routes, exchange cart management, delivery confirmations, collection records, logistics performance, and linen movement traceability. It **does not** own linen inventory planning, laundry processing operations, procurement, warehouse inventory ownership, or environmental cleaning activities.

Ownership is intentionally separated across enterprise services:

- **Linen Distribution & Collection Management Service** owns linen transportation workflows, delivery planning, collection planning, route management, exchange cart operations, logistics execution, and movement tracking.
- **Linen Inventory Management Service** owns linen inventory records, stock levels, replenishment planning, inventory reconciliation, and lifecycle inventory management.
- **Laundry Processing Management Service** owns soiled linen processing, decontamination, washing, drying, quality inspection, packaging, and release of clean linen.
- **Warehouse Management System** owns storage operations, inventory picking, receiving, staging, and warehouse logistics.
- **Inventory Management System** owns inventory transactions, stock balances, inventory adjustments, and inventory movement accounting.
- **Environmental Services Management System** owns staffing, operational workforce management, and environmental services administration.
- **Transport Management System** owns vehicle scheduling, route execution, fleet management, driver assignments, and transportation optimization.
- **Enterprise Resource Planning (ERP) System** owns financial accounting, procurement integration, logistics costing, supplier management, and enterprise resource planning.
- **Notification Service** owns delivery notifications, collection alerts, emergency logistics communications, route updates, and stakeholder messaging.
- **Audit Service** owns immutable audit trails, delivery history, collection history, route records, chain-of-custody documentation, approvals, and compliance evidence.

### FHIR Resources

Linen Distribution & Collection Management is primarily an enterprise logistics capability with interoperability through selected HL7 FHIR resources.

- **SupplyItem** – Represents standardized linen products, reusable textiles, exchange cart contents, and other distributed linen items.
- **InventoryItem** – Represents managed linen inventory participating in distribution and collection activities.
- **SupplyDelivery** – Represents delivery of clean linen from central stores or laundry facilities to clinical departments and operational units.
- **SupplyRequest** – Represents scheduled replenishment requests, emergency linen requests, interdepartmental transfer requests, and logistics requests.
- **Task** – Represents picking, delivery, collection, transportation, exchange cart replenishment, reconciliation, and logistics coordination activities.
- **Location** – Represents warehouses, linen rooms, nursing units, operating rooms, laundry facilities, storage areas, loading docks, and collection points.
- **Organization** – Represents hospitals, laundry providers, logistics providers, warehouses, and operational departments participating in linen movement.
- **Practitioner** – Represents linen technicians, logistics coordinators, warehouse staff, transport personnel, supervisors, and authorized operational staff.
- **PractitionerRole** – Represents logistics, distribution, warehouse, transportation, and supervisory responsibilities supporting linen movement.
- **DocumentReference** – Stores distribution manifests, collection manifests, route sheets, delivery confirmations, reconciliation reports, and logistics documentation.
- **Communication** – Supports delivery notifications, emergency replenishment alerts, route updates, collection confirmations, and multidisciplinary logistics coordination.
- **Provenance** – Provides a complete audit trail for picking, loading, transportation, delivery, collection, inventory updates, reconciliation, documentation revisions, approvals, and governance processes.
- **Identifier** – Represents distribution identifiers, collection identifiers, route identifiers, exchange cart identifiers, delivery identifiers, transportation identifiers, inventory movement identifiers, and enterprise linen logistics identifiers supporting complete end-to-end traceability.