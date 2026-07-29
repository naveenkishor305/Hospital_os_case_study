
# 1. Workflow Overview

## Purpose

The **Warehouse Picking & Dispatch** workflow governs the selection, verification, packaging, staging, dispatch, and confirmation of inventory leaving warehouse facilities to fulfill approved internal or external requests. It ensures that the correct products, in the correct quantities, with the correct batch, lot, serial number, and expiry attributes are picked, packed, dispatched, and tracked while maintaining inventory accuracy, regulatory compliance, and complete traceability.

The workflow supports fulfillment of inventory requests originating from hospital departments, pharmacies, laboratories, operating theatres, satellite clinics, emergency departments, internal stock transfers, and approved external recipients where organizational policy permits.

Warehouse Picking & Dispatch serves as the operational bridge between warehouse inventory management and downstream logistics by ensuring inventory leaves warehouse facilities accurately, efficiently, and under appropriate handling conditions.

Unlike **Internal Stock Transfer Management**, which governs movement between inventory locations, Warehouse Picking & Dispatch governs fulfillment and dispatch of inventory from warehouse storage locations to requesting destinations.

The workflow begins when an approved inventory request, transfer request, replenishment request, or department order requires warehouse fulfillment.

---

# 2. Business Objectives

- Ensure accurate order fulfillment.
    
- Improve warehouse productivity.
    
- Reduce picking errors.
    
- Optimize dispatch operations.
    
- Support uninterrupted clinical services.
    
- Maintain inventory traceability.
    
- Improve fulfillment speed.
    
- Reduce operational costs.
    
- Enhance customer service.
    
- Maintain complete auditability.
    

---

# 3. Workflow Trigger

The workflow begins after:

- Department inventory request approved.
    
- Internal stock transfer approved.
    
- Pharmacy replenishment requested.
    
- Laboratory replenishment requested.
    
- Operating Theatre supply request approved.
    
- Emergency supply request initiated.
    
- Scheduled warehouse replenishment triggered.
    
- External shipment authorized.
    
- Inventory allocation completed.
    
- Executive priority dispatch requested.
    

Common dispatch categories include:

- Pharmaceuticals
    
- Controlled Drugs
    
- Medical Consumables
    
- Surgical Kits
    
- Laboratory Reagents
    
- Blood Products
    
- Vaccines
    
- Medical Equipment
    
- Biomedical Spare Parts
    
- PPE
    
- Nutrition Supplies
    
- Administrative Supplies
    

---

# 4. Actors

## Primary Actors

- Warehouse Picker
    
- Warehouse Dispatcher
    
- Warehouse Supervisor
    

## Supporting Actors

- Inventory Controller
    
- Logistics Coordinator
    
- Pharmacy Store Manager
    
- Laboratory Store Manager
    
- Department Manager
    
- Supply Chain Manager
    
- Quality Assurance Officer
    
- Security Officer
    

## External Actors

- Internal Transport Team
    
- Courier Service
    
- Third-Party Logistics Provider
    
- Receiving Department Representative
    

---

## Supporting Systems

- Warehouse Picking & Dispatch Management Service
    
- Warehouse Inventory Management Service
    
- Warehouse Management Service
    
- Inventory Allocation Service
    
- Logistics Management Service
    
- Transportation Management Service
    
- Notification Service
    
- Audit Service
    

---

# 5. Preconditions

- Approved fulfillment request exists.
    
- Inventory is available.
    
- Inventory allocated.
    
- Warehouse locations configured.
    
- Picking personnel authorized.
    
- Dispatch policies established.
    

---

# 6. Inputs

## Fulfillment Information

- Pick List
    
- Dispatch Order
    
- Transfer Request
    
- Department Request
    
- Priority Level
    

---

## Inventory Information

- Item Code
    
- Description
    
- Quantity
    
- Batch Number
    
- Lot Number
    
- Serial Number
    
- Expiry Date
    

---

## Warehouse Information

- Warehouse
    
- Zone
    
- Rack
    
- Shelf
    
- Bin
    
- Storage Conditions
    

---

## Destination Information

- Department
    
- Hospital
    
- Warehouse
    
- Facility
    
- Delivery Location
    

---

## Logistics Information

- Dispatch Method
    
- Vehicle
    
- Courier
    
- Route
    
- Handling Instructions
    
- Cold Chain Requirements
    

---

