# EDR-116: Phase-Bounded Reviews

**Status:** Proposed

**Date:** 2027-01-01

**Category:** Process

**Scope:** Project

**Would extend:** [EDR-110](EDR-110-follow-main-topic.md) for GSD reviews.
The author requested these limits for v0.1. Permanent adoption is pending.

### Context

One subject can span several phases. A check of smart narrowing can expand
into proof design, cast syntax and release selection. Each has a different
completion test. In 04.1 the plans already ran, yet the author still needs
to confirm the scope of earlier reviews.

### Proposed decision

Apply [One Review — One Subject in GSD](../../process/FOLLOW_MAIN_TOPIC.md#one-review--one-subject-in-gsd)
to every GSD review. Bind the subject to one phase question and measurable
exit criteria. Keep the inventory fixed until the author changes it.
Permit a dependency to interrupt a question only with a blocking example.
Resolve the smallest required guarantee and return. Preserve research
findings, author dispositions and accepted rules as separate evidence.

Use the existing [Concept Pipeline](../../CONCEPT_PIPELINE.md) and
[decision authority](../../process/DECISION_PROCESS.md). No new acceptance
stage, registry or per-concept planning artifact is required.

### Without It

| Risk | Severity | Manifestation |
|---|---|---|
| Unbounded work | High | Each hypothesis adds another mandatory review. |
| Premature acceptance | High | A completed research queue is treated as an amendment. |

### Consequences

- **Benefit.** The author can tell which remaining answers close a phase.
- **Cost.** The agent must maintain the return point and evidence links.
- **New contradiction.** A narrow review can hide a real prerequisite.
  A failing example keeps the affected criterion open.

### Evolution

Revisit if later phases repeatedly reopen the same item despite a recorded
example, or if GSD can represent the same scope directly.

### Compliance

Check that a phase item names its lens, completion test and evidence.
For an interruption, recover the precise blocked question and verify that
answering it restores the original queue. A new hypothesis alone must
leave the denominator unchanged.

### Alternatives Considered

| Alternative | Reason to avoid it |
|---|---|
| A phase per concept | Multiplies planning overhead for a single verification goal. |
| Fixed question cap | Can hide a counterexample that invalidates an earlier finding. |

### Gate Validation

Preliminary assessment for author review. See the
[decision log](../../gates/DECISION_LOG.md#entry-phase-bounded-reviews-edr-116).

| Gate | Method | Assessment | Evidence |
|---|---|---|---|
| User value | Working Backwards | Pass | The next unresolved question is recoverable. |
| Logical consistency | Socratic Method | Pass | A dependency can block an item without changing the subject. |
| Conceptual simplicity | Scientific Method | Pass | One existing queue carries the evidence. |
| Long-term maintainability | Einstein's Method | Pass | The same rule handles semantic and syntax review. |

Architecture, implementation independence and code generation are outside
this process proposal.
