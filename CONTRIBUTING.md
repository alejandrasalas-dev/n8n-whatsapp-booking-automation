# Contributing

Thank you for your interest in improving this project. Contributions are welcome — whether that is a bug fix, a documentation improvement, or a new feature suggestion.

---

## Importing the Workflow for Development

1. Clone the repository and open your n8n instance.
2. Go to **Workflows** → **Add workflow** → **Import from file**.
3. Select `workflow/Conversational_Commerce_Engine.json`.
4. Connect your credentials and fill in the CONFIG node (see [SETUP.md](SETUP.md)).
5. Use the **Test** webhook URL (not Production) while developing — this lets you trigger executions manually without activating the workflow.

---

## Testing Changes Safely

- Always work against a **development n8n instance** or a separate workflow copy — never modify a live production workflow.
- Use the sample payloads in `examples/infobip-webhook-sample.json` to trigger test executions via Postman or curl.
- Use a **dedicated test Google Sheet** for the catalog and bookings — not a sheet with real customer data.
- Open the **n8n execution log** (workflow → Executions) after each test run to inspect node-by-node input and output.
- If you modify AI prompts, test at least five message variations covering the intent paths: `SCHEDULE`, a specific service name, `SERVICES`, and a general greeting.

---

## Submitting Improvements

1. Fork the repository and create a branch:
   ```bash
   git checkout -b feature/your-improvement-name
   ```
2. Make your changes. Keep scope focused — one improvement per pull request.
3. Test your changes using the steps above before submitting.
4. Open a pull request against `main` with:
   - A short title describing what changed
   - A brief description of why the change is useful
   - Any relevant before/after notes for behavior that changed

---

## What to Contribute

- **Documentation fixes** — corrections, clearer wording, missing steps
- **Workflow improvements** — better error handling, additional intent labels, new reply formats
- **New example files** — additional sample payloads or sheet templates for different industries
- **Bug reports** — open an issue describing the problem, the expected behavior, and any relevant execution log output

---

## What Not to Change

- Do not commit credentials, API keys, or real customer data of any kind.
- Do not modify the workflow JSON to include hardcoded secrets — all sensitive values belong in the CONFIG node or n8n credentials.

---

## Development Guidelines

- **Keep the workflow self-contained.** The exported JSON must be importable on any n8n instance without additional plugins, custom nodes, or external scripts.
- **Avoid external dependencies.** Do not introduce npm packages, Python scripts, or third-party services beyond the four already documented (n8n, OpenAI, Infobip, Google Sheets).
- **Prefer the CONFIG node for configuration.** Any value a user might need to change (URLs, identifiers, business details) should be a variable in the CONFIG node — not hardcoded inside individual nodes.

---

## Pull Request Expectations

Keep pull requests small and focused — one improvement per PR makes review faster and discussion easier. The primary goal of this project is to remain a **portable, importable n8n workflow template** that anyone can adapt with minimal setup. Contributions that add external infrastructure requirements or break the standalone nature of the workflow will not be merged.
