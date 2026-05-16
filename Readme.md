# 🤖 WhatsApp AI Sales Agent 

An end-to-end n8n automation that converts form submissions into AI-powered WhatsApp sales conversations, qualifies leads, and routes them to bookings, proposals, or nurture sequences — fully autonomously.

![WhatsApp AI Sales Agent Diagram](./lead-agent.png)

---

## What It Does

A prospect fills out a form. Within seconds, an AI agent named **Aria** sends them a personalised WhatsApp message, conducts a natural qualification conversation, and — depending on the outcome — books a meeting on Cal.com, emails a custom proposal, or queues them for nurture. Every lead is enriched, logged in Airtable, and reported to your team via Telegram.

---

## Architecture Overview

The workflow is split into two independent pipelines:

### Pipeline 1 — Lead Intake & Enrichment (Form → WhatsApp)

```
Form Submit → Validate Input → [Parallel Enrichment] → Build Context → GPT-4o Script → Airtable → WhatsApp Opening
```

### Pipeline 2 — Conversational Agent (WhatsApp Reply → Qualification → Routing)

```
Inbound WhatsApp → Load Session → AI Agent (GPT-4o + Memory + Tools) → Reply → [If ended] → Analyse → Route Intent → Action
```

---

## Node-by-Node Breakdown

### Intake Pipeline

| Node | Purpose |
|---|---|
| **Form Webhook Trigger** | Receives POST from your sign-up form (name, phone, email, website, industry, language) |
| **Validate & Normalize Input** | Sanitises phone/email, generates a session ID, flags whether a website URL was provided |
| **Respond to Form Immediately** | Returns `{"status":"received"}` to the browser instantly — no user is left waiting |
| **Route: Has Website?** | Branches logic: leads with a website URL get full enrichment; others skip to merge |
| **Firecrawl — Scrape Website** | Crawls the prospect's website and extracts raw text content |
| **Tavily — Web Research** | Searches the web for public context about the company/industry |
| **Apollo — Enrich Lead** | Matches email against Apollo's B2B database to pull title and organisation data |
| **Hunter — Verify Email** | Checks email deliverability via Hunter.io |
| **Merge Enrichment Data** | Combines all enrichment streams into a single item |
| **Build Business Context** | Assembles a clean context string from scraped/searched data for the AI prompt |
| **GPT-4o — Build WhatsApp Script** | Generates a personalised opening message, 4 qualification questions, and disqualifier phrases |
| **Parse WhatsApp Script** | Extracts and validates the JSON from GPT output |
| **Airtable — Save Lead** | Persists all lead data + AI script to Airtable for session retrieval |
| **Twilio — Send WhatsApp Opening** | Sends the AI-generated opening message via WhatsApp |

### Conversation Pipeline

| Node | Purpose |
|---|---|
| **WhatsApp Inbound Webhook** | Receives Twilio's POST for every inbound WhatsApp message |
| **Parse Inbound Reply** | Extracts sender phone, message body, session metadata |
| **Airtable — Load Lead Session** | Looks up the lead record by phone number to restore session context |
| **Build Agent Context** | Constructs the system prompt for Aria using stored lead data, questions, and disqualifiers |
| **AI Agent — WhatsApp Turn** | The core LangChain agent: runs GPT-4o with memory and tools to generate a reply |
| **OpenAI GPT-4o Model** | Language model powering the agent (200 token limit for concise WhatsApp replies) |
| **WhatsApp Conversation Memory** | Sliding window buffer (12 turns) — keyed by phone number for per-lead memory |
| **Tool: Book Meeting (Cal.com)** | Agent-callable HTTP tool to book a Cal.com appointment mid-conversation |
| **Tool: Generate Proposal** | Agent-callable code tool to generate a structured proposal summary |
| **Parse Agent Reply** | Extracts the clean reply, detects `END_CONVERSATION` signal |
| **Airtable — Log Turn** | Records each conversation turn for audit/review |
| **Twilio — Send WhatsApp Reply** | Delivers Aria's reply to the lead via WhatsApp |
| **Route: Conversation Ended?** | Checks `isEnd` flag — only proceeds to analysis when conversation is complete |

### Post-Conversation Pipeline

| Node | Purpose |
|---|---|
| **GPT-4o — Analyse Conversation** | Post-mortem analysis: extracts `intent`, `qualified`, `pain_points`, `budget_signal`, `timeline`, `sentiment` |
| **Parse Qualification Analysis** | Parses JSON from the analysis model |
| **Route Intent** | Branches into `booking`, `proposal`, or `nurture` paths |
| **Cal.com — Auto Book Meeting** | Automatically creates a booking for tomorrow if intent is `booking` |
| **GPT-4o — Generate Proposal Email** | Writes a personalised HTML proposal email based on conversation analysis |
| **Gmail — Send Proposal** | Sends the proposal to the lead's email address |
| **Telegram — Team Notification** | Sends a formatted summary to your team with all qualification data |
| **Airtable — Final Update** | Updates the lead record with final intent, qualification status, and analysis |

---

## Tools & Integrations

