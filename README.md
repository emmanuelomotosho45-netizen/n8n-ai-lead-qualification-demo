# AI Lead Intake & Qualification Automation (Demo)

![Portfolio cover](portfolio_cover.png)

> Independent demonstration project — not paid client work. The workflow is a starter template and must be configured and tested with your own credentials before deployment.

## Workflow architecture

![Workflow diagram](workflow_diagram.png)

# AI Lead Intake & Qualification Automation (Demo Project)

**Project type:** Personal demonstration project — not paid client work.  
**Platform:** n8n  
**Integrations:** Google Gemini API, Google Sheets, Gmail  
**Purpose:** Demonstrate an end-to-end workflow for capturing, validating, classifying and routing inbound leads.

## Upwork portfolio copy

**Title:** AI Lead Intake & Qualification (Demo)

**Role:** n8n Automation Developer

**Short description:** Designed a demo n8n workflow that validates website enquiries, uses Gemini to score lead intent, logs every submission in Google Sheets, and emails the owner about high-priority leads. Suggested replies remain subject to human review.

**Project goal:** Show how a small business can organize inbound enquiries, prioritize high-intent leads, and reduce manual sorting without automatically contacting prospects.

## Problem and solution

Small teams can lose time reviewing website enquiries one by one and copying details into spreadsheets. This demo illustrates a consistent intake process: accept a form submission, validate the required fields, ask Gemini for a structured lead assessment, assign a Hot/Warm/Cold tier, store the result, and notify the business owner when a lead meets the hot threshold.

## Workflow outline

1. **Lead intake:** A POST webhook receives name, email, company, message and source.
2. **Validation:** A Code node normalizes the fields and checks required information and email format.
3. **AI qualification:** Gemini (`gemini-3.5-flash-lite`) returns a score, concise rationale and a suggested response in JSON.
4. **Classification:** n8n applies fixed thresholds: Hot >= 70, Warm >= 40, otherwise Cold. The score must be an integer from 0–100, and the rationale and suggested reply must be present. Malformed, incomplete, or invalid AI output is marked `needs_review` with no score; it is never misclassified as Cold.
5. **Record keeping:** Google Sheets stores each qualified enquiry and its assessment.
6. **Owner notification:** Gmail sends an internal alert for Hot leads and `needs_review` cases so a person can inspect high-intent or uncertain assessments. The suggested response is not sent to the prospect automatically.
7. **Webhook response:** The calling form receives a status and lead classification.

## Setup checklist

- Import `ai_lead_qualification_n8n_workflow.json` into n8n.
- In the Lead Intake Webhook node, create/select a Header Auth credential with a strong secret and send that header from your form provider. Keep the webhook protected; do not expose an unauthenticated production endpoint.
- Create a Google spreadsheet with a tab named `Leads` and import `google_sheets_leads_headers.csv` as the header row.
- In the Google Sheets node, select your own Google Sheets OAuth credential and replace `REPLACE_WITH_GOOGLE_SHEET_ID` with your spreadsheet ID.
- In the Gemini HTTP Request node, the configured model is `gemini-3.5-flash-lite`. Confirm that this model is available to your Google AI Studio project. Replace the API-key placeholder with your Gemini API key. Prefer a secure n8n credential / secret-management method where available; never publish a real key in a workflow export.
- In the Gmail node, select your own Gmail OAuth credential and replace `REPLACE_WITH_OWNER_EMAIL` with the business owner's notification address.
- Keep the workflow inactive while configuring. Use the webhook test URL first and inspect each node's output.
- Test missing name, invalid email, empty message, a low-intent enquiry, a high-intent enquiry, and an invalid or incomplete Gemini response (which should be logged as `needs_review` and trigger an owner alert).
- Verify a row is written to Sheets and that only a Hot lead triggers the internal Gmail alert.
- Only activate after all tests pass and you have reviewed the workflow's data handling and access permissions.

## Example test request

POST a JSON body based on `sample_webhook_payload.json` to the webhook test URL. This is synthetic test data, not a real lead or a measured business result.

## Important limitations

- This package is a starter template; it has not been connected to your Google, Gemini, or Gmail accounts and has not been executed in your n8n instance.
- Credentials, spreadsheet ID and notification address must be configured by you.
- AI scores are decision support, not objective truth. Review leads and suggested replies before acting.
- The workflow does not send emails to prospects; only internal hot-lead alerts are configured.
- Do not submit real customer personal data until you have set appropriate access controls, retention rules and privacy notices.

## What to show in your portfolio

After you import and successfully test it, capture screenshots of:
- the complete n8n canvas;
- one successful execution with a synthetic lead;
- the resulting Google Sheets row;
- an internal Hot-lead alert (use your own test email and mask private details).

Replace this note with measured results only after testing. Never claim saved hours, conversion lift or client outcomes unless you have reliable measurements.
