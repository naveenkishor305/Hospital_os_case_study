# 1. Workflow Overview

## Purpose

The **Fee Schedule Management** workflow governs the creation, maintenance, versioning, approval, publication, and retirement of healthcare service pricing across the organization. It manages standard charges, payer-specific negotiated rates, government reimbursement schedules, corporate tariffs, self-pay pricing, package pricing, and department-specific fee structures.

The workflow ensures that all healthcare services are billed using accurate, approved, and effective pricing while supporting contract compliance, revenue optimization, regulatory requirements, and pricing transparency.

The workflow begins when a new fee schedule is created, an existing schedule is modified, reimbursement rates change, or pricing revisions are required.

---

# 2. Business Objectives

- Maintain centralized pricing governance.
    
- Ensure pricing accuracy across the enterprise.
    
- Support multiple pricing methodologies.
    
- Enable payer-specific reimbursement.
    
- Improve billing consistency.
    
- Reduce pricing errors.
    
- Support regulatory compliance.
    
- Simplify pricing updates.
    
- Maintain historical pricing versions.
    
- Ensure complete auditability.
    

---

# 3. Workflow Trigger

The workflow begins after:

- New healthcare service introduced.
    
- Government tariff updated.
    
- Insurance reimbursement revised.
    
- Corporate pricing negotiated.
    
- Hospital pricing committee approves revisions.
    
- Annual pricing review.
    
- Regulatory pricing changes.
    
- Package pricing modifications.
    
- Department requests tariff update.
    
- New payer contract becomes effective.
    

Common fee schedule categories include:

- Standard Hospital Tariff
    
- Self-Pay Pricing
    
- Insurance Fee Schedule
    
- Government Health Scheme Tariff
    
- Corporate Pricing
    
- TPA Pricing
    
- International Patient Pricing
    
- Package Pricing
    
- Promotional Pricing
    
- Specialty-Specific Pricing
    

---

# 4. Actors

## Primary Actors

- Pricing Analyst
    
- Revenue Cycle Manager
    
- Finance Manager
    

## Supporting Actors

- Billing Manager
    
- Department Administrator
    
- Contract Manager
    
- Compliance Officer
    
- Cost Accountant
    
- Executive Leadership
    

## External Actors

- Insurance Company
    
- Third Party Administrator (TPA)
    
- Government Health Authority
    
- Corporate Client
    

---

## Supporting Systems

- Fee Schedule Management Service
    
- Pricing Engine
    
- Billing Service
    
- Payer Contract Management Service
    
- Revenue Cycle Management Service
    
- Service Catalog Management Service
    
- Analytics & Reporting Service
    
- Workflow Management Service
    
- Document Management Service
    
- Audit Service
    

---

# 5. Preconditions

- Service catalog exists.
    
- Pricing governance policies are defined.
    
- Cost information is available.
    
- Approval workflows are configured.
    
- Effective dates are defined.
    

---

# 6. Inputs

## Service Information

- Service Code
    
- Procedure Code
    
- Service Name
    
- Department
    
- Specialty
    
- Package Association
    

---

## Pricing Information

- Base Price
    
- Negotiated Rate
    
- Discount Rules
    
- Tax Information
    
- Currency
    
- Unit Price
    
- Quantity Rules
    

---

## Contract Information

- Payer Contract
    
- Fee Schedule Type
    
- Applicable Payer
    
- Contract Effective Date
    

---

## Schedule Information

- Schedule Identifier
    
- Version Number
    
- Effective Date
    
- Expiration Date
    
- Approval Status
    

---

## Governance Information

- Approval Authority
    
- Pricing Committee Decision
    
- Regulatory References
    
- Cost Analysis
    

---

# 7. High-Level Workflow

```text
Pricing requirement identified
        ↓
Create or update fee schedule
        ↓
Define pricing rules
        ↓
Validate schedule
        ↓
Approval workflow
        ↓
Publish fee schedule
        ↓
Distribute to dependent systems
        ↓
Monitor utilization
        ↓
Revise or retire schedule
```

---

# 8. Detailed Process Steps

## Step 1

The Fee Schedule Management Service receives a request to create or modify a pricing schedule.

---

## Step 2

Pricing data is collected.

Sources include:

- Cost accounting
    
- Market analysis
    
- Government tariffs
    
- Payer contracts
    
- Corporate agreements
    
- Historical utilization
    

---

## Step 3

Pricing rules are configured.

Examples include:

- Fixed pricing
    
- Percentage pricing
    
