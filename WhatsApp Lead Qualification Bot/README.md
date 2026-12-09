# WhatsApp Lead Qualification Bot (Real Estate)

A complete WhatsApp AI system for a real estate agency, built in n8n. It brings old leads back with WhatsApp outreach, qualifies buyers and sellers in their own language, scores every lead, shows buyers matching properties from the CRM, and books viewings and valuations in Microsoft Bookings. It also handles GDPR requests, rescheduling by email, voice-agent follow-ups and error alerts.

The assistant ("Ana") is set up for properties on Spain's Costa Blanca, but the prompts and mappings can be adapted to any agency.

## How it works

```
Old leads sheet ─► (1) Outreach template ─► Lead replies on WhatsApp
                                                     │
                                           (2) Main Router Agent
                       ┌─────────────────────────────┼─────────────────────────────┐
                LEAD_QUAL                       CONVERSATION                   VOICE_AGENT
        Lead Qualification Agent              Concierge Agent               Callback Agent
         ├─ (3) Lead Scoring                  ├─ RAG knowledge base          └─ call_request (Sheets)
         ├─ (5) Property Search (CRM)         ├─ (6) GDPR deletion
         ├─ (4) MS365 Booking                 └─ Human handoff (Teams)
         └─ (7) Seller preparation PDF

(8) Every message logged to Supabase     (9) Email replies → reschedule / cancel via (4)
(10) Any failure → Teams alert + log     (11) Missed voice calls → WhatsApp follow-up
(12) Google Drive docs → embeddings → Supabase knowledge base (used by the RAG tool)
```

## Workflows

| # | Workflow | What it does |
|---|---|---|
| 1 | **WhatsApp Outreach Agent** | Runs daily at noon (Spain time). Picks old leads marked *not sent* in a Google Sheet and sends them an approved WhatsApp template with *Buyer* / *Valuation* quick-reply buttons. It checks the delivery status and marks each row as sent. |
| 2 | **WhatsApp Agent – Main Router** | Webhook for incoming WhatsApp messages (text, buttons and voice). It ignores messages a human agent sent and resumes any pending flow, such as a post-viewing follow-up. Everything else goes to a router agent that picks one of three agents. **Lead Qualification:** asks for language preference and GDPR consent, then runs the buyer or seller questions one at a time without asking again for anything already answered, and confirms a summary. It then scores the lead, searches properties and books an appointment. **Concierge:** answers FAQs from a RAG knowledge base, handles GDPR deletion and hands off to a human in Teams. **Callback:** schedules phone callbacks and never guesses a time. |
| 3 | **Lead Scoring and Rating** | Scores the lead from 0–100 and gives it a star rating (⭐ to ⭐⭐⭐⭐⭐, half stars included) and a HOT / WARM / COLD category. It adds or updates the lead in Supabase and the Qualified Leads sheet, and creates separate buyer and seller records when someone wants both. |
| 4 | **MS365 Booking Agent** | AI booking agent on Microsoft Bookings (Graph API). It converts the timezone, checks for duplicate bookings, searches a 2-hour availability window, and books 30-minute buyer calls or 45-minute seller valuations. It can also reschedule or cancel, retries on 5xx errors, and notifies the sales team in Teams. |
| 5 | **Property Search** | Searches the Sooprema CRM API with HMAC-signed requests. It maps property types, cities and areas to CRM IDs, sorts the budget into fixed price bands, and drops sold or rented listings. It returns the best 3–5 matches with links. For budgets over €1M it offers private listings instead. |
| 6 | **GDPR Data Deletion** | Deletes the lead from Supabase and the leads sheet, then sends confirmation emails to the lead and the admin through Outlook. |
| 7 | **Send Property Preparation PDF** | Sends sellers a property-preparation guide on WhatsApp after their valuation is booked, or whenever they ask for it. |
| 8 | **Save Conversation History** | Logs every incoming and outgoing WhatsApp message to Supabase through an RPC function. The agents read this history so they keep context. |
| 9 | **Reschedule Appointments via Email** | Watches Outlook for replies to booking confirmation emails. An AI agent works out whether the lead wants to reschedule or cancel, asks for any missing date, time or timezone, calls the booking agent (4) and emails the result. Errors go to the sales team. |
| 10 | **Error Workflow** | Global error handler. Any failed execution is logged to a Google Sheet and posted to a Teams channel with the workflow name, the node that failed, the error message and an execution link. |
| 11 | **Voice Agent WhatsApp Follow-Up** | Every 20 minutes, finds leads the voice agent couldn't reach and sends them a WhatsApp template (*Buyer / Valuation / Schedule Voice Call / Opt Out*). It then checks delivery: numbers that can't be reached are marked as dead in the sheet and in Supabase. |
| 12 | **Knowledge Base Ingestion** | Runs every hour. Downloads every document in a Google Drive folder (FAQs, business info, service areas), tags it with the company ID, splits it into chunks, creates OpenAI embeddings and stores them in the Supabase `documents` table. The Concierge agent's RAG tool answers from this table. |

