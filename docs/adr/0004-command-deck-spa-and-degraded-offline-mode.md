# ADR 0004: Dark-Only Six-View Command Deck SPA with Degraded `file://` Offline Mode

## Status

Accepted (retrospective, inferred 2026-12-19)

## Context

Skillspector 1.0–2.0 began as a two-column intake/report page. Adding an optional local AI Analyst, multi-skill roster navigation, bundle file manifests, capability breakdowns, and live job/activity telemetry required a richer operator interface that matched the author's `contingency-atlas` and `book-buddy-2026` command decks while preserving 100% offline `file://` usability.

## Decision

1. Replace the report-page UI with a **dark-only, six-view Command Deck SPA** (`Situation Room`, `Findings`, `Capabilities`, `Bundle`, `AI Analyst`, `About`) featuring a boot sequence, ambient starfield, sticky live-badge header, sidebar nav with counts, keyboard command palette, evidence detail modal, and live activity log (`src/template.html`, `src/style.css`, `src/ui.js`).
2. Enforce `[hidden] { display: none !important; }` globally in `src/style.css` so author `display: flex/grid` rules never override the HTML `hidden` attribute (root-cause fix from `a90f6fc` and `1d6564c`).
3. Support multi-skill drops with a viewport-capped, sortable roster table, per-skill switching across all views, single-skill Markdown export, `Export all .md` (visible when `skills.length >= 2`), and full JSON export.
4. Encapsulate bridge communication in `src/bridge.js` (`globalThis.SkillBridge`): detect `/^https?:$/.test(location.protocol)` so `file://` skips network probing entirely, resolve health/backend probes to structured offline objects instead of throwing, and disable Analyst controls cleanly when offline.

## Consequences

### Positive
- Consistent visual language and operator ergonomics across the author's local-AI command deck family.
- Verified true `file://` offline operation (tested in real Chrome over `file://` in `tests/run-e2e.mjs`, commit `30fdd58`) with zero console errors.
- Rich multi-skill inspection and Markdown/JSON export workflows work identically offline and online.

### Negative
- Dark-only theme with no light mode (intentional design choice matching reference decks).
- `src/ui.js` (~1,820 lines) is a single IIFE without a component framework; DOM state synchronization requires careful manual guards (such as root-binding and poll-miss tracking fixed in `cbc086a`).

## Alternatives Considered

- **Retaining the 2.0 single-page report layout**: Replaced in `867e8ab` to accommodate the AI Analyst, live event stream, and six-view navigation.
- **React / Svelte SPA**: Rejected to preserve zero-dependency single-file HTML builds (ADR 0001).

## Evidence

- `src/template.html`, `src/style.css`, `src/ui.js`, `src/bridge.js`
- `README.md`, `SPEC.md`
- Commits `7dcb28d`, `a90f6fc`, `867e8ab`, `1d6564c`, `30fdd58`
