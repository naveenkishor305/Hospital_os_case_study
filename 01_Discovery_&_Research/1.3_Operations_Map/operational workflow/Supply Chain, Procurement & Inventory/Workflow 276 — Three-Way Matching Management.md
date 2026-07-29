
# 1. Workflow Overview

## Purpose

The **Three-Way Matching Management** workflow governs the validation and reconciliation of procurement transactions by comparing the **Purchase Order (PO)**, **Goods Receipt Note (GRN)**, and **Supplier Invoice** before authorizing supplier payment. It ensures that healthcare organizations only pay for goods and services that were properly ordered, successfully received, and accurately invoiced.

This workflow serves as a critical financial control mechanism within the healthcare supply chain by preventing duplicate payments, fraudulent invoices, pricing discrepancies, quantity mismatches, and unauthorized procurement activities. It integrates Procurement, Warehouse, Inventory, Accounts Payable, Supplier Management, Financial Management, and Audit services to maintain financial integrity and regulatory compliance.

The workflow supports automated matching, configurable tolerance rules, exception handling, partial deliveries, multiple shipments against a single purchase order, contract pricing validation, and supplier dispute resolution.

Unlike **Reverse Logistics Management**, which governs the return and recovery of inventory, Three-Way Matching Management governs the **financial validation of procurement transactions prior to payment**.

The workflow begins whenever a supplier invoice is received for goods or services delivered under an approved purchase order.

---

# 2. Business Objectives

- Prevent unauthorized supplier payments.
    
- Ensure accurate invoice validation.
    
- Improve financial controls.
    
- Reduce payment errors.
    
- Detect procurement discrepancies.
    
- Accelerate invoice processing.
    
- Support supplier payment accuracy.
    
- Maintain procurement compliance.
    
- Improve financial transparency.
    
- Maintain complete auditability.
    

---

# 3. Workflow Trigger

The workflow begins after:

- Supplier invoice received.
    
- Goods receipt completed.
    
- Purchase order approved.
    
- Partial delivery completed.
    
- Contract pricing updated.
    
- Invoice correction received.
    
- Procurement exception identified.
    
- Finance review initiated.
    
- Supplier dispute submitted.
    
- Executive financial review requested.
    

Common matching scenarios include:

- Standard Purchase Orders
    
- Blanket Purchase Orders
    
- Partial Deliveries
    
- Multiple Shipments
    
- Multiple Invoices
    
- Contract Purchases
    
- Capital Equipment Purchases
    
- Medical Consumables
    
- Pharmaceuticals
    
- Laboratory Supplies
    
- Service Procurement
    
- Emergency Procurement
    

---

# 4. Actors

## Primary Actors

- Accounts Payable Officer
    
- Procurement Officer
    
- Financial Controller
    

## Supporting Actors

- Warehouse Manager
    
- Inventory Controller
    
- Department Manager
    
- Procurement Manager
    
- Finance Manager
    
- Compliance Officer
    
- Internal Auditor
    

## External Actors

- Supplier
    
- Vendor Finance Representative
    
- External Auditor
    

---

## Supporting Systems

- Three-Way Matching Management Service
    
- Procurement Management Service
    
- Purchase Order Management Service
    
- Goods Receipt Management Service
    
- Supplier Invoice Management Service
    
- Financial Management Service
    
- Enterprise Inventory Management Service
    
- Supplier Management Service
    
- Notification Service
    
- Audit Service
    

---

# 5. Preconditions

- Purchase Order approved.
    
- Goods Receipt completed.
    
- Supplier Invoice received.
    
- Supplier registered.
    
- Procurement contract available where applicable.
    
- Financial approval policies configured.
    

---

# 6. Inputs

## Purchase Order Information

- Purchase Order Number
    
- Supplier
    
- Ordered Items
    
- Ordered Quantity
    
- Unit Price
    
- Contract Reference
    

---

## Goods Receipt Information

- Goods Receipt Number
    
- Received Quantity
    
- Inspection Status
    
- Acceptance Status
    
- Receipt Date
    

---

## Supplier Invoice Information

- Invoice Number
    
- Invoice Date
    
- Invoice Amount
    
- Tax Information
    
- Payment Terms
    

---

## Supplier Information

- Supplier ID
    
- Contract
    
- Payment Terms
    
- Tax Registration
    
- Banking Information
    

---

## Financial Information

- Cost Center
    
- Budget Allocation
    
- Currency
    
