# 1. Workflow Overview

## Purpose

The **Accounts Receivable (AR) Management** workflow governs the tracking, monitoring, reconciliation, collection, and resolution of all outstanding receivables owed to the healthcare organization by insurance companies, Third-Party Administrators (TPAs), government health schemes, corporate clients, and patients.

The workflow provides complete visibility into the financial lifecycle of unpaid balances from the moment a receivable is created until it is collected, adjusted, written off, transferred, or closed. It supports proactive collection activities, aging analysis, follow-up prioritization, dispute resolution, cash flow forecasting, and revenue optimization while ensuring compliance with contractual agreements and financial regulations.

The workflow begins whenever an outstanding balance is created following billing, claim adjudication, payment posting, or patient invoicing.

---

# 2. Business Objectives

- Maintain complete visibility of outstanding receivables.
    
- Accelerate collections and improve cash flow.
    
- Reduce aging receivables.
    
- Improve collection efficiency.
    
- Monitor payer and patient outstanding balances.
    
- Prioritize collection activities.
    
- Minimize bad debt and write-offs.
    
- Support financial forecasting.
    
- Improve revenue realization.
    
- Maintain complete auditability.
    

---

# 3. Workflow Trigger

The workflow begins after:

- Patient invoice is generated with an outstanding balance.
    
- Insurance claim is partially paid.
    
- Patient responsibility is calculated.
    
- Corporate billing remains unpaid.
    
- Government reimbursement is pending.
    
- Payment posting identifies an outstanding receivable.
    
- Payment reversal creates a new receivable.
    

Common receivable types include:

- Insurance Receivables
    
- Patient Receivables
    
- Corporate Receivables
    
- Government Scheme Receivables
    
- TPA Receivables
    
- Miscellaneous Healthcare Receivables
    

---

# 4. Actors

## Primary Actors

- Accounts Receivable Specialist
    
- Revenue Cycle Officer
    
- Collections Executive
    

## Supporting Actors

- Billing Officer
    
- Finance Manager
    
- Claims Executive
    
- Insurance Coordinator
    
- Accountant
    
- Patient Financial Counselor
    

## External Actors

- Insurance Company
    
- Third Party Administrator (TPA)
    
- Government Health Scheme
    
- Corporate Client
    
- Patient
    
- Collection Agency (where applicable)
    

---

## Supporting Systems

- Accounts Receivable Service
    
- Revenue Cycle Management Service
    
- Billing Service
    
- Claim Management Service
    
- Payment Posting Service
    
- General Ledger Service
    
- Customer Relationship Management (CRM) Service
    
- Notification Service
    
- Reporting & Analytics Service
    
- Audit Service
    

---

# 5. Preconditions

- Outstanding balance exists.
    
- Financial account has been created.
    
- Responsible payer has been identified.
    
- Payment terms are defined.
    
- Receivable has not been fully settled.
    

---

# 6. Inputs

## Financial Information

- Invoice Number
    
- Outstanding Balance
    
- Original Amount
    
- Due Date
    
- Payment Terms
    
- Currency
    
- Adjustment Amount
    
- Write-off Amount
    

---

## Patient Information

- Patient Identifier
    
- UHID / MRN
    
- Financial Account
    
- Contact Information
    

---

## Claim Information

- Claim Number
    
- Payer Reference
    
- Claim Status
    
- Approved Amount
    
- Remaining Balance
    

---

## Payer Information

- Insurance Company
    
- TPA
    
- Government Scheme
    
- Corporate Client
    
- Contract Details
    

---

## Collection Information

- Aging Bucket
    
- Collection Priority
    
- Follow-up Status
    
- Escalation Level
    
- Last Communication
    
- Next Follow-up Date
    

---

# 7. High-Level Workflow

```text
Outstanding balance created
        ↓
Create receivable record
        ↓
Classify receivable
        ↓
Calculate aging
        ↓
Prioritize collections
        ↓
Initiate follow-up
        ↓
Receive payment or response
        ↓
Update receivable balance
        ↓
Close, write off, or escalate
        ↓
Workflow completed
```

---

# 8. Detailed Process Steps

## Step 1

The Accounts Receivable Service creates a receivable record after identifying an unpaid balance.

---

## Step 2

The receivable is classified.

Classification includes:

- Insurance
    
- Patient
    
- Corporate
    
- Government
    
- TPA
    
- Internal Recovery
    

---

## Step 3

Aging calculations are performed.

Typical aging buckets include:

- Current
    
