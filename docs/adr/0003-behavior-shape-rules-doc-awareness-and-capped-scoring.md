# ADR 0003: Attack-Shape Rules, Documentation Awareness, and Per-Rule Capped Scoring

## Status

Accepted (retrospective, inferred 2026-12-19)

## Context

Agent skills legitimately use shell commands, HTTP clients, SMTP, or environment variables, and their `SKILL.md` docs often quote dangerous commands as anti-patterns ("never run `rm -rf /`") or include example keys (`AKIAIOSFODNN7EXAMPLE`). A naive keyword scanner would grade benign skills F and bury real attacks in false positives, while unbounded per-finding deductions would let a single repetitive quality issue crush a skill's score to 0.

## Decision

1. Define **21 static rules** (`RULES` in `src/engine.js`): 10 security rules (`SEC-001`–`SEC-010`: prompt injection, invisible Unicode/ASCII smuggling, exfiltration shape, dangerous shell, dynamic code/obfuscation, hardcoded secrets, sensitive paths, persistence/env tampering, safety bypass, remote fetch-and-run) and 11 quality rules (`QUA-001`–`QUA-011`).
2. Key security rules on **attack shape** rather than mere capability (e.g., `SEC-003` correlates secret sources with outbound POST/webhook shapes, while `CAP_DETECTORS` separately reports legitimate capabilities as informational evidence).
3. Implement **documentation awareness**: `maybeDowngradeDoc()` downgrades findings in Markdown files when warning cues (`WARNING_CUES`, `NEGATED`) appear nearby; `SEC-006` downgrades/ignores placeholder secrets (`PLACEHOLDER`, `KEY_PLACEHOLDER`); `escapeInvisibles()` renders invisible Unicode codepoints as visible `\u{...}` escapes in excerpts.
4. Score starting at 100 with severity weights (`critical: -30`, `high: -15`, `medium: -7`, `low: -3`, `info: 0`), **capping deductions at 3 hits per `ruleId`** (`scoreFindings()`), and map to grades `A (>=90)`, `B (>=75)`, `C (>=60)`, `D (>=40)`, `F (<40)`.
5. Guard global regex loops (e.g., `rmArgListRe()` `/g` flag fixed in `02d8e1b`) with subprocess-isolated timeout tests so catastrophic loops cannot freeze the browser tab.

## Consequences

### Positive
- Legitimate skills with declared network/SMTP capabilities grade A while exfil/injection skills grade F.
- Per-rule 3-hit cap prevents noisy style issues from swamping security signals.
- Escaping invisible Unicode makes ASCII-smuggling attacks immediately visible to human reviewers.

### Negative
- Regex-based static rules cannot infer subtle semantic intent or obfuscated multi-file attack chains — motivating the optional local AI Analyst (ADR 0007).
- Heuristic documentation-cue downgrading can theoretically be gamed by an attacker wrapping malicious instructions in warning-like phrasing (mitigated when the AI Analyst reviews `SKILL.md`, logged in A-002).

## Alternatives Considered

- **Capability-based penalty scoring**: Rejected because legitimate skills need network/shell capabilities; capabilities are surfaced neutrally in the Capabilities view instead.
- **Uncapped deductions**: Rejected so repeated occurrences of one low/medium rule cannot zero out a score independently.

## Evidence

- `src/engine.js` (`RULES`, `WARNING_CUES`, `maybeDowngradeDoc`, `escapeInvisibles`, `ruleSec001`–`ruleSec010`, `ruleQua006`, `ruleQua009`, `CAP_DETECTORS`, `SEV_WEIGHT`, `scoreFindings`, `gradeFor`)
- `SPEC.md`, `README.md`
- `tests/run-tests.mjs`, `tests/fixtures/{clean,evil,sloppy}-skill/`
- Commits `20e7cb8`, `02d8e1b`, `a90f6fc`, `10cc0e1`
