# Constrained Type Input Binding Syntax

> **Status:** Phase 5 input — syntax hypothesis; not a concept under current review.
> **Author direction:** LOCKED on 2026-12-06: declare the checked input name
> explicitly; prefer `requires name where predicate` for Phase 5 evaluation.
> This records the author's confirmation, not final syntax acceptance.
> **Source:** [CONSTRAINED_TYPES.md](../../what/concepts/CONSTRAINED_TYPES.md),
> [EDR-080](../decision_records/architecture/EDR-080-constrained-types.md),
> [UAT G-04.1-1a](../../.planning/phases/04.1-concepts-human-s-verification/04.1-UAT.md).

## Problem

The original `requires v >= 0` examples use an unexplained implicit input
name. Renaming it to `value` improves readability but does not declare the
binding. The constraint needs a visible input declaration whose type is
already known from the base type.

## Preferred Candidate

The following examples are syntax hypotheses, not accepted grammar:

```orthon
type Age = Int requires value where value >= 0 && value <= 150
type Age = Int requires v where v >= 0 && v <= 150
type Age = Int requires age where age >= 0 && age <= 150
```

These are equivalent alternatives, not simultaneous declarations.
`requires name` binds the raw input under an author-selected read-only name.
Its type is inferred as `Int`, and the binding is visible only in the
constraint expression after `where`. The expression produces `Bool` and
must satisfy the existing purity rules. It validates the input; it does
not transform it or add a stored field. The binding name is independent
of the constructed wrapper's `.value` field.

EDR-080 defines nominal identity, immutable backing storage and mandatory
admission at every raw entry. The spelling of the predicate cannot change these rules.

## Alternatives Considered

```orthon
// Brace alternative; not selected as the preferred candidate
type Age = Int requires v { v >= 0 && v <= 150 }

// Lambda alternative; not selected as the preferred candidate
type Age = Int requires (v := v >= 0 && v <= 150)
```

The brace form leaves open how the block produces its Boolean result and
how it relates to existing expression blocks and callable bodies. The
lambda form can express a predicate, but the author prefers a direct
constraint declaration over a function expression. Neither alternative
changes what values are admissible. The earlier implicit-`v` form remains
historical, rather than the preferred candidate.

## Coupling and Open Questions

- [BOUNDS_IN_ANGLE_BRACKETS.md](BOUNDS_IN_ANGLE_BRACKETS.md) proposes
  eliminating `where` for generic bounds, including a language-wide
  elimination claim. Reconcile that proposal with this value-predicate
  use before syntax acceptance; neither open hypothesis overrides the other.
- [Code Block Semantics](../../notes/code-block-semantics.md#selected-function-body-syntax)
  defines the selected function/lambda body separator `:=`. The preferred
  candidate does not use a lambda; the brace alternative needs a block
  semantics check.
- [EDR-081](../decision_records/architecture/EDR-081-require-using-dependency-slots.md)
  uses singular `require` for dependencies. Check readability and grammar
  alongside plural `requires` for value constraints; no semantic dependency
  between the two mechanisms is introduced here.
- Define delimiter, precedence, binding/shadowing rules, and interaction
  with generic constrained type declarations in Phase 5. Generic base-type
  support remains a separate open question in the concept document.

## Decision Pipeline Run

This pre-filter concerns surface syntax for the accepted Level 2 pattern.

| Question | Assessment |
|----------|------------|
| Q1: Problem | An undeclared implicit input name obscures the constraint's meaning. |
| Q2: Language or library | Language declaration syntax. |
| Q3: Existing primitives | Existing input binding, pure predicate, and boundary check suffice. |
| Q4: Principles | Explicit binding supports Explicitness; `where` reuse requires a Uniformity and keyword-role check. |
| Q5: New semantics | No new validation or enforcement mechanism is proposed. |
| Q6: Composition | Named input plus pure Boolean expression over the existing constrained wrapper. |
| Q7: Sugar | Candidate spelling for the existing Level 2 pattern. |
| Q8: Optimisation | No; enforcement and optimisation policies are unchanged. |
| Q9: Compatibility | Historical EDR-080 examples retain implicit `v`; final grammar must reconcile their spelling. No implementation exists here. |
| Q10: Worth adding | Author confirmed explicit naming and this preferred candidate for Phase 5 evaluation. |

## Gate Criteria and Routing

Route through the [Syntax Pipeline](../SYNTAX_PIPELINE.md) and
[language-design gate](../gates/_language-design.md). No final gate pass or
new EDR is claimed by this hypothesis.

- [ ] Resolve `where` coupling and check the Syntax Exceptions Registry.
- [ ] Define binding scope, type inference, Boolean result, and precedence.
- [ ] Preserve purity, nominal identity, boundary enforcement, and policy behavior.
- [ ] Document all accepted forms and their decomposition without a new primitive.
- [ ] Complete syntax acceptance gates and final human sign-off.

## Affected Documents

- [CONSTRAINED_TYPES.md](../../what/concepts/CONSTRAINED_TYPES.md) — current candidate examples and explanation.
- [Decision Queue](README.md#decision-queue) — Phase 5 inventory.
- [UAT 04.1](../../.planning/phases/04.1-concepts-human-s-verification/04.1-UAT.md) — G-04.1-1a resolution.
- [CORE_CONCEPTS.md](../../what/CORE_CONCEPTS.md), [GLOSSARY.md](../../what/GLOSSARY.md),
  [SYNTAX.md](../../what/SYNTAX.md) — reconcile historical examples when syntax is accepted.

## Review Closure

> Reviewed-by: mniedre · Date: 2026-12-06 · Verdict: LOCKED
>
> Scope: explicit input naming and the preferred `requires name where predicate`
> candidate for Phase 5. Recorded from the author's explicit review-closing
> instruction. Final grammar and syntax acceptance remain Phase 5 work.

## Finite literal choices

Open syntax hypothesis pending the [type system review](../../what/TYPE_SYSTEM.md).
Compare these alternative spellings for one declaration (pseudocode).

```text
type Method = "GET" | "POST"
type Method = String requires value where value in {"GET", "POST"}
```

Both would introduce the same nominal constrained type with the same
membership check. In a context requiring a bare instance, a known literal
outside the set must fail statically. A constructor call retaining the
full result yields its declared error for that literal.
Review the [existing separator exception](../SYNTAX_EXCEPTIONS.md) before
adopting this replacement for the union spelling. This example covers
literals of one base type. It leaves anonymous constraints and mixed
base types open. EDR-045 remains in force pending amendment.