- 1–30 Days
    
- 31–60 Days
    
- 61–90 Days
    
- 91–120 Days
    
- Over 120 Days
    

---

## Step 4

Collection priority is determined using configurable business rules.

Factors include:

- Outstanding amount
    
- Aging
    
- Payer type
    
- Contractual SLA
    
- Historical payment behavior
    
- Financial risk
    

---

## Step 5

Collection activities are initiated.

Examples include:

- Reminder notification
    
- Collection call
    
- Email follow-up
    
- Corporate follow-up
    
- Insurance follow-up
    
- Government reimbursement inquiry
    

---

## Step 6

Responses from the payer or patient are recorded.

Possible outcomes include:

- Payment promised
    
- Payment received
    
- Additional documentation requested
    
- Dispute raised
    
- Payment declined
    
- Settlement negotiated
    

---

## Step 7

The receivable balance is updated.

Possible actions include:

- Partial payment
    
- Full payment
    
- Adjustment
    
- Credit note
    
- Write-off
    
- Transfer
    
- Refund
    

---

## Step 8

If collection deadlines are exceeded, escalation workflows are initiated.

Escalation examples include:

- Supervisor review
    
- Finance escalation
    
- Legal review
    
- External collection agency
    
- Contract management review
    

---

## Step 9

The receivable is closed after settlement, approved adjustment, write-off, or transfer.

Workflow completed.

---

# 9. Decision Points

- Is the receivable overdue?
    
- Has payment been received?
    
- Is partial payment acceptable?
    
- Is the balance disputed?
    
- Is escalation required?
    
- Is legal review required?
    
- Should a write-off be approved?
    
- Can the receivable be closed?
    

---

# 10. Business Rules

- Every outstanding balance shall create a receivable record.
    
- Aging shall be recalculated automatically.
    
- Collection priorities shall be configurable.
    
- Collection history shall never be deleted.
    
- Payment postings shall update receivable balances immediately.
    
- Write-offs shall require authorization according to financial policies.
    
- Every receivable shall have an accountable owner.
    
- Escalation shall occur when collection SLAs are exceeded.
    
- All receivable activities shall be fully auditable.
    

---

# 11. Exception Scenarios

- Duplicate receivable created.
    
- Incorrect payer assignment.
    
- Payment received without reference.
    
- Disputed invoice.
    
- Contract disagreement.
    
- Patient bankruptcy.
    
- Insurance insolvency.
    
- Government reimbursement delay.
    
- Payment reversal.
    
- System synchronization failure.
    

---

# 12. Outputs

- Accounts Receivable Record
    
- Aging Report
    
- Collection Activity Log
    
- Outstanding Balance Summary
    
- Escalation Record
    
- Write-off Request
    
- Receivable Closure Record
    

---

# 13. Systems Involved

- Accounts Receivable Service
    
- Revenue Cycle Management Service
    
- Billing Service
    
- Claim Management Service
    
- Payment Posting Service
    
- General Ledger Service
    
- CRM Service
    
- Reporting & Analytics Service
    
- Notification Service
    
- Audit Service
    

---

# 14. Documents Generated

- Accounts Receivable Ledger
    
- Aging Report
    
- Collection Report
    
- Payment Promise Record
    
- Settlement Agreement
    
- Write-off Approval
    
- Receivable Audit Log
    

---

# 15. Notifications

### Internal

- New Receivable Created
    
- Payment Overdue
    
- Collection Follow-up Due
    
- Escalation Required
    
- Partial Payment Received
    
- Receivable Closed
    
- Write-off Approval Required
    

### External

- Payment Reminder
    
- Outstanding Balance Notice
    
- Collection Follow-up
    
- Payment Confirmation
    
- Settlement Confirmation
    

---

# 16. KPIs

- Days Sales Outstanding (DSO)
    
- Average Collection Period
    
- Accounts Receivable Aging
    
- Collection Effectiveness Index (CEI)
    
- Outstanding Receivable Value
    
- Bad Debt Percentage
    
- Write-off Rate
    
- Average Time to Collection
    
- Insurance Collection Rate
    
- Patient Collection Rate
    

---

# 17. Pain Points (Current State)

- Outstanding receivables are often managed across disconnected spreadsheets and billing systems.
    
- Manual follow-up with insurers and patients delays collections.
    
- Aging reports become outdated due to delayed reconciliation.
    
- Collection priorities are frequently based on manual judgment rather than financial impact.
    
- Disputes are tracked inconsistently across departments.
    
