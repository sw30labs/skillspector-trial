# ADR 0001: Self-Contained Single-File `index.html` Build Pipeline

## Status

Accepted (retrospective, inferred 2026-12-19)

## Context

Skillspector inspects untrusted Claude Agent Skills (folders, `.zip`, `.skill` archives). Requiring a web server, bundler, or CDN assets just to scan a skill would break the core privacy guarantee ("nothing is uploaded, zero network calls, works straight off `file://`") and add friction for security-conscious operators. At the same time, authoring CSS, the scan engine, the bridge client, and the UI inside one monolithic 200 KB HTML file would make editing and unit testing painful.

## Decision

1. Maintain clean modular sources under `src/` (`template.html`, `style.css`, `engine.js`, `bridge.js`, `ui.js`) and `assets/favicon.svg`.
2. Inline all sources into a single committed `index.html` (~200 KB) via a zero-dependency Node script (`build.mjs`), stripping ESM `export` syntax from `src/engine.js` so it runs inside a plain `<script>` tag while remaining importable in Node ESM tests, and embedding `assets/favicon.svg` as a `data:image/svg+xml;base64,...` URI.
3. Enforce build-time self-containment assertions in `build.mjs`: fail the build if any template marker is missing or unreplaced, or if the output matches `/<script\b[^>]*\ssrc\s*=|<link\b[^>]*\shref\s*=\s*"(?!data:)/i`.
4. Serve this exact same built `index.html` from the optional bridge (`server.mjs`) so offline and bridge-backed modes always run identical frontend code.

## Consequences

### Positive
- Operators can double-click `index.html` on `file://` with zero install, zero server, and zero external requests.
- Zero npm/bundler dependencies (`node build.mjs` runs in milliseconds on stock Node).
- Build-time guard prevents accidental CDN or external script regressions (hardened in commit `cbc086a` to catch plain `<script src=...>`).

### Negative
- The generated `index.html` (~200 KB) is committed to git alongside `src/*`, creating large diffs whenever UI/engine files change and requiring contributors to remember to run `node build.mjs` before committing.
- Stripping `export` syntax via regex in `build.mjs` constrains `src/engine.js` to top-level `export` forms handled by `stripExports()`.

## Alternatives Considered

- **Vite / esbuild / webpack single-file plugin**: Rejected to preserve the repository's zero-dependency discipline.
- **Serving unbundled ES modules over HTTP only**: Rejected because ES module `<script type="module">` imports fail under browser CORS rules on `file://`.

## Evidence

- `build.mjs` (`stripExports`, `faviconDataUri`, marker checks, self-containment regex)
- `src/template.html`, `index.html`, `server.mjs` (`STATIC`)
- Commits `20e7cb8`, `867e8ab`, `cbc086a`
