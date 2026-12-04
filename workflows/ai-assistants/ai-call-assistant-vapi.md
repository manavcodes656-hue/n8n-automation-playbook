# AI Call Assistant (Vapi + Google Sheets + Twilio)

> **Category:** n8n workflow export
> **File:** `ai-call-assistant-vapi.json`
> **Nodes:** 10
> **Import status:** Not tested in this repository. Import it yourself and verify before use.

## What it does
Receives call events from Vapi over webhooks, records them in Google Sheets, and optionally sends email / Twilio follow-ups.

## Triggers
Webhook (x2)

## Integrations used
Webhook, Respond to Webhook, Google Sheets, Twilio, Email, IF

## Notes and limitations
10 nodes. Webhook paths were renamed to placeholders; you must set your own paths on import.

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