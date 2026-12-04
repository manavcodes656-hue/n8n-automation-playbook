# Dental Clinic Booking Agent

> **Category:** n8n workflow export
> **File:** `dental-clinic-agent.json`
> **Nodes:** 6
> **Import status:** Not tested in this repository. Import it yourself and verify before use.

## What it does
A chat-triggered AI agent that answers clinic questions and books appointments using Google Sheets and Google Calendar tools.

## Triggers
Chat Trigger

## Integrations used
AI Agent, Google Gemini chat model, Google Sheets tool, Google Calendar tool, memory buffer

## Notes and limitations
6 nodes. Demo/teaching workflow for a clinic front desk. Verify booking logic before production use.

## Handling of secrets
This copy has been sanitized for publication:
- All `credentials` objects were removed. After importing, open each node and re-select/create your own credential.
- Webhook paths that looked like UUIDs were replaced with `your-webhook-path`.
- Instance identifiers and pinned/sample data were cleared.
- Personal email addresses were replaced with `example.com` placeholders.

## How to import
1. In n8n: **Workflows â†’ Import from File** and choose this JSON.
2. Reconnect every credential the nodes ask for.
3. Set any webhook/form paths to values you control.
4. Run a single manual test before enabling any trigger.

See `docs/IMPORT_AND_SETUP.md` for the general procedure.