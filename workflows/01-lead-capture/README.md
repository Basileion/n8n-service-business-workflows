# AI Lead Capture + Qualification → Google Sheets + Email Follow-up

> **Demo build, not a client result.** Portfolio demo for local service businesses. No performance metrics, testimonials, or client names.

- **Nodes:** 9
- **Workflow JSON:** [`n8n-lead-capture-workflow.json`](n8n-lead-capture-workflow.json)
- **Live page (setup notes, download, diagram):** https://agency-n8n-workflows.pages.dev/workflows/lead-capture/
- **Import guide:** https://agency-n8n-workflows.pages.dev/guides/import-n8n-workflows/

![Diagram of Lead capture and qualification](diagram.png)

## What it does

1. Receives a lead via webhook (form, Typeform, Zapier bridge, etc.)
2. Normalizes name / email / company / message
3. Uses OpenAI to score fit (1–10) and tier (`hot` / `warm` / `cold`)
4. Appends the lead to a Google Sheet
5. Sends a personalized follow-up for hot leads, or a short ack for warm/cold
6. Returns `{ ok, tier, score }` to the caller

## Flowchart

```mermaid
flowchart LR
  A[Webhook<br/>New Lead] --> B[Normalize<br/>Fields]
  B --> C[AI Qualify<br/>Score 1-10]
  C --> D[Parse Score<br/>+ Tier]
  D --> E[Google Sheets<br/>Log Lead]
  E --> F{Hot?}
  F -->|Yes| G[Email<br/>Hot Follow-up]
  F -->|No| H[Email<br/>Warm/Cold Ack]
  G --> I[Respond<br/>ok + tier]
  H --> I
```

## Setup

1. Download [`n8n-lead-capture-workflow.json`](n8n-lead-capture-workflow.json).
2. In n8n, open a workflow canvas, open the **Workflow** menu, choose **Import from File**, and select the JSON (or paste the JSON onto the canvas).
3. Connect the credentials listed below.
4. Replace the placeholder values listed below.
5. Create the Google Sheet tab **Leads (your choice of tab name)** with headers: `email,name,company,source,score,tier,summary,next_action,message,received_at`
6. Test the workflow from the editor (use the Webhook node's Test URL for webhook triggers).
7. Publish (or activate) the workflow, then point your form, app, or provider at each Production webhook URL.

Full step-by-step instructions: https://agency-n8n-workflows.pages.dev/guides/import-n8n-workflows/

## Credentials to connect

- A chat model (OpenAI, or swap in another model node) — node **AI Qualify Lead**
- Google Sheets OAuth2 — node **Google Sheets — Log Lead**
- Email (SMTP or Gmail OAuth2) — nodes **Email — Hot Follow-up**, **Email — Warm/Cold Ack**

## Placeholders to replace

- `hello@YOURDOMAIN.com` (sender address on the email nodes)
- `YOUR_GOOGLE_SHEET_ID` (Google Sheets node)

## Webhook paths

- `lead-capture` — receives the new lead (POST JSON)

## Test payload

```bash
curl -X POST "https://YOUR_N8N/webhook/lead-capture" \
  -H "Content-Type: application/json" \
  -d '{"name":"Alex Rivera","email":"alex@acme.co","company":"Acme Dental","source":"landing","message":"Need missed-call text-back + calendar booking in GHL"}'
```

## Notes

- The webhook responds with `{ ok, tier, score }`.

## Want this installed for your shop?

If you would rather not wire the credentials yourself, we install and test one workflow in your n8n instance for a one-time payment of $49. Enter the workflow number at checkout.

**[Install it for $49](https://buy.stripe.com/bJe5kF0RCcJtgcsfZfcjS06)**

Need something different, or an install in Make or GoHighLevel? [Ask about custom builds](https://agency-n8n-workflows.pages.dev/?ref=github-n8n#setup).

Fixed-price packages: [https://agency-n8n-workflows.pages.dev/services/](https://agency-n8n-workflows.pages.dev/services/). All free workflows: [https://agency-n8n-workflows.pages.dev/](https://agency-n8n-workflows.pages.dev/).

Licensed under the [MIT License](../../LICENSE).
