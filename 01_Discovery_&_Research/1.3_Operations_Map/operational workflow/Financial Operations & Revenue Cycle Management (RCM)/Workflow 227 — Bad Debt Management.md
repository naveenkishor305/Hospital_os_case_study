
# 1. Workflow Overview

## Purpose

The **Bad Debt Management** workflow governs the identification, evaluation, approval, accounting treatment, write-off, recovery monitoring, and closure of patient and payer receivables that are determined to be uncollectible despite reasonable collection efforts.

The workflow ensures that receivables are classified as bad debt only after predefined collection activities, financial assistance evaluations, contractual obligations, and regulatory requirements have been exhausted. It supports financial integrity, regulatory compliance, accurate financial reporting, and ongoing monitoring of potential recoveries even after write-off.

The workflow begins when an outstanding receivable reaches organizational bad debt evaluation criteria after unsuccessful collection attempts.

---

# 2. Business Objectives

- Identify uncollectible receivables accurately.
    
- Standardize bad debt evaluation.
    
- Minimize financial losses.
    
- Ensure regulatory compliance.
    
- Support accurate financial reporting.
    
- Maintain transparent write-off governance.
    
- Preserve opportunities for future recovery.
    
- Reduce unnecessary collection costs.
    
- Improve revenue cycle analytics.
    
- Maintain complete auditability.
    

---

# 3. Workflow Trigger

The workflow begins after:

- Accounts Receivable aging exceeds organizational thresholds.
    
- Collection activities have been exhausted.
    
- Payment plan has defaulted.
    
- Legal recovery has been completed or deemed uneconomical.
    
- Financial assistance review has concluded.
    
- Bankruptcy notification is received.
    
- Patient is deceased with no recoverable estate.
    
- Management initiates bad debt review.
    

Common scenarios include:

- Long-outstanding patient balances
    
- Defaulted payment plans
    
- Self-pay accounts
    
- Unrecoverable co-payments
    
- Insolvent corporate clients
    
- Payer insolvency
    
- Bankruptcy proceedings
    
- Court-directed write-offs
    
- Collection agency exhaustion
    
- Legacy receivables
    

---

# 4. Actors

## Primary Actors

- Accounts Receivable Specialist
    
- Revenue Cycle Officer
    
- Finance Manager
    

## Supporting Actors

- Collections Executive
    
- Billing Officer
    
- Patient Financial Counselor
    
- General Ledger Accountant
    
- Compliance Officer
    
- Internal Auditor
    

## External Actors

- Patient
    
- Guarantor
    
- Collection Agency
    
- Legal Counsel
    
- Bankruptcy Trustee
    
- Corporate Client
    

---

## Supporting Systems

- Bad Debt Management Service
    
- Accounts Receivable Service
    
- Revenue Cycle Management Service
    
- Collection Management Service
    
- Payment Plan Management Service
    
- General Ledger Service
    
- Financial Reporting Service
    
- CRM Service
    
- Document Management Service
    
- Audit Service
    

---

# 5. Preconditions

- Outstanding receivable exists.
    
- Collection workflow has been completed.
    
- Required follow-up attempts have been documented.
    
- Bad debt eligibility criteria are satisfied.
    
- Required approvals are available.
    

---

# 6. Inputs

## Patient Information

- Patient Identifier
    
- UHID / MRN
    
- Contact Information
    
- Guarantor Information
    
- Financial Assistance Status
    

---

## Receivable Information

- Account Number
    
- Invoice Number
    
- Outstanding Balance
    
- Aging Bucket
    
- Collection History
    
- Payment Plan Status
    

---

## Collection Information

- Reminder History
    
- Collection Attempts
    
- Collection Agency Status
    
- Legal Action Status
    
- Settlement History
    

---

## Financial Information

- Original Charges
    
- Payments Received
    
- Outstanding Balance
    
- Adjustments
    
- Previous Write-offs
    
- Recovery Amount
    

---

## Approval Information

- Bad Debt Recommendation
    
- Approval Authority
    
- Approval Date
    
- Write-off Reason
    
- Regulatory Classification
    

---

# 7. High-Level Workflow

```text
Outstanding receivable identified
        ↓
Evaluate bad debt eligibility
        ↓
Review collection history
        ↓
Perform financial assessment
        ↓
Obtain management approval
        ↓
Execute accounting write-off
        ↓
Update financial records
        ↓
Monitor potential recovery
        ↓
Archive and close case
```

---

# 8. Detailed Process Steps

## Step 1

The Bad Debt Management Service identifies receivables eligible for bad debt review based on configurable aging and collection policies.

---

## Step 2

Eligibility assessment is performed.

Assessment includes:

- Aging analysis
    
