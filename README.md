
# Harken — listen unto me

Math-first, fixed-tonic (0) 12-tone system.

## Layered Architecture
1) **HME (Core math, frozen milestones)** — combinatorics & transformations (Rotations, Retrograde, Reflections).
2) **HPE (Playback engine)** — playback orders, timing, audio/flash sync, MIDI mapping.
3) **HRE (Rendering engine)** — notation/graphics (VexFlow adapter), SVG exports.
4) **HUI (User interface)** — the app UI (HTML/React builds you test).

## Working Agreements
- HME is frozen at tagged milestones, never edited retroactively.
- WIP happens on feature branches; merges via Pull Requests.
- Use tags/releases for “FROZEN” snapshots (immutable checkpoints).

## Quick Start
Open `examples/Harken_HUI_WIP_2025-09-03_v5i_base.html` in a browser.
This is a placeholder; replace it with your approved WIP HTML file when ready.

## Repo Layout
```
hme-core/      # Pure math (HME). Frozen milestones live here.
hpe-playback/  # Playback logic (HPE): orders, timing, audio/flash sync.
hre-render/    # Notation rendering (HRE) via adapters (e.g., VexFlow).
hui-app/       # UI/UX sources or packed single-file builds.
docs/          # Diagrams, PDFs, architecture notes.
examples/      # Small run-ready demos (approved WIP HTML lives here).
scripts/       # Helper scripts (packaging, export, checks).
```
