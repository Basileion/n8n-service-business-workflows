# Free n8n Workflows for Local Service Businesses

Sixteen import-ready [n8n](https://n8n.io) workflow demos for local service businesses: lead capture, inbox triage, missed-call text-back, appointment reminders, review requests, invoice and quote follow-up, maintenance reminders, no-show rebooking, client onboarding, renewal reminders, customer referral requests, a cancellation waitlist, dormant lead reactivation, technician on-my-way alerts, and booking deposit reminders.

> **These are demo builds, not client results.** They are portfolio demos. They do not include performance metrics, testimonials, or client names. You need your own n8n instance and API credentials.

- Live site with setup pages for every workflow: https://agency-n8n-workflows.pages.dev/
- Step-by-step import guide: https://agency-n8n-workflows.pages.dev/guides/import-n8n-workflows/
- Fixed-price deployment: https://agency-n8n-workflows.pages.dev/services/

## Want this installed for your shop?

If you would rather not wire the credentials yourself, we install and test one workflow in your n8n instance for a one-time payment of $49. Enter the workflow number at checkout.

**[Install it for $49](https://buy.stripe.com/bJe5kF0RCcJtgcsfZfcjS06)**

Need something different, or an install in Make or GoHighLevel? [Ask about custom builds](https://agency-n8n-workflows.pages.dev/?ref=github-n8n#setup).

## The 16 workflows

| # | Workflow | Folder | JSON | Live demo page | Nodes | What it does |
|---|----------|--------|------|----------------|-------|--------------|
| 01 | Lead capture and qualification | [workflows/01-lead-capture/](workflows/01-lead-capture/) | [JSON](workflows/01-lead-capture/n8n-lead-capture-workflow.json) | [lead-capture](https://agency-n8n-workflows.pages.dev/workflows/lead-capture/) | 9 | Webhook lead is AI-scored 1–10 and tiered hot/warm/cold, logged to Google Sheets, then gets a hot follow-up or a warm/cold acknowledgement. |
| 02 | Inbox triage and draft replies | [workflows/02-inbox-triage/](workflows/02-inbox-triage/) | [JSON](workflows/02-inbox-triage/n8n-inbox-triage-workflow.json) | [inbox-triage](https://agency-n8n-workflows.pages.dev/workflows/inbox-triage/) | 9 | Polls Gmail for unread mail, AI-classifies it, logs it to a sheet, creates a Gmail draft reply and Slack alert for non-spam, and labels spam. Drafts only; it never auto-sends. |
| 03 | Missed-call text-back | [workflows/03-missed-call-text-back/](workflows/03-missed-call-text-back/) | [JSON](workflows/03-missed-call-text-back/n8n-missed-call-text-back-workflow.json) | [missed-call-text-back](https://agency-n8n-workflows.pages.dev/workflows/missed-call-text-back/) | 10 | Webhook for missed_call or appointment_reminder events: sends an instant Twilio SMS text-back with a YES-to-book CTA, or an AI-composed appointment reminder SMS, and logs to a sheet. |
| 04 | Appointment reminders | [workflows/04-appointment-reminders/](workflows/04-appointment-reminders/) | [JSON](workflows/04-appointment-reminders/n8n-appointment-reminders-workflow.json) | [appointment-reminders](https://agency-n8n-workflows.pages.dev/workflows/appointment-reminders/) | 19 | Starts from a Google Calendar event or booking webhook, sends SMS and email reminders 24 hours and 2 hours before, and handles C (confirm), R (reschedule) and STOP replies. |
| 05 | Post-job review requests | [workflows/05-review-requests/](workflows/05-review-requests/) | [JSON](workflows/05-review-requests/n8n-review-requests-workflow.json) | [review-requests](https://agency-n8n-workflows.pages.dev/workflows/review-requests/) | 20 | Job-completed webhook, validates contact, skips repeats within 30 days, waits 2 hours and for quiet hours to end, then sends the same review link to every eligible customer by SMS or email. No review gating. |
| 06 | Overdue invoice follow-up | [workflows/06-invoice-follow-up/](workflows/06-invoice-follow-up/) | [JSON](workflows/06-invoice-follow-up/n8n-invoice-follow-up-workflow.json) | [invoice-follow-up](https://agency-n8n-workflows.pages.dev/workflows/invoice-follow-up/) | 13 | Daily 9:00 AM check of the invoice tracker; skips paid or disputed invoices and sends at most one polite reminder stage at 3, 7, or 14+ days overdue, with an owner alert at the final stage. |
| 07 | Quote and estimate follow-up | [workflows/07-quote-follow-up/](workflows/07-quote-follow-up/) | [JSON](workflows/07-quote-follow-up/n8n-quote-follow-up-workflow.json) | [quote-follow-up](https://agency-n8n-workflows.pages.dev/workflows/quote-follow-up/) | 18 | Daily 9:30 AM check of the quote tracker; skips accepted, declined, expired or paused quotes and sends the next unsent follow-up on day 2, 5, or 10, with an owner alert and a reply webhook. |
| 08 | Seasonal maintenance reminders | [workflows/08-maintenance-reminders/](workflows/08-maintenance-reminders/) | [JSON](workflows/08-maintenance-reminders/n8n-maintenance-reminders-workflow.json) | [maintenance-reminders](https://agency-n8n-workflows.pages.dev/workflows/maintenance-reminders/) | 16 | Daily 10:00 AM check of past customers; skips opted-out and recently reminded contacts and sends a reminder with a booking link when the service interval has passed. STOP replies are marked opted out. |
| 09 | No-show follow-up and rebooking | [workflows/09-no-show-rebooking/](workflows/09-no-show-rebooking/) | [JSON](workflows/09-no-show-rebooking/n8n-no-show-rebooking-workflow.json) | [no-show-rebooking](https://agency-n8n-workflows.pages.dev/workflows/no-show-rebooking/) | 22 | Daily 11:00 AM check of the no-show tracker; sends a rebooking message the same day and check-ins on day 2 and day 5, alerts the owner on the final stage and on replies, and honors STOP. |
| 10 | New client onboarding | [workflows/10-client-onboarding/](workflows/10-client-onboarding/) | [JSON](workflows/10-client-onboarding/n8n-client-onboarding-workflow.json) | [client-onboarding](https://agency-n8n-workflows.pages.dev/workflows/client-onboarding/) | 22 | Daily 9:00 AM check of newly signed clients; sends a welcome with the intake form, an intake reminder or kickoff scheduling message, and a day-10 check-in with an owner alert. Honors STOP. |
| 11 | Contract and warranty renewal reminders | [workflows/11-renewal-reminders/](workflows/11-renewal-reminders/) | [JSON](workflows/11-renewal-reminders/n8n-renewal-reminders-workflow.json) | [renewal-reminders](https://agency-n8n-workflows.pages.dev/workflows/renewal-reminders/) | 22 | Daily 8:30 AM check of active contracts; sends renewal reminders 30, 14, and 3 days before the end date plus one lapsed note within 30 days after, with owner alerts and STOP handling. |
| 12 | Customer referral requests and referral tracker | [workflows/12-referral-requests/](workflows/12-referral-requests/) | [JSON](workflows/12-referral-requests/n8n-referral-requests-workflow.json) | [referral-requests](https://agency-n8n-workflows.pages.dev/workflows/referral-requests/) | 21 | Daily 12:00 PM check of completed jobs; sends one referral request with a personal referral link at least 3 days after the job, at most once per customer every 90 days, logs submitted referrals to a tracker with the reward pending, and alerts the owner on new referrals and replies. Honors STOP. No review gating. |
| 13 | Last-minute cancellation waitlist and slot filler | [workflows/13-cancellation-waitlist/](workflows/13-cancellation-waitlist/) | [JSON](workflows/13-cancellation-waitlist/n8n-cancellation-waitlist-workflow.json) | [cancellation-waitlist](https://agency-n8n-workflows.pages.dev/workflows/cancellation-waitlist/) | 29 | Appointment-cancelled webhook offers the open slot to the first 3 eligible waitlist entries by join date by email or SMS with a claim link; the first valid claim wins, the owner is alerted, other offers return to waiting, and STOP replies are removed. |
| 14 | Dormant lead reactivation | [workflows/14-dormant-lead-reactivation/](workflows/14-dormant-lead-reactivation/) | [JSON](workflows/14-dormant-lead-reactivation/n8n-dormant-lead-reactivation-workflow.json) | [dormant-lead-reactivation](https://agency-n8n-workflows.pages.dev/workflows/dormant-lead-reactivation/) | 20 | Daily 10:30 AM check of leads that never booked; sends the next unsent check-in with a booking link at 30, 60, and 90 days since last contact, alerts the owner after the final step, marks STOP replies opted out, and marks other replies as replied. |
| 15 | Technician on-my-way alerts | [workflows/15-on-my-way-alerts/](workflows/15-on-my-way-alerts/) | [JSON](workflows/15-on-my-way-alerts/n8n-on-my-way-alerts-workflow.json) | [on-my-way-alerts](https://agency-n8n-workflows.pages.dev/workflows/on-my-way-alerts/) | 18 | Technician-on-my-way webhook looks up the appointment and sends the customer one on-my-way message by email or SMS with the ETA, skipping cancelled, completed, opted-out, and already-alerted appointments; marks the alert sent, and marks STOP replies opted out. |
| 16 | Booking deposit reminders and confirmations | [workflows/16-booking-deposit-reminders/](workflows/16-booking-deposit-reminders/) | [JSON](workflows/16-booking-deposit-reminders/n8n-booking-deposit-reminders-workflow.json) | [booking-deposit-reminders](https://agency-n8n-workflows.pages.dev/workflows/booking-deposit-reminders/) | 22 | Daily 11:30 AM check of upcoming bookings; sends reminders for unpaid deposits within 72 hours and a final reminder within 24 hours with an owner alert; a payment webhook records full deposits and sends confirmations, or alerts the owner to review the payment. |

Each folder contains the n8n JSON, a diagram PNG, the Mermaid source (`diagram.mmd`), and a README with setup notes.

## How the workflows fit together

Each workflow is a separate, standalone n8n workflow. The diagram shows where each one sits in a typical service-business customer journey; the workflows do not call each other automatically.

~~~mermaid
flowchart LR
  subgraph Win["Win the customer"]
    LC["01 Lead capture<br/>and qualification"]
    IT["02 Inbox triage<br/>and draft replies"]
    MC["03 Missed-call<br/>text-back"]
    QF["07 Quote follow-up<br/>day 2, 5, 10"]
    DL["14 Dormant lead reactivation<br/>30, 60, 90 days"]
  end
  subgraph Deliver["Book and deliver"]
    CO["10 Client onboarding<br/>welcome, intake, kickoff"]
    AR["04 Appointment reminders<br/>24h + 2h"]
    NS["09 No-show rebooking<br/>same day, day 2, 5"]
    WL["13 Cancellation waitlist<br/>fills open slots"]
    DP["16 Booking deposits<br/>72h + 24h before"]
    OM["15 On-my-way alerts<br/>dispatch ETA"]
  end
  subgraph Keep["Get paid and keep"]
    IF["06 Invoice follow-up<br/>3, 7, 14 days"]
    RR["05 Review requests<br/>post-job"]
    MR["08 Maintenance reminders<br/>past customers"]
    RN["11 Renewal reminders<br/>30, 14, 3 days before"]
    RF["12 Referral requests<br/>3+ days after job"]
  end
  LC --> QF
  DL -.->|quiet leads| QF
  IT --> QF
  MC --> AR
  QF --> CO
  CO --> AR
  CO -.-> DP
  DP -.-> AR
  AR --> NS
  NS --> AR
  WL -.->|fills cancelled slots| AR
  AR --> OM
  AR --> IF
  IF --> RR
  RR --> MR
  MR --> RN
  RR --> RF
~~~

Per-workflow diagrams: each folder has a Mermaid flowchart in its README and a `diagram.png`.

## Setup and import

The same steps work in n8n Cloud and on a self-hosted instance. Full guide: https://agency-n8n-workflows.pages.dev/guides/import-n8n-workflows/

1. **Download** the JSON from the workflow folder above (or from its live demo page).
2. **Import**: in n8n, open a workflow canvas, open the **Workflow** menu, choose **Import from File**, and select the JSON. You can also copy the JSON and paste it onto the canvas.
3. **Connect credentials**: open each node that asks for a credential and create or select your own. Each workflow README lists the credentials it needs.
4. **Replace placeholders**: sender addresses such as `hello@YOURDOMAIN.com`, Google Sheet IDs (`YOUR_..._SHEET_ID`), Twilio from-numbers (or the `TWILIO_FROM` environment variable), and the Slack channel.
5. **Create the Google Sheet tab and headers** listed in that workflow's README.
6. **Test** from the editor. For webhook triggers, use the Webhook node's Test URL.
7. **Publish** (or activate) the workflow, then point your form, calendar tool, or phone provider at the Production webhook URL.

You must have consent to send SMS or marketing email. Keep opt-out language, such as Reply STOP, in any SMS templates you send.

### Credentials by workflow

| Workflow | Credentials to connect |
|----------|------------------------|
| 01 Lead capture | A chat model (OpenAI, or swap in another model node), Google Sheets, and email (SMTP or Gmail) |
| 02 Inbox triage | Gmail, a chat model, Google Sheets, and Slack if you want alerts |
| 03 Missed-call text-back | Twilio, a chat model, and Google Sheets |
| 04 Appointment reminders | Google Calendar, Twilio, email (SMTP or Gmail), and Google Sheets |
| 05 Review requests | Google Sheets, Twilio, and email (SMTP or Gmail) |
| 06–15 Invoice, quote, maintenance, no-show, onboarding, renewal, referral, cancellation waitlist, dormant lead reactivation, on-my-way alerts | Google Sheets, email (SMTP or Gmail), and Twilio if you send SMS |
| 16 Booking deposit reminders | Google Sheets, email (SMTP or Gmail), Twilio if you send SMS, and Header Auth for the payment webhook |

## Want it deployed for you? Fixed-price packages

If you would rather have a workflow installed, credentialed, and wired to your tools, done-for-you deployment is available in n8n, Make, or GoHighLevel.

- **Services and pricing:** https://agency-n8n-workflows.pages.dev/services/
- **All free workflows:** https://agency-n8n-workflows.pages.dev/
- **Contact:** email basileion.ops@gmail.com

Fixed-price packages from the services page:

| Service | Basic | Standard | Premium |
|---------|-------|----------|---------|
| AI lead capture and qualification (n8n or Make) | Spark — $149, 3-day delivery | Lead Machine — $499, 5-day delivery | Revenue Engine — $1,199, 7-day delivery |
| AI inbox triage and draft replies (n8n) | Sorter — $179, 3-day delivery | Inbox Copilot — $549, 5-day delivery | Ops Desk — $1,299, 8-day delivery |
| Missed-call text-back and reminders (n8n + Twilio, or native GoHighLevel on Premium) | Text-Back — $199, 3-day delivery | Show-Up Kit — $599, 5-day delivery | Local Growth Stack — $1,499, 10-day delivery |

Discovery, retainers, and work whose scope is not clear yet are billed at $65/hr. There is no marketplace listing yet.

## License

[MIT](LICENSE) © 2026 Basileion
