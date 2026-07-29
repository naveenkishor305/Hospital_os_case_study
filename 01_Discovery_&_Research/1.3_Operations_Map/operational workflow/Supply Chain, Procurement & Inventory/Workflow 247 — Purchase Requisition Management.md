
# 1. Workflow Overview

## Purpose

The **Purchase Requisition Management** workflow governs the initiation, submission, validation, approval, and conversion of internal purchasing requests into procurement activities. It serves as the formal mechanism through which departments request goods, services, equipment, software, or other resources required for operational, clinical, administrative, research, or capital purposes.

The workflow ensures that procurement requests are justified, budgeted, compliant with organizational policies, appropriately approved, and aligned with inventory availability before any purchasing commitment is made.

Purchase Requisitions (PRs) are internal authorization documents and **do not constitute commitments to suppliers**. Approved requisitions become inputs for subsequent procurement processes such as Purchase Order creation, Contract-based purchasing, or Strategic Sourcing.

Unlike **Procurement Contract Management**, which governs contractual relationships with suppliers, Purchase Requisition Management governs internal procurement demand from request initiation until procurement authorization.

The workflow begins when a department identifies a requirement that cannot be fulfilled through existing inventory or standing procurement arrangements.

---

# 2. Business Objectives

- Standardize internal purchasing requests.
    
- Ensure procurement justification.
    
- Enforce budget controls.
    
- Improve procurement planning.
    
- Reduce unauthorized purchasing.
    
- Improve approval governance.
    
- Increase procurement transparency.
    
- Optimize inventory utilization.
    
- Support demand forecasting.
    
- Maintain complete auditability.
    

---

# 3. Workflow Trigger

The workflow begins after:

- Department identifies purchasing need.
    
- Inventory stock falls below reorder threshold.
    
- New clinical service launched.
    
- Capital equipment requested.
    
- Department budget allocated.
    
- Project procurement initiated.
    
- Emergency operational requirement.
    
- Scheduled replenishment required.
    
- Preventive maintenance requires spare parts.
    
- Executive procurement initiative.
    

Common requisition categories include:

- Medical Consumables
    
- Pharmaceuticals
    
- Laboratory Supplies
    
- Medical Equipment
    
- Biomedical Spare Parts
    
- Information Technology
    
- Office Supplies
    
- Furniture
    
- Facility Maintenance
    
- Professional Services
    
- Outsourced Services
    
- Capital Equipment
    

---

# 4. Actors

## Primary Actors

- Requesting Employee
    
- Department Manager
    
- Procurement Officer
    

## Supporting Actors

- Budget Controller
    
- Finance Manager
    
- Inventory Manager
    
- Warehouse Manager
    
- Clinical Department Head
    
- Procurement Manager
    
- Contract Manager
    
- Executive Approver
    

## External Actors

- None (Internal Workflow)
    

---

## Supporting Systems

- Purchase Requisition Management Service
    
- Procurement Management Service
    
- Inventory Management Service
    
- Warehouse Management Service
    
- Budget Management Service
    
- Financial Management Service
    
- Supplier Master Data Service
    
- Contract Management Service
    
- Notification Service
    
- Audit Service
    

---

# 5. Preconditions

- User has procurement permissions.
    
- Department budget exists.
    
- Cost centers are configured.
    
- Procurement categories are defined.
    
- Approval hierarchy is configured.
    
- Supplier contracts (if applicable) are active.
    

---

# 6. Inputs

## Request Information

- Requesting Department
    
- Requestor
    
- Cost Center
    
- Project
    
- Business Justification
    
- Required Date
    

---

## Item Information

- Item Description
    
- Item Code
    
- Quantity
    
- Unit of Measure
    
- Estimated Cost
    
- Preferred Supplier (Optional)
    
- Procurement Category
    

---

## Budget Information

- Budget Allocation
    
- Available Budget
    
- Funding Source
    
- Capital or Operational Expense
    

---

## Inventory Information

- Current Stock Level
    
- Reserved Quantity
    
- Reorder Point
    
- Existing Purchase Orders
    
- Warehouse Availability
    

---

## Procurement Information

- Existing Contracts
    
- Approved Vendors
    
- Framework Agreements
    
- Procurement Policies
    

---

# 7. High-Level Workflow

```text
Identify purchasing need
          ↓
Create purchase requisition
          ↓
Validate request
          ↓
Check inventory availability
          ↓
Verify budget
          ↓
Approval workflow
          ↓
Approve or reject requisition
          ↓
Convert to procurement request
          ↓
Proceed to Purchase Order Management
```

---

# 8. Detailed Process Steps

## Step 1

A department identifies a procurement requirement.

Examples include:

- Medical supplies
    
- Equipment replacement
    
- Laboratory reagents
    
- Software licenses
    
- Professional services
    
- Maintenance materials
    

---

## Step 2

The requestor creates a Purchase Requisition.

The requisition includes:

- Items requested
    
- Quantities
    
- Required delivery date
    
- Business justification
    
- Cost center
    
- Budget information
    
- Priority
    

---

## Step 3

System validation is performed.

Validation includes:

- Mandatory fields
    
- Duplicate requisitions
    
