# Workflows

Sanitized n8n workflow exports, grouped by purpose. Each `.json` has a sibling `.md` README describing what it does, its triggers, integrations, and limitations.

| Folder | Focus |
|--------|-------|
| [`ai-assistants/`](ai-assistants/) | Telegram/chat AI assistants and an AI call assistant |
| [`business-automation/`](business-automation/) | Appointment scheduling and a clinic agent |
| [`content-automation/`](content-automation/) | A small webinar signup demo |
| [`workshop-demos/`](workshop-demos/) | The n8n workshop demonstration workflows (three versions) |

## Status

Every workflow is **untested after sanitization**. Import and verify before use. See [`../docs/LIMITATIONS.md`](../docs/LIMITATIONS.md).

## Sanitization

All `credentials`, hardcoded header secrets, webhook UUID paths, `webhookId`s, `instanceId`s, pinned data and personal emails were removed or replaced. See [`../docs/SECURITY.md`](../docs/SECURITY.md).

## Withheld

Some template-derived workflows were withheld from public distribution pending provenance verification. See [`../docs/WORKFLOW_INDEX.md`](../docs/WORKFLOW_INDEX.md).

## Ownership

Ownership notes are in each workflow's README and in [`../docs/WORKFLOW_INDEX.md`](../docs/WORKFLOW_INDEX.md).
