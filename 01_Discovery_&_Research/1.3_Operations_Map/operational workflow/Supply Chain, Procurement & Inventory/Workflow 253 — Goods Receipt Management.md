
# 1. Workflow Overview

## Purpose

The **Goods Receipt Management** workflow governs the receiving, verification, documentation, acceptance, and recording of goods delivered by suppliers against approved Purchase Orders, Blanket Purchase Orders, Procurement Contracts, or Emergency Procurement requests. It ensures that all incoming materials are accurately received, validated, documented, and made available for subsequent quality inspection, warehouse put-away, inventory updates, and financial reconciliation.

The workflow establishes the formal transfer of custody from the supplier to the healthcare organization by verifying deliveries against procurement commitments. It records receipt quantities, shipment conditions, discrepancies, shortages, overages, damages, and supporting documentation while maintaining complete traceability throughout the inbound supply chain.

Goods Receipt is the operational bridge between procurement execution and inventory management, enabling downstream processes such as Quality Inspection, Warehouse Put-away, Three-Way Matching, Inventory Availability, and Supplier Invoice Processing.

Unlike **Purchase Order Management**, which manages procurement commitments, Goods Receipt Management governs the physical receipt and recording of delivered goods.

The workflow begins when goods arrive at a receiving dock, warehouse, pharmacy, laboratory, biomedical engineering unit, or designated receiving location.

---

# 2. Business Objectives

- Standardize inbound receiving processes.
    
- Verify supplier deliveries.
    
- Ensure procurement accuracy.
    
- Improve inventory visibility.
    
- Detect delivery discrepancies early.
    
- Support financial reconciliation.
    
- Strengthen supplier accountability.
    
- Enable downstream warehouse operations.
    
- Improve inbound logistics efficiency.
    
- Maintain complete auditability.
    

---

# 3. Workflow Trigger

The workflow begins after:

- Supplier shipment delivered.
    
- Partial shipment received.
    
- Scheduled delivery arrives.
    
- Emergency procurement delivery received.
    
- Blanket Purchase Order release delivered.
    
- Capital equipment delivered.
    
- Direct department delivery received.
    
- Inter-facility transfer received.
    
- Backorder shipment delivered.
    
- Replacement shipment received.
    

Common receipt categories include:

- Pharmaceuticals
    
- Medical Consumables
    
- Surgical Supplies
    
- Laboratory Reagents
    
- Medical Equipment
    
- Biomedical Spare Parts
    
- Office Supplies
    
- Facility Maintenance Materials
    
- Food & Nutrition Supplies
    
- IT Equipment
    
- Furniture
    
- Contract Deliverables
    

---

# 4. Actors

## Primary Actors

- Receiving Clerk
    
- Warehouse Receiving Officer
    
- Inventory Officer
    

## Supporting Actors

- Warehouse Manager
    
- Procurement Officer
    
- Inventory Manager
    
- Quality Inspector
    
- Biomedical Engineer
    
- Pharmacy Manager
    
- Laboratory Manager
    
- Finance Officer
    

## External Actors

- Supplier Delivery Personnel
    
- Logistics Provider
    
- Courier Service
    
- Freight Carrier
    

---

## Supporting Systems

- Goods Receipt Management Service
    
- Warehouse Management Service
    
- Inventory Management Service
    
- Purchase Order Management Service
    
- Supplier Master Data Service
    
- Quality Control Service
    
- Financial Management Service
    
- Notification Service
    
- Audit Service
    

---

# 5. Preconditions

- Valid Purchase Order, Blanket Purchase Order Release, Contract, or Emergency Procurement exists.
    
- Supplier shipment has arrived.
    
- Receiving location is operational.
    
- Receiving personnel are authorized.
    
- Procurement records are available.
    
- Receiving documentation is accessible.
    

---

# 6. Inputs

## Procurement Information

- Purchase Order Number
    
- Blanket Purchase Order Reference
    
- Contract Reference
    
- Supplier Information
    
- Delivery Schedule
    

---

## Shipment Information

- Delivery Note
    
- Packing List
    
- Shipment Number
    
- Carrier Information
    
- Tracking Number
    
- Bill of Lading (where applicable)
    

---

## Item Information

- Item Codes
    
- Description
    
- Ordered Quantity
    
- Delivered Quantity
    
- Unit of Measure
    
