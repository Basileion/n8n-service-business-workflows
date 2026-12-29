# Past-Customer Seasonal Maintenance Reminders

> **Demo build, not a client result.** Portfolio demo for local service businesses. No performance metrics, testimonials, or client names.

- **Nodes:** 16
- **Workflow JSON:** [`n8n-maintenance-reminders-workflow.json`](n8n-maintenance-reminders-workflow.json)
- **Live page (setup notes, download, diagram):** https://agency-n8n-workflows.pages.dev/workflows/maintenance-reminders/
- **Import guide:** https://agency-n8n-workflows.pages.dev/guides/import-n8n-workflows/

![Diagram of Seasonal maintenance reminders](diagram.png)

## What it does

1. Runs every day at 10:00 AM America/New_York
2. Reads the past-customer sheet
3. Skips opted-out contacts, rows missing both email and phone, rows without a customer_id, and anyone reminded in the last 60 days
4. Sends a reminder by email and/or SMS when the days since last_service_date reach the interval for service_type (configurable map: HVAC 180, gutters 180, pest 90, lawn 30, chimney 365; optional interval_days column overrides it)
5. Reminder includes a booking link, "Reply STOP to opt out" for SMS, and an unsubscribe line and link for email
6. Updates last_reminder_sent_at
7. A reply webhook matches the reply to the customer, emails the owner, and marks STOP/UNSUBSCRIBE replies as opted_out

## Flowchart

```mermaid
flowchart LR
  A[Schedule<br/>Daily 10:00 AM] --> B[Sheets<br/>Read past customers]
  B --> C[Skip opted-out,<br/>no email or phone,<br/>reminded in last 60 days]
  C --> D{Service interval<br/>passed?}
  D -->|Yes| E[Email reminder<br/>+ unsubscribe line]
  D -->|Yes| F[SMS reminder<br/>+ reply STOP]
  E --> G[Sheets<br/>Update last_reminder_sent_at]
  F --> G
  R[Webhook<br/>Customer reply] --> P[Match reply<br/>to customer]
  P --> O[Owner<br/>reply alert]
  O --> S{STOP<br/>reply?}
  S -->|Yes| X[Sheets<br/>Mark opted_out]
```

## Setup

1. Download [`n8n-maintenance-reminders-workflow.json`](n8n-maintenance-reminders-workflow.json).
2. In n8n, open a workflow canvas, open the **Workflow** menu, choose **Import from File**, and select the JSON (or paste the JSON onto the canvas).
3. Connect the credentials listed below.
4. Replace the placeholder values listed below.
5. Create the Google Sheet tab **Customers** with headers: `customer_id, name, email, phone, service_type, last_service_date, opted_out, last_reminder_sent_at (optional: interval_days, booking_link, unsubscribe_link, business_name, owner_email)`
6. Test the workflow from the editor (use the Webhook node's Test URL for webhook triggers).
7. Publish (or activate) the workflow, then point your form, app, or provider at each Production webhook URL.

Full step-by-step instructions: https://agency-n8n-workflows.pages.dev/guides/import-n8n-workflows/

## Credentials to connect

- Google Sheets OAuth2
- Email (SMTP or Gmail OAuth2)
- Twilio API, if you send SMS

## Placeholders to replace

- `YOUR_CUSTOMER_SHEET_ID`
- `hello@YOURDOMAIN.com`
- `owner@YOURDOMAIN.com`
- the Twilio from-number

## Environment variables

- `TWILIO_FROM` — your Twilio sending number (or edit the from-number placeholders directly)

## Webhook paths

- `maintenance-reply` — customer replies; emails the owner and marks STOP/UNSUBSCRIBE replies as opted out

## Notes

- Runs daily at 10:00 AM America/New_York (workflow timezone).
- Default intervals in the configurable map: HVAC 180, gutters 180, pest 90, lawn 30, chimney 365 days. An `interval_days` column overrides the map.
- Skips anyone reminded in the last 60 days.

## Want this installed for your shop?

If you would rather not wire the credentials yourself, we install and test one workflow in your n8n instance for a one-time payment of $49. Enter the workflow number at checkout.

**[Install it for $49](https://buy.stripe.com/bJe5kF0RCcJtgcsfZfcjS06)**

Need something different, or an install in Make or GoHighLevel? [Ask about custom builds](https://agency-n8n-workflows.pages.dev/?ref=github-n8n#setup).

Fixed-price packages: [https://agency-n8n-workflows.pages.dev/services/](https://agency-n8n-workflows.pages.dev/services/). All free workflows: [https://agency-n8n-workflows.pages.dev/](https://agency-n8n-workflows.pages.dev/).

Licensed under the [MIT License](../../LICENSE).
