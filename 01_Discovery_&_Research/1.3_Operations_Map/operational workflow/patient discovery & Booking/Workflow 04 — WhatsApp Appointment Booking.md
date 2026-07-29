# 1. Workflow Overview

## Purpose

The WhatsApp Appointment Booking workflow enables patients to discover healthcare services, search for doctors, schedule appointments, receive confirmations, make payments, and communicate with the hospital through WhatsApp. The workflow may be fully automated using a chatbot, partially assisted by AI, or handed over to a live customer support agent when required.

This workflow provides a familiar, low-friction communication channel that increases accessibility, reduces call center workload, and supports 24×7 patient engagement.

---

# 2. Business Objectives

- Provide appointment booking through a widely used messaging platform.
- Reduce dependency on phone calls and hospital visits.
- Enable 24×7 self-service appointment booking.
- Improve patient accessibility and convenience.
- Reduce operational costs through chatbot automation.
- Increase appointment conversion rates.
- Maintain centralized patient records.
- Support seamless escalation to human agents when needed.
- Improve patient engagement through conversational interactions.
- Deliver a consistent omnichannel booking experience.

---

# 3. Workflow Trigger

The workflow begins when a patient initiates a conversation with the hospital's verified WhatsApp Business account.

Possible triggers include:

- Patient sends a message to the hospital.
- Patient clicks a WhatsApp link on the hospital website.
- Patient scans a QR code.
- Patient responds to a reminder message.
- Patient selects "Book Appointment" from the WhatsApp menu.
- Patient is redirected from a chatbot campaign.
- Follow-up appointment invitation.

---

# 4. Actors

## Primary Actor

- Patient

---

## Supporting Actors

- AI Chatbot
- Live Customer Support Agent (optional)
- WhatsApp Business API
- Notification Service
- Appointment Management System
- Hospital Information System (HIS)
- Electronic Medical Record (EMR/EHR)
- CRM
- Payment Gateway
- Doctor Scheduling System

---

## Administrative Actors

- Hospital Administrator
- Customer Support Supervisor
- IT Administrator

---

# 5. Preconditions

- Hospital WhatsApp Business account is active.
- WhatsApp Business API is operational.
- Chatbot flows are configured.
- Appointment schedules are available.
- Patient database is accessible.
- Notification services are operational.
- Payment gateway is available.
- Human agent escalation is available (if configured).

---

# 6. Inputs

## Patient Information

- Mobile Number (from WhatsApp)
- Full Name
- UHID (if available)
- Date of Birth
- Gender
- Email Address (optional)

---

## Appointment Details

- Hospital / Branch
- Department
- Specialty
- Preferred Doctor
- Consultation Type
- Visit Type
- Preferred Date
- Preferred Time

---

## Clinical Information

- Chief Complaint
- Symptoms (optional)
- Referral Details (optional)
- Previous Medical Records (optional)

---

## Payment Information

- Consultation Fee
- Insurance Details
- Corporate Coverage
- Payment Method

---

# 7. High-Level Workflow

Patient starts WhatsApp conversation

↓

Chatbot greets patient

↓

Identify booking intent

↓

Verify patient identity

↓

Search existing patient

↓

Collect appointment requirements

↓

Display available doctors and slots

↓

Patient selects appointment

↓

Collect payment (if applicable)

↓

Create appointment

↓

Send confirmation

↓

Share directions and reminders

↓

Workflow completed

---

# 8. Detailed Process Steps

### Step 1

Patient sends a message to the hospital's WhatsApp Business account.

Examples:

- "Book appointment"
- "Need to see a doctor"
- "Consultation"
- "Follow-up"

---

### Step 2

The chatbot welcomes the patient and presents quick reply options such as:

- Book Appointment
- Reschedule Appointment
- Cancel Appointment
- View Upcoming Appointment
- Contact Support

---

### Step 3

The chatbot verifies the patient's identity using:

- Mobile Number
- OTP (if required)
- UHID
- Date of Birth

If no patient record exists, a new patient registration process begins.

---

### Step 4

The chatbot collects consultation requirements:

- Hospital / Branch
- Department
- Specialty
- Preferred Doctor
- Reason for Visit
- Preferred Date
- Preferred Time

---

### Step 5

The appointment system retrieves available doctors and time slots.

The chatbot displays the options using interactive buttons or lists.

---

### Step 6

The patient selects a preferred doctor and appointment slot.

The system temporarily reserves the slot while confirmation is completed.

---

