# Customer Referral Requests and Referral Tracker

> **Demo build, not a client result.** Portfolio demo for local service businesses. No performance metrics, testimonials, or client names.

- **Nodes:** 21
- **Workflow JSON:** [`n8n-referral-requests-workflow.json`](n8n-referral-requests-workflow.json)
- **Live page (setup notes, download, diagram):** https://agency-n8n-workflows.pages.dev/workflows/referral-requests/
- **Import guide:** https://agency-n8n-workflows.pages.dev/guides/import-n8n-workflows/

![Diagram of Customer referral requests and referral tracker](diagram.png)

## What it does

1. Runs every day at 12:00 PM America/New_York and reads the Jobs tab.
2. Skips jobs that are not completed, opted-out customers, customers marked do_not_ask_referrals, rows missing both email and phone, rows without a job_id or customer_id, and jobs that already got a referral request.
3. Sends one referral request by email and/or SMS when the job was completed at least 3 days ago and the customer has not received a referral request in the last 90 days (checked across all of that customer's jobs, and at most one request per customer per run).
4. The request includes a personal referral link and referral code (an existing referral_code is kept; otherwise a stable code is derived from customer_id) and an optional reward_note from the sheet.
5. Updates referral_requested_at and referral_code on the Jobs tab.
6. A referral-submitted webhook logs a valid referral (referral code plus the referred person's name, email, or phone) to the Referrals tab with reward_status pending and emails the owner.
7. A reply webhook matches the reply to the customer, emails the owner, and marks STOP/UNSUBSCRIBE replies as opted_out.

The same referral request goes to every eligible customer. It does not depend on any satisfaction score or review, and it is separate from the post-job review request workflow (05). Rewards are tracked for the owner to handle; the workflow does not pay out rewards.

## Flowchart

```mermaid
flowchart LR
  A[Schedule<br/>Daily 12:00 PM] --> B[Sheets<br/>Read completed jobs]
  B --> C[Skip not completed,<br/>opted-out, do-not-ask,<br/>no email or phone,<br/>already asked]
  C --> D{Job done 3+ days<br/>and no request in<br/>last 90 days?}
  D -->|Yes| E[Email referral<br/>request + link]
  D -->|Yes| F[SMS referral<br/>request + link]
  E --> G[Sheets<br/>Mark requested<br/>+ referral code]
  F --> G
  S[Webhook<br/>Referral submitted] --> V{Valid referral?<br/>code + contact}
  V -->|Yes| L[Sheets<br/>Log referral<br/>reward pending]
  L --> O[Owner<br/>new referral alert]
  R[Webhook<br/>Customer reply] --> M[Match reply<br/>to customer]
  M --> P[Owner<br/>reply alert]
  P --> T{STOP<br/>reply?}
  T -->|Yes| X[Sheets<br/>Mark opted_out]
```

## Setup and import

1. Download the JSON from this folder or from the live page.
2. In n8n, open the **Workflow** menu, choose **Import from File**, and select the JSON.
3. Connect the credentials listed below.
4. Replace the placeholder values listed below.
5. Create the Google Sheet tab **Jobs** with headers: `job_id, customer_id, customer_name, email, phone, service, job_status, job_completed_at, referral_requested_at, referral_code, opted_out, do_not_ask_referrals` (optional: `reward_note, referral_link_base, business_name, owner_email`)
6. Create the Google Sheet tab **Referrals** with headers: `referral_id, referral_code, referrer_customer_id, referred_name, referred_email, referred_phone, service, notes, received_at, status, reward_status, reward_note`
7. Test the workflow from the editor (use the Webhook node's Test URL for webhook triggers).
8. Publish (or activate) the workflow, then point your referral form at the Production URL for `referral-submitted` and customer replies at the Production URL for `referral-reply`.

Full step-by-step instructions: https://agency-n8n-workflows.pages.dev/guides/import-n8n-workflows/

## Credentials to connect

- Google Sheets OAuth2
- Email (SMTP or Gmail OAuth2)
- Twilio API, if you send SMS

## Placeholders to replace

- `YOUR_REFERRAL_SHEET_ID`
- `hello@YOURDOMAIN.com`
- `owner@YOURDOMAIN.com`
- the Twilio from-number
- the default referral link base `https://YOURDOMAIN.com/refer` (or set `referral_link_base` per row)

## Environment variables

- `TWILIO_FROM` — your Twilio sending number (or edit the from-number placeholders directly)

## Webhook paths

- `referral-submitted` — logs a valid referral to the Referrals tab with reward_status pending and emails the owner
- `referral-reply` — customer replies; emails the owner and marks STOP/UNSUBSCRIBE replies as opted out

## Notes

- Runs daily at 12:00 PM America/New_York (workflow timezone).
- The 3-day wait and 90-day repeat window can be changed in the Classify Referral Requests Code node.
- You must have consent to text or email customers. If you offer a referral reward, check the rules that apply to referral programs in your area and industry.

## Want this installed for your shop?

If you would rather not wire the credentials yourself, we install and test one workflow in your n8n instance for a one-time payment of $49. Enter the workflow number at checkout.

**[Install it for $49](https://buy.stripe.com/bJe5kF0RCcJtgcsfZfcjS06)**

Need something different, or an install in Make or GoHighLevel? [Ask about custom builds](https://agency-n8n-workflows.pages.dev/?ref=github-n8n#setup).

Fixed-price packages: [https://agency-n8n-workflows.pages.dev/services/](https://agency-n8n-workflows.pages.dev/services/). All free workflows: [https://agency-n8n-workflows.pages.dev/](https://agency-n8n-workflows.pages.dev/).

Licensed under the [MIT License](../../LICENSE).
