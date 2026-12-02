# runner-lab

Sandbox for GitHub Actions + LLM experiments.

## issue-triage

`.github/workflows/issue-triage.yml`

When a new issue is opened:

1. Installs [Ollama](https://ollama.com) on the `ubuntu-latest` runner.
2. Pulls `qwen2.5:1.5b` (cached between runs via `actions/cache`).
3. Sends the issue title/body to the model over the local Ollama API.
4. Posts a 2-sentence summary as a comment and applies up to 3 labels.

No API keys, no paid service — the model runs on the runner's own CPU.

### Why not GitHub Models

GitHub Models (and its `models: read` workflow permission) was retired on
2026-07-30. The old endpoint now returns a plain `OK` for every request, which
is just a tombstone. That is why this workflow runs the model locally instead.

### Test it

Open a new issue, e.g. title `Export to PDF fails on large files`, body
`Anything over ~20 pages produces a blank PDF. Small documents are fine.`
A bot comment + labels should appear within a minute.

### Numbers from a real run

- Whole job: ~50 s (install 25 s, download 0 s when cached, inference ~10 s)
- Cost: $0
- `qwen2.5:0.5b` echoed the prompt instead of answering; `1.5b` follows the format.