- Batch Number
    
- Lot Number
    
- Serial Numbers
    
- Expiry Date
    

---

## Receiving Information

- Receiving Location
    
- Receiving Date & Time
    
- Receiver Identity
    
- Storage Requirements
    
- Temperature Requirements
    

---

## Supporting Documents

- Delivery Note
    
- Shipping Documents
    
- Certificates (if applicable)
    
- Supplier Documentation
    

---

# 7. High-Level Workflow

```text
Supplier delivery arrives
          ↓
Validate shipment
          ↓
Match against Purchase Order
          ↓
Receive and count items
          ↓
Record discrepancies
          ↓
Create Goods Receipt
          ↓
Transfer for quality inspection
          ↓
Update inventory status
```

---

# 8. Detailed Process Steps

## Step 1

Supplier delivery arrives at the designated receiving location.

Receiving personnel verify:

- Supplier identity
    
- Delivery location
    
- Shipment documentation
    
- Purchase Order reference
    
- Delivery authorization
    

---

## Step 2

Shipment validation is performed.

Validation includes:

- Purchase Order existence
    
- Shipment reference
    
- Supplier verification
    
- Delivery schedule
    
- Shipment completeness
    

Unauthorized deliveries are rejected.

---

## Step 3

Goods are physically received.

Receiving activities include:

- Counting packages
    
- Counting units
    
- Visual inspection
    
- Packaging verification
    
- Label verification
    
- Barcode scanning
    
- RFID scanning (if available)
    

---

## Step 4

Goods are matched against procurement records.

Verification includes:

- Ordered quantity
    
- Delivered quantity
    
- Item codes
    
- Unit of measure
    
- Batch/Lot numbers
    
- Serial numbers
    
- Delivery tolerances
    

Discrepancies are identified immediately.

---

## Step 5

Receiving discrepancies are documented.

Examples include:

- Short delivery
    
- Over delivery
    
- Damaged items
    
- Wrong items
    
- Missing documentation
    
- Packaging damage
    
- Temperature excursion
    
- Expired products
    

Exception workflows are initiated where required.

---

## Step 6

A Goods Receipt Record is created.

The record includes:

- Goods Receipt Number
    
- Receipt date
    
- Supplier
    
- Purchase Order reference
    
- Items received
    
- Quantities accepted
    
- Quantities rejected
    
- Receiving officer
    
- Exceptions
    

The receipt status becomes **Received Pending Inspection** where quality inspection is required.

---

## Step 7

Inventory status is updated.

Goods may be placed into:

- Pending Inspection
    
- Quarantine
    
- Direct Available Stock (where inspection is not required)
    
- Controlled Storage
    
- Cold Chain Storage
    

Inventory ownership transfers to the organization.

---

## Step 8

Notifications are generated.

Relevant departments include:

- Procurement
    
- Warehouse
    
- Quality
    
- Accounts Payable
    
- Department Requestor
    

Goods Receipt information becomes available for downstream processes.

---

## Step 9

The Goods Receipt workflow is completed.

Subsequent workflows may include:

- Goods Inspection & Quality Control
    
- Warehouse Put-away
    
- Three-Way Matching
    
- Supplier Invoice Processing
    

Historical receipt records remain permanently available.

Workflow completed.

---

# 9. Decision Points

- Is the shipment authorized?
    
- Does the Purchase Order exist?
    
- Are delivered quantities correct?
    
- Are damaged goods present?
    
- Is quality inspection required?
    
- Should goods be quarantined?
    
- Should discrepancies be reported?
    
- Can inventory be updated?
    

---

# 10. Business Rules

- Every delivery shall reference an approved procurement document unless organizational policy permits otherwise.
    
- Goods shall be received only by authorized personnel.
    
- Delivered quantities shall be verified before acceptance.
    
- Receipt discrepancies shall be documented immediately.
    
- Batch, lot, serial number, and expiry information shall be captured where applicable.
    
- Goods requiring inspection shall not become available for use until released.
    
- Partial deliveries shall update remaining Purchase Order balances.
    
- Every goods receipt activity shall be fully auditable.
    

---

# 11. Exception Scenarios

- Shipment without Purchase Order.
    
- Incorrect delivery location.
    
- Damaged shipment.
    
- Missing delivery documents.
    
- Quantity mismatch.
    
- Wrong item delivered.
    