- Exchange Rate
    
- Tax Codes
    

---

# 7. High-Level Workflow

```text
Receive supplier invoice
           ↓
Retrieve purchase order
           ↓
Retrieve goods receipt
           ↓
Perform three-way matching
           ↓
Identify discrepancies
           ↓
Approve or investigate
           ↓
Authorize payment
           ↓
Archive audit history
```

---

# 8. Detailed Process Steps

## Step 1

A supplier invoice is received.

The invoice is validated for:

- Supplier identity
    
- Invoice completeness
    
- Invoice uniqueness
    
- Tax compliance
    
- Purchase order reference
    

The invoice is registered.

---

## Step 2

The corresponding Purchase Order is retrieved.

The system validates:

- Approved purchase order
    
- Ordered items
    
- Contract pricing
    
- Approved quantities
    
- Procurement approvals
    

PO information is verified.

---

## Step 3

The Goods Receipt is retrieved.

Verification includes:

- Items received
    
- Accepted quantities
    
- Quality inspection
    
- Receipt confirmation
    
- Partial deliveries
    

Receipt records are confirmed.

---

## Step 4

Three-way matching is performed.

Matching compares:

- Ordered quantity
    
- Received quantity
    
- Invoiced quantity
    
- Unit price
    
- Taxes
    
- Discounts
    
- Freight charges
    
- Contract pricing
    

Matching rules are applied.

---

## Step 5

Matching results are evaluated.

Possible outcomes include:

- Full Match
    
- Quantity Variance
    
- Price Variance
    
- Missing Goods Receipt
    
- Missing Purchase Order
    
- Duplicate Invoice
    
- Tax Discrepancy
    
- Contract Violation
    

Exceptions are categorized.

---

## Step 6

Exception handling is initiated where required.

Resolution may involve:

- Procurement review
    
- Warehouse verification
    
- Supplier clarification
    
- Invoice correction
    
- Goods receipt correction
    
- Contract validation
    

Resolved invoices continue processing.

---

## Step 7

Payment authorization is completed.

Approved invoices are forwarded to:

- Accounts Payable
    
- Payment scheduling
    
- Financial posting
    
- Supplier payment processing
    

Financial records are updated.

---

## Step 8

Performance and compliance analytics are generated.

Analytics include:

- Matching accuracy
    
- Invoice cycle time
    
- Exception rates
    
- Supplier performance
    
- Payment efficiency
    

Insights support continuous improvement.

---

## Step 9

Complete matching history is archived.

Historical records support:

- Financial audits
    
- Procurement audits
    
- Supplier evaluations
    
- Regulatory compliance
    
- Enterprise reporting
    

Workflow completed.

---

# 9. Decision Points

- Does the Purchase Order exist?
    
- Has Goods Receipt been completed?
    
- Does the invoice match ordered quantities?
    
- Are pricing tolerances exceeded?
    
- Is supplier authorization valid?
    
- Is duplicate invoicing detected?
    
- Should payment be approved?
    
- Should an exception workflow be initiated?
    

---

# 10. Business Rules

- Every supplier invoice shall reference a valid approved Purchase Order unless organizational policy explicitly permits exceptions.
    
- Payment shall not proceed until three-way matching is successfully completed or approved exceptions are authorized.
    
- Quantity and price variances shall follow configurable organizational tolerance policies.
    
- Duplicate invoices shall be automatically identified and blocked from payment.
    
- Goods Receipt shall confirm accepted quantities before invoice approval.
    
- Contract pricing shall take precedence over invoice pricing where applicable.
    
- Exception approvals shall require authorized personnel according to financial delegation policies.
    
- Every three-way matching activity shall be fully auditable.
    

---

# 11. Exception Scenarios

- Missing Purchase Order.
    
- Missing Goods Receipt.
    
- Quantity mismatch.
    
- Price variance.
    
- Tax discrepancy.
    
- Duplicate invoice.
    
- Unauthorized supplier.
    
- Partial delivery mismatch.
    
- Currency mismatch.
    
- System synchronization failure.
    

---

# 12. Outputs

- Three-Way Match Result
    
- Invoice Approval Record
    
- Exception Report
    
- Payment Authorization
    
- Financial Posting Record
    
- Supplier Dispute Record
    
- Audit Record
    

---

# 13. Systems Involved

- Three-Way Matching Management Service
    
- Purchase Order Management Service
    
- Goods Receipt Management Service
    