# 7. High-Level Workflow

```text
Approved fulfillment request
            ↓
Generate pick list
            ↓
Pick inventory
            ↓
Verify picked items
            ↓
Package and stage shipment
            ↓
Dispatch inventory
            ↓
Confirm delivery
            ↓
Update enterprise inventory
```

---

# 8. Detailed Process Steps

## Step 1

An approved fulfillment request is received.

The request may originate from:

- Department requisition
    
- Internal stock transfer
    
- Pharmacy replenishment
    
- Laboratory replenishment
    
- Emergency request
    
- Scheduled replenishment
    

Warehouse priority is assigned.

---

## Step 2

The Warehouse Picking & Dispatch Management Service generates an optimized pick list.

Optimization considers:

- Warehouse layout
    
- Inventory location
    
- FEFO/FIFO policy
    
- Batch availability
    
- Picking sequence
    
- Travel distance
    
- Picking priority
    

Tasks are assigned to warehouse personnel.

---

## Step 3

Warehouse personnel pick inventory.

Activities include:

- Barcode scanning
    
- RFID verification
    
- Batch verification
    
- Serial verification
    
- Quantity verification
    
- Expiry verification
    

Inventory is removed from storage locations.

---

## Step 4

Picked inventory is verified.

Verification confirms:

- Correct items
    
- Correct quantities
    
- Correct batch/lot
    
- Correct serial numbers
    
- Packaging integrity
    
- Picking accuracy
    

Errors are corrected before dispatch.

---

## Step 5

Inventory is packaged and staged.

Packaging considers:

- Product fragility
    
- Cold-chain requirements
    
- Hazardous materials
    
- Controlled substances
    
- Security seals
    
- Transportation requirements
    

Dispatch documentation is prepared.

---

## Step 6

Inventory is dispatched.

Dispatch activities include:

- Vehicle assignment
    
- Courier assignment
    
- Dispatch confirmation
    
- Shipment tracking
    
- Chain of custody
    
- Route initiation
    

Inventory status changes to **In Transit**.

---

## Step 7

Destination confirms receipt.

Confirmation includes:

- Quantity verification
    
- Package inspection
    
- Temperature verification (where applicable)
    
- Digital signature
    
- Delivery timestamp
    

Discrepancies initiate exception workflows.

---

## Step 8

Enterprise inventory records are updated.

Updates include:

- Warehouse inventory reduction
    
- Destination inventory update
    
- Inventory movement history
    
- Dispatch completion
    
- Logistics status
    

Inventory becomes available at the destination.

---

## Step 9

Dispatch records are finalized.

Operational metrics are updated.

Historical fulfillment records remain permanently available.

Workflow completed.

---

# 9. Decision Points

- Is inventory available?
    
- Is inventory correctly allocated?
    
- Is FEFO/FIFO applied?
    
- Is cold-chain packaging required?
    
- Is dispatch approved?
    
- Is shipment verified?
    
- Was delivery confirmed?
    
- Can fulfillment be closed?
    

---

# 10. Business Rules

- Picking shall occur only against approved fulfillment requests.
    
- Picked inventory shall be verified before dispatch.
    
- FEFO shall take precedence over FIFO for products with expiry management.
    
- Controlled substances shall require enhanced verification and chain-of-custody controls.
    
- Batch, lot, serial number, and expiry information shall accompany dispatched inventory.
    
- Inventory status shall change to **In Transit** immediately after dispatch.
    
- Delivery confirmation shall complete the dispatch transaction.
    
- Every picking and dispatch activity shall be fully auditable.
    

---

# 11. Exception Scenarios

- Inventory unavailable.
    
- Picking location empty.
    
- Incorrect inventory picked.
    
- Barcode unreadable.
    
- Batch mismatch.
    
- Cold-chain packaging failure.
    
- Shipment delayed.
    
- Delivery rejected.
    
- Inventory damaged during transport.
    
- Dispatch system unavailable.
    

---

# 12. Outputs

- Pick List
    
- Dispatch Order
    
- Shipment Manifest
    
- Dispatch Confirmation
    
- Delivery Confirmation
    
- Inventory Movement Record
    
- Audit Record
    

---

# 13. Systems Involved

- Warehouse Picking & Dispatch Management Service
    
- Warehouse Inventory Management Service
    
- Warehouse Management Service
    
- Inventory Allocation Service
    
