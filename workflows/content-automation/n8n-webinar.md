# n8n Webinar Signup

> **Category:** n8n workflow export
> **File:** `n8n-webinar.json`
> **Nodes:** 3
> **Import status:** Not tested in this repository. Import it yourself and verify before use.

## What it does
A tiny form-triggered workflow that captures webinar signups and emails confirmations via Gmail and Gemini.

## Triggers
Form Trigger

## Integrations used
Form Trigger, Gmail, Google Gemini

## Notes and limitations
3 nodes. Beginner-friendly teaching example.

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