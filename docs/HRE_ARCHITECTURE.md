
# HRE Architecture

**Pipeline fit:** `HME (math) → HPE (playback timeline) → HRE (notation) → HUI (display/export UI)`

- HRE ingests sets/rows from HME and optional timing from HPE.
- It maps pitch classes to staff positions based on tonicLabel, clef, and midi0.
- Rendering is delegated to adapters (VexFlow first) to produce SVG.
- The HUI hosts the SVG and provides export/download buttons.

**Export strategy:**
- Canonical: SVG (vector, theme-able).
- Optional: rasterize to PNG; print to PDF via browser.
