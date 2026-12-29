# Overdue Invoice Payment Follow-up — 3, 7, and 14 Day Reminders

> **Demo build, not a client result.** Portfolio demo for local service businesses. No performance metrics, testimonials, or client names.

- **Nodes:** 13
- **Workflow JSON:** [`n8n-invoice-follow-up-workflow.json`](n8n-invoice-follow-up-workflow.json)
- **Live page (setup notes, download, diagram):** https://agency-n8n-workflows.pages.dev/workflows/invoice-follow-up/
- **Import guide:** https://agency-n8n-workflows.pages.dev/guides/import-n8n-workflows/

![Diagram of Overdue invoice follow-up](diagram.png)

## What it does

1. Runs every day at 9:00 AM America/New_York, or when an accounting export is posted to the webhook
2. Reads the invoice tracker sheet, unless the webhook payload already includes invoice rows
3. Skips invoices whose status is paid or disputed
4. Computes days overdue and sends at most one stage per invoice:
   - 3 days overdue: gentle reminder, only if stage 1 has not been sent
   - 7 days overdue: second polite follow-up, only if stage 2 has not been sent
   - 14+ days overdue: final polite notice to the customer plus an owner alert email, only if stage 3 has not been sent
5. Sends email when an email address is present and SMS when a phone number is present
6. Updates reminder_stage and last_reminded_at on the tracker row matched by invoice_id

If an invoice is already 14 or more days overdue and no reminder has been sent, it gets the final notice rather than the earlier reminders.

## Flowchart

```mermaid
flowchart LR
  A[Schedule<br/>Daily 9:00 AM] --> C[Sheets<br/>Read invoices]
  B[Webhook<br/>Accounting export] --> C
  C --> D[Filter unpaid<br/>not disputed]
  D --> E{Days<br/>overdue?}
  E -->|3 days| F[Gentle<br/>reminder]
  E -->|7 days| G[Second<br/>follow-up]
  E -->|14+ days| H[Final notice<br/>+ owner alert]
  F --> I[Sheets<br/>Update stage]
  G --> I
  H --> I
```

## Setup

1. Download [`n8n-invoice-follow-up-workflow.json`](n8n-invoice-follow-up-workflow.json).
2. In n8n, open a workflow canvas, open the **Workflow** menu, choose **Import from File**, and select the JSON (or paste the JSON onto the canvas).
3. Connect the credentials listed below.
4. Replace the placeholder values listed below.
5. Create the Google Sheet tab **Invoices** with headers: `invoice_id, customer_name, email, phone, amount, due_date, status, payment_link, reminder_stage, last_reminded_at, business_name, owner_email`
6. Test the workflow from the editor (use the Webhook node's Test URL for webhook triggers).
7. Publish (or activate) the workflow, then point your form, app, or provider at each Production webhook URL.

Full step-by-step instructions: https://agency-n8n-workflows.pages.dev/guides/import-n8n-workflows/

## Credentials to connect

- Google Sheets OAuth2
- Email (SMTP or Gmail OAuth2)
- Twilio API, if you send SMS

## Placeholders to replace

- `YOUR_INVOICE_SHEET_ID`
- `hello@YOURDOMAIN.com`
- the Twilio from-number

## Environment variables

- `TWILIO_FROM` — your Twilio sending number (or edit the from-number placeholders directly)

## Webhook paths

- `invoice-follow-up` — optional accounting export; if the payload already includes invoice rows, those are used instead of the sheet

## Notes

- Runs daily at 9:00 AM America/New_York (workflow timezone).
- If an invoice is already 14 or more days overdue and no reminder has been sent, it gets the final notice rather than the earlier reminders.
- You must have consent to text. Keep Reply STOP in SMS templates.

## Want this installed for your shop?

If you would rather not wire the credentials yourself, we install and test one workflow in your n8n instance for a one-time payment of $49. Enter the workflow number at checkout.

**[Install it for $49](https://buy.stripe.com/bJe5kF0RCcJtgcsfZfcjS06)**

Need something different, or an install in Make or GoHighLevel? [Ask about custom builds](https://agency-n8n-workflows.pages.dev/?ref=github-n8n#setup).

Fixed-price packages: [https://agency-n8n-workflows.pages.dev/services/](https://agency-n8n-workflows.pages.dev/services/). All free workflows: [https://agency-n8n-workflows.pages.dev/](https://agency-n8n-workflows.pages.dev/).

Licensed under the [MIT License](../../LICENSE).