## Lead scoring model

Out of 100: budget and funding 33, timing 27, location and product fit 20, decision authority 10, language fit 10.
**HOT** is 60 or more, **WARM** 35–59, **COLD** under 35.

## Stack

n8n · WhatsApp Business API (WhatsAble / Notifyer) · OpenAI (GPT-4.1-mini, embeddings) · Supabase (Postgres, vector store, RPC) · Microsoft Bookings / Graph API · Microsoft Outlook · Microsoft Teams · Google Sheets · Sooprema CRM API

## Setup

1. Import all 12 workflows into n8n.
2. Connect your own credentials: WhatsAble, Google Drive, OpenAI, Supabase, Google Sheets, Microsoft Outlook, Microsoft Teams, and an OAuth2 credential for Microsoft Graph (Bookings and Teams).
3. Replace the placeholders:

| Placeholder | Used in |
|---|---|
| `YOUR_WHATSAPP_STATUS_API_BASE`, `YOUR_WHATSAPP_STATUS_API_TOKEN` | 1, 11 (message delivery status check) |
| `YOUR_OUTREACH_TEMPLATE_ID`, `YOUR_FOLLOWUP_TEMPLATE_ID` | 1, 11 (approved WhatsApp templates) |
| `YOUR_SUPABASE_SERVICE_ROLE_KEY`, `YOUR_PROJECT_REF` | 8 |
| `YOUR_COMPANY_ID` | 2, 3, 8, 11 (multi-tenant company filter) |
| `YOUR_SOOPREMA_API_KEY`, `YOUR_SOOPREMA_API_SECRET`, `YOUR_SOOPREMA_AGENCY_ID` | 5 |
| `YOUR_WEBSITE_DOMAIN` | 5 (property links) |
| `YOUR_BOOKINGS_BUSINESS_ID`, `YOUR_STAFF_MEMBER_ID`, `YOUR_BUYER_SERVICE_ID`, `YOUR_SELLER_SERVICE_ID` | 4 |
| `YOUR_LEADS_SHEET_ID`, `YOUR_OUTREACH_SHEET_ID`, `YOUR_ERROR_LOG_SHEET_ID` | Google Sheets nodes |
| `YOUR_TEAMS_TEAM_ID`, `YOUR_TEAMS_CHANNEL_ID`, `YOUR_ERROR_ALERTS_CHANNEL_ID`, `YOUR_TEAMS_USER_ID_1/2/3` | 2, 4, 9, 10 |
| `YOUR_ADMIN_EMAIL`, `YOUR_OFFICE_ADDRESS` | 6 |
| `YOUR_PROPERTY_PREPARATION_GUIDE_URL` | 7 |
| `YOUR_DRIVE_FOLDER_ID`, `YOUR_COMPANY_NAME` | 12 (knowledge base source folder) |

4. In workflows 2 and 9, point each **Call Workflow** tool at your imported sub-workflows (3–7).
5. Set workflow 10 as the **Error Workflow** in the settings of every other workflow.
6. Point your WhatsApp provider's incoming-message webhook at workflow 2 (`/whatsapp-agent`).
7. Supabase needs a `documents` table (vector store, filled by workflow 12), a `whatsapp_conversations` table with an `append_whatsapp_transcript` RPC function, and a `lead_store` table.

> API keys, tokens, account IDs, phone numbers, email addresses, client and team names, and all test data have been removed.
