# Dutch AI Voice Recruitment Agent

An automated candidate screening pipeline for a Dutch-speaking recruitment agency. A candidate applies through a form, gets a confirmation email, and receives an AI phone call (Vapi) that screens them in Dutch and books a follow-up call with the recruiter. The results are written back to Google Sheets, and the recruiter gets an email summary.

## How it works

```
Application form ─► Sheet row ─► Confirmation email
                                      │
                    Sheet trigger ─► Vapi AI call (Dutch)
                                      │
                       during call ─► Booking tool webhook ─► Google Calendar
                                      │
                       call ends ──► Update sheet ─► Email recruiter
```

| # | Workflow | What it does |
|---|---|---|
| 1 | **Application Form → Sheet → Confirmation Email** | n8n form collects name, email, phone, job and GDPR consent. It saves a new row to the *Submissions* sheet, sends the candidate a Dutch confirmation email through Gmail, and marks the row as *Call Status = Yes*. |
| 2 | **New Row → AI Call (Vapi)** | Checks the sheet every minute. For each new candidate marked for a call, it starts an outbound Vapi call with their name, email and job. Phone numbers are cleaned to international format (Belgian local numbers get +32). The Vapi Call ID is saved on the row. |
| 3 | **Booking Tool (Vapi)** | One webhook serves two Vapi tools. `checkAndBookAppointment` books the requested slot if it's free, otherwise it returns nearby free times. `getAvailableSlots` lists the free times for a date. It checks Google Calendar free/busy, respects working hours (Mon–Fri, 09:00–18:00, 30-minute slots, 1 hour minimum notice, Europe/Brussels) and creates the calendar event. |
| 4 | **Call Ended → Sheet + Recruiter** | Receives Vapi's end-of-call report and ignores every other event. It finds the candidate's row by Call ID and saves the call outcome, summary and screening answers. If the candidate actually spoke, it emails the recruiter. |

## Stack

n8n · Vapi (voice AI) · Google Sheets · Gmail · Google Calendar

## Setup

1. Import the four workflows into n8n.
2. Connect your own **Google Sheets**, **Gmail** and **Google Calendar** credentials.
3. Replace the placeholders:

| Placeholder | Where |
|---|---|
| `YOUR_VAPI_API_KEY` | Workflow 2, `Make a call from Vapi` (Authorization header) |
| `YOUR_VAPI_ASSISTANT_ID`, `YOUR_VAPI_PHONE_NUMBER_ID` | Workflow 2, request body |
| `YOUR_GOOGLE_SHEET_ID` | Sheet nodes in workflows 1, 2 and 4 |
| `YOUR_CALENDAR_ID` | Workflow 3, top of *Compute Availability* |
| `RECRUITER_EMAIL` | Workflow 4, recruiter email |

4. In Vapi, point the assistant's tools at workflow 3's `/book-appointment` webhook and its server URL (end-of-call report) at workflow 4's `/vapi-end-of-call` webhook.
5. To change working hours, slot length or timezone, edit the settings block at the top of *Compute Availability*.

> API keys, IDs, email addresses and test call data have been removed.
