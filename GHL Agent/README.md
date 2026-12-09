# GoHighLevel AI Agent (Telegram Personal Assistant)

A Telegram AI assistant that runs a business owner's GoHighLevel (GHL) CRM, Google Calendar and Gmail from chat. Send it a text or a voice note. It works out what's needed, uses the right tools, and replies in text or, if you sent a voice note, with a voice message.

## How it works

```
Telegram (text or voice) ─► Transcribe voice (OpenAI Whisper)
                                   │
                              Main AI Agent ──► GHL Agent (sub-workflow) ─► GHL API + GHL MCP
                                   │        ├─► Google Calendar MCP
                                   │        ├─► Gmail MCP
                                   │        └─► Supabase MCP (Postgres + vector stores)
                                   │
                         Reply as text, plus a voice message (OpenAI TTS) if the user sent a voice note
```

| Workflow | What it does |
|---|---|
| **Telegram Agent (Main Agent)** | Telegram trigger. Voice notes are transcribed with OpenAI. The main agent always plans with a Think tool first, then picks tools: Calendar, Gmail, Supabase, the GHL sub-agent, Date & Time and Calculator. Chat history is kept in Postgres. It replies in text, and if the user sent a voice note it also sends a voice reply generated with OpenAI TTS. |
| **GHL Agent** | A sub-agent that acts as a GHL account manager. It finds contacts by first name or phone through the GHL Contacts API, asks you to pick when several contacts match, confirms before sending, then sends messages and manages conversations, contacts and opportunities through the official GHL MCP server. It can also be run directly from the n8n chat. |
| **MCP Servers + Tools** | Exposes three n8n MCP servers that the main agent connects to. **Google Calendar** can create, get, list, update and delete events. **Gmail** can send, read, get threads, mark as read, and send-and-wait for a reply. **Supabase** can run SQL on Postgres and search three vector stores: lead context, past conversations and YouTube transcripts. |

## Stack

n8n · Telegram · GoHighLevel API + MCP · MCP (n8n MCP Server Trigger) · OpenAI (GPT-4.1-mini, Whisper, TTS, embeddings) · Google Gemini · Google Calendar · Gmail · Supabase / Postgres

## Setup

1. Import all three workflows into n8n.
2. Connect your own credentials: Telegram, OpenAI, Google Gemini, Postgres, Supabase, Gmail, Google Calendar, plus a header-auth credential for the GHL MCP server.
3. Replace the placeholders:

| Placeholder | Where |
|---|---|
| `YOUR_GHL_PRIVATE_INTEGRATION_TOKEN` | GHL Agent, `Get Details With Phone` / `Get Details With First Name` |
| `YOUR_GHL_LOCATION_ID` | GHL Agent, system prompt |
| `YOUR_CALENDAR_MCP_PATH`, `YOUR_GMAIL_MCP_PATH`, `YOUR_SUPABASE_MCP_PATH` | MCP Server triggers, and the matching MCP client URLs in the Telegram agent |
| `YOUR_GOOGLE_CLIENT_ID`, `YOUR_GOOGLE_CLIENT_SECRET` | Sticky note only (Google OAuth app reference) |

4. In the Telegram agent, point the `GHL` tool at your imported GHL Agent workflow.
5. Activate the MCP Servers workflow before the Telegram agent, so the MCP endpoints are live.

> API keys, tokens, account IDs, MCP endpoint paths and client details have been removed.
