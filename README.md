# Token Radar 01

A static token launch radar for the make.fun token-radar-01 bounty.

- `main.ts`: reads `/input/snapshot.json`, scores pre-token protocols with `lib/model.ts`, writes `board.json`, `data.js`, the dashboard, screenshots and `dossier.json`.
- `dashboard/`: a static page with a ranked board, a filter, a live/pre-token switch and a detail view with a farm plan per protocol. No network.
- `screenshots/`: the board, a detail view and a filtered view of the dashboard.

Run: `mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts --input <snapshot.json>` (Node 22.18 or later).

License: MIT (see LICENSE).
