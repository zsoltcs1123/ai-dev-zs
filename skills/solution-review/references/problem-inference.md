# Problem inference

State the problem before you judge the solution. Run after the **Review brief** is complete.

## Outputs (for the report)

Emit **Problem** section fields for the final report (full layout at spine **Report** step). Derive fields as follows:

- **Problem statement:** one to three sentences, falsifiable. What pain or constraint must go away?
- **Confidence:** rubric below.
- **Evidence:** bullets citing sources (brief fields, doc section, PR line, path in diff).
- **Assumptions:** when confidence is not **high**; what you had to guess.

## Evidence priority

Use in order. Stop at **high** confidence unless the proposal contradicts a higher source.

1. User message and **Review brief** (**Stated goal**, **Acceptance criteria**, **Notes**).
2. PR and issue text when branch or PR is in scope (`gh` per input resolution).
3. Ticket, PRD, or requirements in **Notes** or linked from the document.
4. The solution document’s problem, background, goals, or motivation sections.
5. Commit messages on the branch (code).
6. Test names and high-signal comments in the change (code).
7. Structure of the proposal or diff (last resort).

Per skill **Guardrails** (**No invented requirements**). When context is thin, reconstruct cautiously and set confidence to **low** or **medium**.

## Confidence rubric

| Level | When |
| ----- | ---- |
| **high** | Problem explicit in brief, ticket, or document and matches what the proposal addresses. |
| **medium** | Partial spec or strong inference from PR, document, and code; small gaps remain. |
| **low** | Rebuilt mainly from implementation outline, diff shape, or commits; material **Assumptions**. |

## Contradictions

When sources disagree, say so in **Evidence**. Assess against user-stated goal and acceptance criteria, then document, then PR. Note conflict in **Open questions** if it could change the verdict.

## Mixed artifacts

When **Artifact kind** is **mixed**, the document may state the problem while code narrows it. Merge into one statement. Flag if code solves a smaller problem than the doc claims.
