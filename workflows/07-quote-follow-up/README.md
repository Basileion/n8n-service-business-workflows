# Quote & Estimate Follow-up — Day 2, 5, and 10

> **Demo build, not a client result.** Portfolio demo for local service businesses. No performance metrics, testimonials, or client names.

- **Nodes:** 18
- **Workflow JSON:** [`n8n-quote-follow-up-workflow.json`](n8n-quote-follow-up-workflow.json)
- **Live page (setup notes, download, diagram):** https://agency-n8n-workflows.pages.dev/workflows/quote-follow-up/
- **Import guide:** https://agency-n8n-workflows.pages.dev/guides/import-n8n-workflows/

![Diagram of Quote and estimate follow-up](diagram.png)

## What it does

1. Runs every day at 9:30 AM America/New_York
2. An optional webhook logs a newly sent quote or estimate to the tracker. A webhook post with no quote fields runs the follow-up check instead.
3. Reads the quote tracker and skips status accepted, declined, expired, or paused, and skips rows missing both email and phone
4. Computes days since sent_at and sends the next unsent stage:
   - Day 2+: gentle check-in, only if stage 1 has not been sent
   - Day 5+: second helpful follow-up with a common-questions note and booking/approval link, only if stage 2 has not been sent
   - Day 10+: polite final close-the-loop message plus an owner alert, only if stage 3 has not been sent
5. Updates followup_stage and last_followed_up_at
6. A separate reply webhook emails the owner when a prospect replies

## Flowchart

```mermaid
flowchart LR
  A[Schedule<br/>Daily 9:30 AM] --> C[Sheets<br/>Read quotes]
  B[Webhook<br/>New quote sent] --> L[Sheets<br/>Log new quote]
  B -.->|follow-up ping| C
  C --> D[Skip accepted,<br/>declined, expired,<br/>paused]
  D --> E{Next unsent<br/>stage?}
  E -->|Day 2+| F[Gentle<br/>check-in]
  E -->|Day 5+| G[Helpful<br/>follow-up]
  E -->|Day 10+| H[Final close-<br/>the-loop]
  H --> O[Owner<br/>alert]
  F --> I[Sheets<br/>Update stage]
  G --> I
  H --> I
  O --> I
  R[Webhook<br/>Prospect reply] --> S[Owner<br/>reply alert]
```

## Setup

1. Download [`n8n-quote-follow-up-workflow.json`](n8n-quote-follow-up-workflow.json).
2. In n8n, open a workflow canvas, open the **Workflow** menu, choose **Import from File**, and select the JSON (or paste the JSON onto the canvas).
3. Connect the credentials listed below.
4. Replace the placeholder values listed below.
5. Create the Google Sheet tab **Quotes** with headers: `quote_id, customer_name, email, phone, service, amount, sent_at, status, booking_link, followup_stage, last_followed_up_at, business_name, owner_email`
6. Test the workflow from the editor (use the Webhook node's Test URL for webhook triggers).
7. Publish (or activate) the workflow, then point your form, app, or provider at each Production webhook URL.

Full step-by-step instructions: https://agency-n8n-workflows.pages.dev/guides/import-n8n-workflows/

## Credentials to connect

- Google Sheets OAuth2
- Email (SMTP or Gmail OAuth2)
- Twilio API, if you send SMS

## Placeholders to replace

- `YOUR_QUOTE_SHEET_ID`
- `hello@YOURDOMAIN.com`
- `owner@YOURDOMAIN.com`
- the Twilio from-number

## Environment variables

- `TWILIO_FROM` — your Twilio sending number (or edit the from-number placeholders directly)

## Webhook paths

- `quote-sent` — logs a newly sent quote; a post with no quote fields runs the follow-up check instead
- `quote-reply` — prospect replies; emails the owner

## Notes

- Runs daily at 9:30 AM America/New_York (workflow timezone).

## Want this installed for your shop?

If you would rather not wire the credentials yourself, we install and test one workflow in your n8n instance for a one-time payment of $49. Enter the workflow number at checkout.

**[Install it for $49](https://buy.stripe.com/bJe5kF0RCcJtgcsfZfcjS06)**

Need something different, or an install in Make or GoHighLevel? [Ask about custom builds](https://agency-n8n-workflows.pages.dev/?ref=github-n8n#setup).

Fixed-price packages: [https://agency-n8n-workflows.pages.dev/services/](https://agency-n8n-workflows.pages.dev/services/). All free workflows: [https://agency-n8n-workflows.pages.dev/](https://agency-n8n-workflows.pages.dev/).

Licensed under the [MIT License](../../LICENSE).
