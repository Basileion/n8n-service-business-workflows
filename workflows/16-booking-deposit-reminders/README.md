# Pre-Appointment Booking Deposit Reminders and Confirmations

> **Demo build, not a client result.** Portfolio demo for local service businesses. No performance metrics, testimonials, or client names.

- **Nodes:** 22
- **Workflow JSON:** [`n8n-booking-deposit-reminders-workflow.json`](n8n-booking-deposit-reminders-workflow.json)
- **Live page (setup notes, download, diagram):** https://agency-n8n-workflows.pages.dev/workflows/booking-deposit-reminders/
- **Import guide:** https://agency-n8n-workflows.pages.dev/guides/import-n8n-workflows/

![Diagram of Pre-appointment booking deposit reminders and confirmations](diagram.png)

## What it does

1. Runs every day at 11:30 AM America/New_York and reads the Bookings tab.
2. Skips deposits that are paid, waived, or refunded, cancelled or completed bookings, opted-out customers, bookings without a deposit, and bookings without a valid contact or HTTPS payment link.
3. Sends a first reminder when the appointment is within 72 hours and a final reminder when it is within 24 hours, by email and/or SMS with the payment link. A booking first seen within 24 hours gets only the final reminder.
4. Records `deposit_reminder_stage` and `last_deposit_reminder_at`, and emails the owner after the final reminder. It never cancels a booking automatically.
5. A `booking-deposit-paid` webhook, protected by Header Auth, checks the booking and the amount paid. A full payment marks the deposit paid and emails the owner and the customer (if the customer has an email address and has not opted out).
6. Repeat notifications for an already settled deposit are ignored. Underpayments, unknown bookings, and payments for cancelled bookings alert the owner for review.

The workflow records payment notifications; it does not charge cards or create payment links. It is separate from appointment reminders (04) and overdue invoice follow-up (06).

## Flowchart

```mermaid
flowchart LR
  A[Schedule<br/>Daily 11:30 AM] --> B[Sheets<br/>Read bookings]
  B --> C[Unpaid deposits<br/>within 72 hours<br/>skip paid, cancelled,<br/>opted-out]
  C --> D[Email reminder<br/>if email exists]
  C --> E[SMS reminder<br/>if phone exists]
  D --> F[Sheets<br/>Mark reminder sent]
  E --> F
  F --> G{Final reminder<br/>within 24 hours?}
  G -->|Yes| H[Owner alert]
  P[Webhook<br/>Deposit paid] --> Q[Check booking<br/>and amount]
  Q --> R{Full payment<br/>confirmed?}
  R -->|Yes| S[Sheets<br/>Mark deposit paid]
  S --> T[Owner and customer<br/>confirmation emails]
  R -->|Needs review| U[Owner<br/>payment review alert]
```

## Setup and import

1. Download the JSON from this folder or from the live page.
2. In n8n, open the **Workflow** menu, choose **Import from File**, and select the JSON.
3. Connect the credentials listed below.
4. Replace the placeholder values listed below.
5. Create the Google Sheet tab **Bookings** with headers: `booking_id, customer_name, email, phone, service, appointment_start, deposit_amount, deposit_status, deposit_link, deposit_reminder_stage, last_deposit_reminder_at, deposit_payment_id, deposit_paid_at, status, opted_out` (optional: `business_name, owner_email`)
6. Enter `appointment_start` as an ISO date and time with a UTC offset, for example `2026-12-31T12:00:00-05:00`.
7. Test the workflow from the editor (use the Webhook node's Test URL for the webhook trigger).
8. Publish (or activate) the workflow, then point a trusted payment integration at the Production URL for `booking-deposit-paid`, sending the Header Auth header.

Full step-by-step instructions: https://agency-n8n-workflows.pages.dev/guides/import-n8n-workflows/

## Credentials to connect

- Google Sheets OAuth2
- Email (SMTP or Gmail OAuth2)
- Twilio API, if you send SMS
- Header Auth for the Deposit Paid webhook

## Placeholders to replace

- `YOUR_BOOKINGS_SHEET_ID`
- `hello@YOURDOMAIN.com`
- `owner@YOURDOMAIN.com`
- the Twilio from-number

## Environment variables

- `TWILIO_FROM` — your Twilio sending number (or edit the from-number placeholders directly)

## Webhook paths

- `booking-deposit-paid` — expects `booking_id`, `payment_id`, `amount_paid`, and `status` (`paid` or `succeeded`). Add a mapping step if your payment provider sends a different format.

## Notes

- Runs daily at 11:30 AM America/New_York (workflow timezone).
- The 72-hour and 24-hour windows can be changed in the Classify Unpaid Deposits Code node.
- You must have consent to text or email customers.

## Want this installed for your shop?

If you would rather not wire the credentials yourself, we install and test one workflow in your n8n instance for a one-time payment of $49. Enter the workflow number at checkout.

**[Install it for $49](https://buy.stripe.com/bJe5kF0RCcJtgcsfZfcjS06)**

Need something different, or an install in Make or GoHighLevel? [Ask about custom builds](https://agency-n8n-workflows.pages.dev/?ref=github-n8n#setup).

Fixed-price packages: [https://agency-n8n-workflows.pages.dev/services/](https://agency-n8n-workflows.pages.dev/services/). All free workflows: [https://agency-n8n-workflows.pages.dev/](https://agency-n8n-workflows.pages.dev/).

Licensed under the [MIT License](../../LICENSE).