- Collection completion
    
- Payment plan status
    
- Financial assistance review
    
- Legal recovery status
    
- Bankruptcy review
    
- Contractual obligations
    

---

## Step 3

Collection history is reviewed.

Review includes:

- Reminder notices
    
- Phone calls
    
- Emails
    
- Collection agency activity
    
- Payment promises
    
- Settlement negotiations
    
- Returned correspondence
    

---

## Step 4

Financial assessment is completed.

Assessment determines:

- Recovery probability
    
- Collection cost
    
- Legal feasibility
    
- Outstanding exposure
    
- Regulatory requirements
    
- Accounting impact
    

---

## Step 5

Bad debt recommendation is submitted for approval.

Approval hierarchy may include:

- Revenue Cycle Manager
    
- Finance Manager
    
- CFO
    
- Authorized Financial Committee
    

---

## Step 6

Upon approval, the receivable is written off.

Accounting activities include:

- Bad debt expense
    
- Accounts receivable adjustment
    
- General ledger posting
    
- Financial statement update
    

---

## Step 7

Recovery monitoring remains active where permitted.

Possible recovery sources:

- Future patient payments
    
- Estate settlement
    
- Legal recovery
    
- Insurance correction
    
- Collection agency recovery
    

Recovered amounts are recognized according to accounting policy.

---

## Step 8

The case is archived with complete documentation while preserving future recovery capability where applicable.

Workflow completed.

---

# 9. Decision Points

- Has the collection process been exhausted?
    
- Is the receivable eligible for bad debt?
    
- Has financial assistance been evaluated?
    
- Is additional legal action justified?
    
- Is management approval required?
    
- Should the balance be written off?
    
- Has post-write-off recovery occurred?
    
- Can the case be closed?
    

---

# 10. Business Rules

- Bad debt evaluation shall only occur after completion of approved collection workflows.
    
- Financial assistance eligibility shall be evaluated before bad debt classification where applicable.
    
- Write-offs shall require authorization according to delegated financial authority.
    
- Bad debt write-offs shall not delete historical financial records.
    
- Every write-off shall reference supporting documentation.
    
- Recovered bad debt shall be recorded separately from current collections.
    
- Bad debt classifications shall comply with applicable accounting standards and regulations.
    
- All bad debt activities shall be fully auditable.
    

---

# 11. Exception Scenarios

- Bankruptcy proceedings initiated after write-off recommendation.
    
- Patient requests payment plan during approval.
    
- Partial payment received before write-off.
    
- Duplicate write-off request.
    
- Legal hold prevents write-off.
    
- Collection agency reports unexpected recovery.
    
- Incorrect receivable selected.
    
- Financial assistance approved after recommendation.
    
- General ledger posting failure.
    
- System synchronization failure.
    

---

# 12. Outputs

- Bad Debt Case
    
- Bad Debt Recommendation
    
- Write-off Approval
    
- Accounting Write-off Record
    
- Recovery Monitoring Record
    
- Bad Debt Closure Record
    
- Audit Record
    

---

# 13. Systems Involved

- Bad Debt Management Service
    
- Accounts Receivable Service
    
- Revenue Cycle Management Service
    
- Collection Management Service
    
- Payment Plan Management Service
    
- General Ledger Service
    
- Financial Reporting Service
    
- CRM Service
    
- Document Management Service
    
- Audit Service
    

---

# 14. Documents Generated

- Bad Debt Evaluation Report
    
- Collection History Report
    
- Financial Assessment Report
    
- Write-off Approval Form
    
- Accounting Journal Entry
    
- Recovery Record
    
- Bad Debt Audit Log
    

---

# 15. Notifications

### Internal

- Bad Debt Review Initiated
    
- Approval Required
    
- Write-off Approved
    
- Write-off Completed
    
- Recovery Identified
    
- Case Closed
    

### External

- Final Collection Notice
    
- Write-off Confirmation (where policy permits)
    
- Recovery Acknowledgment
    
- Settlement Confirmation
    

---

# 16. KPIs

- Bad Debt Rate
    
- Bad Debt Value
    
- Bad Debt Write-off Percentage
    
- Recovery Rate After Write-off
    
- Average Time to Bad Debt Classification
    
- Collection Exhaustion Rate
    
- Financial Assistance Conversion Rate
    
- Net Revenue Loss
    
- Bad Debt Recovery Value
    
- Write-off Approval Turnaround Time
    

---

# 17. Pain Points (Current State)

- Bad debt identification often depends on manual aging reviews and inconsistent organizational practices.
    
- Collection activities may not be fully documented before write-off decisions.
    
- Approval processes vary across facilities, delaying financial closure.
    
- Financial assistance evaluations are sometimes disconnected from bad debt decisions.
    
