# agent-workflow

Agent skills for three recurring engineering workflows. Each skill is a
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

## License

MIT. See `LICENSE`.
