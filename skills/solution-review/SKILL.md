---
name: solution-review
description: Whole-solution design review of a proposed change (code or design document). Infer the problem with confidence, then judge approach adequacy, patterns, simplification, and alternatives from a high level—not line-by-line or severity-graded findings. Delivers a human-scannable report mixing mermaid diagrams and focused text. Targets include PR, branch, worktree, repo paths, RFCs, ADRs, design docs, or pasted proposal text. Use for "solution review", "is this the right approach", "review this RFC", "could this be simpler", or /solution-review. Not for "should we build this?", defect checklists, or /code-review-style issue lists.
disable-model-invocation: true
compatibility: Document-only input needs no git or gh.
metadata:
  author: zs
  version: "1.2"
---

# Solution review

## Outcome

One structured, human-readable report at step 5 (mermaid + tight text per [references/report-format.md](references/report-format.md)). Open a reference only at the step that names it. Report-only. Stop unless the user asks for more.

## Spine

1. **Input.** Read [references/input-resolution.md](references/input-resolution.md) and produce one **Review brief**. Stop and ask if ambiguous.
2. **Problem.** Read [references/problem-inference.md](references/problem-inference.md) and produce **Problem statement**, **Confidence**, **Evidence**, and **Assumptions** when confidence is not high.
3. **Solution read.** From artifact(s):
   - **Code:** scoped diff plus bounded context: direct callers or importers of changed APIs, siblings in the same directory when local pattern matters, one repo exemplar of the same kind of change. Stop unless the proposal depends on wider code.
   - **Document:** full doc(s); spot-check repo facts cited in the doc when a repo is in scope.
   - **Mixed:** doc as intent, code as instantiation; flag doc/code drift.
4. **Assessment.** Apply [references/solution-lenses.md](references/solution-lenses.md) at **design level** per **Assessment level** there. Fit to brief goal and acceptance criteria when present, else inferred problem.
5. **Report.** Read [references/report-format.md](references/report-format.md) and deliver one report. Stop unless the user asks for more.

## Guardrails

- **Assume the problem is worth solving.** Do not recommend dropping the feature, deferring the project, or arguing the problem is unnecessary. You may note within-solution scope creep vs the stated or inferred problem.
- **Holistic synthesis.** Do not walk the diff file-by-file or emit a defect inventory; one coherent read of the proposal.
- **Escalation.** If the user wants graded issues or line-level review, point them to **code-review**, **structural-review**, or **code-review-hub**; do not blend those modes in this report.
- **Report-only.** No code or document edits in-skill.
- **No invented requirements** when context is thin; lower confidence and widen **Assumptions**.
- **Scope:** do not expand into unrelated legacy or directories unless the proposal explicitly depends on them.
- **Out of scope spotted** (logic bugs, style-only nits, exhaustive security audit): optional one-liners in that report section only; do not expand into those reviews.

## Tools

- Read for document paths and code files.
- Git for diffs, default branch, checkout when the user names a PR or branch.
- GitHub CLI for PR and linked-issue text when code or PR is in scope and `gh` works for the repo.
