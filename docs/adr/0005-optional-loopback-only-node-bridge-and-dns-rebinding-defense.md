# ADR 0005: Optional Zero-Dependency Loopback Bridge with DNS-Rebinding Defense

## Status

Accepted (retrospective, inferred 2026-12-19)

## Context

Browsers cannot safely talk directly to a local OMLX server from `file://` or without CORS, nor should untrusted skill payloads or local LLM access be exposed to the LAN or to malicious websites via DNS rebinding. An adversarial review (`cbc086a`) highlighted that checking only the client socket's `remoteAddress` fails against DNS rebinding because the victim's browser connects from `127.0.0.1` while naming `evil.tld` in `Host`/`Origin`.

## Decision

1. Provide an optional zero-dependency Node HTTP bridge (`server.mjs`, `node:http`, default `127.0.0.1:8787`) serving `index.html`, `/favicon.svg`, and JSON endpoints (`/api/health`, `/api/backend`, `/api/events`, `/api/jobs`, `/api/jobs/:id`, `/api/analyze`, `/api/chat`).
2. Enforce **three independent loopback checks** on every route (not just `/api/*`):
   - Bind host must pass `isLoopbackHost(host)`.
   - Client socket `req.socket.remoteAddress` must pass `isLoopbackHost()`.
   - Request `Host` header (and any non-`"null"` `Origin` or `Referer`) must name a loopback host (`isTrustedNameHeaders()`), returning `403` otherwise.
3. Require `Content-Type: application/json` on `POST /api/analyze` and `POST /api/chat` (`415` otherwise) and enforce a **6 MB body cap** (`MAX_BODY_BYTES = 6_000_000`) both on declared `Content-Length` and on streaming chunks — pausing the stream and rejecting with `413` rather than destroying the socket before the response flushes (`985e0e8`).
4. Attach strict security headers on all responses: `Cache-Control: no-store`, `X-Content-Type-Options: nosniff`, `X-Frame-Options: DENY`, `Referrer-Policy: no-referrer`.

## Consequences

### Positive
- Strong defense against LAN exposure, CSRF, and DNS-rebinding attacks with zero external middleware.
- Streaming 413 handling works reliably for both `Content-Length` and `Transfer-Encoding: chunked` oversize payloads.
- Zero-dependency `node:http` server starts instantaneously on Node ≥ 18.

### Negative
- Intentionally cannot be accessed from another device on the LAN without modifying source code (no remote-bind flag).
- `isLoopbackHost()` in `server.mjs` uses `/^127\.\d+\.\d+\.\d+$/` without checking octet `<= 255` (unlike `server/omlx.mjs::isLoopbackHostname()`), though `net`/URL parsing already constrains real sockets and host headers (minor inconsistency logged in A-003).

## Alternatives Considered

- **Express / Fastify + CORS middleware**: Rejected to keep zero npm dependencies and minimize attack surface.
- **Socket-only loopback check**: Replaced in commit `cbc086a` after adversarial review showed DNS rebinding bypasses socket-only checks.

## Evidence

- `server.mjs` (`isLoopbackHost`, `isTrustedNameHeaders`, `readBody`, `createHandler`, `serve`, `sendJson`, `sendFile`)
- `tests/run-bridge-tests.mjs` (DNS-rebinding, 415, Content-Length 413, chunked 8 MB 413 tests)
- Commits `867e8ab`, `cbc086a`, `1c0118f`, `985e0e8`
