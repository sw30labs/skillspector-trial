# ADR 0006: Parsed IP-Literal Loopback LLM Guard and Non-Streaming OMLX Contract

## Status

Accepted (retrospective, inferred 2026-12-19)

## Context

Because analyst prompts contain untrusted third-party skill text verbatim, accidentally or maliciously pointing the bridge at a remote LLM URL would exfiltrate inspected bundles off the machine. Furthermore, earlier prefix-matching (`/^127\./`) could be bypassed by wildcard-DNS hostnames like `127.0.0.1.evil.tld`, and OMLX hangs with `stream: true` on large local models while a dying HTTP socket after response headers could hang a request promise forever and wedge the single-writer lock.

## Decision

1. Implement `server/omlx.mjs` (`OMLXClient`) with zero dependencies (`node:http` / `node:https`) using the same provider contract as `book-buddy-2026` and `contingency-atlas`:
   - `OMLX_BASE_URL` default `http://127.0.0.1:8000/v1`
   - `OMLX_MODEL` default `DeepSeek-V4-Flash-0731-MLX`
   - `OMLX_API_KEY` default `"test"` (required header, value ignored by OMLX)
   - `stream: false` always
   - `OMLX_TIMEOUT` default `300` seconds
2. Enforce a **parsed IP-literal loopback guard** (`isLoopbackHostname`, `requireLocalEndpoint`) that accepts only `localhost`, valid 4-octet `127.x.y.z` (each octet `<= 255`), `::1` / `0:0:0:0:0:0:0:1`, and IPv4-mapped `::ffff:127.x.y.z`, refusing all non-loopback endpoints unless `SKILLSPECTOR_ALLOW_REMOTE_LLM=1` is explicitly set.
3. Enforce a **hard wall-clock deadline** (`setTimeout` with `.unref()`) across the entire HTTP exchange in addition to `req.setTimeout`, and fail cleanly on `res.complete === false`, `res.on("aborted")`, and `res.on("error")` so no broken peer can hang the promise or lock.

## Consequences

### Positive
- Prevents accidental or wildcard-DNS-based exfiltration of untrusted skill contents to remote endpoints.
- Eliminates permanent single-writer lock wedges from stalled or half-closed LLM sockets.
- Consistent env-var and endpoint contract across the author's local OMLX apps.

### Negative
- Non-streaming requests provide no token-by-token streaming in the UI (mitigated by per-pass progress events in ADR 0007).
- Operators who intentionally run OMLX on a separate LAN machine (e.g., a Mac Studio or DGX Spark) must explicitly export `SKILLSPECTOR_ALLOW_REMOTE_LLM=1`.

## Alternatives Considered

- **OpenAI npm SDK**: Rejected to preserve zero dependencies and retain exact control over loopback validation, non-streaming, and hard exchange deadlines.
- **Prefix-matching `127.`**: Rejected in `cbc086a` due to `127.0.0.1.evil.tld` bypass.

## Evidence

- `server/omlx.mjs` (`isLoopbackHostname`, `isLoopback`, `requireLocalEndpoint`, `resolveConfig`, `request`, `OMLXClient`)
- `README.md`, `SPEC.md`
- `tests/run-bridge-tests.mjs`
- Commits `867e8ab`, `cbc086a`, `1c0118f`
