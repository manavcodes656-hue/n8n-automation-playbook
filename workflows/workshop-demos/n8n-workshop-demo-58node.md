# n8n Workshop Demo (58-node export)

> **Category:** n8n workflow export
> **File:** `n8n-workshop-demo-58node.json`
> **Nodes:** 58
> **Import status:** Not tested in this repository. Import it yourself and verify before use.

## What it does
The 58-node export of the workshop demo taken from the account export archive; intermediate between the 46-node and 70-node versions.

## Triggers
Form, Manual, Schedule, Airtable, Webhook, Gmail, Chat, Execute Workflow, Telegram, Evaluation, Error, Google Sheets

## Integrations used
OpenAI chat model, Google Sheets, Google Calendar, Telegram, Airtable

## Notes and limitations
58 nodes. Kept because it is a genuinely distinct version, not a duplicate.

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