# Solution lenses

Judge whether the proposed solution (code, document, or both) fits the problem. Not every lens applies every time.

Assess against **Stated goal** and **Acceptance criteria** in the **Review brief** when present. Otherwise use the inferred **Problem statement**.

## Owns

| Lens | Question |
| ---- | -------- |
| **adequacy** | Does this *class* of approach solve the problem under real constraints (data, concurrency, UX, operations, rollout)? |
| **alternatives** | Simpler or better-fitting option for this codebase or context? Tradeoffs, not dogma. |
| **edge-cases** | Failure modes, partial states, migration and backward compatibility, idempotency, observability gaps, unaddressed unknowns. |
| **depth** | Careful engineering vs accidental complexity: boundaries, invariants, incremental rollout when risk warrants, proportionate design. |
| **patterns** | Underused idioms, platform primitives, or repo capabilities; whether new abstraction is justified. |
| **simplification** | **Primary emphasis.** Code: delete, consolidate, fewer moving parts, use the framework before adding code, delete-before-add; elegant minimum of mechanism vs brute-force. Document: fewer components, steps, or optional layers while meeting goals. Qualitative shrink: `large`, `moderate`, `small`. Do not invent line counts. |
| **security** | When the domain implies it (auth, trust boundaries, untrusted input, secrets, multi-tenant data). Missing controls or unnecessary exposure. Not generic security lectures. |
| **performance** | When the domain implies it (hot paths, bulk data, tight latency, resource limits). Absent consideration or obvious overkill. Not micro-benchmark fantasies. |

## Assessment level

- Judge **classes** of approach, boundaries, flows, and repo fit—not individual lines.
- For **code**, **patterns**, **depth**, and **simplification** are primary; for **documents**, **adequacy** and **alternatives** lead.
- **edge-cases**, **security**, and **performance**: only **design-relevant** gaps (missing rollout story, wrong trust boundary)—not exhaustive enumeration.

## Does not own

Proof of correctness, exhaustive logic or style review, full test strategy, merge or ship calls, or whether the problem should exist. Severity-graded finding lists and file:line commentary belong to **code-review**, **structural-review**, or **code-review-hub**—do not blend those modes here. See skill **Guardrails** and report **Out of scope spotted**.

## Within-solution scope

Flag when the proposal exceeds the stated or inferred problem (within-solution scope creep).
