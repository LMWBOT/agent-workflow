---
name: zero-token-demo-recorder
description: >-
  Use when recording or updating a product demo video (MP4/GIF) for LMWBOT
  or its UI with shared Playwright plus FFmpeg scripts, instead of paid AI
  video generation.
---
# Zero-token product demo recorder

When a UI milestone is finished, or a product demo video is requested, use
the shared Playwright and FFmpeg scripts in your repo instead of paid AI
video generation. Wait until the requester has finished describing the
video before starting anything.

## Tools

Use the scripts your repo already provides for these jobs (look them up;
do not invent new ones):

1. A UI shell guard that checks every suite page shares the same shell and
   design tokens.
2. A local demo server starter, bound to 127.0.0.1, that serves the UI suite.
3. A recorder that drives headless Chrome through the real interactive
   scenes, overlays callout banners, and encodes a 1920x1080 MP4 plus a
   GIF preview with FFmpeg.
4. Your repo's precommit / de-identification scanner, which must report
   zero hits before anything is committed or synced. If the scanner needs
   a redaction module that is not available on the current machine, say so
   in the report and do not skip the requirement.

## Steps

Typical sequence:

1. Run the UI shell guard against the suite HTML and keep the JSON report.
2. Run the recorder, writing an MP4 and a GIF preview.
3. Run the de-identification scanner over the tree and require zero hits.

Before recording, confirm the UI follows the current product decisions:
names and look follow the product's OS style, light theme by default, and
no internal code names or tuning knobs on public pages. Check the finished
video by inspecting frames, not only the script exit code.
