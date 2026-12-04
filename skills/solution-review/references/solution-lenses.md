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
| **simplification** | **Primary emphasis.** Code: delete, consolidate, fewer moving parts, use the framework before adding code, delete-before-add. Document: fewer components, steps, or optional layers while meeting goals. Qualitative shrink: `large`, `moderate`, `small`. Do not invent line counts. |
| **security** | When the domain implies it (auth, trust boundaries, untrusted input, secrets, multi-tenant data). Missing controls or unnecessary exposure. Not generic security lectures. |
| **performance** | When the domain implies it (hot paths, bulk data, tight latency, resource limits). Absent consideration or obvious overkill. Not micro-benchmark fantasies. |

## Does not own

Proof of correctness, exhaustive logic or style review, full test strategy, merge or ship calls, or whether the problem should exist. See skill **Guardrails** and report **Out of scope spotted**.

## Within-solution scope

Flag when the proposal exceeds the stated or inferred problem (within-solution scope creep).

## Severity

Consequence if the proposal ships as-is and likelihood the gap hurts. Every finding uses **Major**, **Medium**, or **Minor**.

- **Major:** Wrong approach, serious operational or safety risk, or large missed simplification that preserves required behavior.
- **Medium:** Meaningful gap, missed edge case with real delivery risk, or simplification that removes substantial ongoing cost.
- **Minor:** Optional alternative, polish, or small tidy with low risk if ignored.

Prefer **Medium** when unsure between Medium and Minor.
