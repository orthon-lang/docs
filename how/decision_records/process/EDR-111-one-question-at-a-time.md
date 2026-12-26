# EDR-111: One Question at a Time

**Status:** Accepted

**Date:** 2026-12-26

**Category:** Process

**Scope:** Project

### Context

One review can contain several dependent decisions. Agreement on the
success type of a function can be mistaken for agreement on inference,
proof rules and syntax when the agent presents them as a single choice.

### Decision

Adopt [One Question at a Time](../../process/ONE_QUESTION_AT_A_TIME.md)
as the home of the existing dialogue rules in [AGENTS.md §11.3](../../../AGENTS.md#113-one-question-at-a-time).
The agent shows the queue, works on one question until the author resolves
it, states the outcome and identifies the next question. Preserve the
correction rules, syntax routing and Decision Summary Check.

[EDR-110](EDR-110-follow-main-topic.md) governs the subject and exit
criteria. This decision governs the sequence within that subject.
The separate teach-back and human sign-off requirements remain in force.

### Without It

| Risk | Severity | Manifestation |
|---|---|---|
| Ambiguous approval | High | Agreement on a declaration silently settles call behavior. |
| Stale decisions | High | An invalidated premise survives in a dependent decision. |

### Consequences

- **Benefit.** The author can correct a decision and trace its dependencies.
- **Cost.** A review may span several conversations.
- **New contradiction.** Local agreement can conceal an inconsistency
  across decisions. Recheck shared assumptions in the summary.

### Evolution

Revisit the procedure if repeated summaries fail to expose dependencies
or if the author changes how review decisions are confirmed.

### Compliance

Check that a correction to one assumption reopens all dependent outcomes
and holds pending EDRs. An unrelated queued item must remain unchanged.

### Alternatives Considered

| Alternative | Reason for rejection |
|---|---|
| Approve all answers together | A single reply cannot reliably identify which assumptions hold. |
| Maintain full instructions in two places | Corrections and sign-off rules could drift. |

### Gate Validation

| Gate | Method | Verdict | Evidence |
|---|---|---|---|
| User value | Working Backwards | Pass | The author decides one issue per exchange. |
| Logical consistency | Socratic Method | Pass | A local agreement cannot approve dependent choices. |
| Conceptual simplicity | Scientific Method | Pass | The existing question queue suffices. |
| Long-term maintainability | Einstein's Method | Pass | The agent guide links to one procedure. |

Architecture, implementation independence and LLM generability are outside
this dialogue rule. See the [gate reasoning](../../gates/DECISION_LOG.md#entry-one-question-at-a-time-edr-111).
