# Report format

One report in chat. **Structure for human understanding:** scannable headings, tight prose, and **mermaid** diagrams—not walls of text or log-style dumps.

## Human-readable layout

- **Mix visuals and text.** Use mermaid where it clarifies the whole solution: components, boundaries, data or control flow, rollout phases, or before/after shape. One focused diagram often replaces a long explanatory paragraph.
- **Keep copy short.** Cap sections at what a reader can scan in under a minute. Prefer bullets over dense paragraphs when listing tradeoffs, risks, or simplifications.
- **Diagram + caption.** Each diagram gets a brief lead-in or follow-up (a few sentences) for verdict-level judgment; the chart carries topology, text carries adequacy and nuance.
- **When to diagram:** code or mixed artifacts—usually at **Approach** and/or **Solution assessment**. Document-only—use mermaid for proposed architecture or option comparison when the doc implies structure; skip charts for a one-paragraph paste.
- **Mermaid hygiene:** small graphs (about ≤12 nodes); `camelCase` or underscored node IDs; quoted labels if they contain special characters; no styling/colors (theme handles it).

## Required sections

### Problem

Per [problem-inference.md](problem-inference.md): **Problem statement** (prose, not only bullets), **Confidence**, **Evidence**, **Assumptions** (omit or `none` when confidence is **high**).

### Approach

Neutral summary of what the proposal does and how it tries to solve the problem. No verdict. When structure matters, include a **mermaid** diagram here (flow or component view) plus a short caption—not a long prose walkthrough.

### Verdict

One short paragraph. End with **adequate**, **adequate with reservations**, or **inadequate**. Judge relative to the problem as stated or inferred, not as "approve PR" or "reject feature."

### Solution assessment

**Synthesis:** how the proposal fits the problem, the pattern/depth/simplification read, and doc/code drift when mixed. Lead with or include a **mermaid** view when it sharpens the design read; follow with **at most 1–2 short paragraphs** or tight bullets. Name lenses in prose only when it helps; no lens checklist, no wall of text.

### Alternatives and design risks

At most **5** bullets. Each bullet is one sentence at **whole-solution** scope (subsystem, flow, API surface, doc §)—**no line numbers**; file paths only when naming a **module or package**, not a hotspot.

Content: credible **alternatives** (tradeoffs) and **material** design risks or gaps (from edge-cases, security, or performance lenses). Omit anything that would be a style nit or logic-bug fix in code-review.

**No** Major/Medium/Minor prefix or sort-by-severity.

### Simplification opportunities

Ordered by impact (largest first). Per item:

- What to remove, merge, or defer.
- What behavior or contract must stay.
- Code: qualitative shrink (`large` / `moderate` / `small`). Documents: what layer or component count drops.

Mandatory even when assessment is thin. Use `none identified` only when no shrink path exists.

### Open questions

Clarifications that would change the verdict. Do not ask whether the feature should exist.

## Optional sections

### Out of scope spotted

At most a few one-liners (logic bug, style nit, audit item) not expanded. Omit when nothing applies.

## Tone

Direct and specific; anchor at module, flow, or document section—never a line-by-line walk. Alternatives: tradeoffs, not mandates. Do not restate the entire diff or document. Favor **show structure (mermaid), then judge briefly** over narrative-only reports.
