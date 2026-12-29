# Technician On My Way Dispatch ETA Alerts

> **Demo build, not a client result.** Portfolio demo for local service businesses. No performance metrics, testimonials, or client names.

- **Nodes:** 18
- **Workflow JSON:** [`n8n-on-my-way-alerts-workflow.json`](n8n-on-my-way-alerts-workflow.json)
- **Live page (setup notes, download, diagram):** https://agency-n8n-workflows.pages.dev/workflows/on-my-way-alerts/
- **Import guide:** https://agency-n8n-workflows.pages.dev/guides/import-n8n-workflows/

![Diagram of Technician on my way dispatch ETA alerts](diagram.png)

## What it does

1. A `technician-on-my-way` webhook receives the appointment_id, and optionally eta_minutes or eta_time, the technician name, and fallback contact details.
2. Reads the Appointments tab and finds the appointment.
3. Skips appointments that are cancelled, completed, or no-shows, opted-out customers, appointments that already got an on-my-way alert, and appointments with no valid email or phone.
4. If the appointment is not on the sheet, uses contact details from the webhook payload.
5. Sends the customer an "on the way" message by email and/or SMS with the ETA ("in about 20 minutes", "around 3:30 PM", or "shortly").
6. Marks on_my_way_sent_at and sets status on_the_way.
7. A reply webhook matches the reply to the appointment, emails the owner, and marks STOP/UNSUBSCRIBE replies as opted_out.

The workflow sends the message when your dispatch app, form, or button calls the webhook. It does not track location or calculate the ETA itself. It is separate from appointment reminders (04).

## Flowchart

```mermaid
flowchart LR
  A[Webhook<br/>Technician on my way] --> B{Valid dispatch?<br/>appointment id}
  B -->|Yes| C[Sheets<br/>Read appointments]
  C --> D[Prepare alert<br/>skip cancelled, completed,<br/>opted-out, already alerted,<br/>no email or phone]
  D --> E[Email<br/>on my way + ETA]
  D --> F[SMS<br/>on my way + ETA]
  E --> G[Sheets<br/>Mark on my way sent]
  F --> G
  R[Webhook<br/>Customer reply] --> M[Match reply<br/>to appointment]
  M --> P[Owner<br/>reply alert]
  P --> T{STOP<br/>reply?}
  T -->|Yes| X[Sheets<br/>Mark opted_out]
```

## Setup and import

1. Download the JSON from this folder or from the live page.
2. In n8n, open the **Workflow** menu, choose **Import from File**, and select the JSON.
3. Connect the credentials listed below.
4. Replace the placeholder values listed below.
5. Create the Google Sheet tab **Appointments** with headers: `appointment_id, customer_name, email, phone, service, appointment_start, technician, status, on_my_way_sent_at, opted_out` (optional: `business_name, owner_email`)
6. Test the workflow from the editor (use the Webhook node's Test URL for webhook triggers).
7. Publish (or activate) the workflow, then point dispatch events at the Production URL for `technician-on-my-way` and customer replies at `on-my-way-reply`.

Full step-by-step instructions: https://agency-n8n-workflows.pages.dev/guides/import-n8n-workflows/

## Credentials to connect

- Google Sheets OAuth2
- Email (SMTP or Gmail OAuth2)
- Twilio API, if you send SMS

## Placeholders to replace

- `YOUR_APPOINTMENTS_SHEET_ID`
- `hello@YOURDOMAIN.com`
- `owner@YOURDOMAIN.com`
- the Twilio from-number

## Environment variables

- `TWILIO_FROM` — your Twilio sending number (or edit the from-number placeholders directly)

## Webhook paths

- `technician-on-my-way` — dispatch event; sends the customer one on-my-way alert with the ETA
- `on-my-way-reply` — customer replies; emails the owner and marks STOP/UNSUBSCRIBE replies as opted out

## Notes

- Workflow timezone: America/New_York (used to format eta_time).
- You must have consent to text or email customers.

## Want this installed for your shop?

If you would rather not wire the credentials yourself, we install and test one workflow in your n8n instance for a one-time payment of $49. Enter the workflow number at checkout.

**[Install it for $49](https://buy.stripe.com/bJe5kF0RCcJtgcsfZfcjS06)**

Need something different, or an install in Make or GoHighLevel? [Ask about custom builds](https://agency-n8n-workflows.pages.dev/?ref=github-n8n#setup).

Fixed-price packages: [https://agency-n8n-workflows.pages.dev/services/](https://agency-n8n-workflows.pages.dev/services/). All free workflows: [https://agency-n8n-workflows.pages.dev/](https://agency-n8n-workflows.pages.dev/).

Licensed under the [MIT License](../../LICENSE).
