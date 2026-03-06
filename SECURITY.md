# Security Policy

## Credential Handling

**Never commit credentials, API keys, tokens, or any sensitive configuration to this repository.**

This project requires three external credentials: an OpenAI API key, a Google Sheets OAuth2 token, and an Infobip API key. All of these must be stored exclusively inside n8n's credential manager — not in the workflow JSON, not in environment files, and not in any file tracked by git.

### Rules

| Rule | Detail |
|---|---|
| Store secrets in n8n credentials | Use **Settings → Credentials** in n8n for all API keys and tokens. Node credential fields reference these by name at runtime — they are never embedded in the exported workflow JSON. |
| Never hardcode values in the workflow | The CONFIG node holds non-sensitive configuration (URLs, sender numbers, sheet IDs, business name). It must never contain API keys or auth tokens. |
| Use environment variables for infrastructure only | When self-hosting n8n, use environment variables for n8n's own infrastructure secrets (database passwords, encryption keys). Application credentials — OpenAI, Infobip, Google Sheets — must go in n8n's credential manager, not in `.env` files. See the [n8n self-hosting guide](https://docs.n8n.io/hosting/). |
| Keep `.env` out of git | The `.gitignore` in this repository already excludes `.env` and related files. Verify this before pushing any changes. |
| Do not log sensitive data | Avoid adding nodes that output or log raw credential values. Disable execution data saving for nodes that handle auth headers if you run n8n in a shared environment. |

---

## What Is Safe to Commit

- The workflow JSON (`workflow/Conversational_Commerce_Engine.json`) — n8n exports workflows with credential references by name only, not the credential values themselves.
- The CONFIG node values shown in the workflow — these use placeholder strings (`YOUR_INFOBIP_BASE_URL`, etc.) and contain no real secrets.
- Example files in `examples/` — these use fictional phone numbers and placeholder URLs.

---

## Reporting a Vulnerability

If you discover a security issue in this project, please open a GitHub issue with the label `security`. Describe the problem without including any sensitive data in the report.
