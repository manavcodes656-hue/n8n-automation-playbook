# n8n Automation Playbook

A personal collection of n8n workflow exports, workshop materials, and hackathon submissions, organized for learning and reuse.
Ive used this material to conduct an n8n automation event to teach people about n8n 

> **Status:** Local repository only. Nothing here has been published. Workflows have **not** been re-tested after sanitization — treat every import as unverified until you run it yourself.

## Contents

| Area | What's inside |
|------|----------------|
| [`workflows/ai-assistants/`](workflows/ai-assistants/) | Telegram/chat AI assistants, AI call assistant |
| [`workflows/business-automation/`](workflows/business-automation/) | Appointment scheduling, clinic agent |
| [`workflows/content-automation/`](workflows/content-automation/) | Webinar signup demo |
| [`workflows/workshop-demos/`](workflows/workshop-demos/) | The n8n workshop demonstration workflows (three versions) |
| [`workshop/`](workshop/) | Presentations, handbook, scripts, prompt notes |
| [`hackathon/n8n-screening-challenge/`](hackathon/n8n-screening-challenge/) | Hackathon Scenario 2 submission and workflow |
| [`learning/`](learning/) | Written guides and notes |
| [`docs/`](docs/) | Setup, security, workflow index, limitations |

See [`docs/WORKFLOW_INDEX.md`](docs/WORKFLOW_INDEX.md) for the full file-by-file index.

> Some workflow exports were **withheld from public distribution** because their provenance or redistribution rights are unverified. See the "Withheld" section of the workflow index.

## Quick start

1. Install [n8n](https://docs.n8n.io/) (self-hosted or cloud).
2. Open a workflow's folder and read its `README.md`.
3. Import the `.json` via **Workflows → Import from File**.
4. Reconnect all credentials and paths (they are intentionally removed — see [`docs/SECURITY.md`](docs/SECURITY.md)).
5. Run a manual test before enabling any trigger.

Full instructions: [`docs/IMPORT_AND_SETUP.md`](docs/IMPORT_AND_SETUP.md).

## About the material

- **Workshop content** (presentations, handbook, scripts, demo workflows) was created by me, Manav Mistry, for n8n teaching sessions.
- **Workflow exports** come from my own n8n account export. Workflows that appear to be built from third-party templates were withheld from this repository.
- **Hackathon material** is my individual submission for the n8n Screening Challenge, Scenario 2. Context is documented in the hackathon README.

## What is *not* in this repository

n8n runtime data (`database.sqlite`, `config`, encryption keys, event logs), third-party paid courses, copyrighted PDFs, and workflows with unverified provenance were deliberately excluded. See [`docs/SECURITY.md`](docs/SECURITY.md), [`docs/LIMITATIONS.md`](docs/LIMITATIONS.md), and the exclusion list in [`docs/WORKFLOW_INDEX.md`](docs/WORKFLOW_INDEX.md).

## License / reuse

No license has been chosen yet. Until one is added, treat the contents as *all rights reserved* by the author. Third-party-derived material keeps its original terms.

## Safety

All copies are sanitized: credentials, webhook paths, instance IDs and pinned data removed; personal emails replaced. **No guarantee** is made that a workflow is free of issues — review before running, and check any workflow that makes external calls or touches files before executing it.
