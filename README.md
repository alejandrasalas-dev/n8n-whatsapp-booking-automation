# Conversational Commerce Engine

> **WhatsApp-native customer service and booking automation — powered by n8n, OpenAI, and Google Sheets.**

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![n8n Workflow](https://img.shields.io/badge/n8n-workflow-EA4B71?logo=n8n&logoColor=white)](https://n8n.io)
[![Made with n8n](https://img.shields.io/badge/Made%20with-n8n-EA4B71?logo=n8n&logoColor=white)](https://n8n.io)
[![AI Automation](https://img.shields.io/badge/AI-Automation-5C6BC0?logo=openai&logoColor=white)](https://openai.com)

---

## Why This Project Exists

Most small service businesses lose leads through WhatsApp every day — a customer asks about pricing or availability, no one responds for hours, and the booking never happens.

This workflow closes that gap without a chatbot platform subscription or custom backend. It runs entirely on tools you likely already use: **n8n** for orchestration, **OpenAI** for natural language understanding, **Infobip** for the WhatsApp channel, and **Google Sheets** as a zero-ops database. Configure six variables, connect three credentials, and your WhatsApp number becomes a 24/7 booking assistant.

---

## Quick Start

This workflow runs on both **n8n Cloud** and **self-hosted n8n** (v1.x or later). No code changes are required for either deployment.

### n8n Cloud

1. Download `workflow/Conversational_Commerce_Engine.json` from this repository.
2. In n8n Cloud, go to **Workflows** → **Add workflow** → **Import from file**.
3. Connect credentials, fill in the CONFIG node, and activate the workflow.

### Self-hosted n8n

```bash
# 1. Clone the repository
git clone https://github.com/alejandrasalas/n8n-conversational-commerce-engine.git

# 2. Import the workflow
#    Workflows → Add workflow → Import from file
#    Select: workflow/Conversational_Commerce_Engine.json

# 3. Connect credentials (OpenAI, Google Sheets, Infobip)
# 4. Fill in the 6 CONFIG variables on the canvas
# 5. Prepare your Google Sheets catalog (see Google Sheets Schema below)
# 6. Activate the workflow and register the webhook URL in Infobip
```

Full step-by-step instructions: **[SETUP.md](SETUP.md)**

---

## Demo Use Case

A customer messages a day spa's WhatsApp number. Here is what happens end to end:

```
Customer  →  "Hi, do you do massages? How much?"

  [Infobip delivers POST to n8n webhook]
  [Payload validated — chat_id and message text confirmed]
  [GPT-4.1-mini classifies intent → DEEP TISSUE MASSAGE]
  [Catalog lookup → $95 / 60 min + image URL]
  [Greeting & Service Info Agent composes reply]

Bot       →  "Hi! 👋 Our Deep Tissue Massage is $95 for 60 min.
              Great for muscle tension and chronic pain.
              Would you like to book an appointment?"
              [+ product image sent automatically]

Customer  →  "Yes please, I'd like to book for next Friday"

  [Intent classified → SCHEDULE]
  [Booking Conversation Agent starts multi-turn session]

Bot       →  "Happy to help! Could I get your full name?"

Customer  →  "Maria Torres"

Bot       →  "Thanks Maria! And your preferred time on Friday?"

Customer  →  "3pm works for me"

  [Extract Appointment Data: name=Maria Torres,
   service=Deep Tissue Massage, datetime=Friday 3pm]
  [Booking Completeness Check → all fields present]
  [Row appended to Google Sheets bookings log]

Bot       →  "Perfect, Maria! 🗓️ Your request for a Deep Tissue
              Massage on Friday at 3pm is received. Our team
              will confirm availability shortly."
```

No human intervention. No missed leads.

---

## Features

- **Text & voice message support** — handles WhatsApp text and audio messages (voice notes transcribed via OpenAI Whisper)
- **AI intent classification** — GPT-4.1-mini routes each message to the correct handler: booking, service info, pricing, or general conversation
- **Catalog-driven service lookup** — reads live pricing and image data from a Google Sheet; update services without touching the workflow
- **Multi-turn booking conversation** — collects customer name, service, and preferred date/time across multiple messages before confirming
- **Automatic booking log** — confirmed appointments are written to a Google Sheet in real time
- **Product image delivery** — sends a WhatsApp image alongside the service reply when an `IMAGE_URL` is present in the catalog
- **Stateful session memory** — conversation context preserved per customer across turns (10-message window)
- **Payload guardrails** — delivery receipts, status updates, and malformed payloads are rejected before reaching the AI layer

---

## Architecture Overview

The workflow processes inbound WhatsApp messages and routes them through a structured automation pipeline.

1. **Webhook Intake** — Infobip sends incoming WhatsApp messages to the n8n webhook.
2. **Message Normalization** — Text messages are extracted directly. Voice messages are downloaded and transcribed using OpenAI Whisper.
3. **Intent Classification** — An OpenAI model classifies the message as either a service inquiry or a booking request.
4. **Service Lookup** — Service information is retrieved from a Google Sheets catalog.
5. **Booking Flow** — The system collects booking details (name, service, and appointment time) and logs the confirmed booking to Google Sheets.
6. **Response Delivery** — A reply is sent back to the customer through the Infobip WhatsApp API.

---

## Architecture Diagram

```
WhatsApp Customer
       │
       ▼ POST
┌─────────────────────────────────────────────────────────────┐
│  ZONE 1 — Incoming Message                                   │
│  WhatsApp Webhook  →  Validate Payload  →  Guardrails Check  │
└───────────────────────────────┬─────────────────────────────┘
                                │
        ┌───────────────────────┴───────────────────┐
        │ TEXT                                       │ AUDIO
        ▼                                            ▼
┌───────────────────┐                   ┌────────────────────────┐
│ Extract Text Msg  │                   │ Download Audio (Infobip)│
└────────┬──────────┘                   │ → Transcribe (Whisper) │
         │                              └──────────┬─────────────┘
         └──────────────────┬───────────────────────┘
                            ▼
┌─────────────────────────────────────────────────────────────┐
│  ZONE 2 — Message Processing                                 │
│  Normalize Message Input  →  { user_message, chat_id }       │
└───────────────────────────────┬─────────────────────────────┘
                                ▼
┌─────────────────────────────────────────────────────────────┐
│  ZONE 3 — Intent Classification                              │
│  Classify Intent (GPT-4.1-mini)  →  Route by Intent          │
└──────────────────┬──────────────────────────────────────────┘
                   │
       ┌───────────┴─────────────────┐
       │ SCHEDULE                    │ PRICE / SERVICES / <service>
       ▼                             ▼
┌─────────────────┐      ┌──────────────────────────────────────┐
│  ZONE 5         │      │  ZONE 4 — Service Info & Greeting     │
│  Booking Agent  │      │  Lookup Catalog (Google Sheets)       │
│  (multi-turn)   │      │  → Format Response                    │
│  → Extract Data │      │  → Greeting & Service Info Agent      │
│  → Send Reply   │      │  → Send WhatsApp Text                 │
│  → Log to Sheet │      │  → (optional) Send WhatsApp Image     │
└─────────────────┘      └──────────────────────────────────────┘
```

**Node-level data flow:**

| Stage | Key Nodes | Purpose |
|---|---|---|
| Ingestion | WhatsApp Webhook | Receives Infobip POST callbacks |
| Validation | Validate Incoming Message, IF - Guardrails OK | Filters noise and malformed payloads |
| Processing | Route by Message Type, Extract Text/Audio, Transcribe Audio | Normalizes all input to `{ user_message, chat_id }` |
| Classification | Classify Intent, Route by Intent | Single-label GPT-4.1-mini classification |
| Service path | Lookup Service in Catalog, Format Service Response, Greeting & Service Info Agent | Catalog lookup + AI reply |
| Booking path | Booking Conversation Agent, Extract Appointment Data, Booking Completeness Check, Log Booking to Sheets | Multi-turn booking + sheet logging |
| Delivery | Send WhatsApp Text / Image nodes | Infobip API outbound messages |

---

## Screenshots

### Workflow canvas

![Workflow Overview](screenshots/workflow-overview.png)

The n8n canvas showing the five processing zones: webhook intake, message normalization, AI intent classification, booking logic, and outbound WhatsApp response.

### Conversation example

![Conversation Example](screenshots/conversation-example.png)

Example WhatsApp interaction showing service inquiry, booking request, and confirmation handled by the workflow.

---

## Required Credentials

Connect all three credential types in n8n before activating the workflow.

| Credential | n8n Type | Used By |
|---|---|---|
| OpenAI API Key | OpenAI API | LLM - Intent Classifier, LLM - Booking Agent, LLM - Greeting Agent, Transcribe Audio |
| Google Sheets OAuth2 | Google Sheets OAuth2 API | Lookup Service in Catalog, Log Booking to Sheets |
| Infobip Header Auth | HTTP Header Auth | Download Audio, Send WhatsApp Text - Greeting, Send WhatsApp Text - Follow Up, Send WhatsApp Image - Product |

> The Infobip Header Auth credential must use `Authorization` as the header name and your Infobip API key as the value.

See [SECURITY.md](SECURITY.md) for credential handling guidelines.

---

## CONFIG Node Variables

The **CONFIG - Template Vars** node (top-left of the canvas) is the single configuration point. Fill in all six values before activating.

| Variable | Description | Example |
|---|---|---|
| `INFOBIP_BASE_URL` | Your Infobip API base URL | `https://xxxxxx.api.infobip.com` |
| `INFOBIP_SENDER` | Registered WhatsApp sender number, digits only | `12025551234` |
| `BUSINESS_NAME` | Business name injected into AI system prompts | `Serenity Wellness Studio` |
| `BUSINESS_DESCRIPTION` | One-line description injected into AI prompts | `a premium day spa offering massage, facials, and body treatments` |
| `CATALOG_SHEET_ID` | Google Sheets document ID for your service catalog | `1BxiMVs0XRA5nFMdKvBdBZjgmUUqptlbs74OgVE2upms` |
| `BOOKINGS_SHEET_ID` | Google Sheets document ID for your bookings log | `1BxiMVs0XRA5nFMdKvBdBZjgmUUqptlbs74OgVE2upms` |

> The Sheet ID is the alphanumeric string in the Google Sheets URL between `/d/` and `/edit`.

---

## Google Sheets Schema

### Catalog Sheet

| Column | Required | Description |
|---|---|---|
| `SERVICE_NAME` | Yes | Service name in UPPERCASE — must match labels in the Classify Intent prompt |
| `PRICE` | Yes | Display price string, e.g. `$85` or `$85 / 60 min` |
| `IMAGE_URL` | No | Publicly accessible image URL — leave blank to skip image delivery |

### Bookings Sheet

| Column | Description |
|---|---|
| `Request Date` | Auto-populated on each booking (`yyyy-MM-dd`) |
| `Customer Name` | Collected by the AI during the conversation |
| `Service` | Service name extracted from the conversation |
| `Appointment Date/Time` | Preferred date and time extracted from the conversation |
| `Phone (Chat ID)` | Customer's WhatsApp number |

> Both sheets must use these exact column headers before activation. See the [`examples/`](examples/) folder for ready-to-import CSV files.

---

## Tech Stack

| Layer | Technology |
|---|---|
| Workflow automation | [n8n](https://n8n.io) — self-hosted or cloud |
| LLM / AI | OpenAI GPT-4.1-mini — intent classification, booking agent, greeting agent |
| Speech-to-text | OpenAI Whisper — voice note transcription |
| WhatsApp channel | [Infobip WhatsApp API](https://www.infobip.com/docs/whatsapp) |
| Data storage | Google Sheets — service catalog and bookings log |
| Session memory | n8n LangChain Memory Buffer Window — 10-turn context per customer |

> Tested with n8n v1.x or later.

---

## Use Cases

Adaptable to any service business that takes enquiries and appointments over WhatsApp:

- **Spas and wellness centers** — service menus, pricing, treatment bookings
- **Hair salons and barbershops** — stylist availability, service lookup, scheduling
- **Fitness studios** — class information, personal training bookings
- **Clinics and therapy practices** — service descriptions and appointment requests
- **Restaurants and catering** — menu enquiries and reservation intake
- **Any local service business** — update the catalog sheet and CONFIG variables to adapt to any industry

---

## Limitations

- **Single business context** — the workflow is configured for one business at a time via the CONFIG node. Multi-tenant deployments would require significant restructuring.
- **One booking thread per customer** — the booking agent manages one open conversation per customer session. Concurrent or multi-service requests within the same session are not handled out of the box.
- **Google Sheets as a lightweight datastore** — appropriate for low-to-moderate message volume. For higher traffic or more complex querying requirements, a dedicated database is a better fit.
- **Public webhook required** — Infobip must be able to POST to your n8n instance. Local or firewalled deployments will not receive inbound messages without a tunnel or reverse proxy.

---

## Repository Structure

```
.
├── .github/
│   └── ISSUE_TEMPLATE/
│       └── bug_report.md                     # Bug report issue template
├── workflow/
│   └── Conversational_Commerce_Engine.json   # n8n workflow — import this file
├── examples/
│   ├── infobip-webhook-sample.json           # Sample Infobip WhatsApp webhook payload
│   ├── catalog-sheet-sample.csv              # Sample service catalog for Google Sheets
│   └── bookings-sheet-sample.csv             # Sample bookings sheet column layout
├── screenshots/                              # Workflow canvas screenshots
├── README.md
├── SETUP.md
├── CONTRIBUTING.md
├── SECURITY.md
├── LICENSE
├── .gitignore
└── .editorconfig                             # Editor formatting rules
```

---

## Getting Help

Open a GitHub issue for any of the following:

- **Bug reports** — describe what happened, what you expected, and include any relevant output from the n8n execution log
- **Setup questions** — describe your environment and the step where you are stuck
- **Workflow improvement ideas** — explain the use case and the change you are proposing

---

## Suggested Repository Topics

Add these topics to your GitHub repository for discoverability. Go to your repository → click the gear icon next to **About** → add the tags below.

`n8n` `workflow-automation` `whatsapp-automation` `ai-automation` `openai` `low-code` `automation-engineering`

---

## Contributing

Contributions are welcome. See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

---

## Security

Never commit credentials or API keys. See [SECURITY.md](SECURITY.md) for the full policy.

---

## License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.

---

## Author

**Alejandra Salas**
Automation & AI Workflow Developer
