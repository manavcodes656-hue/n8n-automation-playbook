# n8n Screening Challenge — Scenario 2

This folder holds my entry for the **n8n Hackathon Screening Challenge, Scenario 2**.

## Context

- **Challenge:** n8n Screening Challenge.
- **Scenario:** Scenario 2.
- **Submission format:** an n8n workflow plus a short written submission (`scenario-2-submission.pdf`).

## Ownership and team context

This is my **individual** submission; the files are named with my name (`ManavMistry_Scenario_2`). No separate team-attribution file was found for this challenge, so no team contributions are identified here. If this was a team effort, add a `CREDITS.md` noting exactly which parts were teammates' work. **Do not assume sole authorship of any shared components.**

## Files

| File | Description |
|------|-------------|
| `scenario-2-workflow.json` | The n8n workflow — sanitized (credentials, header secrets, webhook paths, instance IDs and pinned data removed) |
| `scenario-2-workflow.md` | Workflow notes |
| `scenario-2-submission.pdf` | The written submission |

## What the workflow does

It reads a source, filters items, applies an LLM step, and writes results to Google Sheets / Gmail. See `scenario-2-workflow.md` for node-level notes.

## Important

- The workflow is **sanitized and untested** here.
- The organiser's challenge brief (`screening-challenge.pdf`) was **intentionally excluded** from this public repository because redistribution permission was not confirmed.
- Import instructions: see `docs/IMPORT_AND_SETUP.md`.