- Limited visibility into payer payment behavior affects collection planning.
    
- Write-off approvals may lack standardized governance.
    
- Patient financial communication is fragmented across multiple channels.
    
- Cash flow forecasting is difficult due to inconsistent receivable tracking.
    
- Reporting across insurance, corporate, and patient receivables is often siloed.
    

---

# 18. UX Opportunities

- Enterprise Accounts Receivable dashboard displaying outstanding balances by payer, patient, corporate account, aging bucket, financial value, and collection status.
    
- Interactive aging visualization with drill-down from enterprise summaries to individual receivable records.
    
- Intelligent collection work queues prioritizing receivables based on aging, financial impact, contractual SLAs, and predicted recovery probability.
    
- Unified receivable workspace consolidating invoices, claims, payment history, communications, disputes, and follow-up activities.
    
- Visual collection timeline capturing reminders, promises to pay, disputes, escalations, payments, adjustments, and closure events.
    
- Bulk collection management supporting automated reminder campaigns and follow-up scheduling.
    
- Executive dashboards monitoring DSO, collection effectiveness, bad debt exposure, payer performance, and expected cash inflows.
    
- Searchable receivable repository with advanced filtering by payer, department, aging bucket, responsible collector, and collection status.
    
- Embedded collaboration tools allowing finance, billing, claims, and patient financial services teams to coordinate collection activities.
    
- Mobile alerts notifying collection teams of overdue receivables, broken payment promises, and high-value accounts requiring immediate action.
    

---

# 19. Future Automation Opportunities

- AI-powered prediction of collection probability based on payer history, patient payment behavior, and historical recovery patterns.
    
- Machine learning models prioritizing collection efforts using expected recovery value and aging risk.
    
- Automated reminder campaigns through email, SMS, mobile applications, and patient portals based on configurable schedules.
    
- Intelligent identification of receivables likely to require escalation or legal intervention.
    
- Robotic Process Automation (RPA) for collecting payment status updates from payer portals without API connectivity.
    
- AI-assisted negotiation recommendations for settlements and payment plans.
    
- Predictive cash flow forecasting using receivable aging, adjudication trends, and contractual payment cycles.
    
- Continuous analytics identifying systemic collection bottlenecks and payer performance issues.
    
- Automatic routing of disputed receivables to the appropriate operational team.
    
- Enterprise revenue intelligence dashboards monitoring collection efficiency, bad debt trends, and recovery opportunities across the healthcare network.
    

---

# 20. Enterprise Design Note

**Accounts Receivable Management** is an **enterprise Revenue Cycle Management financial control capability** responsible for managing all outstanding receivables owed to the organization until they are collected, adjusted, written off, transferred, or closed. It owns receivable creation, aging, collection workflows, payment tracking, escalation, settlement, and financial visibility. It **does not** generate invoices, submit insurance claims, post payments, or adjudicate reimbursement decisions.

Ownership is intentionally separated across enterprise services:

- **Billing Service** owns invoice generation and charge creation.
    
- **Claim Submission Management** owns insurance claim submission.
    
- **Claim Status Tracking** monitors payer claim processing.
    
- **Payment Posting Management** owns reconciliation and posting of received payments.
    
- **Accounts Receivable Service** owns outstanding balances, aging, collections, payment promises, settlements, and receivable lifecycle management.
    
- **General Ledger Service** owns financial accounting, journal entries, and statutory reporting.
    
- **CRM Service** manages communication history and engagement with patients, corporate clients, and payers during collection activities.
    
- **Revenue Cycle Management Service** orchestrates the end-to-end financial lifecycle from charge creation through reimbursement, collections, receivable closure, and financial reporting.
    

### FHIR Resources

- **Account** – Patient or payer financial account associated with outstanding receivables.
    
- **Invoice** – Invoice generating the receivable balance.
    
- **Claim** – Insurance claim linked to the receivable.
    
- **ClaimResponse** – Adjudication results affecting outstanding balances.
    
- **PaymentNotice** – Notification of incoming payments.
    
- **PaymentReconciliation** – Reconciliation of received payments against receivables.
    
- **Coverage** – Insurance coverage associated with payer receivables.
    
- **Communication** – Collection reminders, payment promises, dispute correspondence, and follow-up communications.
    
- **Task** – Collection activities, escalation tasks, settlement negotiations, and follow-up assignments.
    
- **Provenance** – Complete audit trail for receivable creation, aging calculations, collection actions, settlements, write-offs, payments, and financial closure.