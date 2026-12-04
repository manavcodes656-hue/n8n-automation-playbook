# Security

This repository is a **sanitized** copy of local n8n material. This document explains what was removed, how, and what you must still check.

## What was removed from every workflow JSON

| Removed | Method |
|---------|--------|
| `credentials` objects (`id` + `name`) on every node | Deleted entirely, so no credential names or IDs leak |
| Hardcoded secrets in HTTP header/query parameters | Values blanked (one header API key and one Authorization token were found this way) |
| `webhookId` values | Blanked |
| UUID-style webhook/form `path` values | Replaced with `your-webhook-path` |
| `meta.instanceId` | Blanked |
| `pinData` (pinned sample data) | Cleared — pinned data can contain real records |
| `staticData` | Cleared |
| Personal email addresses | Replaced with `example.com` placeholders |
| Telegram bot handle in prompt notes | Replaced with `@yourtelegrambot` |
| Credential placeholders in the guide | Normalized to `<credential-id>` |

## What is **not** included at all

- n8n runtime databases: `database.sqlite`, `database.sqlite-wal`, `database.sqlite-shm`
- n8n `config` files (contain the **encryption key** used to decrypt stored credentials)
- `n8nEventLog*.log` files
- `.n8n/` home directory and its `binaryData`, `git`, `ssh` subfolders
- Any `.env` file, API key, token, password or private key
- Workflows whose provenance could not be verified

If you ever need these for backup, keep them **outside** any Git repository and never commit them.

## Residual risk — read before publishing

1. **Node parameters may still contain non-secret identifiers** such as spreadsheet IDs, calendar IDs, document IDs, or third-party account handles. They are not credentials, but they can reveal account structure. Review each workflow's node parameters before making the repo public.
2. **Workflow logic may reveal business processes.** Sanitization removes secrets, not intent.
3. **Binary documents** (`.pptx`, `.docx`, `.pdf`) were scanned for credential-like strings and came back clean, but they may still contain names, screenshots, or metadata. Re-check before public distribution.
4. **Third-party services.** Where workflows call external APIs, terms of service, rate limits, and redistribution rights are your responsibility.
5. **Some workflows execute external calls or shell-like steps.** Review them before running on real or untrusted data.

## Pre-publish checklist

- [ ] `git grep -iE 'api[_-]?key|secret|password|token|bearer|sk-|sk_|gsk_|ghp_|xoxb-|AKIA'` returns nothing sensitive.
- [ ] `git grep -iE '"credentials"\s*:\s*\{[^}]*"id"'` returns nothing.
- [ ] No `.sqlite`, `config`, `.log`, `.env` files staged.
- [ ] Binary documents reviewed manually.
- [ ] Withheld workflows stay out until provenance is confirmed.
- [ ] A license has been chosen, or the repo remains private.

## If a secret was ever committed

Rotate the secret first, then rewrite history (`git filter-repo`) — deleting the file in a later commit is not enough, because history keeps it.

> Note: during preparation, a header API key and an Authorization token were found in two original exports. They were removed from the copies. The original files still contain them; rotate those keys if they were live.
