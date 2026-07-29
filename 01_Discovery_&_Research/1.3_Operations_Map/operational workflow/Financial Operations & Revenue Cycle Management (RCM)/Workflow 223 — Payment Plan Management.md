
# 1. Workflow Overview

## Purpose

The **Payment Plan Management** workflow governs the creation, approval, scheduling, modification, monitoring, and closure of structured payment arrangements for patients with outstanding financial obligations. It enables healthcare organizations to offer flexible installment plans while ensuring timely revenue recovery, reducing bad debt, and improving patient financial accessibility.

The workflow supports configurable payment schedules, automatic installment generation, payment reminders, delinquency monitoring, financial assistance integration, and complete lifecycle management from plan creation through final settlement or termination.

The workflow begins when a patient is unable to pay the full outstanding balance immediately and requests, or is offered, a payment arrangement.

---

# 2. Business Objectives

- Improve patient affordability.
    
- Increase collection rates.
    
- Reduce bad debt.
    
- Support flexible installment options.
    
- Improve patient financial experience.
    
- Automate installment scheduling.
    
- Monitor payment compliance.
    
- Reduce manual collection activities.
    
- Improve cash flow predictability.
    
- Maintain complete auditability.
    

---

# 3. Workflow Trigger

The workflow begins after:

- Outstanding patient balance exists.
    
- Patient requests installment payments.
    
- Financial counselor recommends a payment plan.
    
- Collection policy allows installment arrangements.
    
- Financial assistance evaluation is completed.
    
- Large patient balances exceed predefined thresholds.
    

Common scenarios include:

- Inpatient hospitalization
    
- High-cost surgeries
    
- Oncology treatment
    
- Long-term rehabilitation
    
- Chronic disease management
    
- Emergency admissions
    
- Self-pay patients
    
- Insurance residual balances
    

---

# 4. Actors

## Primary Actors

- Patient Financial Counselor
    
- Revenue Cycle Officer
    
- Billing Officer
    

## Supporting Actors

- Accounts Receivable Specialist
    
- Finance Manager
    
- Cashier
    
- Customer Support Executive
    
- Collections Executive
    

## External Actors

- Patient
    
- Family Representative
    
- Guarantor
    
- Employer (where applicable)
    
- Financial Assistance Organization
    

---

## Supporting Systems

- Payment Plan Management Service
    
- Accounts Receivable Service
    
- Billing Service
    
- Revenue Cycle Management Service
    
- Payment Gateway Service
    
- Patient Portal
    
- CRM Service
    
- Notification Service
    
- General Ledger Service
    
- Audit Service
    

---

# 5. Preconditions

- Outstanding balance exists.
    
- Patient financial responsibility has been finalized.
    
- Patient account is active.
    
- Payment plan eligibility has been evaluated.
    
- Payment methods are available.
    
- Organizational payment plan policies are configured.
    

---

# 6. Inputs

## Patient Information

- Patient Identifier
    
- UHID / MRN
    
- Patient Name
    
- Contact Information
    
- Financial Profile
    
- Preferred Communication Method
    

---

## Financial Information

- Outstanding Balance
    
- Previous Payments
    
- Insurance Adjustments
    
- Discounts
    
- Financial Assistance
    
- Current Receivable Balance
    

---

## Payment Plan Information

- Requested Installment Amount
    
- Installment Frequency
    
- Start Date
    
- End Date
    
- Number of Installments
    
- Down Payment
    
- Grace Period
    
- Interest Rate (if applicable)
    
- Penalty Rules
    

---

## Payment Method Information

- Credit Card
    
- Debit Card
    
- UPI
    
- Bank Account
    
- Auto Debit Authorization
    
- Online Payment Gateway
    

---

# 7. High-Level Workflow

```text
Outstanding balance identified
        ↓
Evaluate payment plan eligibility
        ↓
Create payment proposal
        ↓
Review and approve plan
        ↓
Generate installment schedule
        ↓
Patient acceptance
        ↓
Activate payment plan
        ↓
Monitor installment payments
        ↓
Complete, modify, or terminate plan
        ↓
Workflow completed
```

---

# 8. Detailed Process Steps

## Step 1

The Payment Plan Management Service identifies patient accounts eligible for installment arrangements.

---

## Step 2

Eligibility is evaluated.

Evaluation includes:

- Outstanding balance
    
- Minimum balance threshold
    
- Previous payment history
    
- Existing payment plans
    
- Collection status
    
- Financial assistance eligibility
    
- Organizational policies
    

---

## Step 3

A payment proposal is generated.

Proposal includes:

- Down payment
    
- Installment amount
    
