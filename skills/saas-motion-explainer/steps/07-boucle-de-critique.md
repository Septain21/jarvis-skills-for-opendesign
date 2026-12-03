# 07 — Boucle de critique

This document describes a critique loop that runs after debugging (step 4) and before the taste pass (step 5), always rendering at draft quality.

Each turn has four moves: render a draft, review frames sampled every 0.5s (0.25s for logo animation) assembled into a single contact sheet to save tokens, critique against a grid, then fix everything found and repeat.

The senior motion designer grid covers ten criteria: story, layout, spacing, typography, timing, transitions, depth, legibility, the through-line element, and sound.

On turn count, it recommends "Au moins 3 tours" (at least 3), or 4 for videos of 20s or more, continuing until a full critique finds nothing left to fix.

A running log is kept in `CRITIQUE.md`, one block per turn noting weaknesses and changes, shown to the user alongside the preview.

Guardrails: the loop never replaces the user's final approval (step 6), scene order and message stay fixed since the storyboard was already validated, and if two consecutive turns fix the same thing back and forth, stop and ask the user.