# Missed-Call Text-Back + Appointment Reminder (GoHighLevel-style)

> **Demo build, not a client result.** Portfolio demo for local service businesses. No performance metrics, testimonials, or client names.

- **Nodes:** 10
- **Workflow JSON:** [`n8n-missed-call-text-back-workflow.json`](n8n-missed-call-text-back-workflow.json)
- **Live page (setup notes, download, diagram):** https://agency-n8n-workflows.pages.dev/workflows/missed-call-text-back/
- **Import guide:** https://agency-n8n-workflows.pages.dev/guides/import-n8n-workflows/

![Diagram of Missed-call text-back](diagram.png)

## What it does

1. Webhook accepts `missed_call` or `appointment_reminder` events (from GHL webhook, Twilio, CallRail, Calendly, etc.)
2. Normalizes phone / name / appointment time
3. **Missed call** → instant Twilio SMS with YES-to-book CTA
4. **Appointment reminder** → AI-composed SMS (<320 chars) with cancel/reschedule codes
5. Logs every send to a CRM-style Google Sheet
6. Returns `{ ok, event, phone }`

## Flowchart

```mermaid
flowchart LR
  A[Webhook<br/>Call / Event] --> B[Normalize<br/>Event]
  B --> C{Event<br/>Type}
  C -->|missed_call| D[Twilio SMS<br/>Text-Back]
  C -->|appointment_reminder| E[AI Compose<br/>Reminder]
  C -->|other| F[Unhandled<br/>Log Only]
  E --> G[Twilio SMS<br/>Reminder]
  D --> H[Sheets<br/>CRM Log]
  G --> H
  F --> H
  H --> I[Respond OK]
```

## Setup

1. Download [`n8n-missed-call-text-back-workflow.json`](n8n-missed-call-text-back-workflow.json).
2. In n8n, open a workflow canvas, open the **Workflow** menu, choose **Import from File**, and select the JSON (or paste the JSON onto the canvas).
3. Connect the credentials listed below.
4. Replace the placeholder values listed below.
5. Create the Google Sheet tab **Outreach** with headers: `phone,name,event,appointment_at,sms_preview,sent_at`
6. Test the workflow from the editor (use the Webhook node's Test URL for webhook triggers).
7. Publish (or activate) the workflow, then point your form, app, or provider at each Production webhook URL.

Full step-by-step instructions: https://agency-n8n-workflows.pages.dev/guides/import-n8n-workflows/

## Credentials to connect

- Twilio API — nodes **Twilio SMS — Missed Call**, **Twilio SMS — Reminder**
- A chat model (OpenAI, or swap in another model node) — node **AI Compose Reminder**
- Google Sheets OAuth2 — node **Sheets — CRM Log**

## Placeholders to replace

- Twilio from-number placeholders on the Twilio nodes

## Environment variables

- `TWILIO_FROM` — your Twilio sending number (or edit the from-number placeholders directly)

## Webhook paths

- `missed-call` — receives `missed_call` or `appointment_reminder` events from your phone provider, GoHighLevel, CallRail, Calendly, etc.

## Test payload

```bash
# Missed call
curl -X POST "https://YOUR_N8N/webhook/missed-call" \
  -H "Content-Type: application/json" \
  -d '{"event":"missed_call","phone":"+15559876543","name":"Sam","business_name":"Bright Smile Dental"}'

# Reminder
curl -X POST "https://YOUR_N8N/webhook/missed-call" \
  -H "Content-Type: application/json" \
  -d '{"event":"appointment_reminder","phone":"+15559876543","name":"Sam","appointment_at":"Tue 3pm","location":"123 Main St","business_name":"Bright Smile Dental"}'
```

## Notes

- The webhook responds with `{ ok, event, phone }`.
- You must have consent to text. Keep opt-out language in SMS you send.

## Want this installed for your shop?

If you would rather not wire the credentials yourself, we install and test one workflow in your n8n instance for a one-time payment of $49. Enter the workflow number at checkout.

**[Install it for $49](https://buy.stripe.com/bJe5kF0RCcJtgcsfZfcjS06)**

Need something different, or an install in Make or GoHighLevel? [Ask about custom builds](https://agency-n8n-workflows.pages.dev/?ref=github-n8n#setup).

Fixed-price packages: [https://agency-n8n-workflows.pages.dev/services/](https://agency-n8n-workflows.pages.dev/services/). All free workflows: [https://agency-n8n-workflows.pages.dev/](https://agency-n8n-workflows.pages.dev/).

Licensed under the [MIT License](../../LICENSE).
