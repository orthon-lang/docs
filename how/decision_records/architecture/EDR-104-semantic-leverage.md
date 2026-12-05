# EDR-104: Semantic Leverage in the Why Documents

**Status:** Accepted

**Date:** 2026-12-05

**Category:** Architecture

**Scope:** Project

**Goals served:** G3 (Comfortable by Construction).

### Human Sign-off

Reviewed-by: Solo author · Date: 2026-12-05 · Verdict: LOCKED

The author confirmed the integrated wording after requesting that ZEN
retain its aphorism structure, MANIFESTO retain its concise form, and
Goal 3 incorporate the objective without a separate principle section.
The final editorial condition removes the trailing strategic-objective
cross-reference from VISION.

### Context

Intent Over Implementation, Simplicity, and Declarative With Static
Guarantees already place implementation responsibility on the language
and compiler. The Why documents need a shared objective for evaluating
the expressive capability, guarantees, and programmer burden that result.
See [DESIGN_PRINCIPLES.md](../../DESIGN_PRINCIPLES.md).

### Decision

Integrate semantic leverage into
[Goal 3](../../../why/GOALS.md#goal-3-comfortable-by-construction):
maximize expressiveness and semantic guarantees while minimizing the
complexity the programmer must control.

[VISION](../../../why/VISION.md#semantic-abstraction-of-computations)
describes expressing computational intent, semantics, constraints, and
guarantees. [MANIFESTO](../../../why/MANIFESTO.md#responsibility-for-complexity)
states responsibility for incidental complexity.
[ZEN](../../../why/ZEN.md) provides aphorisms in its existing structure.
Do not create a standalone concept or change the locked design principles.

Eliminate incidental complexity before inferring properties or delegating
mechanisms. Inference and delegation preserve declared semantics,
correctness, predictability, and efficiency requirements. Retain explicit
control when automatic choices are insufficient or unsuitable.

### Consequences

- **Positive:** Design evaluation considers programmer burden alongside
  expressiveness and guarantees, with a canonical objective in Goal 3.
- **Negative:** Reducing programmer burden can increase implementation
  and language-model complexity, which needs justification.
- **New contradiction:** Delegating mechanisms can make their behavior
  harder to inspect, threatening the predictability delegation must preserve.

### Compliance

Use the existing Goal 3 criteria and the
[language design gate](../../gates/_language-design.md).
Future feature decisions still follow the full pipeline and applicable
gates. This record introduces no syntax, primitive, Policy type, or
observable semantic change.

### Alternatives Considered

| Alternative | Rationale for Rejection |
|-------------|-------------------------|
| Standalone Semantic Leverage concept | Duplicates a Why-layer objective as a language concept. |
| Separate principle section in Goal 3 | Fragments the goal instead of integrating the objective into its existing structure. |
| Expanded explanations in ZEN and MANIFESTO | Disrupt their established forms. |
| Unconditional automation | Removes necessary control and can undermine explicit semantics and predictability. |

### Gate Validation

This is a Tier 1 clarification of design objectives, with no language-rule
change. Apply logical consistency and architectural integrity, plus
conceptual simplicity to check the integration's document structure.
See [Gate Selection](../../gates/DECISION_VALIDATION.md#gate-selection).

| Gate | Method | Verdict | Notes |
|------|--------|---------|-------|
| `LOGICAL_CONSISTENCY_GATE` | Socratic Method | Pass | Delegation remains bounded by explicit semantics and program requirements. |
| `ARCHITECTURAL_INTEGRITY_GATE` | Logical Analysis | Pass | Why-layer intent changes no primitive, dependency, or implementation Policy. |
| `CONCEPTUAL_SIMPLICITY_GATE` | Scientific Method | Pass | Document inspection confirms integration within existing forms, without a new concept. |

**Gates not applied:** User Value, Implementation Independence, Long-term
Maintainability, and LLM Generability: no construct, syntax, implementation
mechanism, or compatibility rule is introduced; this review does not claim
empirical evidence about generated programs or implementation performance.

**Detailed reasoning:** [Decision Log](../../gates/DECISION_LOG.md#entry-semantic-leverage-edr-104).
