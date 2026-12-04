# Report format

One report in chat. Write for a human reader, not a log parser.

## Required sections

### Problem

Per [problem-inference.md](problem-inference.md): **Problem statement** (prose, not only bullets), **Confidence**, **Evidence**, **Assumptions** (omit or `none` when confidence is **high**).

### Approach

Neutral summary of what the proposal does and how it tries to solve the problem. No verdict.

### Verdict

One short paragraph. End with **adequate**, **adequate with reservations**, or **inadequate**. Judge relative to the problem as stated or inferred, not as "approve PR" or "reject feature."

### Findings

One line per item:

```text
severity | lens | location | clause
```

- **severity:** `Major`, `Medium`, or `Minor` (per [solution-lenses.md](solution-lenses.md)).
- **lens:** per solution lenses (Owns table).
- **location:** file path and optional line, document section heading, `PR overview`, `proposal §<heading>`, or similar.
- **clause:** one sentence; issue plus direction of fix when obvious.

Sort: Major, then Medium, then Minor; within a band, **simplification** first when severities tie.

Optional after the list: **Totals:** `Major N · Medium N · Minor N`

### Simplification opportunities

Ordered by impact (largest first). Per item:

- What to remove, merge, or defer.
- What behavior or contract must stay.
- Code: qualitative shrink (`large` / `moderate` / `small`). Documents: what layer or component count drops.

Mandatory even when findings are empty. Use `none identified` only when no shrink path exists.

### Open questions

Clarifications that would change the verdict. Do not ask whether the feature should exist.

## Optional sections

### Out of scope spotted

At most a few one-liners (logic bug, style nit, audit item) not expanded. Omit when nothing applies.

## Tone

Direct and specific; cite locations. Alternatives: tradeoffs, not mandates. Do not restate the entire diff or document.
