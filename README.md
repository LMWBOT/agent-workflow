# agent-workflow

Agent skills for eight recurring engineering workflows. Each skill is a
`SKILL.md` file in Cursor skill format (YAML front matter plus Markdown).

## Contents

- `skills/zero-token-demo-recorder/SKILL.md` — Record a product UI demo
  as an MP4 and a GIF preview with Playwright and FFmpeg, then run a
  de-identification scan, instead of using paid AI video generation.
- `skills/reuse-first/SKILL.md` — Before writing new code, query a
  shared-library index and git-grep the main line; merge verified
  modules the same day; retain or archive branches against a ticket
  ledger.
- `skills/doorbell-triage/SKILL.md` — When a watcher reports idle, done,
  or an alert, apply a false-alarm table first; change only operational
  data, and open a ticket for code changes.
- `skills/experiment-gate/SKILL.md` — Write a prediction before a trial
  run, score MATCH or MISMATCH, attribute failures, and keep the change
  only if it passes the owner's gate.
- `skills/coding-work-router/SKILL.md` — Route large refactors to the
  stronger coding agent and small edits to the cheaper one; compare
  read-only reviews; never merge by yourself.
- `skills/plain-decision-reporting/SKILL.md` — Lead with the conclusion
  and one everyday analogy; offer a single recommended-first decision
  card only when a real choice exists.
- `skills/self-learning-loop/SKILL.md` — When a measurement, test, or
  experiment result returns, reason out cause, a fix hypothesis, the
  cheapest test, and the next step, instead of only reporting the facts.
- `skills/shared-machine-coexist/SKILL.md` — When two or more assistants
  share a machine, use separate work directories and PID lists, a
  message board, and stop only your own processes.

## License

MIT. See `LICENSE`.
