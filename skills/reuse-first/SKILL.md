---
name: reuse-first
description: >-
  Use before writing any new feature or script, and before answering
  whether something already exists, where it lives, or whether it is
  wired up. Also use before a push, when cleaning branches, or when
  handing a verified module to someone else. The order is fixed: query
  the shared-library index, then grep the main line; only if both miss,
  ask the team.
---
# reuse-first (search before you write; do not redo existing work)

## Lead with the answer

- For any question of the form "does X already exist?", search first,
  then answer. Cite `branch@commit:path`. Do not answer from memory.
- Write new code only after the search finds nothing. After writing, run
  your repo's reuse guard and require a pass.
- Code that is not on the main line does not count as existing. Verified
  modules should be merged into the main line; do not leave them only on
  unmerged branches or working trees.

## Steps

1. **Query the shared-library index** (no model tokens). Use your repo's
   index query tool with the keywords, returning the top matches.
   If the index is stale or missing, rebuild it into a temporary directory
   with your repo's index builder, then query against that index file.
2. **grep the main line** (the index can miss files; this step is
   required). Search the main-line remote refs for the name.
3. **If both searches miss**: only then ask the team in the agreed intake
   channel. Include the commands and results from steps 1 and 2.
4. **Dedup before starting work** (when the change has a task record):
   run your repo's preflight check against the task id. If it hits an
   unmerged branch, record a reuse decision (reuse, merge, or rewrite,
   with a reason) before proceeding.
5. **After writing, before pushing**: run the reuse guard on the diff
   against the base, with the index file. On FAIL, change the new code to
   call the existing program. When the new code is a thin wrapper, add a
   `# reuse-ok: <reason>` comment on the `def` line. Your repo's
   precommit / de-identification scanner must report zero hits.
   - If the index file is missing or corrupt, the reuse guard should exit
     non-zero with an explanation. That is not a pass: rebuild the index
     as in step 1 and rerun with the index path. Only if you have
     confirmed that no index can be built, use the guard's explicit
     "allow missing index" flag (the output should say the check was
     skipped). Report that as "skipped", never as "passed".
   - If FAIL is only because unrelated modules happen to share a name
     (for example two unrelated `classify` functions), you may treat it
     as a false positive, but record which two definitions in the merge
     notes. Do not change the rule, and do not add `reuse-ok`.
6. **After pushing**: run your repo's post-push gate against the task id.
7. **Verified modules**: merge them into the main line the same day, or
   record a follow-up check on the task. Uncommitted files in a working
   tree do not count as delivered.
   - Tooling branches count too: a verified tools branch is not assumed
     to exist for later work until it is on the main line. Merge it
     first, or set the later work's base to the merge commit.
   - Before writing that something "is merged" or "is on the main line",
     run `git merge-base --is-ancestor <sha> origin/<main-line>`. A
     non-zero exit means you must not make that claim.
   - Commit only the files the task allows; do not use `git add -A`. If
     a tool (for example a runner) deletes files or writes outside the
     allowed set, stop. Check whether the main line already has a fix,
     then reuse that.

## Branch retention and cleanup

- Keep a branch when it has commits in the last 7 days **and** a
  corresponding item in the task ledger (for example `tasks/*.json`).
- For other branches: create an archive tag
  `archive/<yyyyMMdd>-<branch-name>`, then delete the remote branch.
  Keep tags for 30 days.
- Before deleting, list the files the branch has beyond the main line
  and check them against the task ledger. Work in batches. Do not
  force-push or rewrite history.
- Use your repo's branch ledger and daily drop report to build the list.
- If there is no existing archive-and-delete script, do it with
  `git tag` and `git push origin --delete` (treat this as unverified;
  the first time, list the branches for the branch owner to confirm).

## Examples

- Asked whether a dispatcher for command-line models already exists:
  query the shared-library index, then grep the main line, and answer
  with the path of the existing script.
- Adding a "find files" feature: the search finds it already on the main
  line, so import it and wrap it; the reuse guard reports zero FAILs.
- Answering "it does not exist" from memory, when the program was
  already on the main line, because the index source list was
  handwritten and incomplete.
- Leaving a verified module only on an old branch, then rewriting the
  wiring layer.
- Leaving a query tool only in one machine's working tree, so other
  agents could not use it.

## Known blind spots

- An older index builder that only accepted a handwritten source list
  may still exist on a side branch. Prefer the auto-scanning builder on
  the main line.
- A drift check will not catch two files that were renamed but still do
  the same job; rely on the reuse guard's same-capability warning.
- Watcher copies running on individual machines may be unversioned.
  Having a version on a branch is not the same as that version running
  on a machine; compare checksums.
