# AI Personal Assistant (export variant)

> **Category:** n8n workflow export
> **File:** `ai-personal-assistant-export.json`
> **Nodes:** 11
> **Import status:** Not tested in this repository. Import it yourself and verify before use.

## What it does
A leaner 11-node Telegram personal assistant that transcribes voice, keeps a conversation memory buffer, and can create Google Calendar events through an AI Agent.

## Triggers
Telegram Trigger

## Integrations used
Telegram, Google Gemini chat model, Google Calendar tool, memory buffer

## Notes and limitations
11 nodes. Distinct earlier/leaner variant of the personal assistant. Kept separately because it is not byte-identical to the full build.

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