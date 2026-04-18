# Propulsion Trade Tool — Mission Control

Frontend for a spacecraft propulsion trade study. Mission-control aesthetic
(dark chassis, radar green, missile-lock red). Built as a React-in-browser
prototype so the same files round-trip cleanly between [Claude Design]
(claude.ai/design) and this repo.

Primary view: **v2 Mission Control** (MK 2 BLK 8) — served at `/index.html`.

## Run it

Because `app.jsx` is loaded with `type="text/babel"`, the page must be served
over HTTP (not opened from `file://`).

```
python3 -m http.server 8000
# then open http://localhost:8000/
```

Any static server works (`npx serve`, `caddy file-server`, nginx, GitHub Pages).

## Files

| File | Purpose |
| --- | --- |
| `index.html` | Entry point. Loads React 18 UMD + Babel standalone, then the app. |
| `app.jsx` | Top-level UI — sidebar, config table, schematic panel, sensitivity. |
| `data.js` | `CONFIGS` + `BASELINE` — the trade study dataset. |
| `pid.js` | `buildPID(...)` — P&ID schematic (valves, regulators, pressure labels). |
| `scatter.js` | `buildScatter(...)` — thrust vs wet-mass scatter with Pareto frontier. |
| `style-v2.css` | All visual styling for v2. |

The topbar badge text comes from `window.MARK_BLOCK` set inline in
`index.html` (currently `MK 2 BLK 8`).

## Claude Design ↔ GitHub handoff

This repo is structured so you can iterate in either direction.

**Design → repo (pulling updates from Claude Design):**
1. In Claude Design, open the project and trigger a handoff.
2. Ask Claude Code to fetch the handoff URL and sync the `project/` files
   into the repo root (overwriting `index.html`, `app.jsx`, `data.js`,
   `pid.js`, `scatter.js`, `style-v2.css`).
3. Review the diff, commit, push.

**Repo → design (sending updates back):**
Because the files here keep the same names and structure the design tool
exports, you can paste changed files back into Claude Design when you want
further visual iteration.

Keep `index.html` as the served filename locally; its contents mirror
`v2 Mission Control.html` from the design bundle.

## Data source

Hardware (engines, tanks) is modelled on values from
[`agoculdas/Spacecraft`](https://github.com/agoculdas/Spacecraft)'s
`tank_selector.py`. See `data.js` for the full config list.
