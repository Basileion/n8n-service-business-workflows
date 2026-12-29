# Appointment Reminders — 24h + 2h SMS/Email + Reply Path

> **Demo build, not a client result.** Portfolio demo for local service businesses. No performance metrics, testimonials, or client names.

- **Nodes:** 19
- **Workflow JSON:** [`n8n-appointment-reminders-workflow.json`](n8n-appointment-reminders-workflow.json)
- **Live page (setup notes, download, diagram):** https://agency-n8n-workflows.pages.dev/workflows/appointment-reminders/
- **Import guide:** https://agency-n8n-workflows.pages.dev/guides/import-n8n-workflows/

![Diagram of Appointment reminders](diagram.png)

## What it does

1. Starts when a Google Calendar event is created, or when a booking webhook fires
2. Normalizes name, phone, email, location, and appointment time
3. Waits until 24 hours before the appointment, then sends a Twilio SMS and an email reminder
4. Waits until 2 hours before, then sends a second SMS and email
5. A second webhook accepts inbound SMS replies: **C** to confirm, **R** to reschedule (sends a link), or **STOP** to opt out
6. Logs reminders and replies to a Google Sheet

## Flowchart

```mermaid
flowchart LR
  A[Google Calendar<br/>Event Created] --> C[Normalize<br/>Appointment]
  B[Webhook<br/>Booked] --> C
  C --> D[Wait until<br/>24h before]
  D --> E[SMS + Email<br/>24h reminder]
  E --> F[Wait until<br/>2h before]
  F --> G[SMS + Email<br/>2h reminder]
  G --> H[Sheets<br/>Log]
  I[Webhook<br/>SMS Reply] --> J{Reply?}
  J -->|C confirm| K[Confirm<br/>ack]
  J -->|R reschedule| L[Reschedule<br/>link]
  J -->|other| M[Help<br/>text]
  K --> N[Sheets<br/>Log reply]
  L --> N
  M --> N
```

## Setup

1. Download [`n8n-appointment-reminders-workflow.json`](n8n-appointment-reminders-workflow.json).
2. In n8n, open a workflow canvas, open the **Workflow** menu, choose **Import from File**, and select the JSON (or paste the JSON onto the canvas).
3. Connect the credentials listed below.
4. Replace the placeholder values listed below.
5. Create the Google Sheet tab **Reminders** with headers: `phone,name,email,event,appointment_at,channel,message_preview,reply,sent_at`
6. Test the workflow from the editor (use the Webhook node's Test URL for webhook triggers).
7. Publish (or activate) the workflow, then point your form, app, or provider at each Production webhook URL.

Full step-by-step instructions: https://agency-n8n-workflows.pages.dev/guides/import-n8n-workflows/

## Credentials to connect

- Google Calendar OAuth2 — node **Google Calendar — Event Created** (default calendar `primary`)
- Twilio API — the Twilio SMS nodes
- Email (SMTP or Gmail OAuth2) — the email reminder nodes
- Google Sheets OAuth2 — nodes **Sheets — Log Reminders**, **Sheets — Log Reply**

## Placeholders to replace

- `hello@YOURDOMAIN.com` (sender address)
- Twilio from-number placeholders

## Environment variables

- `TWILIO_FROM` — your Twilio sending number (or edit the from-number placeholders directly)

## Webhook paths

- `appointment-booked` — booking webhook (alternative to the Google Calendar trigger)
- `appointment-reply` — inbound SMS replies from Twilio

## Test payload

```bash
# Book (webhook path)
curl -X POST "https://YOUR_N8N/webhook/appointment-booked" \
  -H "Content-Type: application/json" \
  -d '{"name":"Sam","email":"sam@example.com","phone":"+15559876543","appointment_at":"2099-12-01T15:00:00-05:00","location":"123 Main St","business_name":"Bright Smile Dental","summary":"Cleaning","reschedule_url":"https://YOURDOMAIN.com/reschedule"}'

# Reply (confirm)
curl -X POST "https://YOUR_N8N/webhook/appointment-reply" \
  -H "Content-Type: application/json" \
  -d '{"From":"+15559876543","Body":"C","name":"Sam"}'
```

## Notes

- If the appointment is less than 24 hours (or 2 hours) away, the corresponding Wait node resumes almost immediately so you can still test the send path.
- You must have consent to text. Keep opt-out language (Reply STOP) in the SMS templates.

## Want this installed for your shop?

If you would rather not wire the credentials yourself, we install and test one workflow in your n8n instance for a one-time payment of $49. Enter the workflow number at checkout.

**[Install it for $49](https://buy.stripe.com/bJe5kF0RCcJtgcsfZfcjS06)**

Need something different, or an install in Make or GoHighLevel? [Ask about custom builds](https://agency-n8n-workflows.pages.dev/?ref=github-n8n#setup).

Fixed-price packages: [https://agency-n8n-workflows.pages.dev/services/](https://agency-n8n-workflows.pages.dev/services/). All free workflows: [https://agency-n8n-workflows.pages.dev/](https://agency-n8n-workflows.pages.dev/).

Licensed under the [MIT License](../../LICENSE).