- Temperature breach during transport.
    
- Expired products delivered.
    
- Supplier shipment rejected.
    
- Receiving system unavailable.
    

---

# 12. Outputs

- Goods Receipt Record
    
- Goods Receipt Number
    
- Receiving Confirmation
    
- Discrepancy Report
    
- Inventory Status Update
    
- Supplier Delivery Record
    
- Audit Record
    

---

# 13. Systems Involved

- Goods Receipt Management Service
    
- Warehouse Management Service
    
- Inventory Management Service
    
- Purchase Order Management Service
    
- Supplier Master Data Service
    
- Quality Control Service
    
- Financial Management Service
    
- Notification Service
    
- Audit Service
    

---

# 14. Documents Generated

- Goods Receipt Note (GRN)
    
- Receiving Report
    
- Delivery Verification Report
    
- Discrepancy Report
    
- Shipment Acceptance Record
    
- Receiving Audit Log
    

---

# 15. Notifications

### Internal

- Goods Received
    
- Partial Delivery Received
    
- Delivery Discrepancy Detected
    
- Goods Pending Inspection
    
- Inventory Updated
    
- Procurement Notified
    
- Accounts Payable Notified
    

### External

- Delivery Receipt Confirmation
    
- Shipment Rejected
    
- Delivery Discrepancy Notification
    
- Replacement Request
    
- Goods Acceptance Confirmation
    

---

# 16. KPIs

### Receiving Performance

- Goods Receipt Cycle Time
    
- Average Receiving Time
    
- Receiving Accuracy
    
- On-Time Receipt Rate
    

### Supplier Performance

- Delivery Accuracy
    
- Delivery Completeness
    
- Supplier Damage Rate
    
- Supplier Delivery Compliance
    

### Inventory Performance

- Inventory Update Time
    
- Pending Inspection Volume
    
- Receiving Error Rate
    
- Receipt Processing Throughput
    

### Financial Performance

- Three-Way Match Readiness
    
- Procurement-to-Receipt Cycle Time
    
- Invoice Hold Rate Due to Receipt Issues
    
- Purchase Order Fulfillment Rate
    

### Governance

- Documentation Completeness
    
- Audit Compliance
    
- Exception Resolution Time
    
- Receiving Policy Compliance
    

---

# 17. Pain Points (Current State)

- Receiving teams often perform manual counting and paper-based documentation, increasing processing time and errors.
    
- Shipments are sometimes accepted before verification against Purchase Orders, leading to inventory discrepancies.
    
- Batch numbers, serial numbers, and expiry dates are frequently captured manually, creating traceability challenges.
    
- Partial deliveries and backorders are difficult to reconcile with original Purchase Orders.
    
- Receiving personnel have limited visibility into procurement contracts, expected deliveries, or supplier commitments.
    
- Damaged or incorrect deliveries are not consistently documented with photographic evidence or standardized discrepancy reports.
    
- Delays in recording Goods Receipts postpone inventory availability and supplier payment processing.
    
- Cold-chain products require manual temperature verification with limited automation.
    
- Communication between receiving, procurement, warehouse, quality, and finance teams is fragmented.
    
- Executive leadership lacks enterprise-wide visibility into inbound logistics performance and receiving bottlenecks.
    

---

# 18. UX Opportunities

- Enterprise Receiving Dashboard displaying expected deliveries, active receipts, pending inspections, supplier performance, and receiving workload.
    
- Mobile receiving application supporting barcode/RFID scanning, photo capture, electronic signatures, and real-time discrepancy reporting.
    
- Guided receiving workflow automatically comparing deliveries against Purchase Orders and highlighting quantity variances.
    
- Visual receiving workspace displaying packaging images, shipment status, delivery documents, and supplier history.
    
- Cold-chain monitoring interface showing live temperature data and automatic alerts for excursions.
    
- Interactive discrepancy management console supporting photographs, supplier communication, and corrective action tracking.
    
- Executive inbound logistics dashboard summarizing receiving throughput, supplier performance, shortages, damages, and inspection backlog.
    
- Real-time receiving timeline tracking shipment arrival, unloading, verification, inspection, put-away, and inventory availability.
    
- Smart receiving assistant recommending storage locations and inspection priorities based on item characteristics.
    
- Advanced search enabling retrieval by Goods Receipt Number, Purchase Order, supplier, shipment, batch, or serial number.
    

