# Setup Guide

Complete step-by-step instructions for deploying the Conversational Commerce Engine in n8n.

---

## Prerequisites

Before you begin, make sure you have:

- A running n8n instance, v1.x or later (self-hosted or n8n Cloud)
- An [OpenAI account](https://platform.openai.com) with API access
- An [Infobip account](https://www.infobip.com) with a registered WhatsApp sender number
- A Google account with Google Sheets access
- Your n8n instance reachable from the internet (required for Infobip to POST webhook events)

---

## Step 1 — Import the Workflow

1. Open your n8n instance and navigate to **Workflows**.
2. Click **Add workflow** → **Import from file**.
3. Select `workflow/Conversational_Commerce_Engine.json` from this repository.
4. The workflow will open in the canvas. Do **not** activate it yet.

---

## Step 2 — Connect OpenAI Credentials

The workflow uses OpenAI for intent classification, the booking agent, the greeting agent, and audio transcription.

1. In n8n, go to **Settings** → **Credentials** → **Add credential**.
2. Search for and select **OpenAI**.
3. Enter your OpenAI API key and save the credential.
4. Back on the workflow canvas, click each of the following nodes and assign the OpenAI credential:
   - `LLM - Intent Classifier`
   - `LLM - Booking Agent`
   - `LLM - Greeting Agent`
   - `Transcribe Audio`

> All four nodes must use the same OpenAI credential (or different ones if you use separate keys per environment).

---

## Step 3 — Connect Google Sheets Credentials

1. In n8n, go to **Settings** → **Credentials** → **Add credential**.
2. Search for and select **Google Sheets OAuth2 API**.
3. Follow the OAuth2 flow to authorize n8n to access your Google account.
4. Save the credential.
5. On the canvas, assign the Google Sheets credential to:
   - `Lookup Service in Catalog`
   - `Log Booking to Sheets`

> If you use a Service Account instead of OAuth2, select **Google Sheets Service Account** and upload your JSON key file.

---

## Step 4 — Connect Infobip Header Auth Credential

Infobip uses a custom `Authorization` header for API authentication.

1. In n8n, go to **Settings** → **Credentials** → **Add credential**.
2. Search for and select **HTTP Header Auth**.
3. Set the fields as follows:
   - **Name:** `Authorization`
   - **Value:** Your Infobip API key (copy from your Infobip dashboard under **API Keys**)
4. Save the credential.
5. On the canvas, assign this credential to:
   - `Download Audio`
   - `Send WhatsApp Text - Greeting`
   - `Send WhatsApp Text - Follow Up`
   - `Send WhatsApp Image - Product`

---

## Step 5 — Configure the CONFIG Node

The **CONFIG - Template Vars** node is the only place you need to edit workflow values.

1. Click the `CONFIG - Template Vars` node (top-left area of the canvas).
2. Fill in all six variables:

   | Variable | Where to find it |
   |---|---|
   | `INFOBIP_BASE_URL` | Infobip dashboard → top of the API reference page, e.g. `https://xxxxxx.api.infobip.com` |
   | `INFOBIP_SENDER` | Infobip dashboard → WhatsApp → Senders — the registered sender number |
   | `BUSINESS_NAME` | Your choice, e.g. `Serenity Spa` |
   | `BUSINESS_DESCRIPTION` | Your choice, e.g. `a luxury day spa specializing in massage and skin treatments` |
   | `CATALOG_SHEET_ID` | The ID from your catalog Google Sheet URL (see Step 6) |
   | `BOOKINGS_SHEET_ID` | The ID from your bookings Google Sheet URL (see Step 6) |

3. Save the node.

---

## Step 6 — Prepare Google Sheets

You need two separate Google Sheets documents (or two tabs in the same document).

### Catalog Sheet

1. Create a new Google Sheet.
2. On the first sheet tab, add these column headers in row 1 exactly as shown:
   ```
   SERVICE_NAME | PRICE | IMAGE_URL
   ```
3. Add one row per service. Example:
   ```
   DEEP TISSUE MASSAGE | $95 / 60 min | https://example.com/images/massage.jpg
   HYDRATING FACIAL    | $75 / 45 min | https://example.com/images/facial.jpg
   HOT STONE THERAPY   | $120 / 75 min|
   ```
   See [`examples/catalog-sheet-sample.csv`](examples/catalog-sheet-sample.csv) for the full example.
4. Copy the Sheet ID from the URL:
   ```
   https://docs.google.com/spreadsheets/d/SHEET_ID_IS_HERE/edit
   ```
5. Paste this ID into `CATALOG_SHEET_ID` in the CONFIG node.

> **Important:** `SERVICE_NAME` values must be in UPPERCASE and must match the service labels in the `Classify Intent` node's system prompt (see Step 7).

### Bookings Sheet

1. Create a second Google Sheet (or add a second tab).
2. Add these column headers in row 1:
   ```
   Request Date | Customer Name | Service | Appointment Date/Time | Phone (Chat ID)
   ```
   See [`examples/bookings-sheet-sample.csv`](examples/bookings-sheet-sample.csv) for reference.
3. Leave all other rows empty — the workflow will populate them automatically.
4. Copy the Sheet ID and paste it into `BOOKINGS_SHEET_ID` in the CONFIG node.

---

## Step 7 — Update the Intent Classifier Prompt

The `Classify Intent` node contains a placeholder that must be replaced with your actual service names.

1. Click the `Classify Intent` node.
2. Open the **System Message** field.
3. Find the block:
   ```
   [REPLACE: list your service names here in UPPERCASE, one per line.
    Example:
      HAIRCUT
      DEEP TISSUE MASSAGE
      FACIAL]
   ```
4. Replace the entire `[REPLACE: ...]` block with your actual service labels in UPPERCASE, matching the `SERVICE_NAME` column in your catalog sheet. Example:
   ```
   DEEP TISSUE MASSAGE
   HYDRATING FACIAL
   HOT STONE THERAPY
   ```
5. Save the node.

> The classifier will return one of these labels when a customer asks about a specific service, which is then used to look up that service in your catalog sheet.

---

## Step 8 — Activate the Webhook

1. Click the **Save** button to save all changes to the workflow.
2. Toggle the workflow to **Active** using the switch in the top-right of the canvas.
3. Click the `WhatsApp Webhook` node and copy the **Production** webhook URL. It will look like:
   ```
   https://your-n8n-instance.com/webhook/infobip-whatsapp-webhook
   ```

---

## Step 9 — Register the Webhook in Infobip

1. Log in to your Infobip dashboard.
2. Navigate to **WhatsApp** → **Senders** → select your sender number.
3. Find the **Incoming messages** or **Webhook** section.
4. Paste your n8n webhook URL into the **Delivery URL** or **Forwarded-to URL** field.
5. Set the HTTP method to **POST**.
6. Save the configuration.

Infobip will now forward all incoming WhatsApp messages to your n8n workflow.

---

## Step 10 — Test the Workflow

### Test with the sample payload

Use a tool like [curl](https://curl.se) or [Postman](https://www.postman.com) to POST a test payload to your webhook URL:

```bash
curl -X POST https://your-n8n-instance.com/webhook/infobip-whatsapp-webhook \
  -H "Content-Type: application/json" \
  -d @examples/infobip-webhook-sample.json
```

Or use the contents of [`examples/infobip-webhook-sample.json`](examples/infobip-webhook-sample.json) as the request body in Postman.

### Test from WhatsApp

1. Send a WhatsApp message to your Infobip sender number from any phone.
2. Try the following message types to exercise each path:
   - A greeting: `"Hi there"` → should trigger the greeting agent
   - A service enquiry: `"How much is a massage?"` → should return price from catalog
   - A booking request: `"I'd like to book an appointment"` → should start the booking conversation
   - A voice note → should be transcribed and then classified

### Verify booking logging

After completing a multi-turn booking conversation (providing name, service, and date/time), open your bookings Google Sheet and confirm a new row was appended.

---

## Troubleshooting

| Symptom | Likely Cause | Fix |
|---|---|---|
| Webhook receives nothing | Infobip webhook URL not configured | Re-check Step 9; confirm workflow is Active |
| `Missing chat_id` error | Malformed payload or status update | Normal for delivery receipts — these are filtered out by the guardrail |
| Catalog lookup returns empty | `SERVICE_NAME` mismatch | Ensure classifier label exactly matches sheet column value |
| Google Sheets auth error | OAuth token expired | Re-authorize the Google Sheets credential in n8n |
| OpenAI error 429 | Rate limit or quota exceeded | Check your OpenAI usage limits |
| Audio not transcribed | Download Audio fails | Verify Infobip Header Auth credential is attached; check audio URL accessibility |
| Image not sent | `IMAGE_URL` empty in catalog | Add a publicly accessible URL or leave blank to skip image |

---

## Going Further

- **Custom personas:** Edit the system messages in `Booking Conversation Agent` and `Greeting & Service Info Agent` to match your brand voice.
- **More intent labels:** Add new rows to your catalog sheet and update the `Classify Intent` prompt with the new labels.
- **Multiple languages:** Update the AI system prompts to specify a target language.
- **n8n execution log:** Enable **Save successful executions** in workflow settings to review full run history.
