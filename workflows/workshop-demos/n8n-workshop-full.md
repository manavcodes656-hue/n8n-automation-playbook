# n8n Workshop (full demo)

> **Category:** n8n workflow export
> **File:** `n8n-workshop-full.json`
> **Nodes:** 70
> **Import status:** Not tested in this repository. Import it yourself and verify before use.

## What it does
The full 70-node workshop demo containing many trigger examples (forms, schedules, webhooks, chat, Telegram, Gmail, Sheets) used to teach n8n concepts.

## Triggers
Form, Manual, Schedule, Airtable, Webhook, Gmail, Chat, Execute Workflow, Telegram, Evaluation, Error, Google Sheets

## Integrations used
OpenAI chat model, Google Sheets, Google Calendar, Telegram, Airtable, and many trigger nodes

## Notes and limitations
70 nodes. This is the most complete workshop demo. It is essentially the same workflow as "N8N WORKSHOP DEMO (1)" in the original inventory (identical apart from the name).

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