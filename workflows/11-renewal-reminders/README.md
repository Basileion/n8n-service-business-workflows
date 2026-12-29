# Service Contract and Warranty Renewal Reminders — 30, 14, and 3 Days Before

> **Demo build, not a client result.** Portfolio demo for local service businesses. No performance metrics, testimonials, or client names.

- **Nodes:** 22
- **Workflow JSON:** [`n8n-renewal-reminders-workflow.json`](n8n-renewal-reminders-workflow.json)
- **Live page (setup notes, download, diagram):** https://agency-n8n-workflows.pages.dev/workflows/renewal-reminders/
- **Import guide:** https://agency-n8n-workflows.pages.dev/guides/import-n8n-workflows/

![Diagram of Contract and warranty renewal reminders](diagram.png)

## What it does

1. An optional webhook logs a new service contract or warranty to the contracts tracker, then runs the renewal check. A webhook post with no contract fields runs the renewal check only.
2. Runs every day at 8:30 AM America/New_York
3. Reads the contracts tracker. Only rows with status active (or blank) are considered. Skips opted-out rows, rows missing both email and phone, rows without a contract_id, and rows without an end_date.
4. Sends the next unsent stage by email and/or SMS, with the renewal link:
   - 30 days before end_date: renewal notice, if stage 1 has not been sent
   - 14 days before: renewal reminder, if stage 2 has not been sent
   - 3 days before: final reminder plus an owner alert, if stage 3 has not been sent
   - After end_date, within 30 days: one lapsed-renewal note plus an owner alert, if the lapsed note has not been sent
5. Updates renewal_stage and last_reminder_at
6. A reply webhook matches the reply to the contract, emails the owner (flagging replies that mention renewing), and marks STOP/UNSUBSCRIBE replies as opted_out

## Flowchart

```mermaid
flowchart LR
  A[Schedule<br/>Daily 8:30 AM] --> C[Sheets<br/>Read contracts tracker]
  B[Webhook<br/>New contract] --> L[Sheets<br/>Log new contract]
  L --> C
  B -.->|renewal ping| C
  C --> D[Only active contracts;<br/>skip opted-out and<br/>no email or phone]
  D --> E{Next unsent<br/>stage?}
  E -->|30 days before| F[Renewal<br/>notice]
  E -->|14 days before| G[Renewal<br/>reminder]
  E -->|3 days before| H[Final<br/>reminder]
  E -->|After end date| I[Lapsed<br/>renewal note]
  H --> O[Owner<br/>alert]
  I --> O
  F --> K[Sheets<br/>Update stage]
  G --> K
  H --> K
  I --> K
  O --> K
  R[Webhook<br/>Customer reply] --> M[Match reply<br/>to contract]
  M --> S[Owner<br/>reply alert]
  S --> T{STOP<br/>reply?}
  T -->|Yes| X[Sheets<br/>Mark opted_out]
```

## Setup

1. Download [`n8n-renewal-reminders-workflow.json`](n8n-renewal-reminders-workflow.json).
2. In n8n, open a workflow canvas, open the **Workflow** menu, choose **Import from File**, and select the JSON (or paste the JSON onto the canvas).
3. Connect the credentials listed below.
4. Replace the placeholder values listed below.
5. Create the Google Sheet tab **Contracts** with headers: `contract_id, customer_name, email, phone, plan_name, start_date, end_date, status, renewal_link, renewal_stage, last_reminder_at, opted_out, business_name, owner_email`
6. Test the workflow from the editor (use the Webhook node's Test URL for webhook triggers).
7. Publish (or activate) the workflow, then point your form, app, or provider at each Production webhook URL.

Full step-by-step instructions: https://agency-n8n-workflows.pages.dev/guides/import-n8n-workflows/

## Credentials to connect

- Google Sheets OAuth2
- Email (SMTP or Gmail OAuth2)
- Twilio API, if you send SMS

## Placeholders to replace

- `YOUR_CONTRACTS_SHEET_ID`
- `hello@YOURDOMAIN.com`
- `owner@YOURDOMAIN.com`
- the Twilio from-number

## Environment variables

- `TWILIO_FROM` — your Twilio sending number (or edit the from-number placeholders directly)

## Webhook paths

- `contract-added` — logs a new service contract or warranty, then runs the renewal check
- `renewal-reply` — customer replies; emails the owner (flagging replies that mention renewing) and marks STOP/UNSUBSCRIBE replies as opted out

## Notes

- Runs daily at 8:30 AM America/New_York (workflow timezone).
- Only rows with status active (or blank) are considered.

## Want this installed for your shop?

If you would rather not wire the credentials yourself, we install and test one workflow in your n8n instance for a one-time payment of $49. Enter the workflow number at checkout.

**[Install it for $49](https://buy.stripe.com/bJe5kF0RCcJtgcsfZfcjS06)**

Need something different, or an install in Make or GoHighLevel? [Ask about custom builds](https://agency-n8n-workflows.pages.dev/?ref=github-n8n#setup).

Fixed-price packages: [https://agency-n8n-workflows.pages.dev/services/](https://agency-n8n-workflows.pages.dev/services/). All free workflows: [https://agency-n8n-workflows.pages.dev/](https://agency-n8n-workflows.pages.dev/).

Licensed under the [MIT License](../../LICENSE).
