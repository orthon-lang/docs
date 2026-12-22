# EDR-109: Prior Exclusions in Concept Screening

**Status:** Accepted

**Date:** 2026-12-22

**Category:** Process

**Scope:** Project

### Context

A withdrawn form, a version limit and a permanent exclusion have different effects on future proposals.

### Decision

Adopt [Excluded Directions](../../../why/EXCLUDED_DIRECTIONS.md) as a derived index. **Presume that an applicable prior decision stands.** The cited principle, specification or EDR determines its scope. Check the target version and any amendments or partial supersessions before relying on a rejection.

Use the existing [Concept Pipeline](../../CONCEPT_PIPELINE.md) and records.

- **Stage 2** — at [Q4](../../process/DECISION_PIPELINE.md#prior-exclusions-at-q4-and-q10), compare required behavior with the governing source. Reject a conflicting variant unless there are grounds to reopen the decision. Preserve the use case for compatible alternatives. At Q10 distinguish active exclusions from version limits, deferrals and open research before deciding whether to proceed.
- **Stage 7** — use the [Gate guard](../../gates/_language-design.md#prior-exclusions) to check the actual design, including implicit behavior and expanded sugar. An unresolved conflict blocks convergence. Return to Minimal Solution or pause for reconsideration.

#### Grounds for reconsideration

The proposer must cite the original reason and show how at least one material change affects it. Qualifying evidence includes a counterexample to a premise, a significant unmet use case, a technique addressing the original objection, an accepted semantic change, a material change in cost, an approved strategic change or a newly identified conflict with another guarantee.

Popularity, migration convenience alone, renaming, different spelling, elapsed time, a new release for a version-independent exclusion or a change of preference alone cannot reopen an applicable decision.

#### Decision authority

Evidence opens review only. Keep the dependent proposal paused. Reassess the original trade-off, compatible alternatives and affected guarantees under the [Decision Process](../../process/DECISION_PROCESS.md). Apply the relevant gates and obtain human sign-off for Tier 1–2 decisions. A principle change requires Tier 1 approval first.

If approved, record a separate amending or superseding EDR identifying the affected provisions. Preserve the original record, update the sources and index with links to both decisions, then resume Stage 2 at Q4. If declined, the exclusion stands. A compatible solution may proceed directly. An expired version limit, deferral or open question alone requires no reversal.

### Without It

A reviewer might reject dynamic dispatch on the strength of a ban on unchecked calls.

### Consequences

Prior decisions become easier to locate. Reviewers must still inspect the source.

**New contradiction** — A short exclusion can outlive its scope and discourage legitimate reconsideration.

### Evolution

Retire the separate index if the EDR journal supports equivalent lookup by scope and supersession.

### Compliance

Check that unchecked calls are excluded under EDR-077 and that a checked trait call remains eligible under EDR-105. A deferred intersection type alone cannot justify permanent rejection.

### Alternatives Considered

| Alternative | Reason to prefer the proposal |
|---|---|
| Search all records each time | Easy to miss withdrawals. |
| Make the index binding | A summary could override a narrower source decision. |

### Gate Validation

| Gate | Method | Verdict | Evidence |
|---|---|---|---|
| User value | Working Backwards | Pass | A reviewer might reject dynamic dispatch on the strength of a ban on unchecked calls. |
| Logical consistency | Socratic Method | Pass | The original decision remains authoritative under the [decision process](../../process/DECISION_PROCESS.md). |
| Conceptual simplicity | Scientific Method | Pass | EDR-092 replaced only the syntax rejection in EDR-091. The same lookup preserves the one-way emission rule. |
| Long-term maintainability | Einstein's Method | Pass | The source and target version control applicability. Amendments retain links to the earlier decision. |

Architecture, implementation independence and LLM generability are outside
this process proposal. Language amendments require their own review.