- Procurement category
    
- User authorization
    
- Item master validation
    
- Preferred supplier validation
    

---

## Step 4

Inventory availability is checked.

The Inventory Management Service determines whether:

- Stock is available.
    
- Internal transfer is possible.
    
- Existing purchase orders satisfy demand.
    
- Procurement is required.
    

If inventory can fulfill the request, procurement may not be required.

---

## Step 5

Budget validation is performed.

Validation includes:

- Budget availability
    
- Cost center authorization
    
- Project funding
    
- Capital approval
    
- Budget policy compliance
    

Insufficient budget may trigger additional approvals.

---

## Step 6

Approval workflow begins.

Approval routing depends on:

- Department
    
- Procurement category
    
- Estimated value
    
- Capital vs operational expenditure
    
- Organizational delegation of authority
    

Multiple approval levels may be required.

---

## Step 7

Approvers review the requisition.

Possible decisions:

- Approve
    
- Reject
    
- Return for Revision
    
- Request Clarification
    
- Escalate
    

Electronic approvals are recorded.

---

## Step 8

Approved requisitions are converted into procurement requests.

Depending on procurement policy, they may proceed to:

- Purchase Order creation
    
- Contract-based purchasing
    
- Strategic sourcing
    
- Emergency procurement
    
- Blanket purchase order
    

Rejected requisitions are archived with reasons.

---

## Step 9

The requisition lifecycle is closed.

Status examples:

- Approved
    
- Rejected
    
- Cancelled
    
- Converted
    
- Expired
    

Workflow completed.

---

# 9. Decision Points

- Is the requisition complete?
    
- Is inventory available?
    
- Is procurement required?
    
- Is sufficient budget available?
    
- Is executive approval required?
    
- Can procurement proceed?
    
- Should requisition be revised?
    
- Should requisition be rejected?
    

---

# 10. Business Rules

- Every procurement activity shall begin with an approved Purchase Requisition unless exempted by organizational policy.
    
- Inventory availability shall be checked before external procurement.
    
- Budget validation shall occur before approval.
    
- Approval routing shall follow the organizational delegation matrix.
    
- Emergency requisitions shall follow expedited approval policies.
    
- Converted requisitions shall not be modified without authorized change control.
    
- Historical requisitions shall remain immutable after closure.
    
- Every requisition activity shall be fully auditable.
    

---

# 11. Exception Scenarios

- Budget unavailable.
    
- Inventory data unavailable.
    
- Duplicate requisition detected.
    
- Unauthorized requester.
    
- Invalid procurement category.
    
- Approval timeout.
    
- Requisition cancelled.
    
- Procurement policy violation.
    
- Emergency procurement override.
    
- System integration failure.
    

---

# 12. Outputs

- Purchase Requisition
    
- Approval Record
    
- Budget Validation Result
    
- Inventory Availability Assessment
    
- Procurement Request
    
- Requisition Status
    
- Audit Record
    

---

# 13. Systems Involved

- Purchase Requisition Management Service
    
- Procurement Management Service
    
- Inventory Management Service
    
- Warehouse Management Service
    
- Budget Management Service
    
- Financial Management Service
    
- Contract Management Service
    
- Notification Service
    
- Audit Service
    

---

# 14. Documents Generated

- Purchase Requisition
    
- Budget Approval Record
    
- Inventory Verification Report
    
- Procurement Authorization
    
- Approval History
    
- Requisition Audit Log
    

---

# 15. Notifications

### Internal

- Purchase Requisition Created
    
- Approval Required
    
- Budget Validation Failed
    
- Inventory Available
    
- Requisition Approved
    
- Requisition Rejected
    
- Clarification Requested
    
- Requisition Converted to Purchase Order
    

### External

None

---

# 16. KPIs

### Requisition Performance

- Purchase Requisition Cycle Time
    
- Requisition Approval Time
    
- Requisition Conversion Rate
    
- Average Processing Time
    

### Financial

- Budget Compliance Rate
    
- Budget Exception Rate
    
- Procurement Spend Accuracy
    
- Capital Approval Compliance
    

### Operational

- Inventory Fulfillment Rate
    
- Requisition Rejection Rate
    
- Duplicate Requisition Rate
    
- Emergency Requisition Percentage
    

### Governance

- Approval SLA Compliance
    
- Policy Compliance Rate
    
- Audit Compliance
    
- Exception Handling Time
    

---

# 17. Pain Points (Current State)

- Departments often create duplicate requisitions because they lack visibility into existing requests or pending purchase orders.
    
- Requestors frequently submit incomplete or inaccurate requisitions, resulting in repeated clarification cycles.
    
- Inventory is not consistently checked before creating purchase requests, leading to unnecessary external procurement.
    
- Budget validation is often performed late in the process, causing approved requests to be delayed or rejected.
    
- Approval workflows are manual and dependent on email chains, increasing processing time.
    
- High-value requisitions require multiple approvals, making status tracking difficult for requestors.
    
- Procurement teams spend significant time correcting requisition data instead of focusing on sourcing activities.
    
- Emergency requisitions bypass standard controls, creating governance and audit challenges.
    
