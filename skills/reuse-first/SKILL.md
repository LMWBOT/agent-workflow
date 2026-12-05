---
name: reuse-first
description: >-
  Use before writing any new feature or script, and before answering
  whether something already exists, where it lives, or whether it is
  wired up. Also use before a push, when cleaning branches, and when
  handing a verified module to someone else. Order is fixed: query the
  shared-library index, then git-grep the main line; only if both miss,
  ask in the team coordination channel.
---
# reuse-first (search before you write)

## Lead with the conclusion

- For "does this already exist?", always search first. Cite
  `branch@commit:path` in the answer; do not rely on memory.
- Write new code only after a miss. After writing, always run the
  reuse guard.
- Code that is not on the main line does not count as existing.
  Verified modules must be merged into the main line; do not leave
  them only on unmerged branches or worktrees.

## Steps

1. **Query the index** (do not call a language model for this step).
   Run your repository shared-library query tool with the keywords,
   limited to a short top-N list.
   If the index is stale or missing, rebuild it into a temporary
   directory with your repository index builder, then query again
   with that index file.

2. **git-grep the main line** (the index can miss files; this step
   is required).
   Search the main-line remote refs for the name. Do not search only
   a feature branch.

3. **If both miss**: ask in the team coordination channel. Include
   the exact commands and results from steps 1 and 2. Do not use a
   side channel that bypasses that process.

4. **Dedup check before starting work** (when a ticket exists):
   Run your repository preflight or dedup check for that ticket. If
   it hits an unmerged branch, record a reuse decision (reuse, merge,
   or rewrite, plus a reason) before continuing.

5. **After writing, before pushing**:
   Run your repository reuse guard on the diff against the merge
   base, pointing it at the index from step 1.
   On FAIL, change the new code to call the existing implementation.
   If the new code is a thin wrapper, mark that on the `def` line
   with a short reuse-ok comment and a reason.
   Your repository precommit scanner must report zero hits.
   - If the index file is missing or unreadable, the reuse guard
     should fail closed (non-zero exit plus a one-line explanation).
     That is not a pass: rebuild the index as in step 1 and rerun
     with the index path. Only if you have confirmed that no index
     can be built, use the guard explicit missing-index override,
     report the result as "skipped", and never call it a "pass".
   - If FAIL is only a name collision across unrelated modules (for
     example two unrelated `classify` functions), you may treat it
     as a false positive, but record which two definitions collided.
     Do not change the guard rules, and do not add a reuse-ok marker.

6. **After pushing**: run your repository post-push gate for the ticket.

7. **Verified modules**: merge them into the main line the same day, or
   record a next-check date on the ticket. Uncommitted files in a
   worktree are not a delivery.
   - The same rule applies to tool branches (for example a branch that
     pins a gate environment): later tickets must not assume that work
     exists until it is merged, or until their base is set to the merge
     commit.
   - Before writing "already merged" or "already on the main line", run
     `git merge-base --is-ancestor <sha> origin/<main-line>`. A non-zero
     exit means you may not write that claim.
   - Stage only the ticket allowed files; do not use `git add -A`. If a
     tool (for example a runner) starts deleting files or touching paths
     outside the ticket, stop. Check whether the main line already has a
     fix before writing another.

## Branch retention and cleanup

- Keep a branch only if it has commits in the last 7 days **and** a
  matching item in the ticket ledger.
- For other branches: create an archive tag
  `archive/<yyyyMMdd>-<branch-name>`, then delete the remote branch.
  Keep tags for 30 days.
- Before deleting, list files the branch added relative to the main
  line and reconcile them with the ticket ledger. Work in batches. Do
  not force-push or rewrite history.
- Use your repository branch-ledger and daily drop-report tools (with
  a fetch) as the source of the list.
- If there is no ready-made archive-and-delete script, use `git tag`
  and `git push origin --delete` by hand. On the first run, list the
  planned deletes for the branch owner to confirm before deleting.

## Examples

- Asked whether a coordinator can dispatch work to a command-line
  model: query the shared-library index for dispatch, then git-grep
  the main line; answer with the path of the existing dispatch script.
- Writing a "find file" feature: the main line already has it, so
  import and wrap it; reuse guard FAIL count is 0.
- Answering "it does not exist" from memory, when the code was already
  on the main line, because the index source list was handwritten and
  incomplete.
- Leaving a verified module only on an old branch, then rewriting the
  wiring layer.
- Leaving a query tool only in a private worktree, so other assistants
  cannot use it.

## Known blind spots

- An older index builder that only accepted a handwritten source list
  may still exist on a stale branch. Prefer the auto-scanning builder
  on the main line.
- Renamed files that still do the same job are not caught by drift
  checks; rely on the reuse guard same-capability warning.
- Unpackaged watcher copies on each machine may differ from the
  versioned copy. "It exists on the branch" does not mean "the machine
  is already running it." Compare checksums before assuming they match.
