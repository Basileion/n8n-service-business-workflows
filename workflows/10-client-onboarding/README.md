# New Client Onboarding Sequence — Welcome, Intake Reminder, Kickoff, Check-in

> **Demo build, not a client result.** Portfolio demo for local service businesses. No performance metrics, testimonials, or client names.

- **Nodes:** 22
- **Workflow JSON:** [`n8n-client-onboarding-workflow.json`](n8n-client-onboarding-workflow.json)
- **Live page (setup notes, download, diagram):** https://agency-n8n-workflows.pages.dev/workflows/client-onboarding/
- **Import guide:** https://agency-n8n-workflows.pages.dev/guides/import-n8n-workflows/

![Diagram of New client onboarding](diagram.png)

## What it does

1. An optional webhook logs a newly signed client to the onboarding tracker, then runs the onboarding check. A webhook post with no client fields runs the onboarding check only.
2. Runs every day at 9:00 AM America/New_York
3. Reads the onboarding tracker. Skips rows whose status is completed, cancelled, paused, or closed, rows marked opted out, rows missing both email and phone, and rows without a client_id.
4. Sends the next unsent step by email and/or SMS:
   - Day 0+: welcome message with the intake form link
   - Day 2+: intake reminder if intake_status is not complete; if intake is already complete, the kickoff scheduling message instead
   - Day 5+: kickoff scheduling message with the scheduling link
   - Day 10+: check-in message plus an owner alert
5. Updates onboarding_stage and last_sent_at
6. A reply webhook matches the reply to the client, emails the owner, and marks STOP/UNSUBSCRIBE replies as opted_out

## Flowchart

```mermaid
flowchart LR
  A[Schedule<br/>Daily 9:00 AM] --> C[Sheets<br/>Read onboarding tracker]
  B[Webhook<br/>New client signed] --> L[Sheets<br/>Log new client]
  L --> C
  B -.->|onboarding ping| C
  C --> D[Skip completed,<br/>cancelled, paused,<br/>opted-out, no contact]
  D --> E{Next unsent<br/>step?}
  E -->|Day 0+| F[Welcome<br/>+ intake form]
  E -->|Day 2+| G{Intake<br/>done?}
  G -->|No| H[Intake<br/>reminder]
  G -->|Yes| I[Schedule<br/>kickoff call]
  E -->|Day 5+| I
  E -->|Day 10+| J[Check-in]
  J --> O[Owner<br/>alert]
  F --> K[Sheets<br/>Update stage]
  H --> K
  I --> K
  J --> K
  O --> K
  R[Webhook<br/>Client reply] --> M[Match reply<br/>to client]
  M --> S[Owner<br/>reply alert]
  S --> T{STOP<br/>reply?}
  T -->|Yes| X[Sheets<br/>Mark opted_out]
```

## Setup

1. Download [`n8n-client-onboarding-workflow.json`](n8n-client-onboarding-workflow.json).
2. In n8n, open a workflow canvas, open the **Workflow** menu, choose **Import from File**, and select the JSON (or paste the JSON onto the canvas).
3. Connect the credentials listed below.
4. Replace the placeholder values listed below.
5. Create the Google Sheet tab **Onboarding** with headers: `client_id, client_name, email, phone, service, signed_at, status, intake_status, intake_link, scheduling_link, onboarding_stage, last_sent_at, opted_out, business_name, owner_email`
6. Test the workflow from the editor (use the Webhook node's Test URL for webhook triggers).
7. Publish (or activate) the workflow, then point your form, app, or provider at each Production webhook URL.

Full step-by-step instructions: https://agency-n8n-workflows.pages.dev/guides/import-n8n-workflows/

## Credentials to connect

- Google Sheets OAuth2
- Email (SMTP or Gmail OAuth2)
- Twilio API, if you send SMS

## Placeholders to replace

- `YOUR_ONBOARDING_SHEET_ID`
- `hello@YOURDOMAIN.com`
- `owner@YOURDOMAIN.com`
- the Twilio from-number

## Environment variables

- `TWILIO_FROM` — your Twilio sending number (or edit the from-number placeholders directly)

## Webhook paths

- `client-signed` — logs a newly signed client, then runs the onboarding check
- `onboarding-reply` — client replies; emails the owner and marks STOP/UNSUBSCRIBE replies as opted out

## Notes

- Runs daily at 9:00 AM America/New_York (workflow timezone).
- On day 2, if intake is already complete, the kickoff scheduling message is sent instead of the intake reminder.

## Want this installed for your shop?

If you would rather not wire the credentials yourself, we install and test one workflow in your n8n instance for a one-time payment of $49. Enter the workflow number at checkout.

**[Install it for $49](https://buy.stripe.com/bJe5kF0RCcJtgcsfZfcjS06)**

Need something different, or an install in Make or GoHighLevel? [Ask about custom builds](https://agency-n8n-workflows.pages.dev/?ref=github-n8n#setup).

Fixed-price packages: [https://agency-n8n-workflows.pages.dev/services/](https://agency-n8n-workflows.pages.dev/services/). All free workflows: [https://agency-n8n-workflows.pages.dev/](https://agency-n8n-workflows.pages.dev/).

Licensed under the [MIT License](../../LICENSE).
