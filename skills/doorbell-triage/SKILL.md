---
name: doorbell-triage
description: >-
  Use when a doorbell or watcher reports alert, idle, or done: apply the
  lookup table first, end immediately on a known false alarm, and for a
  real problem open a ticket instead of changing program code yourself.
---
# doorbell-triage

## Lead with the conclusion

- Apply the table below first. If it matches a known false alarm, stop:
  do not call tools and do not dispatch an investigation.
- For a real problem: find the root cause. Change only operational data
  files (back them up first and write them atomically). If program code
  must change, open one ticket for a coding worker. Merge the same class
  of problem into a single ticket.
- Record one line in that day's ops log for every judgment: which machine,
  which ticket, true or false, root cause, and what you did.

## Lookup table (watcher report to judgment)

| Message | Typical reading | Check first |
|---|---|---|
| idle, or the backlog is all in cooldown | False: in a cooldown | The next runnable time; hold and release notes from another assistant |
| a "no code committed" review flag | A docs-only ticket was treated as a code ticket | Whether the ticket is marked docs-only; whether the deliverable was ignored by gitignore |
| done, but status still says running | True: a background batch was stopped when the turn ended | Whether the row or count target was met; file a follow-on ticket that does not call a language model |
| escalate, but status already says done | False: an old status file was read | Whether the status file modification time is earlier than this ticket's start |
| branch already used by a worktree | True: a re-queued ticket reused an old branch | Use a new branch name; do not delete the old worktree |
| after a restart, an old ticket runs again | True: completed tickets were not put on hold first | Stop only your own process IDs; mark the ticket held |
| a spec-lint rejection | True: the ticket format is wrong | The lint output; test files must not be listed as allowed files |

## Examples

- An idle doorbell overnight, with the run queue cooling until a later
  timestamp: false alarm; write one log line and stop.
- Dispatching a coding worker to redo work on a "no code committed"
  flag, when the deliverable was already there and only gitignore was
  hiding it.
