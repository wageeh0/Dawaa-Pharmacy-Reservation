# Dawaa: Pharmacy Medicine Reservation

Dawaa lets customers reserve a medicine at a pharmacy for two hours by sending its name or a photo on WhatsApp. If the medicine is controlled or the name looks misspelled, the request goes to the pharmacist on Telegram, who approves or rejects it, and the customer is told the result.

**Live site:** https://wageeh0.github.io/Dawaa-Pharmacy-Reservation/
(The site is live only while the author's computer, Docker, n8n and ngrok are running.)

## Workflows

| Workflow | Triggers | What it does |
|---|---|---|
| `dawaa-main.json` | WhatsApp Trigger, Telegram Trigger | Reads the customer's message or photo, identifies the medicine, matches it against the catalog, reserves it for two hours, or sends it to the pharmacist for approval. The Telegram trigger receives the pharmacist's approve/reject decision and notifies the customer. |
| `dawaa-error-handler.json` | Error Trigger, Schedule Triggers | Logs and classifies failures, alerts the team on Telegram, and runs scheduled checks on reservations and stock. |

The error handler is set as the error workflow of the main workflow.

## Services needed

- n8n (self-hosted with Docker) with a public https address
- WhatsApp Business Cloud API (Meta developer app)
- A Telegram bot (created with @BotFather)
- Google Sheets (catalog, reservations and error log)
- Google Gemini API (reading the request and the photo)

## How to import

1. In n8n, create a folder for the project.
2. For each file in `workflows/`: Create workflow, then the ... menu, then Import from File.
3. Create your own credentials in n8n (WhatsApp, Telegram, Google Sheets, Google Gemini) and select them in every node that shows a warning.
4. Create your own Google Sheet with tabs for the catalog, the reservations and the error log. Open each Google Sheets node and choose your own document and tab.
5. Set your own WhatsApp phone number ID and Telegram chat ID in the nodes that have `YOUR_...` placeholders.
6. In the main workflow's settings, set the error workflow to the error handler.
7. Activate the error handler first, then the main workflow.

No keys, IDs or email addresses are included in this repository.

## Disclaimer

A learning project. The information here does not replace advice from a pharmacist or doctor.
