---
name: experiment-gate
description: >-
  Use this when the owner wants to try a change as an experiment: write the
  prediction before the run, score MATCH or MISMATCH, attribute failures, and
  keep the change only if it passes the owner's gate.
---
# Experiment gate

Per round:

1. HYPOTHESIS: one sentence on what you think will happen and why.
2. PREDICTION, written BEFORE running: the specific numbers or items you
   expect to change, and how.
3. RUN the change behind a switch that defaults off. Do not touch
   protected or held-out data.
4. MEASURE and mark MATCH or MISMATCH against the prediction. Do not
   change the prediction afterwards.
5. If it failed or mismatched: find the EARLIEST step that lost
   information (not the last visible symptom) and run one counterfactual
   that would prove it.
6. GATE: keep the change only if it passes the gate the owner set (ask
   for it if missing, for example no regressions and a minimum gain). A
   better score alone is not enough.
7. End every round by writing three notes: STATUS (what is true now),
   ATTRIBUTION (what caused what, with evidence), LEARNING_LOG (what to
   do or avoid next).

Rules: never invent metrics; label results real or example; do not
chase the score; one variable per round; report once at the end in
plain words.
