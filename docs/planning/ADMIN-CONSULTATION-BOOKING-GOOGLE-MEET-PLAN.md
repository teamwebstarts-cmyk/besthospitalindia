# Best Hospital India — Admin Consultation Booking & Google Meet Integration Plan

**Document status:** Proposed implementation plan (not implemented)  
**Prepared:** 30 November 2026  
**Repository:** `teamwebstarts-cmyk/besthospitalindia`  
**Scope owner:** Best Hospital India website owner / master admin

---

## 1. Executive decision

Build a **single, central consultation-booking flow** inside Best Hospital India.

Every patient books a consultation with the **website owner / central admin**. Patients do **not** choose a doctor, hospital, clinic, or individual specialist. The website collects the consultation category/speciality and the patient's problem so the admin knows what the enquiry is about.

The admin may handle the consultation personally or assign it to an authorised team member. This assignment happens internally in the admin dashboard; it is not a patient-facing provider-selection step.

### Recommended stack

| Responsibility | Recommended component |
|---|---|
| Public booking experience | Existing Best Hospital India website |
| Booking and availability UI | Custom module in the existing website |
| Appointment records / slot locking | Existing backend + MongoDB (verify production readiness first) |
| Admin operations | Existing Admin Dashboard, extended |
| Calendar event and schedule | Google Calendar API |
| Video meeting | Google Meet link created with the Calendar event |
| Spoken translation | Google Meet Speech Translation |
| Booking and reminder emails | Existing Resend/Nodemailer mail pipeline |
| Hosting | Existing Vercel deployment |

**Do not add SuiteDash or Cal.com for this scope.** The site already has its own dashboard and data model. Another booking/CRM product would create a second place for the client to manage appointments.

---

## 2. Important distinction from the current MVP

The repository's current README describes the existing preview as a demo build: appointment requests are stored in browser localStorage, and production database persistence, real scheduling, email/SMS delivery and cross-device sync are not yet established.

The existing planning documents also describe patient enquiries/leads and routing to the master admin / city desk. That enquiry flow is not the same thing as a confirmed, time-slot-based video consultation.

This document defines a **new scheduled online consultation module**. It must not silently convert the existing hospital/doctor profile enquiry flow into provider bookings.

- Keep the existing patient enquiry / lead workflow intact unless the product owner separately approves a change.
- For this new consultation module, every booking belongs to the central admin account.
- Do not create doctor/hospital selection, provider calendars, or provider-side appointment dashboards for this module.
- Reuse the existing speciality/problem fields if they are already present and suitable. Verify the actual form before reusing; do not duplicate fields unnecessarily.

---

## 3. Actors and responsibilities

| Actor | Responsibility |
|---|---|
| Patient / website visitor | Submits consultation details, chooses an available slot, receives the meeting link and joins the call |
| Website owner / master admin | Owns the central availability calendar, sees all bookings, handles or assigns consultations |
| Assigned handler (optional) | An admin-authorised team member who conducts a particular consultation after assignment |
| Website backend | Validates slots, creates appointment records, creates Calendar events, stores Meet links and triggers emails |
| Google Workspace account | Owns the central consultation calendar and creates eligible Meet meetings |

**Patient-facing rule:** the booking page must say that the consultation is with the Best Hospital India consultation team / central consultation desk. It must not imply that a selected doctor or hospital is being booked.

---

## 4. Patient journey — end-to-end

### 4.1 Patient flowchart

```mermaid
flowchart TD
    A[Patient opens Best Hospital India] --> B[Online Consultation page]
    B --> C[Choose consultation category / speciality]
    C --> D[Describe question or medical concern]
    D --> E[Enter patient contact details]
    E --> F[Choose preferred language]
    F --> G[Choose date and available time]
    G --> H[Review details and timezone]
    H --> I[Accept privacy / consultation notice]
    I --> J[Confirm booking]
    J --> K{Slot still available?}
    K -- No --> L[Show refreshed available slots]
    L --> G
    K -- Yes --> M[Create appointment in MongoDB]
    M --> N[Create Google Calendar event + Meet request]
    N --> O{Meet link ready?}
    O -- No --> P[Keep event in provisioning state and retry/check]
    P --> O
    O -- Yes --> Q[Save Meet URL and confirm appointment]
    Q --> R[Email patient and admin/assigned handler]
    R --> S[Patient joins from email or dashboard]
    S --> T[Consultation in Google Meet]
    T --> U[Admin marks completed]
```

