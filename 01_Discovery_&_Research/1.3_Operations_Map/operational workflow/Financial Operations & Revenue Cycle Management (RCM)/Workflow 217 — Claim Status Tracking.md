# 1. Workflow Overview

## Purpose

The **Claim Status Tracking** workflow manages the end-to-end monitoring of insurance claims after submission until final financial closure. It provides continuous visibility into each claim's processing status, captures payer responses, tracks adjudication milestones, identifies delays, supports proactive follow-up, and ensures timely reimbursement or escalation.

The workflow enables hospitals to monitor claims across multiple insurance companies, Third-Party Administrators (TPAs), government health schemes, corporate payers, and clearinghouses through a unified enterprise platform. It minimizes revenue delays, improves operational transparency, and supports efficient revenue cycle management.

The workflow begins immediately after a claim has been successfully submitted and acknowledged by the payer.

---

# 2. Business Objectives

- Provide real-time visibility into claim processing.
    
- Monitor claim progress across multiple payers.
    
- Reduce reimbursement delays.
    
- Identify stalled or aging claims early.
    
- Support timely follow-up with payers.
    
- Improve claim recovery rates.
    
- Maintain complete claim lifecycle traceability.
    
- Enable proactive revenue cycle management.
    
- Reduce manual status inquiries.
    
- Maintain complete auditability.
    

---

# 3. Workflow Trigger

The workflow begins after:

- Claim submission has been completed.
    
- Electronic or manual acknowledgment has been received.
    
- Claim reference number has been assigned.
    
- Claim status becomes **Submitted**.
    

Tracking continues until:

- Claim is fully paid.
    
- Claim is partially paid.
    
- Claim is denied.
    
- Claim is withdrawn.
    
- Claim is cancelled.
    
- Claim is written off.
    
- Claim is successfully closed.
    

---

# 4. Actors

## Primary Actors

- Claims Executive
    
- Insurance Coordinator
    
- Revenue Cycle Officer
    

## Supporting Clinical Actors

- Billing Officer
    
- Medical Records Officer
    
- Finance Manager
    
- Case Manager
    
- Medical Coder
    

## External Actors

- Insurance Company
    
- Third Party Administrator (TPA)
    
- Government Health Scheme
    
- Corporate Payer
    
- Clearinghouse
    

---

## Supporting Systems

- Claim Management Service
    
- Revenue Cycle Management Service
    
- Insurance Management Service
    
- Billing Service
    
- Payment Posting Service
    
- Document Management Service
    
- Workflow Management Service
    
- EMR/EHR
    
- Notification Service
    
- Integration Service
    
- Audit Service
    

---

# 5. Preconditions

- Claim has been submitted.
    
- Submission acknowledgment has been received.
    
- Claim reference exists.
    
- Payer information is available.
    
- Tracking channels are configured.
    
- Integration with payer or clearinghouse is available (where supported).
    

---

# 6. Inputs

## Claim Information

- Claim Number
    
- Submission Reference
    
- Payer Reference Number
    
- Claim Type
    
- Submission Date
    
- Submission Channel
    

---

## Patient Information

- Patient Identifier
    
- UHID / MRN
    
- Insurance Member ID
    
- Policy Information
    

---

## Financial Information

- Claim Amount
    
- Approved Amount
    
- Pending Amount
    
- Patient Responsibility
    
- Co-payment
    
- Deductibles
    

---

## Payer Information

- Insurance Company
    
- TPA
    
- Government Scheme
    
- Corporate Agreement
    
- Contact Information
    

---

## Status Information

- Current Status
    
- Status Timestamp
    
- Previous Status
    
- Status History
    
- Expected Turnaround Time (TAT)
    
- Escalation Level
    

---

# 7. High-Level Workflow

```text
Claim submitted
        ↓
Receive acknowledgment
        ↓
Monitor claim status
        ↓
Capture payer updates
        ↓
Identify delays or exceptions
        ↓
Initiate follow-up (if required)
        ↓
Receive adjudication outcome
        ↓
Update claim lifecycle
        ↓
Proceed to payment posting or denial management
        ↓
Workflow completed
```

---

# 8. Detailed Process Steps

## Step 1

The Claim Management Service activates tracking after successful claim submission and stores the payer acknowledgment reference.

---

## Step 2

The system periodically retrieves claim status updates from payer APIs, clearinghouses, government portals, or through authorized manual updates.

---

## Step 3

Each status update is validated and recorded.

Information includes:

- Status code
    
- Status description
    
- Processing timestamp
    
