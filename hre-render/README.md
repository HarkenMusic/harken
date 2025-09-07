
# HRE — Harken Rendering Engine (Notation & Graphics)

**Purpose:** Staff notation & visual rendering layer. Consumes HME math outputs and (optionally) HPE playback timelines to draw scores/parts, figures, and exports (SVG/PNG/PDF).

## Responsibilities
- Map pitch-class sets and playback orders to notated pitches in a selected key/clef.
- Render staves, noteheads, beams, ties, accidentals via adapters (default: VexFlow).
- Provide export pipeline (SVG as canonical, with PNG/PDF conversions upstream).
- Keep rendering decisions configurable (key/tonic, octave mapping, enharmonics).

## Non-Goals
- Audio playback (belongs to HPE).
- Core math/combinatorics (belongs to HME).

## Directory
- `adapters/vexflow/` — primary adapter; calls VexFlow to draw notation.
- `exporters/` — SVG → PNG/PDF jobs (TBD).
- `themes/` — staff/note styling tokens.
- `examples/` — minimal demos for quick verification.
- `types/` — shared type defs for the adapter contracts.
- `tests/` — lightweight checks (render smoke tests, JSON schema).

## Minimal Data Contract (WIP)
```ts
export type PitchClass = 0|1|2|3|4|5|6|7|8|9|10|11;

export interface HREEvent {
  pc: PitchClass;       // pitch-class (0..11), tonic-fixed scheme
  step: number;         // rhythmic grid index (e.g., 16th steps)
  dur: number;          // length in grid steps
  tie?: boolean;        // tie to next event of same pc
}

export interface HREScore {
  meter: string;        // e.g., "4/4"
  tempo: number;        // bpm
  clef: "treble" | "bass";
  tonicLabel: string;   // e.g., "D"
  midi0: number;        // base MIDI for tonic (e.g., 62 for D4)
  events: HREEvent[];   // linear sequence for a single staff
}
```

## Adapter API (concept)
```ts
export function renderScoreToSVG(container: HTMLElement, score: HREScore): SVGElement;
```

## Next Steps
- Implement `types/contracts.ts` and a tiny VexFlow demo binding.
- Provide `examples/hre_vexflow_adapter_placeholder.html` that renders a single-measure pattern.
- Wire an exporter that returns outerHTML (SVG string) for save-as.