### 4.2 Patient-facing booking page

Recommended page content and sequence:

1. **Consultation type / speciality** — reuse the existing field if already implemented.
2. **Your question / problem** — reuse the existing free-text field if suitable.
3. **Patient details** — full name, email, phone (only if required), country.
4. **Preferred language** — e.g. English, Hindi, French. This is a preference for the meeting, not a guarantee of a human interpreter.
5. **Date and available time** — only slots generated from the central admin availability.
6. **Timezone** — detect automatically, allow the patient to change it, and clearly show both local time and India time.
7. **Review and confirm** — show date, time, timezone, duration, consultation desk wording and cancellation/reschedule policy.
8. **Confirmation** — show booking reference and explain that the meeting link will arrive by email once ready.

Do not show:
- Doctor cards or doctor selection.
- Hospital / clinic selection.
- “Choose your specialist” as a provider-selection step.
- Multiple provider calendars.

### 4.3 Example slot presentation

```text
Online consultation with Best Hospital India

Consultation: General medical enquiry
Speciality: Cardiology
Your question: [Patient's submitted query]

Date: 5 December 2026
Available times (shown in your timezone):
[10:00 AM] [10:30 AM] [11:00 AM] [12:00 PM]

Your timezone: Europe/Paris
India time: 10:00 AM IST (shown beside selected slot)

[Review booking]  [Confirm booking]
```

The actual slot list must come from the backend. The frontend must never invent or independently calculate bookable slots.

---

## 5. Admin journey and dashboard

### 5.1 Admin flowchart

```mermaid
flowchart TD
    A[Admin signs in] --> B[Consultation Management]
    B --> C[View all bookings]
    C --> D[Open booking details]
    D --> E[Review patient details, speciality and query]
    E --> F{Who will handle it?}
    F -- Website owner --> G[Keep owner as handler]
    F -- Team member --> H[Assign authorised handler]
    G --> I[Open meeting details]
    H --> I
    I --> J[View / copy Google Meet link]
    J --> K[Conduct consultation]
    K --> L[Mark completed]
    C --> M[Reschedule or cancel]
    M --> N[Update Calendar event and notify participants]
```

### 5.2 Admin dashboard fields

| Field | Purpose |
|---|---|
| Booking reference | Unique internal ID |
| Patient name / email / phone | Contact information |
| Country and timezone | Local-time communication |
| Consultation type / speciality | Categorisation |
| Patient question | Context for the consultation |
| Preferred language | Language preference |
| Scheduled date/time | Display in admin timezone and patient timezone |
| Handler | Website owner by default; optional authorised team member |
| Appointment status | Pending, Confirmed, Rescheduled, Cancelled, Completed, Failed |
| Calendar event ID | Link to the Google Calendar event |
| Meet URL | Join/copy link |
| Email delivery status | Sent / failed / retry required |

### 5.3 Availability management

The admin needs one central availability screen:

- Set weekly working days and time ranges.
- Set consultation duration (initial recommendation: 30 minutes; client can change it).
- Set buffer between appointments (initial recommendation: 10 minutes).
- Block holidays, breaks and one-off unavailable dates.
- Set minimum advance notice and maximum booking window.
- View upcoming appointments and remaining free slots.

For the first release, use **one central consultation calendar**. The website owner manages availability. Team-member assignment is an internal handling decision; it does not create a separate public calendar or a new patient booking destination.

If a team member is assigned, add that person to the Calendar event as an attendee. The central Workspace account remains the event organiser. Test the exact permissions and guest-joining behaviour before production.

---

## 6. Google Calendar and Google Meet integration

