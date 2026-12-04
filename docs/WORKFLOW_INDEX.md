# Workflow Index

Every workflow published in this repository, with its category, node count, trigger type and ownership note.

## Published workflows

| # | File | Category | Nodes | Trigger(s) | Ownership |
|---|------|----------|-------|-----------|-----------|
| 1 | `workflows/ai-assistants/ai-personal-assistant.json` | AI assistant | 20 | Telegram | My work |
| 2 | `workflows/ai-assistants/ai-personal-assistant-export.json` | AI assistant | 11 | Telegram | My work (distinct leaner variant) |
| 3 | `workflows/ai-assistants/ai-call-assistant-vapi.json` | AI assistant | 10 | Webhook | My work |
| 4 | `workflows/business-automation/dental-clinic-agent.json` | Business automation | 6 | Chat | My work (no third-party attribution found) |
| 5 | `workflows/business-automation/schedule-appointment-agent.json` | Business automation | 12 | Webhook | My work |
| 6 | `workflows/content-automation/n8n-webinar.json` | Beginner / content | 3 | Form | My work |
| 7 | `workflows/workshop-demos/n8n-workshop-full.json` | Workshop demo | 70 | Many (teaching) | My work |
| 8 | `workflows/workshop-demos/n8n-workshop-demo.json` | Workshop demo | 46 | Many (teaching) | My work |
| 9 | `workflows/workshop-demos/n8n-workshop-demo-58node.json` | Workshop demo | 58 | Many (teaching) | My work |
| 10 | `hackathon/n8n-screening-challenge/scenario-2-workflow.json` | Hackathon | 14 | Manual / Schedule | My work (individual submission) |

Each workflow has a sibling `README.md`.

## Version notes (near-duplicates kept intentionally)

- `ai-personal-assistant.json` (20 nodes) and `ai-personal-assistant-export.json` (11 nodes) are **different builds**, not duplicates.
- `n8n-workshop-demo.json` (46), `n8n-workshop-demo-58node.json` (58) and `n8n-workshop-full.json` (70) are three **distinct versions** of the workshop demo.

## Withheld from public distribution (provenance / licensing unverified)

The following exports were removed from the public repository because they appear to be third-party templates or the redistribution rights could not be confirmed. They remain in the private source archive only and are **not** part of this repo.

| Workflow (working name) | Reason withheld |
|------------------------|-----------------|
| `email-management-ai.json` | Large email-triage build matching a known n8n template; authorship unverified |
| `youtube-to-x.json` | Matches a known n8n template name; authorship unverified |
| `video-clipping-pipeline.json` | Built around third-party community nodes / tutorial setup instructions |
| `ai-video-avatar-generator.json` | Third-party API tutorial build (HeyGen / ScreenshotOne) |
| `viral-title-thumbnail.json` | Sticky notes credit an external n8n creator (`n8n.io/creators/nasser`) |
| `tiktok-instagram-shorts.json` | Third-party creator's Vizard template ("Get my Google Sheets template here") |
| `my-workflow-11.json` | Same third-party Vizard template as above |

Restore any of these only after confirming provenance and redistribution permission.

## Workshop and supporting documents

| File | Type | Notes |
|------|------|-------|
| `workshop/presentations/n8n-workshop-demo.pptx` | Slides | Workshop demo deck |
| `workshop/presentations/workshop-guide.pptx` | Slides | Workshop guide deck |
| `workshop/handbook/n8n-workshop-handbook.pdf` | Handbook | Participant handbook |
| `workshop/handbook/workshop-pack-readme.pdf` | PDF | Original pack readme |
| `workshop/handbook/workshop-pack-readme.txt` | Text | Original pack readme (plain) |
| `workshop/scripts/n8n-workshop-demo-script.docx` | Script | Presentation script |
| `workshop/scripts/n8n-workshop-demo-notes.docx` | Notes | Demo notes |
| `workshop/prompts/ai-meeting-assistant-prompts.txt` | Prompt notes | Bot handle sanitized |
| `workshop/prompts/personal-ai-assistant-prompts.txt` | Prompt notes | — |
| `learning/ai-call-assistant-guide.md` | Guide | Credential placeholders normalized |
| `hackathon/n8n-screening-challenge/scenario-2-submission.pdf` | Submission | Scenario 2 write-up |

## Excluded from the repository (and why)

| Item | Reason |
|------|--------|
| `n8n-data/config`, `database.sqlite`, `-wal`, `-shm` | Runtime data + encryption key |
| `n8nEventLog*.log` | Runtime logs |
| `node_modules`, `binaryData`, `git`, `ssh` folders | Runtime/service data |
| `.n8n/` home directory | Runtime data + encryption key |
| `The Ultimate n8n Course.zip`, `The Ultimate n8n Course(nate herk).zip` | Third-party paid course |
| `promt enginnering.pdf` (both copies) | Third-party material |
| `Why-Automation-Agencies-Are-Exploding+(1).pdf` | Third-party article |
| `Mastering_AI_Agents_Learning_Roadmap.pdf` | Third-party material, possibly truncated |
| `n8n-vs-Zapier-vs-Make.pdf` | Third-party comparison doc |
| `n8n_Hackathon_Screening_Challenge.pdf` (`screening-challenge.pdf`) | Organiser's document; redistribution permission not confirmed |
| `ai_automation_sales_call_transcript_recruitment.md` | Contains real personal names — privacy |
| `N8N WORKSHOP DEMO (1).json` | Exact duplicate of `N8N WORKSHOP.json` (name-only difference) |
| `n8n_Workshop_Demo_1.pptx` | Byte-identical duplicate of `n8n_Workshop_Demo.pptx` |
| `AI_Lead_Automation_Workflow.json` | OneDrive cloud-only; not downloaded |
| `n8n_templates/*` | Superseded by cleaner account-export versions, or withheld as third-party |
| `framework-ai/` (Next.js project) | Unrelated web project |
| `FITVERSE/fitverse_hackathon-docs` | Unrelated hackathon project |

### Template → export mapping

The `framework-ai-automation/n8n_templates` folder contained near-copies of account-export workflows. Clean export versions were preferred where provenance was clear. Files mapped to withheld workflows were not published.

| `n8n_templates` file | Outcome |
|---|---|
| `ai-call-assistant-workflow.json` | `ai-call-assistant-vapi.json` (published) |
| `dental clinic.json` | `dental-clinic-agent.json` (published) |
| `?? Schedule Appointment Agent.json` | `schedule-appointment-agent.json` (published) |
| `Email Management…Review.txt` | Withheld (`email-management-ai`) |
| `extract-viral-worthy-clips…json` | Withheld (`video-clipping-pipeline`) |
| `Viral Title_Thumbnail Generation.json` | Withheld (`viral-title-thumbnail`) |
| `Auto Post New YouTube Videos to X.txt` | Withheld (`youtube-to-x`) |
| `generate-ai-video-avatars…json` | Withheld (`ai-video-avatar-generator`) |

`ai_call_assistant_n8n.md` was kept as `learning/ai-call-assistant-guide.md`.
