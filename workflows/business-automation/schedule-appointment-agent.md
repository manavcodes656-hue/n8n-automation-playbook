# Schedule Appointment Agent

> **Category:** n8n workflow export
> **File:** `schedule-appointment-agent.json`
> **Nodes:** 12
> **Import status:** Not tested in this repository. Import it yourself and verify before use.

## What it does
Webhook-driven agent exposing availability lookup and booking actions backed by Google Calendar, with structured information extraction.

## Triggers
Webhook (x2)

## Integrations used
Webhook, Respond to Webhook, Google Calendar, AI information extractor, Switch, Merge, Code

## Notes and limitations
12 nodes. Originally had an emoji in the filename; renamed to an ASCII-safe name here.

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