- Limited visibility into departmental demand reduces the organization's ability to consolidate purchases and negotiate better pricing.
    
- Historical requisition data is underutilized for forecasting future procurement demand.
    

---

# 18. UX Opportunities

- Enterprise Purchase Requisition Portal providing guided requisition creation with intelligent validation and policy guidance.
    
- Real-time inventory availability panel showing warehouse stock, reserved inventory, incoming purchase orders, and internal transfer options before procurement is initiated.
    
- Budget visibility dashboard displaying remaining departmental budget, project allocations, and estimated financial impact while creating the requisition.
    
- Intelligent approval tracker allowing requestors to monitor approval progress, pending approvers, expected completion dates, and bottlenecks.
    
- Configurable requisition templates for recurring purchases such as laboratory reagents, pharmaceuticals, maintenance supplies, and office consumables.
    
- Mobile requisition creation and approval workflows supporting field personnel and department heads.
    
- AI-assisted item search recommending standardized catalog items instead of free-text entries to improve procurement consistency.
    
- Executive dashboards highlighting procurement demand trends, departmental spending, approval bottlenecks, and emergency procurement activity.
    
- Self-service request revision workspace enabling users to respond to clarification requests without restarting the approval process.
    
- Procurement demand analytics identifying opportunities for purchase consolidation and strategic sourcing.
    

---

# 19. Future Automation Opportunities

- AI-powered requisition assistant recommending catalog items, quantities, preferred suppliers, contracts, and delivery schedules based on historical purchasing behavior.
    
- Machine learning models predicting future departmental demand using seasonality, clinical activity, inventory consumption, and historical requisitions.
    
- Intelligent duplicate detection identifying similar pending requisitions across departments for consolidation before approval.
    
- Automated budget impact analysis providing real-time forecasting of departmental spending before requisition approval.
    
- Generative AI producing procurement justifications and executive summaries for complex or high-value requisitions.
    
- Predictive approval routing dynamically optimizing approval workflows based on workload, organizational hierarchy, and procurement urgency.
    
- Automated policy validation identifying compliance issues before submission.
    
- AI-driven inventory optimization recommending internal stock transfers instead of external procurement whenever feasible.
    
- Intelligent procurement orchestration automatically routing approved requisitions to existing contracts, blanket purchase orders, or strategic sourcing events.
    
- Enterprise Demand Intelligence Platform integrating requisitions, inventory, procurement, budgeting, forecasting, supplier contracts, and purchasing analytics into a unified demand planning ecosystem.
    

---

# 20. Enterprise Design Note

**Purchase Requisition Management** is an **enterprise Demand Management capability** responsible for capturing, validating, approving, and governing internal purchasing requests before procurement execution. It owns requisition creation, business justification, budget validation, inventory verification, approval workflows, procurement authorization, and demand visibility. It **does not** negotiate with suppliers, issue purchase orders, manage supplier contracts, receive goods, or process supplier invoices.

Ownership is intentionally separated across enterprise services:

- **Purchase Requisition Management Service** owns internal purchase requests, approval workflows, demand validation, budget checks, inventory verification, and requisition lifecycle management.
    
- **Inventory Management Service** owns stock availability, inventory reservations, reorder points, warehouse availability, and internal stock movements used during requisition validation.
    
- **Budget Management Service** owns departmental budgets, project funding, financial controls, expenditure limits, and budget availability validation.
    
- **Procurement Management Service** owns purchase order creation, supplier engagement, procurement execution, and purchasing operations after requisition approval.
    
- **Procurement Contract Management Service** owns contract-based purchasing, commercial agreements, pricing schedules, and contractual governance.
    
- **Supplier Master Data Service** owns approved supplier records, supplier catalogs, and supplier master information referenced during procurement.
    
- **Financial Management Service** owns accounting integration, commitment accounting, encumbrances, and financial reporting associated with approved requisitions.
    
- **Warehouse Management Service** owns warehouse inventory operations, stock allocation, picking, transfers, and fulfillment activities supporting requisition decisions.
    

### FHIR Resources

Purchase Requisition Management is primarily an ERP and Supply Chain capability. Although HL7 FHIR does not define a native Purchase Requisition resource, several resources support interoperability where procurement activities intersect with healthcare operations:

- **SupplyRequest** – Represents requests for medical supplies, pharmaceuticals, equipment, consumables, or other materials required to support patient care and organizational operations.
    
- **Organization** – Represents requesting departments, healthcare facilities, cost centers, and organizational units initiating procurement requests.
    
- **Task** – Approval activities, budget reviews, inventory verification, requisition validation, and procurement authorization tasks.
    
- **DocumentReference** – Stores purchase requisitions, approval records, budget justifications, inventory verification reports, supporting documentation, and procurement evidence.
    
- **Communication** – Approval requests, clarification requests, rejection notifications, requisition updates, and internal procurement communications.
    
- **Provenance** – Complete audit trail for requisition creation, edits, approvals, budget validations, inventory checks, status changes, and procurement authorization decisions.
    
- **Identifier** – Purchase requisition numbers, approval references, cost center identifiers, project identifiers, and internal procurement tracking numbers supporting enterprise traceability.