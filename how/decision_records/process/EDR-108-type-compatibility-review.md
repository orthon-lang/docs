# EDR-108: Type Compatibility in Concept Review

**Status:** Accepted

**Date:** 2026-12-22

**Category:** Process

**Scope:** Project

### Context

A proposal may preserve the result type while invalidating the access required to use it. A borrowed result that outlives its source illustrates this gap.

### Decision

Apply two checks in the [Concept Pipeline](../../CONCEPT_PIPELINE.md) against the accepted rules of the [Type System](../../../what/TYPE_SYSTEM.md#accepted-rules) under [EDR-107](EDR-107-type-system-reference.md). Reuse the existing ten questions, validation gates and records.

1. **Stage 2 — screen the idea.** Extend [Decision Pipeline Q4](../../process/DECISION_PIPELINE.md#q4-and-type-system-invariants). Does the idea inherently require violating or changing an accepted type system invariant? Cite the rule and reject the variant or pause it for a separate amendment EDR. Resume only after approval of the amendment and repeat Q4. If the answer depends on design details, record the uncertainty and continue to design.
2. **Stage 7 — verify the design.** After design Steps 1–6 and validation gates, before Step 7 (Convergence Check) and human sign-off, complete the [interaction analysis](../../gates/_language-design.md#type-system-compatibility) under [EDR-004](EDR-004-language-design-checklist.md). Resolve any open Q4 concern. Cite the applicable rules and check input and result types and bounds, compatibility and inference, access and lifetime, preservation of static guarantees, and a valid use paired with a required static rejection. A justified `N/A` covers a design with no typing impact.

A failed check or unresolved concern at Stage 7 blocks convergence. Return to Step 3 (Minimal Solution) and repeat validation. Apply EDR-107 before changing a governing rule. Route conflicts between accepted concepts through Stage 10. Stage 11 retains the broader cross-concept review.

### Without It

An escaping slice can pass a review focused only on the element type.

### Consequences

Q4 filters inherent conflicts before detailed design. Stage 7 has concrete examples and a defined contract to test before sign-off. Reviewers can reuse design examples in the checklist.

**New contradiction** — A narrow example can pass while an alias or a different branch invalidates its assumptions.

### Evolution

Reuse existing scenario evidence. Revisit the check if it duplicates the Phase 6 interaction review.

### Compliance

| Proposal | Stage 2 | Stage 7 |
|---|---|---|
| Allow arbitrary unchecked method calls | Stop at Q4 under the static checking rule | Unreachable until redesigned or the rule is amended |
| Borrow a slice | Continue with the lifetime question open | Accept use within the source lifetime. Require rejection of a borrow escaping that lifetime. A design allowing the escape fails. |
| Change spelling only | No inherent conflict | Record `N/A` with the unchanged expansion and typing as justification |

### Alternatives Considered

| Alternative | Reason to prefer the proposal |
|---|---|
| Check only at Stage 7 | An inherent conflict would consume a full design cycle. |
| Check only at Q4 | A borrow can depend on lifetime details absent from the idea. |
| Wait until Phase 6 | A conflict may surface after sign-off. |
| Add a separate validation gate | Existing interaction analysis already owns this evidence. |

### Gate Validation

| Gate | Method | Verdict | Evidence |
|---|---|---|---|
| User value | Working Backwards | Pass | An escaping slice can pass a review focused only on the element type. |
| Logical consistency | Socratic Method | Pass | Q4 may leave a concern open. Stage 7 blocks convergence until it is resolved. |
| Conceptual simplicity | Scientific Method | Pass | The slice and spelling cases reuse existing examples or a justified N/A. |
| Long-term maintainability | Einstein's Method | Pass | The checklist covers relevant aliases and branches. Stage 11 retains pairwise review. |

Architecture, implementation independence and LLM generability are outside
this process proposal. Language amendments require their own review.
