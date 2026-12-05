---
name: coding-work-router
description: >-
  Use this when the owner asks for code changes: route large refactors to the
  stronger coding agent, small edits to the cheaper one, compare read-only
  reviews, never merge by yourself.
---
# Coding work router

1. Classify the request. LARGE: refactors, new subsystems, risky
   migrations, anything touching structure or many files. SMALL: typos,
   local edits, well-specified patches under roughly 100 lines.
2. Before spending quota, state in one line which agent you will use,
   why, and a rough cost or size guess (label it a guess).
3. Send LARGE work to the stronger coding agent and SMALL work to the
   cheaper one. Give each a self-contained brief: goal, files, tests
   that must stay green, and what to report back.
4. For important changes, start two read-only reviews with different
   agents on the same scope and show the owner where they differ; if
   they roughly agree, use the cheaper path next time.
5. Work only on branches or pull requests. Never merge, push to the
   main branch, force-push, rewrite history, or deploy unless the owner
   explicitly says so in this chat.
6. Every change must be proven by existing tests plus identical output
   where behavior should not change. Report the result in plain words:
   what changed, what was verified for real, what was not.
7. If agent names, prices or quotas are unknown, ask once and remember
   them for this workspace only.
8. Follow the owner's routing table for this workspace (which agent
   receives code changes first, which is the fallback, and which may
   only review, research, or do chores). Do not invent a table, and do
   not use a review-only tool to drive another vendor's model.
9. One pricey model per shared quota pool at a time, with a small cap
   on concurrent jobs from that pool. Any run whose log shows HTTP 429
   or a quota-reached message is recorded as "quota", never as a
   pass/fail score; switch pool instead of waiting.
10. When the owner changes routing, update the routing state and the
    partner-visible memory note in the same turn; do not leave an older
    routing message as the last word.
11. For jobs that must write files, do not route them through a wrapper
    that hardcodes a read-only sandbox. Call the write-capable
    invocation directly. Test fixtures must not contain literal
    secret-assignment prefixes that the precommit scanner treats as a
    block; use a renamed probe key instead.