---

# 19. Future Automation Opportunities

- AI-powered receiving verification using computer vision to identify products, count packages, and detect damaged shipments automatically.
    
- Machine learning models predicting receiving delays, supplier discrepancies, and quality inspection failures.
    
- Intelligent shipment matching automatically reconciling deliveries with Purchase Orders using barcode, RFID, IoT, and supplier integrations.
    
- Generative AI producing discrepancy summaries, supplier claims, and executive receiving reports.
    
- Automated cold-chain validation using IoT temperature sensors with real-time compliance monitoring.
    
- AI-driven anomaly detection identifying unusual receiving patterns, duplicate deliveries, or potential procurement fraud.
    
- Robotics-assisted unloading and automated receiving for high-volume warehouse operations.
    
- Predictive dock scheduling optimizing unloading resources based on shipment forecasts.
    
- Digital inbound logistics twins simulating warehouse receiving capacity and congestion scenarios.
    
- Enterprise Inbound Supply Chain Intelligence Platform integrating procurement, logistics, receiving, quality inspection, warehouse operations, inventory, and financial reconciliation into a unified inbound operations ecosystem.
    

---

# 20. Enterprise Design Note

**Goods Receipt Management** is an **enterprise Inbound Supply Chain Operations capability** responsible for receiving, validating, documenting, and recording goods delivered by suppliers against approved procurement commitments. It owns shipment verification, receipt recording, discrepancy management, receipt documentation, inventory receipt status, and inbound receiving governance. It **does not** inspect product quality, determine warehouse storage locations, manage inventory replenishment policies, negotiate supplier contracts, or process supplier invoices.

Ownership is intentionally separated across enterprise services:

- **Goods Receipt Management Service** owns physical receipt of deliveries, shipment verification, Goods Receipt Notes (GRNs), discrepancy recording, receipt confirmation, and procurement receipt traceability.
    
- **Purchase Order Management Service** owns procurement commitments, supplier purchase orders, fulfillment tracking, and purchase order closure.
    
- **Quality Control Service** owns inspection, product acceptance, laboratory testing, quarantine decisions, and release of goods for operational use.
    
- **Warehouse Management Service** owns put-away, storage assignment, warehouse movements, picking, replenishment, and warehouse optimization after receipt.
    
- **Inventory Management Service** owns inventory balances, stock availability, batch and serial traceability, inventory valuation, and inventory lifecycle management.
    
- **Financial Management Service** owns accounting entries, inventory capitalization, financial postings, and integration with Accounts Payable.
    
- **Accounts Payable Service** owns supplier invoice processing, three-way matching, payment authorization, and supplier settlements.
    
- **Supplier Master Data Service** owns supplier identities, supplier capabilities, approved supplier records, and supplier reference information.
    

### FHIR Resources

Goods Receipt Management is primarily an ERP, Supply Chain, and Warehouse capability. Where inbound goods support healthcare delivery, the following HL7 FHIR resources enable interoperability:

- **SupplyDelivery** – Represents the receipt and delivery of pharmaceuticals, medical devices, laboratory materials, consumables, equipment, blood products, and other healthcare supplies into the organization.
    
- **SupplyRequest** – Provides traceability from the received goods back to the originating procurement or clinical supply request.
    
- **InventoryItem** – Represents inventory master information for received products, including product identity and characteristics used during receiving and inventory management.
    
- **Organization** – Represents suppliers, healthcare organizations, warehouses, receiving facilities, and departments participating in inbound logistics.
    
- **Task** – Represents receiving activities, discrepancy investigations, inspection requests, unloading assignments, and receipt confirmation tasks.
    
- **DocumentReference** – Stores Goods Receipt Notes (GRNs), delivery notes, packing lists, discrepancy reports, shipment documentation, certificates, and receiving evidence.
    
- **Communication** – Supports notifications related to shipment arrival, receiving discrepancies, acceptance confirmations, replacement requests, and supplier communications.
    
- **Provenance** – Provides a complete audit trail for receipt creation, quantity verification, discrepancy recording, inventory updates, receiving approvals, and downstream handoffs.
    
- **Identifier** – Represents Goods Receipt Numbers, shipment identifiers, delivery references, Purchase Order references, supplier shipment numbers, batch numbers, lot numbers, and serial numbers supporting end-to-end traceability.