- Tiered pricing
    
- Time-based pricing
    
- Quantity pricing
    
- Package pricing
    
- Department-specific pricing
    

---

## Step 4

Validation is performed.

Validation includes:

- Duplicate service detection
    
- Effective date validation
    
- Pricing consistency
    
- Contract alignment
    
- Regulatory compliance
    

---

## Step 5

Approval workflow is initiated.

Approvals may include:

- Pricing Committee
    
- Finance Manager
    
- Revenue Cycle Director
    
- Executive Leadership
    

---

## Step 6

Approved fee schedules are published.

Publication includes:

- Pricing Engine
    
- Billing Service
    
- Patient Estimate Service
    
- Revenue Cycle
    
- Patient Portal
    
- Online Price Transparency Portal (where applicable)
    

---

## Step 7

Dependent systems automatically synchronize with the new pricing schedule.

---

## Step 8

Fee schedule performance is monitored.

Monitoring includes:

- Utilization
    
- Revenue impact
    
- Pricing exceptions
    
- Billing accuracy
    
- Contract compliance
    

---

## Step 9

Fee schedules are amended, versioned, or retired when superseded.

Workflow completed.

---

# 9. Decision Points

- Is a new fee schedule required?
    
- Is pricing approved?
    
- Is regulatory approval required?
    
- Does the schedule conflict with existing pricing?
    
- Is payer-specific pricing applicable?
    
- Has the effective date been reached?
    
- Should the previous version be retired?
    
- Can the fee schedule be published?
    

---

# 10. Business Rules

- Every fee schedule shall have a unique identifier.
    
- Active fee schedules shall have defined effective dates.
    
- Historical pricing shall remain immutable.
    
- Only approved schedules may be published.
    
- Pricing changes shall not alter historical billing records.
    
- Payer-specific pricing shall override standard pricing where applicable.
    
- Expired schedules shall not be used for new billing.
    
- All pricing changes shall be fully auditable.
    

---

# 11. Exception Scenarios

- Duplicate pricing schedule.
    
- Invalid effective dates.
    
- Missing approval.
    
- Service code not found.
    
- Conflicting payer pricing.
    
- Government tariff unavailable.
    
- Synchronization failure.
    
- Pricing publication failure.
    
- Invalid package pricing.
    
- System integration failure.
    

---

# 12. Outputs

- Fee Schedule
    
- Pricing Rules
    
- Published Pricing Configuration
    
- Version History
    
- Pricing Audit Record
    
- Distribution Status
    
- Pricing Performance Report
    

---

# 13. Systems Involved

- Fee Schedule Management Service
    
- Pricing Engine
    
- Billing Service
    
- Payer Contract Management Service
    
- Revenue Cycle Management Service
    
- Service Catalog Management Service
    
- Analytics & Reporting Service
    
- Workflow Management Service
    
- Document Management Service
    
- Audit Service
    

---

# 14. Documents Generated

- Fee Schedule
    
- Pricing Matrix
    
- Pricing Approval Report
    
- Pricing Committee Minutes
    
- Version Comparison Report
    
- Pricing Distribution Report
    
- Fee Schedule Audit Log
    

---

# 15. Notifications

### Internal

- Fee Schedule Created
    
- Pricing Review Required
    
- Approval Required
    
- Fee Schedule Published
    
- Pricing Updated
    
- Fee Schedule Expiring
    
- New Version Available
    

### External

- Updated Pricing Notification (where applicable)
    
- Contract Pricing Update
    
- Government Tariff Update
    
- Corporate Pricing Notification
    

---

# 16. KPIs

- Fee Schedule Accuracy Rate
    
- Pricing Update Turnaround Time
    
- Billing Error Rate Due to Pricing
    
- Pricing Approval Time
    
- Pricing Synchronization Success Rate
    
- Revenue Impact of Pricing Changes
    
- Schedule Utilization Rate
    
- Pricing Exception Rate
    
- Version Adoption Rate
    
- Contract Pricing Compliance Rate
    

---

# 17. Pain Points (Current State)

- Fee schedules are often maintained across multiple spreadsheets, making version control difficult.
    
- Pricing updates may not propagate consistently across billing, estimation, and claims systems.
    
- Multiple payer-specific fee schedules create operational complexity.
    
- Manual tariff updates increase the risk of billing inaccuracies.
    
- Government reimbursement changes require rapid updates across multiple departments.
    
- Historical pricing records are difficult to retrieve during audits.
    
- Pricing exceptions and overrides are not consistently governed.
    
