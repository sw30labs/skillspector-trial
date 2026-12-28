# ADR 0008: Reasoning-Model Token Budgets, Envelope Strictness, and 1.6× JSON Repair

## Status

Accepted (retrospective, inferred 2026-12-19)

## Context

Live testing against `DeepSeek-V4-Flash-0731-MLX` (`9834143`) revealed that reasoning models spend ~800 tokens on `reasoning_content` before emitting JSON, causing a flat 1100-token ceiling to truncate JSON mid-object. Furthermore, retrying a `length`-truncated response with the same ceiling failed repeatedly, `OMLX_MAX_TOKENS` was previously ignored by per-pass callers, lenient JSON extraction on the HTTP envelope could latch onto a fenced block inside the model's reply, and repair round-trips previously under-reported token usage.

## Decision

1. Size **per-pass token budgets** for reasoning models in `server/analyst.mjs` (`BUDGET = { triage: 1800, adjudicate: 2400, verdict: 1400, chat: 1600 }`) while letting an explicitly set `OMLX_MAX_TOKENS` env var pin the ceiling across all calls (`maxTokensPinned` in `server/omlx.mjs`).
2. Keep HTTP response envelope parsing **strict** (`parseEnvelope` uses raw `JSON.parse`), while parsing model reply content leniently via balanced-brace scanning (`extractJson`, handling markdown fences and surrounding prose).
3. In `OMLXClient.chatJson()`, perform **one automatic repair round-trip** if the first reply is not parseable JSON: when `finishReason === "length"`, raise the repair budget by **1.6×** (`Math.ceil(budget * 1.6)`) and instruct the model to think briefly; sum both calls' token usage and elapsed time via `mergeUsage()`; surface repairs in the event stream via `repairNote()`.
4. Throw `TruncatedError` (distinct from generic parse errors) when `finishReason === "length"` leaves empty content or truncates across both attempts, and return `truncated: finishReason === "length"` on `OMLXClient.chat()` so prose callers can flag cut-off answers.

## Consequences

### Positive
- Eliminates routine JSON truncation on reasoning models while honestly accounting for repair token cost and latency.
- Strict envelope parsing prevents malformed upstream responses from being misread as valid chat completions.
- Operators can tune ceilings via `OMLX_MAX_TOKENS` without editing code.

### Negative
- **Code defect / incomplete wiring**: `OMLXClient.chat()` returns `truncated: finishReason === "length"` and `src/ui.js:1482` checks `r.truncated` to append `"[the model ran out of tokens; this answer is cut off]"`, **but `server/analyst.mjs::ask()` omits `truncated: res.truncated` from its returned JSON object**, so truncated chat answers are never flagged in the UI (logged in `docs/assumptions.md` A-004).
- Raising the repair budget 1.6× can still hit `maxTokensPinned` if `OMLX_MAX_TOKENS` is set too low (because `budgetFor()` prefers `config.maxTokens` when `maxTokensPinned` is true; logged in A-005).

## Alternatives Considered

- **Single flat `DEFAULT_MAX_TOKENS = 1200` without repair**: Rejected after live testing showed ~287s wasted on truncated adjudication batches.
- **Unlimited retries**: Rejected to bound worst-case wall-clock time on slow local models.

## Evidence

- `server/omlx.mjs` (`TruncatedError`, `budgetFor`, `resolveConfig`, `parseEnvelope`, `extractJson`, `mergeUsage`, `chat`, `chatJson`)
- `server/analyst.mjs` (`BUDGET`, `repairNote`, `ask`)
- `src/ui.js` (line 1482, `r.truncated`)
- Commits `9834143`, `cbc086a`, `1c0118f`
