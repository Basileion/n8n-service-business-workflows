# Dormant Lead Reactivation Sequence

> **Demo build, not a client result.** Portfolio demo for local service businesses. No performance metrics, testimonials, or client names.

- **Nodes:** 20
- **Workflow JSON:** [`n8n-dormant-lead-reactivation-workflow.json`](n8n-dormant-lead-reactivation-workflow.json)
- **Live page (setup notes, download, diagram):** https://agency-n8n-workflows.pages.dev/workflows/dormant-lead-reactivation/
- **Import guide:** https://agency-n8n-workflows.pages.dev/guides/import-n8n-workflows/

![Diagram of Dormant lead reactivation sequence](diagram.png)

## What it does

1. Runs every day at 10:30 AM America/New_York and reads the Leads tab.
2. Skips leads without a lead_id, leads whose status is booked, won, converted, customer, lost, closed, not interested, spam, duplicate, or unsubscribed, leads marked booked, opted_out, or do_not_contact, leads missing both a valid email and phone, and leads that already received all 3 steps.
3. Sends the next unsent step by email and/or SMS with a booking link: step 1 at 30 days since last contact (or created_at), step 2 at 60 days, step 3 (final) at 90 days.
4. Sends at most one step per lead per run, and waits at least 14 days after the previous reactivation message.
5. Updates reactivation_stage and last_reactivation_at, and emails the owner after the final step.
6. A reply webhook matches the reply to the lead, emails the owner (flagging replies that mention booking), marks STOP/UNSUBSCRIBE replies as opted_out, and marks other matched replies as replied with last_contact_at updated.

This workflow is for leads that never booked. It is separate from lead capture (01), which handles new inquiries, and quote follow-up (07), which follows up on open quotes over 2 to 10 days.

## Flowchart

```mermaid
flowchart LR
  A[Schedule<br/>Daily 10:30 AM] --> B[Sheets<br/>Read leads]
  B --> C[Skip booked, lost,<br/>opted-out, do-not-contact,<br/>no email or phone,<br/>finished sequence]
  C --> D{Next unsent step<br/>due? 30, 60,<br/>or 90 days since<br/>last contact}
  D -->|Yes| E[Email<br/>reactivation message]
  D -->|Yes| F[SMS<br/>reactivation message]
  E --> G[Sheets<br/>Update stage]
  F --> G
  G --> H{Final<br/>step?}
  H -->|Yes| I[Owner<br/>final step alert]
  R[Webhook<br/>Lead reply] --> M[Match reply<br/>to lead]
  M --> P[Owner<br/>reply alert]
  P --> T{STOP<br/>reply?}
  T -->|Yes| X[Sheets<br/>Mark opted_out]
  T -->|No| Y[Sheets<br/>Mark replied]
```

## Setup and import

1. Download the JSON from this folder or from the live page.
2. In n8n, open the **Workflow** menu, choose **Import from File**, and select the JSON.
3. Connect the credentials listed below.
4. Replace the placeholder values listed below.
5. Create the Google Sheet tab **Leads** with headers: `lead_id, lead_name, email, phone, service, status, booked, created_at, last_contact_at, reactivation_stage, last_reactivation_at, opted_out, do_not_contact` (optional: `booking_link, business_name, owner_email`)
6. Test the workflow from the editor (use the Webhook node's Test URL for webhook triggers).
7. Publish (or activate) the workflow so the 10:30 AM schedule runs, then point lead replies at the Production URL for `lead-reactivation-reply`.

Full step-by-step instructions: https://agency-n8n-workflows.pages.dev/guides/import-n8n-workflows/

## Credentials to connect

- Google Sheets OAuth2
- Email (SMTP or Gmail OAuth2)
- Twilio API, if you send SMS

## Placeholders to replace

- `YOUR_LEADS_SHEET_ID`
- `hello@YOURDOMAIN.com`
- `owner@YOURDOMAIN.com`
- the Twilio from-number
- the default booking link `https://YOURDOMAIN.com/book` (or set `booking_link` per row)

## Environment variables

- `TWILIO_FROM` — your Twilio sending number (or edit the from-number placeholders directly)

## Webhook paths

- `lead-reactivation-reply` — lead replies; emails the owner, marks STOP/UNSUBSCRIBE replies as opted out, and marks other matched replies as replied

## Notes

- Runs daily at 10:30 AM America/New_York (workflow timezone).
- The 30, 60, and 90 day steps and the 14-day minimum gap can be changed in the Classify Dormant Leads Code node.
- You must have consent to text or email leads.

## Want this installed for your shop?

If you would rather not wire the credentials yourself, we install and test one workflow in your n8n instance for a one-time payment of $49. Enter the workflow number at checkout.

**[Install it for $49](https://buy.stripe.com/bJe5kF0RCcJtgcsfZfcjS06)**

Need something different, or an install in Make or GoHighLevel? [Ask about custom builds](https://agency-n8n-workflows.pages.dev/?ref=github-n8n#setup).

Fixed-price packages: [https://agency-n8n-workflows.pages.dev/services/](https://agency-n8n-workflows.pages.dev/services/). All free workflows: [https://agency-n8n-workflows.pages.dev/](https://agency-n8n-workflows.pages.dev/).

Licensed under the [MIT License](../../LICENSE).