### Step 7

If payment is required:

- Generate a secure payment link.
- Share the link via WhatsApp.
- Verify payment completion.

---

### Step 8

The appointment is confirmed.

The system generates:

- Appointment ID
- Confirmation Number
- Queue Reference (if applicable)

---

### Step 9

The chatbot sends:

- Appointment confirmation
- Date and time
- Doctor details
- Hospital address with map link
- Arrival instructions
- Documents to carry
- Cancellation and rescheduling options

---

### Step 10

If the chatbot cannot complete the request, the conversation is transferred to a live customer support agent with the chat history preserved.

Workflow completed.

---

# 9. Decision Points

- Existing patient or new patient?
- AI chatbot can resolve the request?
- Escalation to human agent required?
- Preferred doctor available?
- Alternative slot accepted?
- Advance payment required?
- Payment successful?
- Insurance accepted?
- Referral required?
- Appointment within booking window?

---

# 10. Business Rules

- WhatsApp mobile number may be used as the primary identifier.
- Patient identity must be verified before accessing sensitive information.
- Double booking is not allowed.
- Appointment slots are allocated in real time.
- Human agent takeover should preserve conversation context.
- Payment confirmation must be received before confirming appointments if advance payment is mandatory.
- All conversations should be securely logged for audit and compliance.

---

# 11. Exception Scenarios

- Patient stops responding.
- Invalid mobile number.
- OTP verification fails.
- No appointment slots available.
- Preferred doctor unavailable.
- Payment failure.
- WhatsApp API outage.
- Chatbot cannot understand the request.
- Escalation queue unavailable.
- Notification delivery failure.

---

# 12. Outputs

Successful completion generates:

- Appointment Record
- Appointment ID
- Updated Patient Record (if applicable)
- WhatsApp Conversation Log
- CRM Interaction Record
- Payment Record (if applicable)
- Audit Log
- Notification Record

---

# 13. Systems Involved

- WhatsApp Business API
- Conversational AI Platform
- CRM
- Appointment Management System
- Hospital Information System (HIS)
- EMR/EHR
- Doctor Scheduling System
- Notification Service
- Payment Gateway
- Analytics Platform
- Audit Service

---

# 14. Documents Generated

- Appointment Confirmation
- Payment Receipt (if applicable)
- Chat Transcript
- Audit Record

---

# 15. Notifications

### Patient

- Appointment Confirmation
- Payment Link
- Payment Confirmation
- Appointment Reminder
- Queue Updates (if applicable)
- Reschedule Notification
- Cancellation Notification
- Follow-up Reminder

### Hospital

- Doctor Notification
- Reception Dashboard Update
- CRM Activity Update
- Support Agent Notification (if escalated)

---

# 16. KPIs

- WhatsApp Booking Volume
- Conversation Completion Rate
- Chatbot Resolution Rate
- Human Escalation Rate
- Appointment Conversion Rate
- Average Conversation Time
- Payment Completion Rate
- Customer Satisfaction (CSAT)
- Response Time
- Drop-off Rate

---

# 17. Pain Points (Current State)

- Patients struggle to navigate complex chatbot menus.
- Incomplete conversations leading to abandoned bookings.
- Lack of context when transferring from chatbot to human agents.
- Delayed responses during high chat volumes.
- Difficulty handling multilingual conversations.
- Manual intervention for complex scheduling scenarios.
- Fragmented communication across channels.

---

# 18. UX Opportunities

- Natural language understanding for free-text appointment requests.
- Interactive cards, buttons, and list messages for doctor and slot selection.
- Persistent conversation history across devices.
- One-tap appointment confirmation and rescheduling.
- Smart doctor recommendations based on symptoms or past visits.
- Live agent takeover with full conversation context.
- Rich media support for maps, hospital directions, and preparation instructions.
- Multilingual conversational interface.
- Personalized quick actions based on previous appointments.
- Seamless integration with the hospital's patient portal.

---

# 19. Future Automation Opportunities

- AI-powered conversational booking using natural language.
- Symptom analysis to recommend the appropriate specialty.
- Voice message transcription and intent recognition.
- Predictive appointment suggestions based on patient history.
- Automated follow-up scheduling after consultations.
- AI-driven multilingual translation for patient interactions.
- Personalized health reminders and preventive care campaigns.
- Smart waitlist promotion through WhatsApp notifications.
- Automated collection of patient feedback after visits.
- Integration with wearable devices or health apps for proactive appointment recommendations.