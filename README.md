# Customer Enquiry Automation Workflow

AI-powered customer enquiry automation built with n8n, Google Gemini AI, Google Sheets, and Webhooks. It receives a customer enquiry, classifies it, and replies automatically with an answer taken from the business FAQ sheet.

## How it works

The workflow in `customer enquiry automation.json` has 21 nodes:

1. **Webhook** — receives a `POST` to `/business` with the customer and their message.
2. **AI Agent + Google Gemini Chat Model** (`gemini-3.1-flash-lite`) — classifies the message into exactly one category: **Sales**, **Support**, **Finance**, or **Inventory**. A Structured Output Parser returns the category as structured output.
3. **Switch** — routes the enquiry to the matching branch based on that category.
4. **One branch per category** — each branch has its own AI Agent + Gemini model and a **Get row(s) in sheet** node that reads the matching tab (Sales / Support / Finance / Inventory) from the `Business_FAQ` Google Sheet. The agent answers using only that FAQ data.
5. **Respond to Webhook** — sends the answer back (HTTP 200).

## Files

- `customer enquiry automation.json` — the n8n workflow. Import it into n8n (**Workflows → Import from file**).
- `▶️ customer enquiry automation - n8n (2).mp4` — demo video of the workflow running in n8n.

## Setup

Before running it, connect your own credentials in n8n:

- A Google Gemini API credential for the Gemini Chat Model nodes.
- A Google Sheets OAuth2 credential, pointing at your own `Business_FAQ` sheet with Sales, Support, Finance, and Inventory tabs.
- Activate the workflow in n8n, then send a `POST` to the webhook URL with a JSON body containing `customer` and `message`.

Note: the workflow file contains credential references (IDs and account names) from the original n8n instance, but no API keys or tokens — you must reconnect your own credentials after importing.
