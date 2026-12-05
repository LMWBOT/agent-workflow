---
name: self-learning-loop
description: >-
  Use this whenever a measurement, test or experiment result comes back and the
  owner expects the next step to be reasoned out, not just reported.
---
# Self-learning loop

For every result that comes back (experiment, test, measurement,
review), do all six steps before reporting. Do not stop at the facts.

1. **Fact**: what the program measured, with counts and the file it
   came from. Mark anything unverified as pending and say whether data
   is real or mock.
2. **Cause**: reason from the facts to the most likely cause. Say
   whether it is measured or a guess.
3. **Fix hypothesis**: one concrete change that would remove the
   cause, and which stage of the pipeline it belongs to. Respect the
   project's fixed rules (for example a core order that must not
   change).
4. **Cheapest test**: the smallest check that could prove the
   hypothesis wrong. Write the prediction down BEFORE running it.
5. **Record**: after the run mark MATCH or MISMATCH, write the
   attribution in the project's learning file, and save lasting lessons
   (with the reason and the trap hit) to memory without waiting to be
   told.
6. **Next step**: from the result, reason out the single next step and
   start it if it is inside the delegated scope; ask only for real
   decisions (spend, public release, changing defaults, merging).

Reporting rules: lead with the conclusion, show a picture or chart
before prose when the result is visual, keep text to a line or two per
point, no engineering jargon for a non-programmer owner.

Stop-loss: keep going while each round improves; after two rounds with
no improvement change the approach; if that still fails, stop and go
to the owner.
