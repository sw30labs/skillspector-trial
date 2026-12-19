# ADR 0007: Structurally Separate Three-Pass Analyst Pipeline and Follow-Up Chat

## Status

Accepted (retrospective, inferred 2026-12-19)

## Context

Static regex rules catch known attack patterns but cannot read `SKILL.md` semantically to detect hidden intent, contextualize false positives, or synthesize an install recommendation. Combining triage, finding-by-finding adjudication, and final verdict into one giant prompt degrades JSON reliability on local reasoning models and hides progress during multi-minute local inference.

## Decision

1. Structure the AI Analyst (`server/analyst.mjs`) as **three structurally separate LLM passes**, each with its own focused prompt and JSON schema:
   - **PASS 1 — `triage`**: Reads `SKILL.md` (capped at 12,000 chars), declared description, file list, and detected capabilities to produce `intent`, `behaviours`, `undeclared`, `semantic_risks`, `injection_attempt`, and `notes`.
   - **PASS 2 — `adjudicate`**: Sorts findings worst-first (`selectFindings`), caps at `MAX_ADJUDICATED = 24` (explicitly reporting any `dropped_findings`), and processes batches of `ADJUDICATION_BATCH = 5` to emit per-finding `confirmed` / `false_positive` / `needs_review` rulings with confidence and one-line notes.
   - **PASS 3 — `verdict`**: Weighs the engine grade, triage output, and adjudicated findings to issue `recommendation` (`allow` / `caution` / `block`), `adjusted_grade` (`A`–`F`), `confidence`, `headline`, `rationale`, and remediation `actions`.
2. Update `job.result` incrementally after PASS 1 and after each PASS 2 batch so the UI surfaces triage and adjudication progress live while the review runs.
3. Provide a synchronous follow-up `/api/chat` endpoint (`analyst.ask`) that injects report summary, triage/verdict context, top 30 findings, `SKILL.md` (capped at 8,000 chars), and the last 6 chat turns for concise (<=120 words) plain-prose answers.

## Consequences

### Positive
- Smaller, single-purpose JSON schemas improve reliability on local models and keep per-call token budgets bounded.
- Incremental job results and event emissions make multi-minute local reviews transparent to the operator.
- Explicitly reporting `dropped_findings` ensures findings beyond the 24-item cap are never silently ignored.

### Negative
- A busy skill with 24 findings requires 7 sequential LLM calls (1 triage + 5 adjudication batches + 1 verdict), taking several minutes on a local reasoning model.
- Capping adjudication at 24 findings means lower-severity findings on very noisy bundles are left unadjudicated by the LLM.

## Alternatives Considered

- **Single mega-prompt returning triage + all adjudications + verdict**: Rejected because reasoning models exhaust context/output budgets and fail JSON formatting at higher rates, and operators would see zero progress for minutes.

## Evidence

- `server/analyst.mjs` (`triagePrompt`, `adjudicatePrompt`, `verdictPrompt`, `chatPrompt`, `selectFindings`, `runAnalysis`, `ask`)
- `README.md`, `SPEC.md`
- Commits `867e8ab`, `9834143`, `e817469`