- Supplier Invoice Management Service
    
- Procurement Management Service
    
- Financial Management Service
    
- Enterprise Inventory Management Service
    
- Supplier Management Service
    
- Notification Service
    
- Audit Service
    

---

# 14. Documents Generated

- Three-Way Matching Report
    
- Invoice Approval Report
    
- Exception Investigation Report
    
- Payment Authorization Report
    
- Supplier Dispute Documentation
    
- Financial Reconciliation Report
    
- Three-Way Matching Audit Log
    

---

# 15. Notifications

### Internal

- Invoice Received
    
- Matching Completed
    
- Invoice Approved
    
- Matching Exception Detected
    
- Duplicate Invoice Alert
    
- Payment Authorized
    
- Supplier Dispute Initiated
    
- Matching Workflow Closed
    

### External

- Supplier Invoice Rejection
    
- Supplier Invoice Approval
    
- Supplier Payment Scheduled
    
- Supplier Dispute Notification
    

---

# 16. KPIs

### Financial Performance

- Three-Way Match Success Rate
    
- Invoice Approval Cycle Time
    
- Payment Accuracy
    
- Duplicate Invoice Detection Rate
    

### Operational Performance

- Invoice Processing Time
    
- Exception Resolution Time
    
- Payment Processing Time
    
- Automated Match Rate
    

### Supplier Performance

- Invoice Accuracy Rate
    
- Pricing Compliance
    
- Contract Compliance
    
- Supplier Dispute Rate
    

### Financial Control

- Unauthorized Payment Prevention Rate
    
- Financial Variance Rate
    
- Procurement Compliance
    
- Budget Adherence
    

### Governance

- Audit Compliance
    
- Regulatory Compliance
    
- Financial Control Compliance
    
- Payment Policy Compliance
    

---

# 17. Pain Points (Current State)

- Invoice validation is frequently performed manually, increasing processing time and the risk of payment errors.
    
- Purchase Orders, Goods Receipts, and Supplier Invoices often reside in separate systems, requiring manual reconciliation.
    
- Partial deliveries and multiple invoices against a single purchase order create complex matching scenarios that are difficult to manage manually.
    
- Pricing discrepancies caused by outdated contracts or supplier price changes frequently delay payment approvals.
    
- Duplicate invoices are not always detected before payment, increasing financial risk.
    
- Exception handling often relies on email communications between procurement, warehouse, finance, and suppliers, slowing resolution.
    
- Finance teams have limited visibility into the status of invoice matching and outstanding discrepancies.
    
- Manual tax validation increases the likelihood of compliance issues and incorrect financial postings.
    
- Supplier payment delays negatively affect supplier relationships and procurement performance.
    
- Financial audits require extensive manual evidence gathering to demonstrate procurement and payment controls.
    

---

# 18. UX Opportunities

- **Three-Way Matching Command Center** displaying invoice status, matching progress, exceptions, approvals, payment readiness, and financial risk indicators.
    
- **Accounts Payable Workspace** presenting Purchase Orders, Goods Receipts, Supplier Invoices, variances, and supporting documents in a unified interface.
    
- **Exception Resolution Dashboard** prioritizing mismatches by financial impact, urgency, supplier, and procurement category.
    
- **Supplier Invoice Timeline** showing the complete lifecycle from purchase order issuance through receipt, matching, approval, payment, and audit.
    
- **Executive Financial Control Dashboard** summarizing invoice processing performance, payment accuracy, exception trends, supplier compliance, and working capital metrics.
    
- **Duplicate Invoice Detection Console** highlighting suspected duplicate invoices using invoice number, amount, supplier, purchase order, and payment history.
    
- **Tolerance Rule Configuration Workspace** allowing finance administrators to define matching thresholds by supplier, category, contract, or procurement type.
    
- **Supplier Collaboration Portal** enabling suppliers to respond to invoice discrepancies, upload corrected invoices, and monitor approval status.
    
- **Financial Audit Workspace** providing complete traceability across procurement, receiving, invoicing, approvals, and payment history.
    
- **Enterprise Search** supporting retrieval by purchase order number, invoice number, goods receipt number, supplier, contract, payment status, or cost center.
    

---

# 19. Future Automation Opportunities

- AI-powered invoice matching automatically resolving complex multi-line, multi-delivery, and multi-invoice procurement scenarios.
    
- Machine learning models detecting duplicate invoices, fraudulent billing patterns, unusual pricing, and abnormal supplier behavior.
    
