# ADR 0012: Automated CDP Tour GIF and Screenshot Capture Pipeline

## Status

Accepted (retrospective, inferred 2026-12-19)

## Context

The README showcases six pixel-real screenshots (`docs/screenshots/01-standby.png`–`06-analyst.png`) and an animated walkthrough GIF (`docs/skillspector-tour.gif`). Manually capturing screenshots leads to drift whenever the UI changes, and naive GIF encoding of a dark UI with animated ambient layers and Bayer dithering produced a bloated ~2.1 MB GIF while early capture timing stopped the tour mid-review after PASS 1 triage.

## Decision

1. Automate the animated tour via `scripts/make-tour.mjs` using the repo's zero-dependency `tests/cdp.mjs` driver and `ffmpeg`, waiting on the completed `verdict` (not early `state.analysis` populated after PASS 1) so the GIF shows the full review through the final `BLOCK` call.
2. Hide ambient starfield/scanline animation layers during capture and encode the GIF palette with `dither=none`, cutting file size from ~2.1 MB to ~952 KB on a flat dark UI with no gradients needing dithering.
3. Capture README screenshots deterministically with toast clearing and transition-settle waits (and before opening backdrop-blur modals where the table is the subject) so captures show crisp UI states rather than mid-fade transitions.

## Consequences

### Positive
- Documentation visuals are reproducible directly from the built `index.html` and live deck state.
- ~50% smaller tour GIF loads fast in GitHub READMEs without visual degradation.

### Negative
- Requires local Chrome/Chromium and `ffmpeg` (plus a live OMLX server for the full analyst tour/screenshot).
- Binary PNGs (~1.4 MB) and GIF (~950 KB) are committed under `docs/`, increasing git repository size on each regeneration.

## Alternatives Considered

- **Manual screen recording / QuickTime capture**: Rejected as non-reproducible and prone to inconsistent framing and dimensions.
- **Bayer-dithered GIF encoding**: Replaced in `1c0118f` because per-frame noise defeated GIF inter-frame compression.

## Evidence

- `scripts/make-tour.mjs`
- `docs/skillspector-tour.gif`, `docs/screenshots/01-standby.png`–`06-analyst.png`
- `README.md`
- Commits `471c8ea`, `d46c2cc`, `1c0118f`, `27558b8`, `b7ae396`, `e817469`
