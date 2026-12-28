# Garden Grid — Visual Coding Task Package

Order #10020 | 网页游戏·贪吃蛇类·中等 | author Northern001

## Contents
- `brief.md` — original evolving brief with three client rounds
- `assets/PROVENANCE.md` — originality and AI-training license ledger
- `assets/level_config.json` — deterministic level and rule configuration
- `assets/target_trace.json` — recorded seed + input trace + exact expected numeric summary
- `assets/symbol_sheet.svg` — original symbol sheet
- `assets/reference_board.svg` — original annotated reference board
- `reference/index.html` — zero-build browser entry point
- `reference/engine.js` — deterministic standalone game engine
- `reference/renderer.js` — Canvas 2D renderer and replay controls
- `tools/verify.mjs` — independent verifier with seeded traces and negative controls
- `rubric.md` — binary visual/functional/quantitative rubric
- `evidence/verify_output.txt` — actual verifier transcript
- `README.md` — run and reproduction instructions
- `LICENSE` — MIT + explicit AI training/evaluation/derivative grant

## Quick start (clean environment, zero build)
```bash
# Option A: open reference/index.html directly in a browser
# Option B: serve the directory locally
python -m http.server 8000
# then visit http://127.0.0.1:8000/reference/index.html
# Run the independent verifier (Node.js 18+ standard library only):
node tools/verify.mjs
```
No `npm install`, no CDN, no runtime download, no credentials.

## What is being verified
seed G17 with the recorded 240-tick input trace yielding score 180, length 12 and head cell (9,6), plus 80-seed determinism.

## Verification transcript
```
SUMMARY: ALL PASS | mode=portals seeds=80 checks=99/99 target={"mode":"portals","seed":"G17","ticks":240,"score":180,"length":12,"head":[9,6],"status":"running","failReason":null,"eaten":9,"carried":0,"snapped":0,"portalsUsed":0,"burns":0,"water":0,"crystals":"","pulses":0}
```

## Rights
All files original and fictional; `LICENSE` explicitly permits AI training, evaluation and derivative editing.
