
# 1. Workflow Overview

## Purpose

The **Payment Posting Management** workflow governs the receipt, reconciliation, allocation, posting, adjustment, and financial recording of payments received from insurance companies, Third-Party Administrators (TPAs), government health schemes, corporate payers, and patients against submitted healthcare claims.

The workflow ensures that remittance advice is accurately reconciled with submitted claims, payments are allocated to the appropriate patient accounts and invoices, contractual adjustments are applied correctly, patient responsibilities are identified, outstanding balances are updated, and the revenue cycle progresses toward financial closure.

The workflow begins when a payer remittance advice, electronic funds transfer (EFT), cheque, bank credit, or other payment notification is received.

---

# 2. Business Objectives

- Accurately record payer reimbursements.
    
- Reconcile payments against submitted claims.
    
- Identify payment variances.
    
- Apply contractual adjustments correctly.
    
- Update patient financial responsibility.
    
- Reduce manual reconciliation effort.
    
- Maintain complete financial traceability.
    
- Improve cash flow visibility.
    
- Support accurate financial reporting.
    
- Maintain complete auditability.
    

---

# 3. Workflow Trigger

The workflow begins after:

- Electronic Remittance Advice (ERA) is received.
    
- Payment Advice is received.
    
- EFT payment notification is received.
    
- Bank reconciliation identifies incoming funds.
    
- Government reimbursement notification is received.
    
- Corporate settlement advice is received.
    

Common payment methods include:

- Electronic Funds Transfer (EFT)
    
- NEFT / RTGS / IMPS
    
- Cheque
    
- Bank Transfer
    
- Government reimbursement
    
- Corporate settlement
    
- Manual payment posting
    

---

# 4. Actors

## Primary Actors

- Payment Posting Executive
    
- Revenue Cycle Officer
    
- Accounts Receivable Specialist
    

## Supporting Actors

- Billing Officer
    
- Finance Manager
    
- Claims Executive
    
- Insurance Coordinator
    
- Accountant
    
- Cash Management Officer
    

## External Actors

- Insurance Company
    
- Third Party Administrator (TPA)
    
- Government Health Scheme
    
- Corporate Payer
    
- Bank
    
- Clearinghouse
    

---

## Supporting Systems

- Payment Posting Service
    
- Revenue Cycle Management Service
    
- Accounts Receivable Service
    
- Billing Service
    
- Claim Management Service
    
- General Ledger Service
    
- Bank Reconciliation Service
    
- Insurance Management Service
    
- EMR/EHR
    
- Notification Service
    
- Audit Service
    

---

# 5. Preconditions

- Claim has been adjudicated.
    
- Payment advice has been received.
    
- Claim exists in the system.
    
- Patient financial account is active.
    
- Outstanding receivable exists.
    
- Payment reference is available.
    

---

# 6. Inputs

## Claim Information

- Claim Number
    
- Claim Response
    
- Payer Reference
    
- Submission Reference
    
- Claim Amount
    

---

## Payment Information

- Payment Reference Number
    
- Payment Date
    
- Payment Amount
    
- Payment Method
    
- Bank Transaction Number
    
- EFT Reference
    
- Cheque Number
    
- Deposit Reference
    

---

## Remittance Information

- Electronic Remittance Advice (ERA)
    
- Explanation of Benefits (EOB)
    
- Payment Advice
    
- Adjustment Codes
    
- Remark Codes
    

---

## Financial Information

- Approved Amount
    
- Contractual Adjustment
    
- Co-payment
    
- Deductible
    
- Patient Responsibility
    
- Write-off Amount
    
- Outstanding Balance
    

---

## Patient Information

- Patient Identifier
    
- UHID / MRN
    
- Insurance Policy
    
- Financial Account
    

---

# 7. High-Level Workflow

```text
Receive remittance advice
        ↓
Validate payment
        ↓
Match payment to claim
        ↓
Reconcile payment
        ↓
Identify variances
        ↓
Post payment
        ↓
Apply contractual adjustments
        ↓
Update patient balance
        ↓
Update accounts receivable
        ↓
Financial posting completed
```

---

# 8. Detailed Process Steps

## Step 1

The Payment Posting Service receives payment information from the payer, bank, clearinghouse, or government reimbursement portal.

---

## Step 2

Payment authenticity is validated.

Validation includes:

- Payment reference
    
- Bank confirmation
    
- Duplicate payment detection
    
- Payment amount
    
- Payer identity
    

---

## Step 3

The payment is matched with the corresponding submitted claim.

