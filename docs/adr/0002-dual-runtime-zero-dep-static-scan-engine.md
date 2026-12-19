# ADR 0002: Dual-Runtime Zero-Dependency Static Scan Engine & Native ZIP Reader

## Status

Accepted (retrospective, inferred 2026-12-19)

## Context

The static scanner must run 100% client-side in browsers (including `file://`) with zero external libraries, handle `.zip` and `.skill` archives as well as dragged folders, support multi-skill bundles, and run directly in Node for fast unit testing.

## Decision

1. Implement `src/engine.js` (v2.0.0) with zero dependencies and a dual export surface: attach `globalThis.SkillScanner` for plain browser `<script>` execution while exporting `{ scanFiles, parseZip, VERSION, RULES }` for Node ESM tests (stripped by `build.mjs`).
2. Implement a native ZIP reader (`parseZip`) in ~115 lines of pure JS: locate the End of Central Directory (EOCD), walk Central Directory headers and Local File Headers, handle stored (method 0) and deflate (method 8) members via the standard Web Streams `DecompressionStream("deflate-raw")` (kicking off `writer.write`/`close` before draining `readable` to prevent backpressure deadlocks), and skip corrupt/unsupported members rather than failing the whole archive.
3. Normalize paths during `scanFiles()` by converting backslashes, stripping leading slashes, dropping directory entries, and excluding macOS `__MACOSX/` subtrees (preventing AppleDouble `._SKILL.md` resource forks from registering as ghost skills).
4. Detect one or more skill roots (`detectRoots`) by locating `SKILL.md` files and assigning each bundle file to its nearest enclosing root (`assignFilesToRoots`), degrading cleanly to a synthetic root with `QUA-001` when no `SKILL.md` exists and never throwing out of `scanFiles()`.

## Consequences

### Positive
- Runs identically in browsers and Node with zero third-party ZIP or YAML libraries (zero supply-chain surface).
- Handles macOS Finder-zipped `.skill` archives cleanly without ghost skills.
- Never-throw contract ensures malformed archives or edge-case bundles still produce an inspectable report rather than crashing the UI.

### Negative
- Hand-rolled ZIP parsing supports only stored and raw-deflate entries (no ZIP64, encrypted archives, or exotic compression methods) and requires `DecompressionStream` (modern browsers and Node ≥ 18).
- Hand-rolled frontmatter parsing (`parseFrontmatter`) supports only simple `key: value` YAML lines rather than full nested YAML structures (logged in `docs/assumptions.md` A-001).

## Alternatives Considered

- **Bundling JSZip / fflate and js-yaml**: Rejected to maintain zero external dependencies and keep the single-file HTML small and auditable.

## Evidence

- `src/engine.js` (`VERSION`, `inflateRaw`, `parseZip`, `parseFrontmatter`, `detectRoots`, `assignFilesToRoots`, `scanFiles`)
- `tests/run-tests.mjs` (ZIP round-trip and `__MACOSX/` tests)
- Commits `20e7cb8`, `a90f6fc`, `10cc0e1`
