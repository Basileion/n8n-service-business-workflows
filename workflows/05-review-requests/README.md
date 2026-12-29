# Post-Job Google Review Requests — No Review Gating

> **Demo build, not a client result.** Portfolio demo for local service businesses. No performance metrics, testimonials, or client names.

- **Nodes:** 20
- **Workflow JSON:** [`n8n-review-requests-workflow.json`](n8n-review-requests-workflow.json)
- **Live page (setup notes, download, diagram):** https://agency-n8n-workflows.pages.dev/workflows/review-requests/
- **Import guide:** https://agency-n8n-workflows.pages.dev/guides/import-n8n-workflows/

![Diagram of Post-job review requests](diagram.png)

## What it does

1. Starts on a job-completed webhook (or an invoice-paid / CRM job-completed event)
2. Validates that the customer has a name and a usable phone or email
3. Reads a Google Sheet and skips the customer if a review request was already sent to the same phone or email within 30 days
4. Waits 2 hours, then waits until quiet hours end (default 9:00 PM–8:00 AM in the business timezone) before sending
5. Sends a polite SMS when a phone is present, otherwise an email. Every message includes the direct Google Business Profile review link and an option to reply privately if anything needs attention. The same review link goes to every eligible customer. There is no satisfaction filter and no review gating.
6. Logs sends and skips to the sheet
7. A second webhook accepts inbound replies and emails an owner alert

## Flowchart

```mermaid
flowchart LR
  A[Webhook<br/>Job completed] --> B[Validate<br/>contact]
  B --> C{Valid<br/>contact?}
  C -->|no| S[Sheets<br/>Log skip]
  C -->|yes| D[Sheets<br/>Read log]
  D --> E{Sent in<br/>last 30 days?}
  E -->|yes| S
  E -->|no| F[Wait<br/>2 hours]
  F --> G[Respect<br/>quiet hours]
  G --> H{Phone?}
  H -->|yes| I[SMS + review link<br/>+ private reply]
  H -->|no| J[Email + review link<br/>+ private reply]
  I --> K[Sheets<br/>Log send]
  J --> K
  L[Webhook<br/>Customer reply] --> M[Owner<br/>alert]
  M --> N[Sheets<br/>Log reply]
```

## Setup

1. Download [`n8n-review-requests-workflow.json`](n8n-review-requests-workflow.json).
2. In n8n, open a workflow canvas, open the **Workflow** menu, choose **Import from File**, and select the JSON (or paste the JSON onto the canvas).
3. Connect the credentials listed below.
4. Replace the placeholder values listed below.
5. Create the Google Sheet tab **ReviewRequests** with headers: `phone, email, name, job_id, event, channel, status, message_preview, reply, sent_at`
6. Test the workflow from the editor (use the Webhook node's Test URL for webhook triggers).
7. Publish (or activate) the workflow, then point your form, app, or provider at each Production webhook URL.

Full step-by-step instructions: https://agency-n8n-workflows.pages.dev/guides/import-n8n-workflows/

## Credentials to connect

- Google Sheets OAuth2
- Twilio API — node **Twilio SMS — Review Request**
- Email (SMTP or Gmail OAuth2) — nodes **Email — Review Request**, **Email — Owner Alert**

## Placeholders to replace

- `YOUR_REVIEW_SHEET_ID`
- `hello@YOURDOMAIN.com`
- `owner@YOURDOMAIN.com`
- the Twilio from-number
- `YOUR_PLACE_ID` in the Google review link

## Environment variables

- `TWILIO_FROM` — your Twilio sending number (or edit the from-number placeholders directly)

## Webhook paths

- `review-request` — job-completed or invoice-paid event
- `review-reply` — inbound SMS or email replies

## Notes

- The job webhook responds as soon as it is received, so the caller is not held during the 2-hour wait.
- Quiet hours default to 9:00 PM–8:00 AM in the business timezone.
- You must have consent to text. Keep opt-out language (Reply STOP) in the SMS template.

## Want this installed for your shop?

If you would rather not wire the credentials yourself, we install and test one workflow in your n8n instance for a one-time payment of $49. Enter the workflow number at checkout.

**[Install it for $49](https://buy.stripe.com/bJe5kF0RCcJtgcsfZfcjS06)**

Need something different, or an install in Make or GoHighLevel? [Ask about custom builds](https://agency-n8n-workflows.pages.dev/?ref=github-n8n#setup).

Fixed-price packages: [https://agency-n8n-workflows.pages.dev/services/](https://agency-n8n-workflows.pages.dev/services/). All free workflows: [https://agency-n8n-workflows.pages.dev/](https://agency-n8n-workflows.pages.dev/).

Licensed under the [MIT License](../../LICENSE).
