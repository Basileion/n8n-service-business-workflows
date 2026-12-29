# AI Inbox Triage + Auto-Reply Drafts

> **Demo build, not a client result.** Portfolio demo for local service businesses. No performance metrics, testimonials, or client names.

- **Nodes:** 9
- **Workflow JSON:** [`n8n-inbox-triage-workflow.json`](n8n-inbox-triage-workflow.json)
- **Live page (setup notes, download, diagram):** https://agency-n8n-workflows.pages.dev/workflows/inbox-triage/
- **Import guide:** https://agency-n8n-workflows.pages.dev/guides/import-n8n-workflows/

![Diagram of Inbox triage and draft replies](diagram.png)

## What it does

1. Polls Gmail for unread messages
2. Extracts from / subject / body
3. AI classifies: category, priority, labels, draft reply, `needs_human`
4. Logs every item to Google Sheets
5. Non-spam → create Gmail draft in-thread + Slack alert
6. Spam → apply spam label (no draft)

## Flowchart

```mermaid
flowchart LR
  A[Gmail Trigger<br/>Unread] --> B[Extract<br/>Fields]
  B --> C[AI Triage<br/>+ Draft]
  C --> D[Parse<br/>JSON]
  D --> E[Sheets<br/>Log]
  E --> F{Spam?}
  F -->|No| G[Gmail<br/>Create Draft]
  F -->|Yes| H[Gmail<br/>Label Spam]
  G --> I[Slack<br/>Alert]
```

## Setup

1. Download [`n8n-inbox-triage-workflow.json`](n8n-inbox-triage-workflow.json).
2. In n8n, open a workflow canvas, open the **Workflow** menu, choose **Import from File**, and select the JSON (or paste the JSON onto the canvas).
3. Connect the credentials listed below.
4. Replace the placeholder values listed below.
5. Create the Google Sheet tab **Inbox** with headers: `from,subject,category,priority,needs_human,draft_subject,draft_body,received_at`
6. Test the workflow from the editor (use the Webhook node's Test URL for webhook triggers).
7. Publish (or activate) the workflow, then point your form, app, or provider at each Production webhook URL.

Full step-by-step instructions: https://agency-n8n-workflows.pages.dev/guides/import-n8n-workflows/

## Credentials to connect

- Gmail OAuth2 — nodes **Gmail — New Unread**, **Gmail — Create Draft Reply**, **Gmail — Label Spam**
- A chat model (OpenAI, or swap in another model node) — node **AI Triage + Draft**
- Google Sheets OAuth2 — node **Sheets — Triage Log**
- Slack (optional, for alerts) — node **Slack — Priority Alert**

## Placeholders to replace

- Slack channel (default `#inbox-alerts`) on **Slack — Priority Alert**

## Notes

- Safety defaults: drafts only (no auto-send node); the spam path never drafts; the `needs_human` flag is always logged.
- Starts from the Gmail trigger, so there is no webhook. Execute it from the editor, or send a test email to the connected mailbox, before publishing.

## Want this installed for your shop?

If you would rather not wire the credentials yourself, we install and test one workflow in your n8n instance for a one-time payment of $49. Enter the workflow number at checkout.

**[Install it for $49](https://buy.stripe.com/bJe5kF0RCcJtgcsfZfcjS06)**

Need something different, or an install in Make or GoHighLevel? [Ask about custom builds](https://agency-n8n-workflows.pages.dev/?ref=github-n8n#setup).

Fixed-price packages: [https://agency-n8n-workflows.pages.dev/services/](https://agency-n8n-workflows.pages.dev/services/). All free workflows: [https://agency-n8n-workflows.pages.dev/](https://agency-n8n-workflows.pages.dev/).

Licensed under the [MIT License](../../LICENSE).
