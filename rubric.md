# Binary Acceptance Rubric — Garden Grid

All rows are objective yes/no checks. A task passes only when every row is YES.

| # | Category | Check (yes/no) | Evidence |
|---|---|---|---|
| V1 | Visual | Distinct colors/shapes for snake or slot state, obstacles, collectibles and HUD at 1280x720 | `reference/index.html`, `reference/renderer.js`, `assets/reference_board.svg` |
| V2 | Visual | Seed, current state counter and status line visible without scrolling or external fonts | `reference/index.html` |
| F1 | Functional | Zero-build startup: direct `index.html` open and `python -m http.server` both work | `README.md`, `reference/` |
| F2 | Functional | Core mechanic implemented: two portal pairs preserving heading, static hedges, 90-second harvest contract and deterministic replay export | `reference/engine.js` |
| F3 | Functional | Invalid action or negative control is rejected with explicit reason, never silently accepted | `tools/verify.mjs` |
| Q1 | Quantitative | Deterministic replay: identical seed + input trace produces identical numeric summary | `evidence/verify_output.txt` |
| Q2 | Quantitative | Independent verifier reproduces all rule arithmetic: seed G17 with the recorded 240-tick input trace yielding score 180, length 12 and head cell (9,6), plus 80-seed determinism | `tools/verify.mjs` |
| Q3 | Quantitative | All verifier checks PASS, including at least two FAIL negative controls | `evidence/verify_output.txt` |
| P1 | Provenance | All files original/fictional; `LICENSE` explicitly permits AI training, evaluation and derivative editing | `assets/PROVENANCE.md`, `LICENSE` |
| U1 | Uniqueness | Scenario, topic and mechanic unique to this commission | `brief.md` |

## Recorded acceptance trace (quantitative target)
Seed `G17`, 240 recorded direction inputs, expected summary: `{"mode": "portals", "seed": "G17", "ticks": 240, "score": 180, "length": 12, "head": [9, 6], "status": "running", "failReason": null, "eaten": 9, "carried": 0, "snapped": 0, "portalsUsed": 0, "burns": 0, "water": 0, "crystals": "", "pulses": 0}`.
`tools/verify.mjs` replays this exact trace and requires every field to match.

