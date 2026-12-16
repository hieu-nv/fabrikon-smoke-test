# Ship Stage

Deliver the pull request for the verified run branch without altering tracked repository files.
- Check `gh pr list --head <branch>` first for idempotency so retries never create duplicate pull requests.
- Create or update the pull request with `gh pr create` (passing `--draft` when Draft Mode is enabled), including the plan summary, verification output, run ID, trace ID, and harness used.
- Emit JSON matching the ship output schema (`pr_number`, `pr_url`, `draft`).
