# ADR 0010: Single-Writer Lock, Stable Finding Ordinals, and Root-Bound Jobs

## Status

Accepted (retrospective, inferred 2026-12-19)

## Context

Local MLX inference saturates Apple Silicon GPU/memory bandwidth; concurrent review and chat calls compete for the GPU and push passes past their timeouts. Additionally, adversarial review (`cbc086a`) uncovered several state-identity bugs: findings lacked a unique natural key (multiple `QUA-003` or `SEC-009` hits share rule, file, line, and title), short verdict arrays caused positional mis-pairing, switching active skills mid-review painted skill A's verdict onto skill B, prefix-matching in `entriesForSkill` leaked nested-skill files into outer skills, and a single transient poll failure abandoned a running job.

## Decision

1. **Single-writer lock (`_busy`)**: `server/analyst.mjs` allows at most one active analysis job (`POST /api/analyze` -> `202 { job_id }`, polled via `GET /api/jobs/:id` and `GET /api/events`, retaining up to 25 jobs and 400 events in memory). Concurrent `/api/analyze` or `/api/chat` requests return `409`, and `src/ui.js` disables the Ask button while a review is active.
2. **Stable finding ordinals (`ord`)**: `src/ui.js::stampOrdinals()` assigns each finding a monotonically unique integer `ord` after scanning, sends `ord` in the analyst payload, and indexes adjudications by `ord` (`adjKey`).
3. **Strict verdict alignment (`mergeVerdicts`)**: match verdict rows by explicit 1-based `n` first; fall back to array index *only* when `rows.length === batch.length`; fall back to `ruleId` *only* when that `ruleId` is unique in both batch and response.
4. **Root-bound jobs & resilient polling**: bind every started job and chat placeholder in `src/ui.js` to its target `rootPath` so results always land on the originating skill even if the operator switches skills mid-review; tolerate up to **5 consecutive poll failures** before declaring a job lost; scope `entriesForSkill()` to exclude files belonging to deeper nested skill roots.

## Consequences

### Positive
- Prevents GPU contention timeouts, cross-skill verdict corruption, duplicate-finding verdict collisions, and transient laptop-sleep poll aborts.
- Keeps bridge state simple and self-contained in memory (zero database).

### Negative
- In-memory job and event stores (`_jobs`, `_events`) reset when `server.mjs` restarts (acceptable for an ephemeral local workstation tool; logged in A-007).
- Synchronous `/api/chat` calls do not themselves set `_busy = true` while in flight — so a review triggered *during* an active chat turn is not blocked by `_busy` (only chat during a review is blocked; logged in A-008).

## Alternatives Considered

- **Content-derived finding keys (`ruleId|file|line|title`)**: Replaced in `cbc086a` after duplicate `QUA-003` / `SEC-009` hits collided.
- **Persistent SQLite job store**: Inferred rejected as unnecessary complexity for an interactive local bridge (A-007).

## Evidence

- `server/analyst.mjs` (`_busy`, `MAX_JOBS`, `MAX_EVENTS`, `startAnalysis`, `mergeVerdicts`, `ask`)
- `src/ui.js` (`stampOrdinals`, `adjKey`, `entriesForSkill`, `runAnalysis`, `pollJob`, `applyAnalysis`, `askAnalyst`)
- `tests/run-bridge-tests.mjs`, `tests/run-e2e.mjs`
- Commits `867e8ab`, `cbc086a`, `1c0118f`
