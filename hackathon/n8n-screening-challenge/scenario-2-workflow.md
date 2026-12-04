# Hackathon Screening Challenge — Scenario 2

> **Category:** n8n workflow export
> **File:** `scenario-2-workflow.json`
> **Nodes:** 14
> **Import status:** Not tested in this repository. Import it yourself and verify before use.

## What it does
The workflow submitted for the n8n hackathon screening challenge (Scenario 2). It reads a source, filters items, applies an LLM step, and writes results to Google Sheets / Gmail.

## Triggers
Manual, Schedule

## Integrations used
Filter, OpenAI chat model, Gmail, Google Sheets

## Notes and limitations
14 nodes, individual submission. See the hackathon README for context.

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