- Payer remarks
    
- Expected next action
    

---

## Step 4

The claim lifecycle is updated.

Typical statuses include:

- Submitted
    
- Acknowledged
    
- Under Initial Review
    
- Documentation Requested
    
- Clinical Review
    
- Financial Review
    
- Medical Review
    
- Pending Information
    
- Under Investigation
    
- Approved
    
- Partially Approved
    
- Denied
    
- Returned
    
- Resubmission Required
    
- Payment Initiated
    
- Payment Completed
    
- Closed
    

---

## Step 5

The Workflow Management Service compares claim progress against expected payer turnaround times.

Monitoring includes:

- Aging
    
- SLA compliance
    
- Payer-specific TAT
    
- Escalation thresholds
    

---

## Step 6

If delays or inactivity exceed configured thresholds, automated follow-up tasks are generated.

Examples include:

- Contact payer
    
- Upload requested documentation
    
- Correct missing information
    
- Escalate unresolved claim
    

---

## Step 7

All communications, correspondence, and supporting documents exchanged during tracking are linked to the claim record.

---

## Step 8

When adjudication is completed, the claim status is updated and the workflow routes to:

- Payment Posting
    
- Denial Management
    
- Appeal Management
    
- Claim Closure
    

---

## Step 9

The complete claim timeline remains available for auditing, reporting, and revenue cycle analytics.

Workflow completed.

---

# 9. Decision Points

- Has acknowledgment been received?
    
- Is the claim progressing normally?
    
- Has the payer requested additional information?
    
- Has the claim exceeded SLA?
    
- Is escalation required?
    
- Has adjudication been completed?
    
- Was the claim approved?
    
- Was the claim partially approved?
    
- Was the claim denied?
    
- Has payment been received?
    
- Can the claim be closed?
    

---

# 10. Business Rules

- Every submitted claim shall remain under continuous tracking until closure.
    
- Each status update shall be time-stamped and retained.
    
- Payer turnaround times shall be monitored against configurable SLAs.
    
- Escalation rules shall be automatically triggered when thresholds are exceeded.
    
- Supporting communications shall be associated with the corresponding claim.
    
- Manual status updates shall capture the responsible user and source.
    
- Status history shall never be overwritten.
    
- All tracking activities shall be fully auditable.
    

---

# 11. Exception Scenarios

- Payer API unavailable.
    
- Clearinghouse communication failure.
    
- Duplicate status messages.
    
- Conflicting payer updates.
    
- Missing acknowledgment.
    
- Incorrect payer reference number.
    
- Manual status update error.
    
- Extended payer inactivity.
    
- System integration failure.
    
- Claim transferred between payers.
    
- Government portal unavailable.
    

---

# 12. Outputs

- Updated Claim Status
    
- Claim Status Timeline
    
- Follow-up Tasks
    
- Escalation Record
    
- Status Audit Trail
    
- Aging Report
    
- SLA Monitoring Record
    

---

# 13. Systems Involved

- Claim Management Service
    
- Revenue Cycle Management Service
    
- Insurance Management Service
    
- Workflow Management Service
    
- Billing Service
    
- Payment Posting Service
    
- Document Management Service
    
- Integration Service
    
- EMR/EHR
    
- Notification Service
    
- Audit Service
    

---

# 14. Documents Generated

- Claim Status Log
    
- Status Timeline Report
    
- Follow-up Activity Log
    
- Escalation Report
    
- Payer Communication Record
    
- SLA Monitoring Report
    
- Claim Tracking Audit Log
    

---

# 15. Notifications

### Internal

- Claim Acknowledged
    
- Status Updated
    
- Documentation Requested
    
- Claim Aging Alert
    
- SLA Breach Warning
    
- Escalation Required
    
- Claim Approved
    
- Claim Partially Approved
    
- Claim Denied
    
- Payment Initiated
    
- Claim Closed
    

### External

- Documentation Submitted
    
- Follow-up Response Sent
    
- Additional Information Provided
    
- Claim Inquiry Submitted
    

---

# 16. KPIs

- Average Claim Processing Time
    
- Average Days in Each Status
    
- Claim Aging Distribution
    
- SLA Compliance Rate
    
- Claims Requiring Escalation
    
- Average Follow-up Response Time
    
- Percentage of Claims Tracked Automatically
    
- Payer Response Time
    
- Claim Closure Turnaround Time
    
- Average Time from Submission to Adjudication
    

---

# 17. Pain Points (Current State)

- Hospitals manually check multiple payer portals for status updates.
    
