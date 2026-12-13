flowchart TD
    A[Customer] --> B[Vapi Voice Assistant]
    B --> C[End-of-Call Report]
    C --> D[Google Apps Script Webhook]
    D --> E[Webhook Secret Validation]
    E --> F[OpenAI GPT-4o-mini]
    F --> G[Lead Extraction and Classification]
    G --> H[Google Sheets]
