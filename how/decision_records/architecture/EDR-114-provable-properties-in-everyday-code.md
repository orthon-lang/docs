# EDR-114: Provable Properties in Everyday Code

**Status:** Accepted

**Date:** 2026-12-31

**Category:** Architecture

**Scope:** Project philosophy (Tier 1)

**Human Sign-off:** Reviewed-by: mniedre · Date: 2026-12-31 · Verdict: LOCKED

## Context

[Compiler as Static Analyzer](EDR-030-compiler-as-static-analyzer.md)
assigns verification responsibilities to the compiler. Language designers
also decide how easily programmers can express the facts those checks need.
Requiring proof annotations throughout ordinary code can cost more than
the errors a particular check prevents.

## Decision

Adopt [Provable Properties in Everyday Code](../../../why/VISION.md#provable-properties-in-everyday-code)
as an independent design goal. Draw on proof-oriented programming so that
the compiler can establish useful properties from ordinary code. Keep extra
proof work local to the components that need stronger guarantees.

Choose properties by weighing error frequency and severity in the target
domain against annotation burden, analysis time and rejection of valid
programs. Where a contract permits runtime checking, make the check and
failure handling explicit. Where it requires static proof, insufficient
evidence remains a compile-time error.

[Positioning](../../../why/POSITIONING.md) explains the trade-off and the
[README](../../../README.md) illustrates it. This decision introduces no
syntax or static rule and leaves formalization of the language semantics
outside the scope of v0.1.

## Consequences

- **Positive.** A programmer can reuse facts already expressed by control
  flow instead of restating them at each access.
- **Negative.** A static requirement can reject valid code when the
  available facts are too weak to establish the property.
- **New contradiction.** More inference can reduce annotations while making
  it harder to predict which programs will pass. Each future proposal must
  explain what evidence a programmer can rely on.

## Compliance

Review a common case and a case where its evidence is insufficient.
For example, compare iteration over valid indices of a fixed-size collection
with an index read from input. Identify the required guarantee, what
invalidates the evidence, the permitted response to missing evidence and
the cost of stronger checking. The example illustrates the review criterion.
It leaves specific indexing rules open.

## Alternatives Considered

| Alternative | Rationale for rejection |
|---|---|
| Require explicit proofs for every access | Repeats facts already available in ordinary loops. |
| Always fall back to runtime checks | Silently weakens contracts that require static evidence. |

## Gate Validation

| Gate | Method | Verdict | Notes |
|------|--------|---------|-------|
| `LOGICAL_CONSISTENCY_GATE` | Socratic Method | Pass | The contract determines whether runtime checking is admissible. |
| `ARCHITECTURAL_INTEGRITY_GATE` | Logical Analysis | Pass | The principle leaves compiler mechanisms open. |
| `CONCEPTUAL_SIMPLICITY_GATE` | Scientific Method | Pass | No additional programming construct is required. |

**Gates not applied.** Under [Gate Selection](../../gates/DECISION_VALIDATION.md#gate-selection),
User Value, Implementation Independence, Long-Term Maintainability and LLM
Generability remain for concrete proposals. This principle changes no
language rule, implementation mechanism or syntax.

**Detailed reasoning.** See the [Decision Log](../../gates/DECISION_LOG.md#entry-provable-properties-in-everyday-code-edr-114).
