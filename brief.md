# Brief — Garden Grid

**Commission class:** B1 Visual Coding 网页游戏·贪吃蛇类·中等 (ClawHunt task #10020)
**One-line topic:** Garden Grid, an original snake time-attack with portals, static hedges and deterministic replays.

## Client Round 1 — baseline
The client commissions an original, self-contained medium/hard Visual Coding task in the 网页游戏·贪吃蛇类·中等 scenario.
The task must be authored from scratch with fictional inputs, a runnable reference implementation, and an
outcome-checkable rubric. No real production data, credentials, personal information or third-party assets.

## Client Round 2 — mechanic and constraint layer
Add the defining mechanic: two portal pairs preserving heading, static hedges, 90-second harvest contract and deterministic replay export.
The client asks that the state transitions be deterministic, seeded and replayable so that two independent
runs with the same seed and input sequence produce identical numeric summaries, and that illegal actions are
rejected with an explicit reason rather than silently ignored.

## Client Round 3 — verification and handoff
Deliver a binary (yes/no) rubric covering visual, functional and quantitative criteria; an independent
verifier that recomputes the rules without calling the reference engine's decision path; at least two
negative controls that must FAIL; provenance and a license explicitly covering AI training, evaluation and
derivative editing; and a fixed public repository commit plus inline verification transcript.

## Required four parts (one directory / repository)
1. **Original evolving brief** — this file, with three client rounds.
2. **Input assets** — original reference PNG, two JSON maps and a symbol sheet, plus `assets/PROVENANCE.md`.
3. **Runnable reference** — zero-build HTML/CSS/JS (direct file open or `python -m http.server`), no CDN or runtime download.
4. **Acceptance rubric** — `rubric.md` with only yes/no rows for visual, functional and quantitative results.

## Acceptance criteria mapping (order #10020)
- AC1: four parts above present in one directory/repository.
- AC2: clean-environment startup with no build step; each brief requirement maps to an explicit control or rule.
- AC3: binary visual/functional/quantitative rubric rows with objective thresholds.
- AC4: `assets/PROVENANCE.md` and `LICENSE` covering AI training, evaluation and modification.
- AC5: exact scenario and question type, distinct from every other commission in this batch.

## Recorded acceptance trace (quantitative target)
Seed `G17`, 240 recorded direction inputs, expected summary: `{"mode": "portals", "seed": "G17", "ticks": 240, "score": 180, "length": 12, "head": [9, 6], "status": "running", "failReason": null, "eaten": 9, "carried": 0, "snapped": 0, "portalsUsed": 0, "burns": 0, "water": 0, "crystals": "", "pulses": 0}`.
`tools/verify.mjs` replays this exact trace and requires every field to match.
