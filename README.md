# AI-Powered Lead Qualification Assistant

An AI-powered voice-based lead qualification system that automates customer conversations, extracts important business information, classifies potential leads, and stores structured lead data in Google Sheets.

## Project Overview

Businesses often spend significant time speaking with potential customers and manually recording their requirements.

This project automates the initial lead qualification process using a voice AI assistant.

The assistant speaks with customers, collects relevant business information, and sends the call report to a backend workflow. OpenAI processes the conversation transcript to extract structured lead details and determine the lead status.

The extracted information is automatically stored in Google Sheets.

## Architecture

```mermaid
flowchart TD
    A[Customer] --> B[Vapi Voice Assistant]
    B --> C[End-of-Call Report]
    C --> D[Google Apps Script Webhook]
    D --> E[Webhook Authentication]
    E --> F[OpenAI API - gpt-4o-mini]
    F --> G[Lead Extraction and Classification]
    G --> H[Google Sheets]
```

## Technology Stack

| Technology | Purpose |
|---|---|
| Vapi | Voice AI assistant and customer conversations |
| OpenAI API | Lead information extraction and classification |
| GPT-4o-mini | AI model for structured extraction |
| Google Apps Script | Backend webhook and processing |
| Google Sheets | Lead data storage |
| JavaScript | Backend implementation |

## Key Features

- **AI-powered voice conversations:** Interacts with customers through a Vapi voice assistant.
- **Automated lead extraction:** Extracts customer and business information from conversation transcripts.
- **Lead classification:** Categorizes leads as `QUALIFIED`, `NOT_QUALIFIED`, or `FOLLOW_UP_REQUIRED`.
- **Google Sheets integration:** Automatically stores structured lead information.
- **Webhook authentication:** Validates incoming requests using a configured secret.
- **Duplicate report protection:** Uses Google Apps Script LockService to prevent duplicate call reports.
- **Fallback processing:** Uses basic rule-based classification when AI extraction is unavailable.
- **Health-check endpoint:** Provides a GET endpoint to check backend availability.
- **Error handling:** Handles webhook and AI extraction failures.

## Lead Information Collected

The system stores the following information:

| Field | Description |
|---|---|
| Call ID | Unique Vapi call identifier |
| Timestamp | Date and time of the report |
| Customer Name | Customer's name |
| Company Name | Customer's organization |
| Requirement | Product or service requirement |
| Company Size | Approximate company size |
| Budget | Customer's stated budget |
| Timeline | Expected purchase timeline |
| Demo Interest | Whether the customer is interested in a demo |
| Lead Status | Qualification result |
| Ended Reason | Reason the call ended |
| Summary | Conversation summary |
| Transcript | Conversation transcript |
| Cost | Call cost reported by Vapi |

## Lead Classification

The system uses three lead categories:

- **QUALIFIED:** The customer has a clear business requirement and demonstrates genuine buying interest.
- **NOT_QUALIFIED:** The customer clearly rejects the service or has no requirement.
- **FOLLOW_UP_REQUIRED:** More information or further discussion is needed.

## Project Workflow

1. A customer interacts with the Vapi voice assistant.
2. The assistant collects relevant business information.
3. Vapi generates an end-of-call report.
4. The report is sent to the Google Apps Script webhook.
5. The backend validates the webhook secret.
6. The backend checks the report type and call ID.
7. OpenAI extracts structured information from the transcript.
8. The backend classifies the lead.
9. The extracted information is saved in Google Sheets.

## Repository Structure

```text
ai-lead-qualification-assistant/
│
├── apps-script/
│   └── Code.gs
│
└── README.md
```

## Configuration

### 1. Google Apps Script

Create a Google Apps Script project and add the backend code from:

`apps-script/Code.gs`

### 2. Configure Script Properties

In Google Apps Script, open:

**Project Settings → Script Properties**

Add these properties:

| Property | Description |
|---|---|
| `WEBHOOK_SECRET` | Secret used to authenticate incoming webhook requests |
| `OPENAI_API_KEY` | OpenAI API key |
| `SPREADSHEET_ID` | Google Spreadsheet ID |

Do not commit these values to GitHub.

### 3. Google Sheets

Create a spreadsheet with a sheet named:

`Leads`

Add the column headings in the same order as the fields listed in the Lead Information Collected section.

### 4. Deploy Google Apps Script

Deploy the application as a web app and configure the required access settings for Vapi webhook requests.

Keep the deployment URL private.

### 5. Configure Vapi

Configure the Vapi assistant with:

- A suitable system prompt for lead qualification.
- A first message to begin the conversation.
- An end-of-call-report webhook pointing to the deployed Apps Script web app.
- The configured webhook secret.

### 6. Configure OpenAI

Add your OpenAI API key to Google Apps Script Script Properties.

The backend uses the `gpt-4o-mini` model for structured lead extraction.

## Security Notes

- API keys and webhook secrets are stored in Google Apps Script Script Properties.
- Never upload credentials, private deployment URLs, or real customer data to a public repository.
- Use fictional customer information when demonstrating the project.
- Restrict access to the Google Sheet according to your requirements.

## Future Enhancements

- CRM integration.
- Automated email notifications for qualified leads.
- Advanced lead scoring.
- Dashboard for lead analytics.
- Improved conversation and classification handling.
- Support for additional languages.

## Author

**Sanika Shinde**

GitHub: [Sanika122003](https://github.com/Sanika122003)

---

*This project demonstrates the integration of voice AI, large language models, webhook-based backend processing, and automated data management.*
