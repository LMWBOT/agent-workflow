# agent-workflow

Agent skill files. Each skill is a short instruction document an assistant can follow.

## Contents

- `skills/zero-token-demo-recorder/SKILL.md` — Record a product UI demo as MP4 and GIF with Playwright and FFmpeg, then run a de-identification scan, instead of using paid AI video generation.
- `skills/reuse-first/SKILL.md` — Search the shared-library index and the main line before writing new code; run a reuse guard before push; merge verified modules onto the main line; archive and delete stale branches without rewriting history.
- `skills/doorbell-triage/SKILL.md` — When a watcher reports alert, idle, or done, classify it with a fixed lookup table. Stop on known false alarms. For real issues, change data only or open a ticket; do not edit program code in place.

## License

MIT. See `LICENSE`.