Matching criteria include:

- Claim number
    
- Patient identifier
    
- Payer reference
    
- Policy number
    
- Payment advice
    

---

## Step 4

Payment reconciliation is performed.

Reconciliation includes:

- Claimed amount
    
- Approved amount
    
- Paid amount
    
- Pending amount
    
- Contractual adjustments
    
- Co-payment
    
- Deductibles
    
- Non-payable services
    

---

## Step 5

Variance analysis is executed.

Examples include:

- Underpayment
    
- Overpayment
    
- Partial payment
    
- Duplicate payment
    
- Unexpected adjustment
    
- Missing reimbursement
    

---

## Step 6

The payment is posted to the patient's financial account.

Posting updates:

- Accounts Receivable
    
- Patient Ledger
    
- Insurance Ledger
    
- Claim Balance
    
- Revenue Records
    

---

## Step 7

Approved contractual adjustments and write-offs are applied according to payer agreements and organizational policies.

---

## Step 8

Remaining patient responsibility is calculated.

Examples:

- Co-payment
    
- Deductibles
    
- Non-covered services
    
- Balance billing
    

---

## Step 9

The financial status of the claim is updated.

Possible statuses include:

- Fully Paid
    
- Partially Paid
    
- Underpaid
    
- Overpaid
    
- Payment Pending
    
- Closed
    

---

## Step 10

Completed payment information is transferred to financial reporting, denial management (if required), and claim closure workflows.

Workflow completed.

---

# 9. Decision Points

- Is the payment authentic?
    
- Does payment match the submitted claim?
    
- Has the full approved amount been received?
    
- Is there a payment variance?
    
- Are contractual adjustments valid?
    
- Is patient responsibility remaining?
    
- Is additional follow-up required?
    
- Should the claim proceed to denial management?
    
- Can the claim be financially closed?
    

---

# 10. Business Rules

- Every payment shall reference a valid submitted claim.
    
- Payments shall be reconciled before posting.
    
- Duplicate payments shall be prevented.
    
- Contractual adjustments shall follow payer agreements.
    
- Financial postings shall update the general ledger.
    
- Partial payments shall retain outstanding balances.
    
- Payment history shall never be modified after posting.
    
- Manual adjustments shall require authorization.
    
- Every financial posting shall be fully auditable.
    

---

# 11. Exception Scenarios

- Payment reference not found.
    
- Duplicate payment received.
    
- Underpayment identified.
    
- Overpayment identified.
    
- Payment posted to incorrect claim.
    
- Bank reconciliation failure.
    
- Missing remittance advice.
    
- Invalid adjustment codes.
    
- Payment reversal.
    
- System outage during posting.
    

---

# 12. Outputs

- Payment Posting Record
    
- Updated Patient Ledger
    
- Updated Insurance Ledger
    
- Updated Accounts Receivable
    
- Financial Transaction Record
    
- Outstanding Balance Record
    
- Payment Audit Record
    

---

# 13. Systems Involved

- Payment Posting Service
    
- Revenue Cycle Management Service
    
- Accounts Receivable Service
    
- Billing Service
    
- Claim Management Service
    
- General Ledger Service
    
- Bank Reconciliation Service
    
- Insurance Management Service
    
- EMR/EHR
    
- Notification Service
    
- Audit Service
    

---

# 14. Documents Generated

- Payment Posting Record
    
- Payment Reconciliation Report
    
- Adjustment Report
    
- Accounts Receivable Update
    
- Financial Posting Journal
    
- Payment Receipt Record
    
- Payment Posting Audit Log
    

---

# 15. Notifications

### Internal

- Payment Received
    
- Payment Posted
    
- Partial Payment Received
    
- Underpayment Identified
    
- Overpayment Identified
    
- Adjustment Applied
    
- Outstanding Balance Updated
    
- Claim Financially Closed
    

### External

- Payment Receipt Acknowledged
    
- Payment Reconciliation Completed
    
- Outstanding Balance Notification (where applicable)
    

---

# 16. KPIs

- Payment Posting Turnaround Time
    
- Payment Reconciliation Accuracy
    
- First-Time Match Rate
    
- Average Days from Payment Receipt to Posting
    
- Underpayment Rate
    
- Overpayment Rate
    
- Outstanding Accounts Receivable
    
- Cash Collection Rate
    
- Payment Posting Error Rate
    
- Financial Close Cycle Time
    

---

# 17. Pain Points (Current State)

- Manual reconciliation between remittance advice and claims is labor-intensive.
    
- Different payers provide remittance data in inconsistent formats.
    