- Payment frequency
    
- Due dates
    
- Estimated completion date
    
- Applicable interest
    
- Penalties (if applicable)
    

---

## Step 4

The proposed payment plan is reviewed and approved according to organizational approval policies.

Approval may require:

- Financial Counselor
    
- Finance Manager
    
- Revenue Cycle Manager
    

---

## Step 5

The patient reviews the proposed payment arrangement.

Patient may:

- Accept
    
- Request modification
    
- Decline
    
- Request financial assistance review
    

---

## Step 6

Upon acceptance, the payment plan is activated.

The system generates:

- Installment schedule
    
- Payment calendar
    
- Automatic reminders
    
- Collection schedule
    
- Receivable allocation
    

---

## Step 7

Installments are monitored continuously.

Monitoring includes:

- Payments received
    
- Missed payments
    
- Partial payments
    
- Delinquency
    
- Auto-debit status
    
- Remaining balance
    

---

## Step 8

If installments are missed, escalation policies are applied.

Possible actions include:

- Reminder notification
    
- Payment rescheduling
    
- Temporary suspension
    
- Collections referral
    
- Payment plan termination
    

---

## Step 9

The payment plan is closed when:

- Outstanding balance is fully paid.
    
- Approved settlement is completed.
    
- Payment plan is terminated.
    
- Balance is written off.
    

Workflow completed.

---

# 9. Decision Points

- Is the patient eligible for a payment plan?
    
- Is managerial approval required?
    
- Has the patient accepted the proposal?
    
- Is auto-debit available?
    
- Has an installment been received?
    
- Has the payment become overdue?
    
- Should the payment plan be modified?
    
- Should collection activities begin?
    
- Can the payment plan be closed?
    

---

# 10. Business Rules

- Payment plans shall only be created for eligible patient accounts.
    
- Each patient account may have configurable limits on active payment plans.
    
- Installment schedules shall be generated automatically after approval.
    
- Payment allocations shall update outstanding receivables immediately.
    
- Payment plan modifications shall preserve historical schedules.
    
- Missed installments shall trigger configurable reminder and escalation workflows.
    
- Early payoff shall automatically close the payment plan.
    
- All payment plan activities shall be fully auditable.
    

---

# 11. Exception Scenarios

- Patient withdraws from payment plan.
    
- Auto-debit authorization fails.
    
- Installment payment fails.
    
- Payment gateway unavailable.
    
- Payment plan approval rejected.
    
- Patient requests schedule modification.
    
- Financial assistance approved after plan activation.
    
- Duplicate payment plan request.
    
- Outstanding balance changes after plan creation.
    
- System synchronization failure.
    

---

# 12. Outputs

- Payment Plan Agreement
    
- Installment Schedule
    
- Payment Calendar
    
- Payment Reminder Schedule
    
- Updated Accounts Receivable Record
    
- Payment Plan Status
    
- Payment Plan Audit Record
    

---

# 13. Systems Involved

- Payment Plan Management Service
    
- Accounts Receivable Service
    
- Billing Service
    
- Revenue Cycle Management Service
    
- Payment Gateway Service
    
- Patient Portal
    
- CRM Service
    
- Notification Service
    
- General Ledger Service
    
- Audit Service
    

---

# 14. Documents Generated

- Payment Plan Agreement
    
- Installment Schedule
    
- Payment Authorization Form
    
- Auto-Debit Consent
    
- Payment Plan Amendment
    
- Payment Completion Certificate
    
- Payment Plan Audit Log
    

---

# 15. Notifications

### Internal

- Payment Plan Created
    
- Payment Plan Approved
    
- Payment Plan Modified
    
- Installment Due
    
- Installment Received
    
- Missed Payment
    
- Delinquency Alert
    
- Payment Plan Closed
    

### External

- Payment Plan Proposal
    
- Payment Plan Approval
    
- Installment Reminder
    
- Payment Confirmation
    
- Payment Failure Notification
    
- Outstanding Balance Reminder
    
- Payment Plan Completion
    

---

# 16. KPIs

- Payment Plan Enrollment Rate
    
- Installment Collection Rate
    
- Payment Plan Completion Rate
    
- Delinquency Rate
    
- Average Outstanding Balance per Plan
    
- Early Payoff Rate
    
- Default Rate
    
- Collection Recovery Rate
    
- Average Payment Plan Duration
    
- Patient Financial Satisfaction Score
    

---

# 17. Pain Points (Current State)

- Payment plan eligibility decisions are often inconsistent across departments.
    
- Installment schedules are frequently maintained in spreadsheets, increasing administrative overhead.
    