- Intelligent tolerance management dynamically adjusting variance thresholds based on supplier history, contract type, and procurement category.
    
- OCR and Intelligent Document Processing (IDP) automatically extracting invoice information and validating it against procurement records.
    
- Generative AI producing exception summaries, supplier dispute communications, financial reconciliation reports, and audit documentation.
    
- Predictive analytics identifying suppliers likely to generate invoice discrepancies, delayed invoicing, or pricing inconsistencies.
    
- Autonomous workflow orchestration automatically approving low-risk invoices meeting organizational policies while routing exceptions for review.
    
- Digital procurement twins simulating invoice processing capacity, payment cycles, and supplier cash flow impacts.
    
- AI-assisted supplier scorecards incorporating invoice accuracy, pricing compliance, dispute frequency, and payment performance.
    
- **Enterprise Procure-to-Pay Intelligence Platform** integrating procurement, supplier management, warehouse operations, inventory management, accounts payable, financial management, contract management, AI-powered invoice processing, and predictive financial controls into a unified procure-to-pay ecosystem.
    

---

# 20. Enterprise Design Note

**Three-Way Matching Management** is an **enterprise Procure-to-Pay Financial Control capability** responsible for validating supplier invoices against approved Purchase Orders and Goods Receipts before payment authorization. It owns matching rules, tolerance validation, discrepancy detection, exception workflows, invoice approval orchestration, payment authorization readiness, and three-way matching analytics. It **does not** own purchase order creation, goods receipt execution, supplier invoice capture, inventory ownership, or payment execution.

Ownership is intentionally separated across enterprise services:

- **Three-Way Matching Management Service** owns invoice matching logic, variance analysis, tolerance rules, exception management, approval orchestration, payment authorization readiness, and matching analytics.
    
- **Purchase Order Management Service** owns purchase order lifecycle, procurement approvals, ordered quantities, contract references, and purchasing commitments.
    
- **Goods Receipt Management Service** owns receipt confirmation, accepted quantities, quality inspection outcomes, and receiving documentation.
    
- **Supplier Invoice Management Service** owns supplier invoice capture, invoice validation, invoice lifecycle management, tax validation, and invoice record management.
    
- **Procurement Management Service** owns procurement policies, supplier relationships, sourcing activities, contracts, and purchasing governance.
    
- **Financial Management Service** owns accounts payable, payment scheduling, financial postings, general ledger integration, taxation, and supplier payment execution.
    
- **Enterprise Inventory Management Service** owns inventory balances and inventory valuation supporting financial reconciliation.
    
- **Supplier Management Service** owns supplier master data, supplier qualifications, payment terms, contractual relationships, banking information, and supplier performance.
    
- **Notification Service** owns invoice status notifications, exception alerts, supplier communications, payment notifications, and operational messaging.
    
- **Audit Service** owns immutable audit trails, financial compliance evidence, procurement audit records, invoice history, and governance reporting.
    

### FHIR Resources

Three-Way Matching Management is primarily an ERP Financial and Procurement capability. While financial matching itself is not directly modeled by HL7 FHIR, interoperability with healthcare supply chain systems is supported through the following resources:

- **SupplyRequest** – Represents procurement requests and approved supply requests that ultimately generate purchase orders.
    
- **SupplyDelivery** – Represents goods receipt events confirming delivery of ordered inventory for matching purposes.
    
- **InventoryItem** – Represents inventory items referenced in purchase orders, goods receipts, and supplier invoices.
    
- **Task** – Represents invoice review, variance investigation, approval workflows, exception resolution, and payment authorization tasks.
    
- **Organization** – Represents healthcare organizations, suppliers, procurement departments, finance departments, and external vendors participating in procure-to-pay processes.
    
- **DocumentReference** – Stores purchase orders, goods receipt documents, supplier invoices, contracts, matching reports, approval records, and audit evidence.
    
- **Communication** – Supports supplier communications, discrepancy notifications, approval requests, payment status updates, and exception handling messages.
    
- **Provenance** – Provides a complete audit trail for purchase order approvals, goods receipt confirmations, invoice matching, variance resolution, payment authorization, and governance activities.
    
- **Identifier** – Represents purchase order numbers, goods receipt numbers, invoice numbers, supplier identifiers, contract identifiers, payment authorization references, financial transaction identifiers, and enterprise procure-to-pay tracking identifiers supporting complete end-to-end traceability.