- Package pricing and bundled services require complex manual maintenance.
    
- Lack of centralized governance leads to inconsistent pricing practices across facilities.
    
- Pricing performance is often evaluated retrospectively rather than proactively.
    

---

# 18. UX Opportunities

- Enterprise fee schedule dashboard displaying active schedules, upcoming expirations, version history, utilization, and pricing performance.
    
- Interactive pricing editor supporting bulk updates, spreadsheet-style editing, rule validation, and real-time impact analysis.
    
- Visual comparison tool highlighting differences between fee schedule versions, payer-specific rates, and regulatory tariff changes.
    
- Pricing simulator allowing analysts to evaluate the financial impact of proposed tariff changes before publication.
    
- Configurable approval workflow with electronic signatures, delegated approvals, and policy-based routing.
    
- Integrated service catalog explorer linking procedures, departments, packages, and applicable fee schedules.
    
- Executive dashboards monitoring pricing consistency, reimbursement performance, contract utilization, and revenue impact.
    
- Bulk import/export capabilities with automated validation for large-scale tariff updates.
    
- Enterprise search enabling rapid retrieval of pricing rules by service, department, payer, package, or contract.
    
- Mobile notifications for approvals, schedule expirations, pricing conflicts, and publication status.
    

---

# 19. Future Automation Opportunities

- AI-assisted pricing recommendations based on service costs, market benchmarks, payer reimbursements, and historical utilization.
    
- Machine learning models predicting revenue impact before fee schedule publication.
    
- Automated synchronization of approved fee schedules across billing, estimation, claims, and patient-facing systems.
    
- Intelligent conflict detection identifying overlapping payer pricing, contract inconsistencies, or duplicate tariff rules.
    
- Natural Language Processing (NLP) to extract updated reimbursement rates from government notifications and payer circulars.
    
- Predictive analytics recommending optimal pricing adjustments based on utilization, profitability, and reimbursement trends.
    
- Automated regression testing ensuring pricing updates do not introduce billing inconsistencies.
    
- AI-powered monitoring identifying abnormal pricing overrides or unauthorized tariff modifications.
    
- Continuous compliance monitoring against regulatory pricing requirements and contractual obligations.
    
- Enterprise pricing intelligence dashboards supporting strategic pricing optimization across hospitals, specialties, and payer networks.
    

---

# 20. Enterprise Design Note

**Fee Schedule Management** is an **enterprise Revenue Cycle Management pricing governance capability** responsible for defining, versioning, approving, publishing, and maintaining healthcare service pricing. It owns tariff schedules, payer-specific pricing, reimbursement rates, package pricing, and pricing lifecycle governance. It **does not** calculate patient bills, negotiate payer contracts, submit claims, or process payments.

Ownership is intentionally separated across enterprise services:

- **Service Catalog Management Service** owns the master catalog of healthcare services, procedures, investigations, and billable items.
    
- **Payer Contract Management Service** owns negotiated reimbursement methodologies, contractual pricing agreements, and payer-specific commercial terms.
    
- **Fee Schedule Management Service** owns tariff schedules, pricing rules, version control, approvals, publication, and pricing governance.
    
- **Pricing Engine** applies the appropriate fee schedule during patient estimation, charge capture, billing, and reimbursement calculations.
    
- **Billing Service** generates invoices using the active pricing determined by the Pricing Engine.
    
- **Claim Validation Service** validates billed charges against applicable fee schedules and payer pricing rules.
    
- **Revenue Cycle Management Service** coordinates pricing governance with billing, claims, reimbursement, collections, and financial reporting.
    

### FHIR Resources

- **ChargeItemDefinition** – Defines pricing rules, calculation methodologies, applicability conditions, and tariff logic for billable healthcare services.
    
- **ChargeItem** – Represents billable services that consume fee schedule pricing during charge capture and billing.
    
- **Invoice** – Generated using the applicable published fee schedule.
    
- **Contract** – References payer-specific negotiated pricing and reimbursement agreements.
    
- **InsurancePlan** – Associates payer plans with applicable pricing structures where relevant.
    
- **Organization** – Healthcare facilities, business units, and payer organizations associated with fee schedules.
    
- **DocumentReference** – Pricing committee approvals, tariff documents, regulatory notifications, fee schedule publications, and supporting documentation.
    
- **Task** – Fee schedule creation, review, approval, publication, amendment, and retirement activities.
    
- **Provenance** – Complete audit trail for pricing changes, approvals, publications, version management, synchronization, and retirement.