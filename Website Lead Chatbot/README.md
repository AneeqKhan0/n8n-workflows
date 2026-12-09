# Website Lead Chatbot (Real Estate)

A multi-agent AI chatbot for a real estate agency website, built in n8n. It answers questions, qualifies buyers and sellers, scores leads, books appointments in Microsoft Bookings, schedules callbacks, and alerts the sales team. A separate workflow captures the website's contact-form leads from email.

The chatbot ("Ana") replies in the visitor's own language and is set up for properties on Spain's Costa Blanca, but the prompts can be adapted to any agency.

## Workflows

| # | Workflow | What it does |
|---|---|---|
| 1 | **Website Chatbot (Main Router Agent)** | Public chat webhook. A router agent reads the conversation and sends each message to one of three agents: lead qualification, concierge, or voice callback. |
| 2 | **Lead Scoring (Sub-workflow)** | Scores a qualified lead 0–100, gives a star rating and a HOT / WARM / COLD category, then saves it to Supabase and Google Sheets. |
| 3 | **Appointment Booking (Sub-workflow)** | AI booking agent on Microsoft Bookings (Graph API): checks for duplicates, finds free slots, books, reschedules or cancels, and notifies the sales team in Teams. |
| 4 | **Save Chat Messages to Supabase** | Webhook that logs every chat message (visitor and bot) to Supabase, pulling out name, email and phone when a visitor types them. |
| 5 | **Website Form Lead Capture & Teams Alerts** | Watches an Outlook inbox for website form emails, sorts them into contact / property inquiry / seller valuation, posts a formatted alert to Teams and saves each lead to Google Sheets. |

## How the chatbot works

```
Chat message ──► Router Agent ──► LEAD_QUAL ────► Lead Qualification Agent
                                │                   ├─ Memory_History (Supabase)
                                │                   ├─ Lead_Score  → workflow 2
                                │                   ├─ Property_Search
                                │                   └─ Appointment_Booking → workflow 3
                                ├─► CONVERSATION ─► Concierge Agent
                                │                   ├─ RAG_Tool (Supabase vector store)
                                │                   ├─ delete_data / GDPR
                                │                   └─ notify-human (Teams)
                                └─► VOICE_AGENT ──► Callback Agent
                                                    └─ call_request (Google Sheets)
```

- **Router agent:** reads the whole conversation and returns one route. It keeps the conversation with whichever agent asked the last question, so a reply like "my email is…" goes back to the agent that asked for it.
- **Lead qualification agent:** asks for GDPR consent, then works through the buyer or seller questions one at a time without asking for anything already given. It confirms a summary, scores the lead, shows matching properties to buyers, and books a viewing or valuation. If someone just asks to book, it skips straight to booking.
- **Concierge agent:** answers business questions only from the knowledge base (RAG), handles GDPR data requests, hands the visitor to a human on request, and politely steers off-topic chat back to property.
- **Callback agent:** books a callback only when the visitor gives a date and time or says "call me now / in X minutes", and refuses times in the past.

## Lead scoring model

Out of 100: budget and funding 33, timing 27, location and product fit 20, decision authority 10, language fit 10.
**HOT** is 60 or more, **WARM** 35–59, **COLD** under 35. A lead who wants to both buy and sell gets two separate scored records.

## Stack

n8n · OpenAI (GPT-4.1-mini, embeddings) · Supabase (Postgres, vector store, RPC) · Microsoft Bookings / Graph API · Microsoft Teams · Microsoft Outlook · Google Sheets

## Setup

1. Import all five workflows into n8n.
2. Connect your own credentials: OpenAI, Supabase, Google Sheets, Microsoft Teams, Microsoft Outlook, and an OAuth2 credential for Microsoft Graph (Bookings access).
3. Replace the placeholders:

| Placeholder | Used in |
|---|---|
| `YOUR_SUPABASE_SERVICE_ROLE_KEY`, `YOUR_PROJECT_REF` | Workflow 4 (Supabase RPC request) |
| `YOUR_COMPANY_ID` | Workflows 1, 2, 4 (multi-tenant company filter) |
| `YOUR_LEADS_SHEET_ID` | Workflows 1, 2 |
| `YOUR_SUBMISSIONS_SHEET_ID` | Workflow 5 |
| `YOUR_BOOKINGS_BUSINESS_ID`, `YOUR_STAFF_MEMBER_ID`, `YOUR_BUYER_SERVICE_ID`, `YOUR_SELLER_SERVICE_ID` | Workflow 3 (Credentials node and prompt) |
| `YOUR_TEAMS_TEAM_ID`, `YOUR_TEAMS_CHANNEL_ID` | Workflows 1, 3 |
| `YOUR_SALES_TEAM_ID`, `YOUR_SALES_CHANNEL_ID` | Workflow 5 |
| `YOUR_PROPERTY_PREPARATION_GUIDE_URL` | Workflow 1 (seller guide link) |

4. In workflow 1, point the `Lead_Score` and `Appointment_Booking` tools at your imported workflows 2 and 3. `Property_Search` and `delete_data/GDPR` call sub-workflows that are not in this folder; point them at your own versions or remove them.
5. Supabase needs a `documents` table (vector store; fill it with the *Knowledge Base Ingestion* workflow in the `WhatsApp Lead Qualification Bot` folder), a `website_conversations` table with an `append_website_transcript` RPC function, and a `lead_store` table.

> API keys, IDs, sheet IDs and client contact details have been removed.
