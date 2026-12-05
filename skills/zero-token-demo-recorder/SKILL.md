---
name: zero-token-demo-recorder
description: >-
  Use when recording or updating a product demo video (MP4/GIF) with shared
  Playwright and FFmpeg scripts instead of paid AI video generation.
---
# Zero-token product demo recorder

When a UI milestone finishes, or the owner asks for a demo video, use the
shared Playwright and FFmpeg recording scripts in your product repository
instead of paid AI video generation. Wait until the owner has finished
describing the video before starting anything.

## Tools

Your repository should provide scripts that do the following (exact names
will differ by repository):

1. A shell and design-variable guard: checks that every page in the UI
   suite shares the same shell and visual variables.
2. A local demo server: starts a server bound to localhost only (not all
   interfaces) and serves the UI suite.
3. A headless recorder: drives headless Chrome through the real interactive
   scenes, overlays callout banners, and encodes a 1920x1080 MP4 plus a
   GIF preview with FFmpeg.
4. A de-identification scan (your repository precommit scanner): must
   report zero hits before anything is committed or published. If the
   scanner or its redaction module is not available in the current
   environment, say so in the report and do not claim a clean scan.

## Steps

1. Run the shell and design-variable guard against the suite HTML and
   confirm it passes.
2. Record the demo to an MP4 and a GIF preview with the headless recorder.
3. Run the precommit scanner on the output and the surrounding repository.

Before recording, confirm the UI follows the current owner decisions
(names and look follow the host OS, light theme by default, no internal
code names or tuning knobs on public pages). Check the finished video by
inspecting frames, not only the script exit code.