- Accounting write-offs require coordination between finance and revenue cycle teams.
    
- Post-write-off recoveries are difficult to track without integrated workflows.
    
- Reporting on bad debt trends across patient populations, specialties, and facilities is limited.
    
- Regulatory documentation requirements increase administrative workload.
    
- Recovery opportunities may be overlooked after write-off.
    
- Executive visibility into the relationship between collections, bad debt, and financial assistance is often fragmented.
    

---

# 18. UX Opportunities

- Enterprise bad debt dashboard displaying eligible accounts, aging, financial exposure, approval status, and recovery opportunities.
    
- Interactive bad debt review workspace combining receivable history, collection activities, payment plans, financial assistance reviews, legal actions, and accounting information.
    
- Intelligent prioritization of write-off candidates based on aging, balance, recovery probability, and collection cost.
    
- Visual financial timeline illustrating the complete lifecycle from invoice creation through collections, payment plans, legal actions, write-off, and post-write-off recovery.
    
- Approval workflow supporting configurable financial authority levels with electronic approvals and delegation.
    
- Executive analytics highlighting bad debt trends by payer, specialty, department, facility, and patient category.
    
- Integrated collaboration workspace enabling finance, collections, legal, and compliance teams to coordinate write-off decisions.
    
- Advanced search and reporting supporting audits, regulatory reviews, and financial reconciliation.
    
- Mobile notifications for pending approvals, recovery events, and policy exceptions.
    
- Recovery dashboard tracking recovered bad debt and measuring long-term recovery effectiveness.
    

---

# 19. Future Automation Opportunities

- AI-powered prediction of receivables likely to become bad debt based on historical payment behavior, demographics, and collection outcomes.
    
- Machine learning models recommending optimal timing for financial assistance, settlement offers, or write-off.
    
- Intelligent recovery probability scoring to support financial decision-making.
    
- Automated identification of policy-compliant write-off candidates based on configurable business rules.
    
- Robotic Process Automation (RPA) for updating accounting systems and generating write-off documentation.
    
- Predictive analytics forecasting future bad debt exposure and financial impact.
    
- AI-assisted optimization of collection strategies before bad debt classification.
    
- Continuous monitoring identifying post-write-off recovery opportunities from insurance corrections, estate settlements, or patient payments.
    
- Enterprise dashboards measuring relationships between collections, payment plans, financial assistance, and bad debt.
    
- Automated compliance monitoring ensuring write-off activities adhere to accounting policies, regulatory requirements, and internal governance.
    

---

# 20. Enterprise Design Note

**Bad Debt Management** is an **enterprise Revenue Cycle Management financial recovery and accounting capability** responsible for evaluating, approving, recording, monitoring, and reporting receivables that have become uncollectible after all reasonable recovery efforts have been exhausted. It owns bad debt eligibility assessment, write-off governance, accounting coordination, post-write-off recovery monitoring, and bad debt analytics. It **does not** perform routine collections, manage payment plans, generate invoices, or administer financial assistance programs.

Ownership is intentionally separated across enterprise services:

- **Accounts Receivable Service** owns outstanding receivables, aging, and collection status.
    
- **Collection Management Service** owns collection workflows, communication, and recovery attempts.
    
- **Payment Plan Management Service** manages installment arrangements before bad debt consideration.
    
- **Financial Assistance Service** (if implemented) owns charity care, discounts, and hardship assistance determinations.
    
- **General Ledger Service** owns accounting entries, bad debt expense recognition, and financial statement reporting.
    
- **Bad Debt Management Service** owns bad debt evaluation, approval workflows, write-off lifecycle management, post-write-off recovery tracking, and bad debt reporting.
    
- **Revenue Cycle Management Service** coordinates receivables, collections, payment plans, financial assistance, bad debt, and overall revenue optimization across the enterprise.
    

### FHIR Resources

- **Account** – Patient financial account containing receivables considered for bad debt.
    
- **Invoice** – Original invoice(s) associated with the outstanding balance.
    
- **PaymentNotice** – Historical payment records and post-write-off recoveries.
    
- **PaymentReconciliation** – Financial reconciliation supporting write-off decisions and recovered payments.
    
- **Communication** – Collection notices, payment reminders, settlement discussions, and final communications.
    
- **DocumentReference** – Bad debt evaluations, approval documents, legal correspondence, financial assessments, and supporting evidence.
    
- **Task** – Review, approval, accounting, recovery monitoring, and case closure activities.
    
- **Contract** – Payment agreements or settlement contracts where applicable.
    
- **Provenance** – Complete audit trail for collection activities, approvals, accounting write-offs, recovery events, financial adjustments, and bad debt case closure.