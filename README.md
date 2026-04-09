# PeterBorough Calling Agent

An n8n workflow that processes **completed voice-call transcripts** for Peterborough Plumbers. It receives a webhook when a call ends, extracts structured data with GPT-4 Turbo, generates an internal team summary, and pushes everything to the backend.

## How It Works

```
Call Completed Webhook (POST)
  → Normalise payload (callId, waId, phone, transcript, etc.)
  → Validate: reject if callId or transcript is missing
  → GPT-4 Turbo: extract structured fields (name, postcode, urgency, emergency type…)
  → Safe-parse JSON response
  → GPT-4 Turbo: generate concise team summary
  → Safe-parse summary
  → POST structured data + summary to backend API
  → Respond 200 with outcome
```

## Key Features

- **Structured extraction** — pulls name, phone, postcode, service type, urgency, property/customer type, emergency classification, and recommended outcome from free-form transcripts.
- **Emergency detection** — flags gas smells, flooding, active leaks, no heating, drain overflow, and ceiling leaks.
- **Human-handoff logic** — marks calls needing human follow-up (vulnerable occupants, angry customers, legal complaints, pricing disputes, explicit requests).
- **Team summary** — generates a short, actionable internal brief for staff.
- **Resilient parsing** — safe JSON parse with fallback defaults so the workflow never breaks on malformed LLM output.

## Node Count

10 nodes: webhook → normalise → validate → extract → parse → summarise → parse → send to backend → respond.

## Prerequisites

| Dependency | Purpose |
|---|---|
| OpenAI API key | GPT-4 Turbo for extraction and summarisation |
| Peterborough Plumbers backend API | Receives processed call data |

## Setup

1. Import `PeterBorough-Calling-Agent.json` into your n8n instance.
2. Configure the **OpenAI API** credential.
3. Update the backend URL and API key in the **Send To Backend** node.
4. Point your voice platform's call-completed webhook at the `/call-completed` path.
5. Activate the workflow.

## License

Private / internal use.
