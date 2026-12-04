# AI Personal Assistant (full build)

> **Category:** n8n workflow export
> **File:** `ai-personal-assistant.json`
> **Nodes:** 20
> **Import status:** Not tested in this repository. Import it yourself and verify before use.

## What it does
A Telegram-driven personal assistant that routes voice and text input, transcribes audio, and exposes tools for Google Sheets, Google Calendar and HTTP calls. This is the larger of two personal-assistant builds.

## Triggers
Telegram Trigger

## Integrations used
Telegram, Google Gemini / OpenAI chat models, Google Sheets tool, Google Calendar tool, HTTP Request, vector store tool

## Notes and limitations
20 nodes. This is a personal assistant, not a business workflow. It depends on several accounts (chat model, Telegram, and any tool services).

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