- Different payers use inconsistent claim status terminology.
    
- Delayed payer responses are often discovered too late.
    
- Follow-up activities are poorly coordinated across teams.
    
- Manual spreadsheets are commonly used to track claim aging.
    
- Lack of centralized visibility makes prioritization difficult.
    
- Supporting correspondence is scattered across emails and portals.
    
- Escalations depend heavily on individual staff experience.
    
- Integration limitations require duplicate status updates.
    
- Revenue forecasting is impacted by uncertain claim progress.
    

---

# 18. UX Opportunities

- Enterprise claim tracking dashboard displaying the real-time status of all submitted claims with payer, aging, financial value, and SLA indicators.
    
- Interactive claim lifecycle timeline showing every milestone from submission through adjudication, payment, and closure.
    
- Configurable work queues prioritizing aging, high-value, or SLA-breached claims requiring immediate attention.
    
- Unified communication workspace consolidating payer correspondence, uploaded documents, notes, and follow-up activities within a single claim view.
    
- Visual heat maps highlighting payer-specific processing delays, bottlenecks, and claims at risk of exceeding turnaround times.
    
- Bulk follow-up management allowing insurance coordinators to initiate reminders or documentation uploads for multiple claims simultaneously.
    
- Intelligent filtering by payer, scheme, claim value, denial risk, status, and assigned claims executive.
    
- Executive dashboards summarizing reimbursement pipeline, outstanding claim value, average payer response times, and revenue at risk.
    
- Mobile notifications alerting staff to new payer requests, status changes, and SLA breaches.
    
- Searchable historical status repository supporting audit, dispute resolution, and operational analytics.
    

---

# 19. Future Automation Opportunities

- AI-powered prediction of claim processing completion dates based on payer behavior and historical adjudication patterns.
    
- Machine learning models identifying claims likely to become delayed, denied, or require additional documentation.
    
- Automatic synchronization of claim status through payer APIs, clearinghouses, and government portals without manual intervention.
    
- Intelligent prioritization of follow-up activities based on financial impact, aging, contractual SLAs, and denial probability.
    
- AI-generated summaries of payer correspondence with recommended next actions.
    
- Robotic Process Automation (RPA) for retrieving claim updates from legacy payer portals lacking API integration.
    
- Automated escalation workflows based on configurable payer-specific turnaround rules.
    
- Predictive dashboards forecasting expected reimbursement cash flow from active claims.
    
- Continuous analytics comparing payer performance, turnaround times, and approval trends across insurers.
    
- AI-assisted workload distribution ensuring balanced assignment of follow-up activities among claims management staff.
    

---

# 20. Enterprise Design Note

**Claim Status Tracking** is an **enterprise Revenue Cycle Management capability** responsible for monitoring the lifecycle of submitted insurance claims until financial closure. It owns claim status visibility, milestone tracking, SLA monitoring, follow-up orchestration, and lifecycle reporting. It **does not** validate claims, adjudicate reimbursement decisions, post payments, or manage appeals.

Ownership is intentionally separated across enterprise services:

- **Claim Submission Management** owns claim packaging, transmission, acknowledgment capture, and initial submission.
    
- **Claim Status Tracking** owns monitoring of payer responses, lifecycle status updates, aging analysis, follow-up coordination, and escalation management.
    
- **Payment Posting Service** owns recording of remittance advice and financial settlements after payer payment.
    
- **Denial Management Service** owns investigation and resolution of denied or partially denied claims.
    
- **Appeal Management Service** owns formal payer appeal workflows for disputed adjudications.
    
- **Insurance Management Service** maintains payer master data, contracts, and communication channels.
    
- **Revenue Cycle Management Service** coordinates the end-to-end financial lifecycle across submission, tracking, adjudication, payment, denial, appeal, and closure.
    

### FHIR Resources

- **Claim** – Insurance claim whose lifecycle is being tracked.
    
- **ClaimResponse** – Payer acknowledgments, adjudication updates, and reimbursement decisions.
    
- **Coverage** – Insurance policy supporting the claim.
    
- **Encounter** – Clinical encounter associated with the claim.
    
- **Communication** – Correspondence between the hospital and payer.
    
- **Task** – Follow-up, escalation, and information request activities.
    
- **DocumentReference** – Supporting documents submitted during claim processing.
    
- **PaymentNotice** – Notification of payment initiation or completion.
    
- **PaymentReconciliation** – Reconciliation of payer remittances against submitted claims.
    
- **Provenance** – Complete audit trail of all claim status updates, communications, and tracking activities.