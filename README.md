# runner-lab

Sandbox for GitHub Actions + LLM experiments.

## issue-triage

`.github/workflows/issue-triage.yml`

When a new issue is opened:
1. Sends the title/body to GitHub Models (`openai/gpt-4o-mini`) using the built-in `GITHUB_TOKEN`.
2. Posts a 2-sentence summary as a comment.
3. Adds up to 3 matching labels from: `bug`, `enhancement`, `question`, `documentation`, `good first issue`.

No API keys, no billing. Auth comes from `permissions: models: read`.

### Test it

Open a new issue in this repo, e.g. title `App crashes on start`, body `It closes right after the splash screen on Windows 11.` — a bot comment should appear within ~20 seconds.