- Logistics Management Service
    
- Transportation Management Service
    
- Notification Service
    
- Audit Service
    

---

# 14. Documents Generated

- Pick List
    
- Dispatch Manifest
    
- Packing List
    
- Delivery Note
    
- Chain of Custody Record
    
- Shipment Confirmation
    
- Dispatch Audit Log
    

---

# 15. Notifications

### Internal

- Pick Task Assigned
    
- Picking Completed
    
- Inventory Verified
    
- Shipment Ready
    
- Shipment Dispatched
    
- Delivery Confirmed
    
- Dispatch Exception Alert
    

### External

- Dispatch Notification
    
- Shipment Tracking Notification
    
- Delivery ETA
    
- Delivery Confirmation
    
- Delivery Exception Notification
    

---

# 16. KPIs

### Picking Performance

- Picking Accuracy
    
- Picking Productivity
    
- Average Picking Time
    
- Picks per Hour
    

### Dispatch Performance

- Dispatch Cycle Time
    
- On-Time Dispatch Rate
    
- On-Time Delivery Rate
    
- Shipment Accuracy
    

### Warehouse Performance

- Order Fulfillment Rate
    
- Warehouse Throughput
    
- Inventory Availability
    
- Dispatch Backlog
    

### Logistics Performance

- Transportation SLA Compliance
    
- Shipment Damage Rate
    
- Cold Chain Compliance
    
- Delivery Success Rate
    

### Governance

- Chain of Custody Compliance
    
- Inventory Traceability
    
- Audit Compliance
    
- Dispatch Exception Rate
    

---

# 17. Pain Points (Current State)

- Warehouse personnel often follow paper-based pick lists, increasing the likelihood of picking errors and delayed fulfillment.
    
- Pick routes are frequently inefficient, resulting in unnecessary travel time and reduced warehouse productivity.
    
- FEFO/FIFO rules are sometimes applied manually, increasing the risk of expired inventory remaining in storage.
    
- Verification of batch numbers, serial numbers, and expiry dates is often inconsistent across different warehouse teams.
    
- Cold-chain products and controlled substances require additional documentation that is frequently managed outside the warehouse system.
    
- Dispatch preparation lacks real-time visibility into transportation schedules and vehicle availability.
    
- Inventory records may not be updated immediately after dispatch, causing temporary discrepancies between physical and system inventory.
    
- Warehouse supervisors have limited visibility into picking workloads, dispatch bottlenecks, and fulfillment priorities.
    
- Delivery confirmation from receiving departments is often delayed, preventing timely closure of warehouse transactions.
    
- Executive leadership lacks enterprise-wide visibility into warehouse fulfillment performance, picking efficiency, and dispatch accuracy.
    

---

# 18. UX Opportunities

- Enterprise Warehouse Fulfillment Dashboard displaying active pick waves, dispatch queues, order priorities, and warehouse workload.
    
- Mobile picking application supporting barcode/RFID scanning, voice-directed picking, digital verification, and offline operation.
    
- Interactive warehouse navigation guiding pickers through optimized routes based on warehouse layout and inventory locations.
    
- AI-assisted pick sequencing minimizing travel distance while prioritizing urgent clinical requests and FEFO compliance.
    
- Real-time dispatch board displaying staged shipments, assigned vehicles, departure schedules, and delivery status.
    
- Cold-chain compliance interface validating packaging requirements, environmental monitoring, and chain-of-custody documentation before dispatch.
    
- Executive fulfillment dashboard summarizing warehouse productivity, order cycle times, picking accuracy, dispatch performance, and delivery SLAs.
    
- Digital shipment timeline tracking every event from pick initiation through delivery confirmation.
    
- Exception management workspace consolidating picking errors, shipment delays, delivery issues, and corrective actions.
    
- Advanced enterprise search supporting retrieval by pick list, dispatch order, shipment number, item, batch, serial number, or destination.
    

---

# 19. Future Automation Opportunities

- AI-powered wave planning automatically grouping warehouse orders to maximize picking efficiency and minimize travel time.
    
- Autonomous Mobile Robots (AMRs) transporting picked inventory from storage locations to packing and staging areas.
    
- Computer vision systems automatically verifying picked items, quantities, packaging quality, and shipment completeness.
    
- Voice-directed picking using wearable devices to improve hands-free warehouse operations and reduce picking errors.
    
