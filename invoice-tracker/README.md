# Invoice Tracker — n8n Workflow

Automatically track invoices and get email alerts for overdue payments.

<img width="1535" height="556" alt="Screenshot 2026-04-16 at 22 18 29" src="https://github.com/user-attachments/assets/f49aa7fe-8ace-441e-b4ef-f3e9910e8acd" />


## What it does
- Fetches invoice data from any invoice API daily at 8am
- Syncs unpaid invoices to a Google Sheets dashboard
- Sends Gmail alerts for any invoice overdue by 30+ days

## Workflow
Schedule Trigger → Mock Invoice API → Filter Unpaid → Google Sheets → IF Overdue → Gmail Alert

## How to use
1. Import `workflow.json` into your n8n instance
2. Replace the "Mock Invoice API" node with an HTTP Request node pointing to your invoice API
3. Connect your Google Sheets account
4. Connect your Gmail account
5. Activate the workflow

## Google Sheet columns required
Invoice Number | Contact | Amount | Currency | Status | Due Date | Due Days | Is Overdue

## Requirements
- n8n (self-hosted or cloud)
- Any invoice API (e.g. Bexio, Stripe, Zoho)
- Google account (Sheets + Gmail)

## Built with
- [n8n](https://n8n.io)