- Underpayments are frequently overlooked without systematic variance analysis.
    
- Contractual adjustments are often applied manually, increasing the risk of errors.
    
- Bank deposits and remittance advice may arrive at different times, delaying posting.
    
- Duplicate payments or duplicate postings require extensive investigation.
    
- Payment reversals are difficult to trace without comprehensive audit trails.
    
- Outstanding patient balances are not always updated promptly.
    
- Financial reporting may be delayed due to reconciliation backlogs.
    
- Limited visibility into payer payment performance affects cash flow forecasting.
    

---

# 18. UX Opportunities

- Enterprise payment posting dashboard displaying incoming remittances, unapplied payments, reconciliation status, and outstanding receivables in real time.
    
- Intelligent payment matching workspace presenting remittance advice, submitted claim details, and patient financial records side by side.
    
- Visual reconciliation interface highlighting payment variances, contractual adjustments, write-offs, and patient responsibility before posting.
    
- Bulk payment posting capabilities for high-volume remittance files with configurable validation rules.
    
- Interactive variance analysis panel prioritizing underpayments, overpayments, duplicate payments, and unmatched transactions by financial impact.
    
- Configurable work queues routing reconciliation exceptions to finance, billing, or revenue cycle teams.
    
- Executive dashboards monitoring payer reimbursement performance, collection trends, outstanding receivables, and cash flow metrics.
    
- Searchable payment timeline displaying remittance receipt, reconciliation, posting, adjustments, reversals, and financial closure.
    
- Mobile alerts for large-value payments, reconciliation exceptions, payment reversals, and aging receivables.
    
- Embedded collaboration workspace linking finance, billing, and claims teams during payment investigation.
    

---

# 19. Future Automation Opportunities

- AI-powered automatic matching of remittance advice with submitted claims using multiple financial identifiers.
    
- Machine learning models identifying probable underpayments based on payer contracts and historical reimbursement patterns.
    
- Automated contractual adjustment calculations using configurable payer agreement rules.
    
- Robotic Process Automation (RPA) for importing remittance advice from legacy payer portals without API integration.
    
- Intelligent detection of duplicate payments, duplicate postings, and payment anomalies.
    
- Automated bank reconciliation linking EFT transactions with corresponding remittance advice.
    
- Predictive cash flow analytics forecasting reimbursement timing and expected collections.
    
- AI-generated recommendations for payment variance investigations and recovery actions.
    
- Continuous analytics monitoring payer payment accuracy, reimbursement delays, and collection efficiency.
    
- Automated routing of underpayments to Denial Management or Appeals Management when contractual reimbursement obligations are not met.
    

---

# 20. Enterprise Design Note

**Payment Posting Management** is an **enterprise Revenue Cycle Management financial settlement capability** responsible for recording and reconciling payments received from payers against submitted claims. It owns payment matching, reconciliation, financial posting, contractual adjustment application, patient responsibility calculation, and accounts receivable updates. It **does not** adjudicate claims, negotiate reimbursement decisions, investigate denials, or manage payer appeals.

Ownership is intentionally separated across enterprise services:

- **Claim Submission Management** owns claim packaging and submission.
    
- **Claim Status Tracking** monitors claim progress until adjudication.
    
- **Payment Posting Management** owns receipt, reconciliation, allocation, posting, and financial recording of payments.
    
- **Accounts Receivable Service** owns outstanding balances and collection management.
    
- **General Ledger Service** owns financial accounting and journal postings.
    
- **Denial Management Service** investigates underpayments, denied reimbursements, and disputed payer decisions.
    
- **Revenue Cycle Management Service** orchestrates the end-to-end financial lifecycle from claim creation through reimbursement and financial closure.
    

### FHIR Resources

- **Claim** – Insurance claim associated with the payment.
    
- **ClaimResponse** – Payer adjudication outcome used as the basis for payment reconciliation.
    
- **PaymentNotice** – Notification that a payment has been initiated or completed by the payer.
    
- **PaymentReconciliation** – Detailed reconciliation between remittance advice and submitted claims.
    
- **Coverage** – Insurance coverage associated with the reimbursement.
    
- **Account** – Patient financial account updated during payment posting.
    
- **Invoice** – Financial invoice against which payments are applied (where implemented).
    
- **Communication** – Payment-related correspondence with payers.
    
- **Task** – Payment reconciliation, investigation, and posting activities.
    
- **Provenance** – Complete audit trail for payment receipt, reconciliation, posting, adjustments, reversals, and financial closure.