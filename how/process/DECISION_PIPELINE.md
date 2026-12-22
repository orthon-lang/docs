# Decision Pipeline

> This document defines the 10-question pipeline that every proposed
> language feature must pass before detailed design begins.
>
> **Status:** Finalized during Phase 1.1 (Foundation Completion).
> Per-concept pipeline application results are recorded in
> [`DECISION_LOG.md`](../gates/DECISION_LOG.md) — one entry per
> concept with full Q&A, classification, and primitive decomposition.
> See [`EDR-079`](../decision_records/architecture/EDR-079-aggregating-p4.md)
> for the Phase 4 aggregating acceptance record.
> **See also:** [`ROADMAP.md`](../../when/ROADMAP.md) § Phase 4,
> [`DECISION_PROCESS.md`](DECISION_PROCESS.md),
> [`Concept Design Review`](../../how/concept-design-review.md),
> [`DECISION_LOG.md`](../gates/DECISION_LOG.md)

---

## The Pipeline

For each proposed feature, run through these 10 questions in order:

```
 1. What problem are we solving?
 2. Is this a language problem or a library problem?
 3. Can it be solved with existing primitives?
 4. Does it conflict with a Design Principle, an accepted type system invariant or an applicable exclusion?
 5. Does it add new semantics (vs. syntactic sugar)?
 6. Can it be expressed through composition?
 7. Can it be syntactic sugar over existing primitives?
 8. Is this an optimisation, not semantics?
 9. Does it affect backward compatibility?
10. Is it worth adding for the target version given prior decisions and deferrals?
```

For proposals that continue to detailed design, use
[Nyquist Validation](../gates/methods/NYQUIST_VALIDATION_METHOD.md)
while preparing gate evidence to check whether significant semantic
invariant violations would be detectable. This supplemental method
does not change the ten-question pre-filter.

## Q4 and type system invariants

Under [EDR-108](../decision_records/process/EDR-108-type-compatibility-review.md),
check the idea against [accepted typing rules](../../what/TYPE_SYSTEM.md#accepted-rules).
Proposed release scope and unresolved claims cannot justify rejection.

- **Inherent conflict** — cite the rule in the Q4 answer. Reject the variant
  or pause for a separate amendment EDR under [EDR-107](../decision_records/process/EDR-107-type-system-reference.md).
  Repeat Q4 after the amendment is accepted.
- **Depends on design** — record the open question in the Q4 answer and
  continue to Q5. Resolve it in the [Stage 7 checklist](../gates/_language-design.md#type-system-compatibility).
  A shortcut such as syntactic sugar requires an expansion that preserves typing.
- **No conflict** — continue to Q5. Designs still undergo Stage 7.

## Prior exclusions at Q4 and Q10

Under [EDR-109](../decision_records/process/EDR-109-excluded-directions-review.md),
presume that applicable decisions stand.

**Q4.** Look up the required behavior in [Excluded Directions](../../why/EXCLUDED_DIRECTIONS.md).
Cite the governing source, affected provision and version scope in the Q4
answer. Check later amendments. A compatible alternative can proceed.
Reject an excluded variant unless the proposer shows how
[material changes](../decision_records/process/EDR-109-excluded-directions-review.md#grounds-for-reconsideration)
affect the original rationale. In that case pause for separate review.
Resume at Q4 only after an approved amendment and index update. If the
answer depends on design details, carry the question to the
[Gate guard](../gates/_language-design.md#prior-exclusions). Resolve it
before taking any shortcut that bypasses Stage 7.

**Q10.** Confirm the current status for the target version. An expired
limit calls for reassessing the rationale. For deferred work, check the
conditions for resumption. Evaluate open research on its merits. None of
these statuses alone justifies permanent rejection. An active exclusion
cannot be waived by a favorable cost assessment.

## Decision Flow

```mermaid
flowchart TD
    P[Proposed feature] --> Q13["Q1–Q3: Problem, layer, existing primitives"]
    Q13 -->|Library problem or existing primitives| RL[Reject as language feature]
    Q13 -->|Continue| Q4{"Q4: Principle, typing or applicable exclusion conflict?"}
    Q4 -->|Yes| RP[Reject or pause for a separate amendment EDR]
    Q4 -->|No or depends on design| Q57["Q5–Q7: Semantics, composition, and sugar"]
    Q57 -->|Expressible as sugar or composition| S[Mark as syntactic sugar]
    Q57 -->|Continue| Q8{"Q8: Optimisation rather than semantics?"}
    S --> Q8
    Q8 -->|Yes| O[Move to OPTIMIZATION_MODEL]
    Q8 -->|No| Q9["Q9: Assess compatibility impact"]
    Q9 --> Q10{"Q10: Worth adding given scope and deferrals?"}
    Q10 --> A[Accept]
    Q10 --> D[Defer]
    Q10 --> R[Reject]
```
