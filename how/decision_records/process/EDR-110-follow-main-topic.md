# EDR-110: Follow Main Topic

**Status:** Accepted

**Date:** 2026-12-26

**Category:** Process

**Scope:** Project

### Context

The Integer Semantics review reached iterator preparation and duplicate
`try_*` APIs. The minimum type system review reached the cost of built-in
compile-time operations. The method review moved from receiver access to
effects and contracts. Even when the agent asks a single question at a time,
following the last answer can displace the original decision indefinitely.

### Decision

Adopt [Follow Main Topic](../../process/FOLLOW_MAIN_TOPIC.md)
for agent-assisted reviews under [AGENTS.md](../../../AGENTS.md#112-follow-main-topic).
The author alone initiates a change of subject. The agent independently
prepares and shows the scope, ordered questions and exit criteria, then
proceeds without waiting for approval of the plan.

The agent captures independent hypotheses autonomously, resolves only the
necessary part of a dependency and returns to the primary queue. It preserves
the point of return and identifies what would reopen a decision. Existing
stage requirements, author decisions and sign-off remain in force under
the [Concept Pipeline](../../CONCEPT_PIPELINE.md).

### Without It

| Risk | Severity | Manifestation |
|---|---|---|
| Scope drift | High | A review of division becomes a redesign of all fallible APIs. |
| Lost discoveries | Medium | Returning to integers loses the shared call problem. |
| Premature closure | High | A recorded dependency is mistaken for a compatible solution. |

### Consequences

- **Benefit.** The author can see the remaining decisions and resume a review across sessions.
- **Cost.** The agent must classify discoveries and keep the queue current.
- **New contradiction.** A narrow scope can conceal a cross-concept failure.
  Record the affected guarantee and block the stage that needs it.

### Evolution

Revisit the classification if the same dependency repeatedly reopens reviews
or if separate records duplicate an existing research question.

### Compliance

When integer division exposes duplicate checked APIs, retain the required
behavior for zero divisors, link the [call hypothesis](../../concepts/research/essential/CHECKED_APPLICATION.md)
and resume the integer queue. If the author switches to call semantics, save
the pending integer question first. The agent must be able to name it on return.

### Alternatives Considered

| Alternative | Reason for rejection |
|---|---|
| Follow every new question immediately | The queue can grow without advancing the original decision. |
| Require approval of each plan and extraction | Routine bookkeeping repeatedly interrupts the author. |
| Limit the number of questions | A fixed cap can hide a necessary counterexample. |

### Gate Validation

| Gate | Method | Verdict | Evidence |
|---|---|---|---|
| User value | Working Backwards | Pass | The author can locate the next decision after a diversion. |
| Logical consistency | Socratic Method | Pass | A blocking dependency keeps its stage open even when tracked elsewhere. |
| Conceptual simplicity | Scientific Method | Pass | Existing research and roadmap entries carry the queue. |
| Long-term maintainability | Einstein's Method | Pass | One procedure governs both new and resumed reviews. |

Architecture, implementation independence and LLM generability do not apply
to this interaction rule. See the [gate reasoning](../../gates/DECISION_LOG.md#entry-follow-main-topic-edr-110).
