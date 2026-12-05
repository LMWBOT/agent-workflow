---
name: doorbell-triage
description: >-
  Use when a doorbell or watcher reports alert, idle, or done. Apply the
  lookup table first. Stop immediately on a known false alarm. For a real
  problem, open a ticket; do not edit program code yourself.
---
# doorbell-triage

## Lead with the answer

- Apply the table below first. If the report matches a known false alarm,
  stop: do not call tools and do not dispatch an investigation.
- For a real problem: find the root cause. Change data only (queue and
  state files; back them up first and write them with a structured JSON
  dump). If code must change, open one ticket for a coding worker. Merge
  the same class of problem into a single ticket.
- Record one line in that day's operations log for every judgment:
  machine, ticket name, real or false, root cause, and what was done.

## Lookup table (watcher report to judgment)

| Message | Usually means | Check first |
|---|---|---|
| idle, or `backlog all cooling` | False: cooling-off period | When the next run is allowed; hold and release notes from another assistant |
| `needs_review: no_code_committed` | A docs-only ticket was treated as a code ticket | Whether the ticket is marked `docs_only`; whether the deliverable was ignored by gitignore |
| `done`, but STATUS still says running | Real: a background batch was stopped when the turn ended | Whether the row or count target was met; schedule a no-token continuation ticket |
| ESCALATE, but STATUS says DONE | False: an old STATUS.md was read | Whether STATUS.md was last modified before this ticket started |
| `branch already used by worktree` | Real: a requeued ticket reused an old branch | Use a new branch name; do not delete the old worktree |
| An old ticket starts again after a restart | Real: completed tickets were not put on hold first | Stop only your own PIDs; mark the ticket held |
| `SPEC_LINT_REJECTED` | Real: the ticket format is wrong | The linter output; test files must not be listed in `allowed_files` |

## Examples

- An idle doorbell overnight, with the queue showing a cooling-off window
  until 02:05: judge it a false alarm, write one log line, and stop.
- Dispatching a coding model to redo work on `no_code_committed` when the
  deliverable was already present and only hidden by gitignore.
