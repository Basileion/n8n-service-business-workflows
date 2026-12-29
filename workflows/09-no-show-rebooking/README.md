# No-Show Follow-up and Rebooking — Same Day, Day 2, Day 5

> **Demo build, not a client result.** Portfolio demo for local service businesses. No performance metrics, testimonials, or client names.

- **Nodes:** 22
- **Workflow JSON:** [`n8n-no-show-rebooking-workflow.json`](n8n-no-show-rebooking-workflow.json)
- **Live page (setup notes, download, diagram):** https://agency-n8n-workflows.pages.dev/workflows/no-show-rebooking/
- **Import guide:** https://agency-n8n-workflows.pages.dev/guides/import-n8n-workflows/

![Diagram of No-show follow-up and rebooking](diagram.png)

## What it does

1. Runs every day at 11:00 AM America/New_York
2. An optional webhook logs an appointment marked no-show to the tracker, then runs the follow-up check. A webhook post with no appointment fields runs the follow-up check only.
3. Reads the no-show tracker and only considers rows whose status is no_show. Skips opted-out rows, rows missing both email and phone, and rows without an appointment_id.
4. Sends the next unsent stage:
   - Same day or later: "we missed you" message with the rebooking link, if stage 1 has not been sent
   - Day 2 or later: check-in with the rebooking link, if stage 2 has not been sent
   - Day 5 or later: final friendly note plus an owner alert, if stage 3 has not been sent
5. Updates followup_stage and last_followed_up_at
6. A reply webhook matches the reply to the appointment, emails the owner (flagging rebook requests), and marks STOP/UNSUBSCRIBE replies as opted_out

## Flowchart

```mermaid
flowchart LR
  A[Schedule<br/>Daily 11:00 AM] --> C[Sheets<br/>Read no-show tracker]
  B[Webhook<br/>Marked no-show] --> L[Sheets<br/>Log no-show]
  L --> C
  B -.->|follow-up ping| C
  C --> D[Only status no_show;<br/>skip opted-out and<br/>no email or phone]
  D --> E{Next unsent<br/>stage?}
  E -->|Same day+| F[We missed you<br/>+ rebook link]
  E -->|Day 2+| G[Check-in<br/>+ rebook link]
  E -->|Day 5+| H[Final friendly<br/>note]
  H --> O[Owner<br/>alert]
  F --> I[Sheets<br/>Update stage]
  G --> I
  H --> I
  O --> I
  R[Webhook<br/>Customer reply] --> M[Match reply<br/>to appointment]
  M --> S[Owner<br/>reply alert]
  S --> T{STOP<br/>reply?}
  T -->|Yes| X[Sheets<br/>Mark opted_out]
```

## Setup

1. Download [`n8n-no-show-rebooking-workflow.json`](n8n-no-show-rebooking-workflow.json).
2. In n8n, open a workflow canvas, open the **Workflow** menu, choose **Import from File**, and select the JSON (or paste the JSON onto the canvas).
3. Connect the credentials listed below.
4. Replace the placeholder values listed below.
5. Create the Google Sheet tab **NoShows** with headers: `appointment_id, customer_name, email, phone, service, appointment_at, no_show_at, status, rebook_link, followup_stage, last_followed_up_at, opted_out, business_name, owner_email`
6. Test the workflow from the editor (use the Webhook node's Test URL for webhook triggers).
7. Publish (or activate) the workflow, then point your form, app, or provider at each Production webhook URL.

Full step-by-step instructions: https://agency-n8n-workflows.pages.dev/guides/import-n8n-workflows/

## Credentials to connect

- Google Sheets OAuth2
- Email (SMTP or Gmail OAuth2)
- Twilio API, if you send SMS

## Placeholders to replace

- `YOUR_NOSHOW_SHEET_ID`
- `hello@YOURDOMAIN.com`
- `owner@YOURDOMAIN.com`
- the Twilio from-number

## Environment variables

- `TWILIO_FROM` — your Twilio sending number (or edit the from-number placeholders directly)

## Webhook paths

- `no-show` — logs an appointment marked no-show, then runs the follow-up check
- `no-show-reply` — customer replies; emails the owner (flagging rebook requests) and marks STOP/UNSUBSCRIBE replies as opted out

## Notes

- Runs daily at 11:00 AM America/New_York (workflow timezone).
- Only rows whose status is `no_show` are considered.

## Want this installed for your shop?

If you would rather not wire the credentials yourself, we install and test one workflow in your n8n instance for a one-time payment of $49. Enter the workflow number at checkout.

**[Install it for $49](https://buy.stripe.com/bJe5kF0RCcJtgcsfZfcjS06)**

Need something different, or an install in Make or GoHighLevel? [Ask about custom builds](https://agency-n8n-workflows.pages.dev/?ref=github-n8n#setup).

Fixed-price packages: [https://agency-n8n-workflows.pages.dev/services/](https://agency-n8n-workflows.pages.dev/services/). All free workflows: [https://agency-n8n-workflows.pages.dev/](https://agency-n8n-workflows.pages.dev/).

Licensed under the [MIT License](../../LICENSE).