### 6.1 Integration flow

```mermaid
sequenceDiagram
    participant P as Patient Website
    participant B as Best Hospital Backend
    participant DB as MongoDB
    participant G as Google Calendar API
    participant M as Google Meet
    participant E as Resend
    participant A as Admin / Handler

    P->>B: Submit selected slot + patient details
    B->>DB: Atomically reserve slot and create appointment
    DB-->>B: Appointment reference
    B->>G: Create event + conferenceData.createRequest
    G-->>B: Event ID / conference creation status
    B->>G: Check event until conference details are ready
    G-->>B: Meet URL
    B->>DB: Save event ID, Meet URL, confirmed status
    B->>E: Send patient confirmation
    B->>E: Send admin/handler notification
    E-->>P: Confirmation + Meet link
    E-->>A: Booking details + Meet link
    A->>M: Join scheduled meeting
    P->>M: Join scheduled meeting
```

### 6.2 How the Meet link is created

Use the **Google Calendar API**, not a separate video-provider product:

- Create a Calendar event using the dedicated consultation Workspace account.
- Include patient email and admin/assigned-handler email as attendees.
- Include start and end times with an explicit timezone.
- Request a Meet conference using `conferenceData.createRequest`.
- Send the request with `conferenceDataVersion=1`.
- Check the event until conference creation is complete.
- Save the returned `hangoutLink` / conference entry point in the appointment record.
- Only send the final confirmed email after the meeting link is available.

Conference creation can be asynchronous. The backend must not assume the Meet URL exists immediately after the first API response.

**Calendar event privacy:** use a generic title such as “Best Hospital India — Online Consultation” and the booking reference. Do not put detailed symptoms, medical history, reports or other sensitive patient data in the Google Calendar title or description.

