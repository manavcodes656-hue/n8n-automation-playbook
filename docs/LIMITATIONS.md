# Limitations and Requirements

## Testing status

**No workflow in this repository has been executed or verified after sanitization.** They are published as imports from a working n8n account, minus credentials. Treat them as *examples to learn from*, not as tested, supported automations.

## General requirements

- **n8n version:** recent release. LangChain/AI nodes (`@n8n/n8n-nodes-langchain.*`) must match your n8n version.
- **Accounts:** every workflow needs credentials for the services it uses; see [`IMPORT_AND_SETUP.md`](IMPORT_AND_SETUP.md#6-credential-checklist-by-workflow).
- **Local execution:** if you add workflows that touch the filesystem or run shell commands, use a self-hosted instance, not n8n Cloud.

## Per-area limitations

| Area | Limitation |
|------|-----------|
| AI assistants | Depend on LLM providers (Gemini/OpenAI) and messaging platforms (Telegram). Token/usage costs apply. |
| Business automation | Google Workspace access and correct Sheet/Calendar IDs needed. Booking/clinic logic is demo-grade. |
| Webinar demo | Small teaching workflow; not production hardening. |
| Workshop demos | Teaching workflows with many placeholder branches; not designed for production. |
| Hackathon submission | Challenge-specific logic; not a general-purpose tool. |

## Withheld workflows

Several large, template-derived workflows were **removed from public distribution** because their provenance or licensing is unverified. They are not part of this repository; see the "Withheld" section in [`WORKFLOW_INDEX.md`](WORKFLOW_INDEX.md).

## Known caveats from preparation

- Filenames were normalized to ASCII (e.g. the original emoji-prefixed appointment filename became `schedule-appointment-agent.json`).
- `dental-clinic-agent` has no third-party attribution in its nodes, but its origin was not independently confirmed; verify before reuse.
- The `n8n_templates` originals were not copied where cleaner account-export versions existed.

## What was intentionally not tested

Because running these would call external services and could incur costs or side effects, and because the task was read-only discovery followed by a sanitized copy, the workflows were validated only for **JSON syntax** and **n8n structure** (`nodes` + `connections`), not for runtime correctness.
