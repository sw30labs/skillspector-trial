# ADR 0011: Zero-Dependency Three-Tier Test Suite with Custom Node 22 CDP Driver

## Status

Accepted (retrospective, inferred 2026-12-19)

## Context

Skillspector spans a dual-runtime static scan engine, a security-hardened HTTP/OMLX bridge, and a browser Command Deck that must work both over `http://127.0.0.1` and over `file://`. Adding Jest, Playwright, or Puppeteer would violate the repository's zero-dependency philosophy, yet pure unit tests alone missed real browser CSS/DOM bugs (such as `[hidden]` specificity collisions and `file://` behavior).

## Decision

1. Build **three zero-dependency Node test runners** using only `node:assert`, `node:http`, `node:zlib`, `node:child_process`, and Node 22's built-in global `WebSocket`:
   - **Engine suite (`tests/run-tests.mjs`, 74 tests)**: tests ZIP round-trips via an inline CRC32/deflate ZIP writer, all 21 rules against `tests/fixtures/{clean,evil,sloppy}-skill/` and synthetic cases, and subprocess-guarded timeout regressions for regex hang safety.
   - **Bridge suite (`tests/run-bridge-tests.mjs`, 77 tests)**: drives `omlx.mjs`, `analyst.mjs`, and `server.mjs` against an in-process fake OMLX HTTP server, covering loopback guards, DNS-rebinding headers, 415/413 (including chunked 8 MB), fence neutralization, token-budget repairs, and ordinal merging.
   - **Real-Chrome E2E suite (`tests/run-e2e.mjs`, 42 default / 52 with `--analyst`)**: boots an ephemeral bridge on a free port and drives headless Chrome via a 202-line custom CDP client (`tests/cdp.mjs`), verifying all six views, exports, multi-skill switching, 390px mobile layout, genuine `file://` offline operation, and optional live OMLX review (`--analyst`).

## Consequences

### Positive
- 193 deterministic tests (203 with live OMLX) run with `zero` `npm install` steps.
- Real-Chrome CDP testing caught genuine CSS, DOM, and `file://` issues that JSDOM or unit tests would miss.
- Every adversarial-review defect from `cbc086a` has a regression test that fails without the fix.

### Negative
- `tests/cdp.mjs` relies on Node 22's global `WebSocket` and a locally installed Chrome/Chromium binary at hardcoded macOS/Linux paths (`CHROME_CANDIDATES`), whereas `README.md` states `Node >= 18` for running `server.mjs` (logged in `docs/assumptions.md` A-009).
- Custom minimal test harnesses lack standard JUnit/TAP reporters or parallel test execution out of the box.

## Alternatives Considered

- **Playwright / Puppeteer / Vitest**: Rejected to preserve zero external dependencies.
- **Mocking `SkillBridge.connect` over HTTP for offline E2E**: Replaced in commit `30fdd58` with a real `file://` browser target to prove offline behavior end-to-end.

## Evidence

- `tests/cdp.mjs`, `tests/run-tests.mjs`, `tests/run-bridge-tests.mjs`, `tests/run-e2e.mjs`
- `tests/fixtures/{clean-skill,evil-skill,sloppy-skill}/`
- `README.md`, `SPEC.md`
- Commits `20e7cb8`, `02d8e1b`, `867e8ab`, `1d6564c`, `30fdd58`, `cbc086a`, `985e0e8`, `b7ae396`