Official guide: [Google Calendar API — Create events](https://developers.google.com/workspace/calendar/api/guides/create-events).

### 6.3 Google account and authorisation

Recommended setup:

- Create/use one dedicated Workspace account, e.g. `consultations@besthospitalsindia.com`.
- The client owns the account and completes the Google sign-in/consent flow.
- Create a Google Cloud project owned by the client (or explicitly transferred/managed under an agreed ownership arrangement).
- Enable Google Calendar API.
- Configure OAuth consent and an OAuth web client.
- Register the exact production callback URL and development callback URL.
- Store client ID, client secret and refresh token only in server-side environment variables / secret storage.
- Never expose OAuth secrets or refresh tokens in frontend code or Git.

For a single calendar owned by a user, OAuth is the simplest initial integration. Do not introduce domain-wide delegation or a service account unless a verified Workspace administrator use case requires it.

### 6.4 Calendar event ownership and meeting access

The dedicated Workspace account is the meeting organiser and eligible host. Patient and assigned handler are attendees. Google states that Speech Translation is available to meeting participants, including guests from other domains, when the scheduled meeting is organised by an eligible Workspace user. Verify this in a real external-patient test before launch.

---

## 7. Speech Translation — Hindi / English / French

Google Meet Speech Translation supports Hindi, English and French in its current language list.

Expected example:

| Person | Speaks | Wants to hear |
|---|---|---|
| Patient | French | Hindi or English |
| Admin / handler | Hindi or English | French |

Important operating details:

- The meeting organiser must have an eligible plan for a scheduled meeting.
- Each participant enables Speech Translation and consents to translating their speech.
- Translations are delivered with a delay of a few seconds; this is not instantaneous simultaneous interpretation.
- Business Standard and Business Plus currently have a 90-minute Speech Translation limit per meeting.
- Google says audio is not saved and voice models are not trained on the participant's voice.
- Real-time translation can contain errors. Do not rely on it alone for diagnosis, medicine names, dosage or other critical medical instructions. Confirm critical details in writing or with a qualified human interpreter.

Participant steps in Meet:
1. Join the meeting.
2. Open Captions & translation.
3. Select **Translate speech**.
4. Choose the language to hear.
5. Enable **Translate me** if they want their speech translated for others.
6. Accept the translation prompt / consent.

The website cannot guarantee that this control is enabled automatically. Explain the steps in the confirmation email / pre-meeting instructions.

Official guide: [Google Meet — Use Speech Translation](https://support.google.com/meet/answer/16221730).

---

## 8. Appointment lifecycle and system rules

### 8.1 Status model

```mermaid
stateDiagram-v2
    [*] --> SlotChecking
    SlotChecking --> Provisioning: Slot reserved
    SlotChecking --> SlotUnavailable: Conflict
    SlotUnavailable --> [*]
    Provisioning --> Confirmed: Calendar event + Meet link ready
    Provisioning --> IntegrationFailed: Calendar / Meet error
    IntegrationFailed --> Provisioning: Retry succeeds
    IntegrationFailed --> NeedsAdminAction: Retry limit reached
    NeedsAdminAction --> Confirmed: Admin resolves
    Confirmed --> Rescheduled: New slot saved
    Rescheduled --> Confirmed: Updated event and link verified
    Confirmed --> Cancelled
    Rescheduled --> Cancelled
    Confirmed --> Completed
    Rescheduled --> Completed
    Cancelled --> [*]
    Completed --> [*]
```

### 8.2 Essential backend rules

- Store all timestamps in UTC; retain the IANA timezone (e.g. `Asia/Kolkata`, `Europe/Paris`) used for display.
- Show the patient their local time and the corresponding India time before confirmation.
- Use an atomic database operation / unique slot constraint to prevent two patients booking the same slot.
- Re-check slot availability on the server at confirmation time.
- Use an idempotency key for booking creation and Calendar event creation to avoid duplicate events on retries.
- Store Google event ID, calendar ID, Meet URL, handler ID, email status and timestamps.
- Do not mark a booking Confirmed until the event and Meet URL are ready.
- If Google is temporarily unavailable, retain a recoverable appointment state and alert admin; do not silently lose the booking.
- On reschedule, update the existing Calendar event where possible, re-check availability and notify both parties.
- On cancellation, cancel/update the Calendar event and send cancellation notices.
- Use a background job/cron for reminders; do not rely on the patient's browser remaining open.
- Protect admin endpoints with existing authentication and server-side role checks.

### 8.3 Suggested MongoDB appointment record

```json
{
  "bookingReference": "BHI-CONS-10001",
  "type": "central_consultation",
  "patient": {
    "name": "Patient Name",
    "email": "patient@example.com",
    "phone": null,
    "country": "France",
    "timezone": "Europe/Paris",
    "preferredLanguage": "fr"
  },
  "consultation": {
    "category": "medical_consultation",
    "speciality": "Cardiology",
    "query": "Patient-provided question"
  },
  "handler": {
    "type": "admin",
    "userId": "master-admin-id"
  },
  "schedule": {
    "startUtc": "2026-12-05T04:30:00.000Z",
    "endUtc": "2026-12-05T05:00:00.000Z",
    "displayTimezone": "Europe/Paris"
  },
  "meeting": {
    "provider": "google_meet",
    "calendarEventId": null,
    "meetUrl": null,
    "status": "provisioning"
  },
  "status": "provisioning",
  "email": {
    "patientConfirmation": "pending",
    "handlerNotification": "pending"
  },
  "createdAt": "2026-11-30T00:00:00.000Z",
  "updatedAt": "2026-11-30T00:00:00.000Z"
}
```

This is an illustrative schema, not a claim that these fields already exist in the current database.

---

## 9. Email notifications

Use the existing mail sender / Resend integration if it is already configured and verified. Avoid introducing another email provider.

| Trigger | Patient | Admin / handler |
|---|---:|---:|
| Booking confirmed | Confirmation + Meet link | New booking + Meet link |
| Booking needs admin action | Optional receipt / status notice | Action required |
| 24-hour reminder | Yes | Yes |
| 1-hour reminder | Yes | Yes |
| Rescheduled | Updated date/time/link | Updated date/time/link |
| Cancelled | Cancellation notice | Cancellation notice |
| Completed | Optional follow-up | Status update |

Email content should contain only the minimum information needed. Prefer booking reference, time, timezone, consultation desk contact and Meet URL. Do not include detailed health information in the subject line.

**Resend Free limit:** 3,000 emails/month and 100 emails/day. A booking with patient + admin notices and two reminders can consume several email sends. Monitor daily volume. Upgrade only if actual traffic exceeds the free tier.

---

## 10. Exact third-party pricing (checked 30 November 2026)

### 10.1 Google Workspace — required paid subscription for Speech Translation

Official India pricing currently displays:

| Billing choice | Business Standard price | Billing commitment |
|---|---:|---|
| Annual commitment, billed monthly | **₹864 per user/month** | One-year commitment |
| Flexible monthly billing | **₹1,040 per user/month** | Month-to-month |

Business Standard includes Google Meet, Calendar, business email, 150-participant meetings and recording. Speech Translation is available on Business Standard with a 90-minute limit per meeting.

For this design, start with **one dedicated consultation account**. One user licence is sufficient for the central host account; patients do not need Workspace licences to join as guests. If the assigned handler needs their own managed Workspace identity and calendar ownership, assess additional licences separately.

**Estimated required subscription: ₹864/month on annual commitment, or ₹1,040/month flexible, before applicable taxes.**

Official pricing: [Google Workspace India — Business plans](https://workspace.google.com/intl/en_in/business/).

### 10.2 Google Calendar API

| Usage mode | Price |
|---|---:|
| Standard Tier | **₹0** |
| Higher quotas / Scaled Tier | Usage-based billing rules apply |

As of 30 November 2026, Standard Tier is no-cost with published quotas. Google says Standard Tier usage does not create a Google Cloud bill. Scaled Tier billing for supported Workspace REST APIs starts on 1 April 2027 and only applies after daily no-charge allowances are exceeded. Do not opt into Scaled Tier for this normal booking workload unless quota evidence shows it is necessary.

Calendar API requests are currently in Google's Plus billing bucket for Scaled Tier. The daily no-charge allowance published for Calendar REST API is 1,000,000 requests per billing account. Standard Tier remains the recommended choice for this project.

Official references:
- [Google Workspace API pricing and billing tiers](https://developers.google.com/workspace/guides/quota-pricing)
- [Google Calendar API quotas](https://developers.google.com/workspace/calendar/api/guides/quotas)

### 10.3 Google Meet and Speech Translation

| Item | Additional price |
|---|---:|
| Meet link generated through Calendar event | ₹0 separate per-link fee |
| Meet video meeting | Included in Workspace subscription |
| Speech Translation | Included for eligible plan; no separate add-on listed |
| Speech Translation limit | 90 minutes per meeting on Business Standard |

The Workspace licence is the cost-bearing item. Do not add a separate Meet subscription or a separate translation API to this proposed design.

Official feature eligibility: [Google Meet Speech Translation](https://support.google.com/meet/answer/16221730).

### 10.4 Resend email

| Plan | Price | Included volume | Daily limit |
|---|---:|---:|---:|
| Free | **US$0/month** | 3,000 emails/month | 100/day |
| Pro | **US$20/month** | 50,000 emails/month | No daily limit |
| Scale | **US$90/month** | 100,000 emails/month | No daily limit |

Pro overage shown by Resend: US$0.90 per additional 1,000 emails. Resend bills in USD; the INR amount depends on the card/bank exchange rate and taxes at billing time. Start with Free if the existing account/domain is configured and sending volume is within limits.

Official pricing: [Resend pricing](https://resend.com/pricing).

### 10.5 Existing infrastructure

| Component | Incremental subscription cost for this feature |
|---|---:|
| Existing Vercel project | ₹0 additional assumed; verify current plan/usage |
| Existing MongoDB deployment | ₹0 additional assumed; verify current plan/usage |
| Existing Resend account | ₹0 additional if Free quota is sufficient |
| Custom development | Not a SaaS subscription; implementation effort is separate |

No hosting plan or database plan price is asserted here because the repository/account's current paid tier and usage were not verified.

### 10.6 Monthly operating-cost examples

**Scenario A — recommended initial setup**

| Item | Monthly recurring amount |
|---|---:|
| 1 Google Workspace Business Standard user, annual commitment | ₹864 |
| Calendar API Standard Tier | ₹0 |
| Google Meet / Speech Translation additional fee | ₹0 |
| Resend Free | ₹0 |
| Existing hosting/database | Existing bill; not included |
| **Known incremental total** | **₹864/month + applicable tax** |

**Scenario B — flexible Google Workspace billing**

| Item | Monthly recurring amount |
|---|---:|
| 1 Google Workspace Business Standard user, flexible | ₹1,040 |
| Calendar API Standard Tier | ₹0 |
| Google Meet / Speech Translation additional fee | ₹0 |
| Resend Free | ₹0 |
| Existing hosting/database | Existing bill; not included |
| **Known incremental total** | **₹1,040/month + applicable tax** |

**Scenario C — if Resend Pro becomes necessary**

| Item | Monthly recurring amount |
|---|---:|
| Workspace annual-commitment monthly rate | ₹864 |
| Resend Pro | US$20 |
| Calendar API Standard Tier | ₹0 |
| Meet / Speech Translation additional fee | ₹0 |
| **Known incremental total** | **₹864 + US$20/month + applicable tax** |

These are recurring vendor charges only. They do not include one-time implementation/development fees, current Vercel/MongoDB bills, domain/mailbox charges not already covered, or applicable taxes.

---

## 11. Configuration checklist

### Client must provide / approve

- [ ] Confirm the central consultation account email (recommended: `consultations@besthospitalsindia.com`).
- [ ] Create or approve one Google Workspace Business Standard account.
- [ ] Confirm the account can sign in and access Google Calendar / Meet.
- [ ] Approve the website's OAuth consent and grant Calendar access.
- [ ] Confirm default consultation duration, buffer and booking window.
- [ ] Confirm who can be assigned as an internal handler.
- [ ] Confirm patient-facing cancellation/reschedule policy.
- [ ] Confirm supported consultation languages and the translation disclaimer.
- [ ] Confirm sender identity and that Resend domain verification is complete.

### Developer must configure

- [ ] Google Cloud project owned/controlled by client.
- [ ] Google Calendar API enabled.
- [ ] OAuth consent screen and web OAuth client.
- [ ] Production and development redirect URIs.
- [ ] Server-side OAuth token storage and refresh.
- [ ] Calendar event creation with Meet conference request.
- [ ] Conference status polling/retry.
- [ ] MongoDB appointment persistence and unique slot protection.
- [ ] Central admin availability and slot generation.
- [ ] Admin appointment list/detail/actions.
- [ ] Optional internal handler assignment.
- [ ] Resend templates and delivery status logging.
- [ ] Background reminder job.
- [ ] Reschedule/cancel event synchronisation.
- [ ] Timezone and daylight-saving tests.
- [ ] Monitoring and admin error alerts.

### Environment variables (illustrative names)

Do not commit real secrets.

```env
GOOGLE_CLIENT_ID=
GOOGLE_CLIENT_SECRET=
GOOGLE_REDIRECT_URI=
GOOGLE_REFRESH_TOKEN=
GOOGLE_CALENDAR_ID=primary

RESEND_API_KEY=
MAIL_FROM=Best Hospital India <info@besthospitalsindia.com>
APP_BASE_URL=https://besthospitalsindia.com
```

Final variable names must match the implementation. Store production secrets in Vercel environment settings, not in source control.

---

## 12. Implementation phases

| Phase | Deliverables | Completion criteria |
|---|---|---|
| 0. Current-state audit | Verify existing form fields, auth, database, mail sender, admin UI and deployment | Written map of reusable code vs missing production pieces |
| 1. Booking foundation | Central availability, slot API, patient booking UI, MongoDB record, duplicate-slot protection | Two users cannot reserve the same slot |
| 2. Admin management | All bookings, details, status, handler assignment, availability, reschedule/cancel | Admin can operate bookings without external SaaS |
| 3. Google integration | OAuth, Calendar event, Meet creation, URL persistence | Confirmed booking has a working Meet URL |
| 4. Email automation | Confirmation, admin notice, reminders, cancellation/reschedule notices | Both sides receive correct messages once |
| 5. International readiness | Local timezone display, language preference, translation guide and consent notice | India/France test passes in both directions |
| 6. Production release | Security review, logs, retry handling, backup and acceptance tests | No demo/localStorage-only booking path remains in production |

Do not estimate development hours until Phase 0 verifies the actual codebase and existing integrations.

---

## 13. Acceptance test checklist

### Booking and slot safety
- [ ] Patient can book without selecting a doctor or hospital.
- [ ] Speciality and problem/query are captured.
- [ ] Patient sees the correct local timezone and India time.
- [ ] A past slot cannot be booked.
- [ ] Two simultaneous requests for the same slot cannot both succeed.
- [ ] Refreshing or retrying does not create duplicate bookings.

### Admin operations
- [ ] New booking appears in the central admin dashboard.
- [ ] Admin can view the patient query and contact details.
- [ ] Default handler is the central admin.
- [ ] Admin can assign an authorised handler.
- [ ] Admin can reschedule/cancel and both parties are notified.

### Google integration
- [ ] Calendar event is created in the central consultation calendar.
- [ ] Meet URL is generated and saved.
- [ ] Patient can join as an external guest.
- [ ] Admin/assigned handler can join.
- [ ] Calendar event does not expose detailed medical information.

### Email and reminders
- [ ] Patient receives one confirmation email with the correct time and Meet link.
- [ ] Admin/handler receives the booking notice.
- [ ] Reminders send at the configured times.
- [ ] Failed email delivery is logged and retryable.
- [ ] Cancellation and rescheduling notices are accurate.

### Translation and safety
- [ ] Hindi ↔ French is tested with real external accounts/devices.
- [ ] Both participants can enable Speech Translation.
- [ ] The few-seconds delay and possible translation errors are explained.
- [ ] No promise is made that AI translation is a certified medical interpreter.
- [ ] No meeting recording is enabled by default.

---

## 14. Explicitly out of scope

- Patient choosing a doctor or hospital.
- Doctor/hospital appointment calendars.
- Provider-side booking dashboards for this central consultation module.
- SuiteDash or Cal.com subscription/integration.
- Custom video conferencing infrastructure.
- Custom speech-to-speech translation engine.
- Automatic medical diagnosis or treatment recommendations.
- Meeting recording by default.
- Payment collection (unless separately approved and scoped).

---

## 15. Final recommendation

Implement one custom consultation-booking module in Best Hospital India, backed by MongoDB and the existing admin dashboard. Use one client-owned Google Workspace Business Standard account as the central Calendar/Meet organiser. Use the Calendar API to create the event and Meet link, and the existing Resend mail pipeline for notifications.

**Expected known incremental recurring vendor cost at launch: ₹864/month + applicable tax**, assuming annual-commitment Business Standard, Resend Free, and the existing Vercel/MongoDB plans have sufficient capacity. Flexible Workspace billing is ₹1,040/month + applicable tax. Revisit Resend Pro only if email volume requires it.

This is a planning document. No booking code, Google credentials, OAuth connection, production configuration, or live booking workflow is changed by adding this document.

---

## Official references

1. [Google Workspace India pricing](https://workspace.google.com/intl/en_in/business/)
2. [Google Meet Speech Translation — languages, eligible plans and usage limits](https://support.google.com/meet/answer/16221730)
3. [Google Calendar API — Create events and conference data](https://developers.google.com/workspace/calendar/api/guides/create-events)
4. [Google Workspace API pricing and billing tiers](https://developers.google.com/workspace/guides/quota-pricing)
5. [Google Calendar API quotas](https://developers.google.com/workspace/calendar/api/guides/quotas)
6. [Resend pricing](https://resend.com/pricing)