| Category | Service |
|---|---|
| **Automation** | [n8n](https://n8n.io) |
| **AI / LLM** | OpenAI GPT-4o |
| **Messaging** | Twilio WhatsApp Business API |
| **Lead Enrichment** | Apollo.io, Hunter.io |
| **Web Research** | Tavily Search, Firecrawl |
| **CRM / Storage** | Airtable |
| **Booking** | Cal.com |
| **Email** | Gmail (Google Workspace) |
| **Team Alerts** | Telegram Bot |

---

## Setup Guide

### 1. Prerequisites

- n8n instance (self-hosted or cloud)
- Twilio account with a WhatsApp-enabled number (sandbox or approved Business number)
- OpenAI API key (GPT-4o access)
- Airtable base with a leads table
- Apollo.io, Hunter.io, Tavily, and Firecrawl API keys
- Cal.com account with a configured event type
- Gmail account with Google API credentials
- Telegram bot token + chat ID

### 2. Configure Credentials

In n8n, add credentials for each service. The workflow references these by name:

| Credential Name in Workflow | Type |
|---|---|
| `OpenAI account` | OpenAI API |
| `Twilio account` | Twilio API |
| `Hunter account` | Hunter API |
| `Airtable Personal Access Token account` | Airtable Token |
| `Gmail account` | Google OAuth2 / Service Account |
| `Tavily account` | Tavily API |

### 3. Replace Placeholder Values

Search the workflow JSON for these strings and replace them:

```
REPLACE_WITH_YOUR_APOLLO_KEY     → Your Apollo.io API key
REPLACE_WITH_CAL_API_KEY         → Your Cal.com API key
REPLACE_WITH_EVENT_TYPE_ID       → Your Cal.com event type ID
REPLACE_WITH_TELEGRAM_CHAT_ID    → Your Telegram chat/group ID
appZ8yX7bM2qL1bM9                → Your Airtable Base ID
tblXyZ123kdl2532                 → Your Airtable Table ID
```

### 4. Airtable Schema

Create a table with at least these fields:

| Field | Type |
|---|---|
| `phone` | Phone / Single line text |
| `email` | Email |
| `name` | Single line text |
| `company` | Single line text |
| `industry` | Single line text |
| `language` | Single line text |
| `session_id` | Single line text |
| `business_context` | Long text |
| `agent_questions` | Long text (JSON array) |
| `disqualifiers` | Long text (JSON array) |
| `intent` | Single select |
| `qualified` | Checkbox |
| `sentiment` | Single select |
| `summary` | Long text |

### 5. Configure Twilio Webhooks

In Twilio Console → Messaging → WhatsApp Sandbox (or your Business number):

- **When a message comes in:** `https://your-n8n-instance.com/webhook/whatsapp-inbound`
- Method: `HTTP POST`

### 6. Import the Workflow

1. Open n8n → Workflows → Import
2. Paste or upload the `workflow.json` file
3. Activate both webhooks
4. Test with a form submission

---

## Conversation Flow

```
User submits form
       ↓
Aria sends personalised opening message
       ↓
User replies on WhatsApp
       ↓
Aria asks qualification questions (one at a time)
       ↓
   [Detects disqualifier?] → Graceful exit
       ↓
   [User wants to book?] → Book meeting via Cal.com tool
       ↓
   [User wants proposal?] → Generate proposal summary
       ↓
Aria ends conversation → Analysis runs
       ↓
   Intent: booking → Auto-book Cal.com + Telegram alert
   Intent: proposal → Generate email + Send via Gmail + Telegram alert
   Intent: nurture → Telegram alert (manual follow-up)
       ↓
Airtable updated with final status
```

---

## Customisation

**Changing the AI persona:** Edit the system prompt in `Build Agent Context`. Update the name "Aria" and company "Verilyx" to match your brand.

**Adding qualification questions:** The GPT-4o script builder generates these dynamically based on industry. You can add static fallback questions in `Build Agent Context`.

**Adjusting conversation memory:** The `WhatsApp Conversation Memory` node uses a 12-turn window. Increase `contextWindowLength` for longer conversations, keeping in mind token costs.

**Language support:** The workflow is multilingual by design. The `language` field from the form drives both script generation and agent responses. Arabic, French, English, and any other language GPT-4o supports will work.

**Disqualification handling:** Disqualifier phrases are generated by GPT-4o and injected into the agent's system prompt. Add domain-specific phrases in the script-builder prompt if needed.

---

## Security Notes

- API keys are stored as n8n credentials, not hardcoded in node parameters (replace all `REPLACE_WITH_*` placeholders before production use).
- Phone numbers are sanitised on input — only `+` and digits are retained.
- The form webhook allows all origins (`*`) by default; restrict this to your form domain in production.
- Email is lowercased and trimmed before any API calls or storage.

---

## License

MIT — built by **Kevork Lepedjian**. Use freely, attribute kindly.

---

## Author

**Kevork Lepedjian**

[![GitHub](https://img.shields.io/badge/GitHub-kevorklepedjian1-181717?logo=github)](https://github.com/kevorklepedjian1?tab=repositories)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-kevork--lepedjian-0A66C2?logo=linkedin)](https://www.linkedin.com/in/kevork-lepedjian/)