- IoT-enabled smart packaging continuously monitoring temperature, humidity, vibration, and chain-of-custody during transportation.
    
- Machine learning models predicting dispatch delays and recommending proactive workload balancing or transportation adjustments.
    
- Generative AI producing fulfillment summaries, warehouse performance reports, dispatch analyses, and executive operational dashboards.
    
- Predictive warehouse analytics identifying opportunities to optimize picking routes, labor allocation, and dispatch scheduling.
    
- Digital warehouse twins simulating picking strategies, fulfillment capacity, warehouse congestion, and transportation performance.
    
- Enterprise Intelligent Fulfillment Platform integrating warehouse inventory, picking, packing, dispatch, transportation, delivery confirmation, and logistics analytics into a unified outbound warehouse ecosystem.
    

---

# 20. Enterprise Design Note

**Warehouse Picking & Dispatch Management** is an **enterprise Outbound Warehouse Operations capability** responsible for fulfilling approved inventory requests through warehouse picking, verification, packaging, staging, dispatch, shipment tracking, and delivery confirmation. It owns pick list generation, warehouse fulfillment execution, dispatch preparation, chain-of-custody management, shipment confirmation, and outbound inventory movement. It **does not** manage procurement, receive supplier deliveries, determine replenishment policies, maintain inventory balances, or perform transportation fleet management.

Ownership is intentionally separated across enterprise services:

- **Warehouse Picking & Dispatch Management Service** owns pick list generation, picking execution, packaging, dispatch, shipment staging, delivery confirmation, and outbound warehouse fulfillment.
    
- **Warehouse Inventory Management Service** owns warehouse inventory balances, inventory availability, storage locations, reservations, and inventory visibility prior to fulfillment.
    
- **Inventory Allocation Service** owns inventory reservations, allocation priorities, fulfillment authorization, and demand assignment to warehouse operations.
    
- **Warehouse Management Service** owns warehouse infrastructure, zoning, warehouse labor management, operational task orchestration, and warehouse workflow optimization.
    
- **Logistics Management Service** owns shipment planning, transportation coordination, carrier selection, shipment tracking, and delivery execution after warehouse dispatch.
    
- **Transportation Management Service** owns fleet management, route planning, vehicle assignments, driver scheduling, and transportation performance.
    
- **Inventory Management Service** owns enterprise inventory governance, inventory valuation, inventory lifecycle management, and inventory synchronization across organizational locations.
    
- **Notification Service** owns operational alerts, shipment notifications, delivery updates, and workflow communications.
    

### FHIR Resources

Warehouse Picking & Dispatch Management is primarily an ERP, Warehouse Management, and Logistics capability. Where outbound inventory supports healthcare operations, the following HL7 FHIR resources enable interoperability:

- **SupplyDelivery** – Represents the dispatch and delivery of pharmaceuticals, medical devices, laboratory supplies, blood products, consumables, equipment, and other healthcare inventory from warehouse facilities to requesting locations.
    
- **SupplyRequest** – Represents the originating inventory request, replenishment request, departmental order, or clinical demand fulfilled through warehouse picking and dispatch.
    
- **InventoryItem** – Represents inventory master information, handling requirements, product classifications, and traceability information used during picking and dispatch.
    
- **Location** – Represents warehouses, pharmacies, laboratories, operating theatres, clinics, departments, storage rooms, staging areas, and delivery destinations participating in fulfillment.
    
- **Task** – Represents pick assignments, verification activities, packaging tasks, dispatch operations, delivery confirmation, and exception resolution tasks.
    
- **Organization** – Represents healthcare organizations, warehouses, hospitals, departments, logistics teams, transportation providers, and operational units participating in fulfillment.
    
- **DocumentReference** – Stores pick lists, packing lists, dispatch manifests, delivery notes, shipment documentation, chain-of-custody records, and operational reports.
    
- **Communication** – Supports pick assignments, dispatch notifications, shipment tracking updates, delivery confirmations, delay alerts, and operational communications.
    
- **Provenance** – Provides a complete audit trail for picking, verification, packaging, dispatch, transportation handoffs, delivery confirmation, and inventory updates.
    
- **Identifier** – Represents pick list numbers, dispatch order numbers, shipment identifiers, delivery references, batch numbers, lot numbers, serial numbers, and enterprise fulfillment tracking identifiers supporting complete end-to-end traceability.