# Illustration completion audit — 2026-12-07

The record reconciliation reduced 427 distinct pending idioms to 79. All 1,466 installed illustrations remain in place, with unchanged image bytes.

- Reused 359 archived reviews only after verifying the exact current full-size WebP SHA-256 and all eight completed checks.
- Actually inspected 96 images at full composition and native-size detail: 77 passed, 19 need redraw. Reviewed 274 comparison candidates as composition references; this is not a new full review of those 274 images.
- Inspected 42 historical aspect ratios on 390×844 mobile pages: complete images, proportional display, no horizontal overflow. Retained those historical ratios.
- Fixed eight alt descriptions that contained an idiom bigram.
- Missing reviews and legacy incomplete checklists are both zero. Completed negative reviews are counted separately from missing evidence.

Remaining tasks overlap: 65 exact original PNGs are unavailable, 19 installed images await reviewed redraws, and idiom 658 lacks its original generation prompt. These are 79 different idiom numbers. Historical P2/P3 flags remain on the confirmed failures until replacements pass. Original gaps were checked against 418 distinct workspace PNGs and 373 source objects in locally available Git history, in addition to the preserved archive’s prior 2,304-blob scan. No source was reconstructed from a WebP, and no prompt was invented.

The complete producer handoff has all 19 IDs, specific observed defects, and a 120–220-character scene for each. Remove these IDs from the producer’s `progress.json` `done` list before regenerating; this repository does not hold that producer state.

Canonical redraw list: [19 redraws](https://github.com/kckuo-ai/chengyu/blob/illustration-archive/redraw/completion-sweep-19.txt).

The archive branch preserves the original files and prior/current individual reviews. `docs/illustration-worklist.json` is the current deduplicated task list; historical reports remain history.