- Manual reminder processes lead to missed installments and delayed collections.
    
- Patients have limited visibility into their remaining balance and future payment obligations.
    
- Modifying existing payment plans is cumbersome and often results in inaccurate receivable records.
    
- Failed automatic payments require significant manual follow-up.
    
- Financial assistance and payment plans are often managed as separate processes, creating patient confusion.
    
- Lack of centralized monitoring makes it difficult to identify delinquent payment plans.
    
- Payment promises are difficult to track without integrated workflow support.
    
- Reporting on payment plan performance is often fragmented across financial systems.
    

---

# 18. UX Opportunities

- Unified patient payment plan dashboard displaying outstanding balance, installment schedule, payment progress, and remaining obligations.
    
- Interactive payment simulator allowing staff and patients to adjust installment amounts, payment frequency, and down payment before finalizing the agreement.
    
- Visual repayment timeline showing completed, upcoming, overdue, and remaining installments.
    
- Self-service patient portal enabling payment plan acceptance, schedule review, installment payments, and modification requests.
    
- One-click enrollment with integrated electronic signatures and digital consent for payment agreements.
    
- Intelligent collection workspace highlighting delinquent plans, failed payments, and high-risk accounts requiring intervention.
    
- Executive dashboards monitoring payment plan adoption, collection success, default trends, and financial recovery.
    
- Configurable reminder center supporting SMS, email, mobile push notifications, and automated voice reminders.
    
- Mobile payment integration allowing installment payments through multiple digital payment channels.
    
- Collaboration workspace enabling finance, billing, and patient financial services teams to coordinate payment plan management.
    

---

# 19. Future Automation Opportunities

- AI-powered recommendation engine suggesting optimal installment plans based on patient financial history, outstanding balance, and repayment behavior.
    
- Machine learning models predicting payment plan default risk and recommending proactive intervention.
    
- Automatic generation of personalized payment schedules balancing organizational collection goals and patient affordability.
    
- Intelligent payment reminders optimized for timing, communication channel, and patient engagement history.
    
- Automated adjustment of installment schedules following approved financial assistance or balance changes.
    
- AI-assisted negotiation support recommending revised payment plans during delinquency management.
    
- Predictive analytics forecasting future installment collections and cash flow.
    
- Continuous monitoring identifying patients eligible for refinancing or early settlement offers.
    
- Automated routing of delinquent plans into collection workflows based on configurable business policies.
    
- Enterprise dashboards monitoring payment affordability, recovery rates, and patient financial engagement across the healthcare network.
    

---

# 20. Enterprise Design Note

**Payment Plan Management** is an **enterprise Revenue Cycle Management patient financing capability** responsible for establishing, administering, monitoring, and closing installment-based payment arrangements for patient financial obligations. It owns payment plan lifecycle management, installment scheduling, repayment monitoring, and delinquency handling. It **does not** generate invoices, calculate healthcare charges, adjudicate insurance claims, or post financial transactions independently.

Ownership is intentionally separated across enterprise services:

- **Billing Service** owns charge calculation, invoice generation, and patient financial responsibility.
    
- **Accounts Receivable Service** owns outstanding balances and receivable aging.
    
- **Payment Plan Management Service** owns installment agreements, repayment schedules, payment monitoring, amendments, and payment plan closure.
    
- **Payment Gateway Service** processes installment payments and automatic debits.
    
- **Patient Portal Service** enables patients to review payment plans, make payments, and request modifications.
    
- **General Ledger Service** records financial transactions resulting from successful installment payments.
    
- **CRM Service** manages patient communications, reminders, and financial engagement.
    
- **Revenue Cycle Management Service** coordinates billing, collections, payment plans, receivables, settlements, and overall patient financial management.
    

### FHIR Resources

- **Account** – Patient financial account associated with the payment plan.
    
- **Invoice** – Invoice(s) covered by the installment agreement.
    
- **PaymentNotice** – Notifications of installment payments received.
    
- **PaymentReconciliation** – Reconciliation of installment payments with outstanding balances.
    
- **Coverage** – Insurance coverage affecting patient financial responsibility.
    
- **Contract** – Digital payment plan agreement defining repayment terms, obligations, and conditions.
    
- **Communication** – Payment reminders, plan proposals, delinquency notices, and patient correspondence.
    
- **Task** – Approval, installment monitoring, reminder generation, modification, and collection activities.
    
- **DocumentReference** – Payment plan agreements, amendments, consent forms, and supporting documentation.
    
- **Provenance** – Complete audit trail for payment plan creation, approvals, modifications, installment payments, delinquency events, and plan closure.