# EDR-080: Runtime-Constrained Types — Language Pattern Over Struct + Contract

**Status:** Accepted

**Date:** 2026-07-30

**Amended:** 2027-01-02. [C-008](../../concepts/research/essential/INTEGER_SEMANTICS.md#constrained-type-construction) establishes the invariant in every build. Constructor results follow the [single declared result](../../concepts/research/essential/CHECKED_APPLICATION.md#single-declared-result) for this pattern.

**Category:** Architecture

**Scope:** Language Pattern (Level 2) — type-level constraint predicate decomposed via `struct` + `Callable` trait.

---

## Context

Orthon has two mechanisms for constraining values:

1. **Contracts** (`requires`/`ensures` on functions) — operational constraints checked at call boundaries. They answer *"what must be true when this function is called?"*
2. **Nominal types** (`struct`, `alias`) — type identity without validation. `struct Email { value: String }` creates a distinct type but requires manual constructor boilerplate for validation.

The gap: there is no ergonomic way to say *"this type can only contain values from a specific subset"* at the type declaration level. The programmer must write a `struct` + hand-written contract on `new` for every domain primitive — `Age`, `Email`, `NonEmptyString`, `PositiveInt` — repeating the same 6-line pattern each time.

For LLM generability, this gap is acute. An LLM consuming `fn register(age: Age)` benefits from knowing that `Age` is constrained to 0–150 at the schema level. Without it, the LLM must infer constraints from documentation or contract names, which is unreliable.

Three concrete pain points:

1. **LLM hallucination surface** — `fn set_age(a: Int)` — LLM may generate `set_age(999)`. `fn set_age(a: Age)` with schema-visible constraint eliminates this.
2. **Boilerplate repetition** — Every domain primitive requires `struct` + `new` + `requires` + `ensures`. The pattern is mechanically identical across types; only the constraint expression changes.
3. **No type-level documentation** — `Int` in a signature communicates no domain meaning. `Age` communicates intent but not bounds without external documentation.

## Decision

Orthon introduces **Runtime-Constrained Types** as a **Language Pattern (Level 2)** — a nominal type with a compiler-enforced predicate, decomposed via `struct` + `Callable` trait. The constraint lives **only on the type**, not on consuming functions.

### Core form

```orthon
type Age = Int requires v >= 0 && v <= 150
```

Where:
- `Age` — new nominal type (distinct from `Int`)
- `Int` — base type
- `requires v >= 0 && v <= 150` — constraint predicate (pure expression, implicit `v`)

### Desugaring

The generated constructor implements one callable contract. Its successful branch alone may initialize the immutable wrapper. In pseudocode:

```text
Callable(Int) -> Result<Age, ConstraintViolation<Age>>
call(v):
    if 0 <= v and v <= 150:
        return Ok(pack Age with value v)
    return Error(ConstraintViolation<Age>)
```

### Key semantic rules

1. Every construction of a constrained type `T` must establish its declared predicate before an instance exists, in every build and implementation strategy. Consumers may rely on the invariant. Passing an existing `T` preserves it.
2. The constructor declares one result, `Result<T, E>`. Its default error is the payload-free `ConstraintViolation<T>`. The type author may declare a different `E` and specify its rejection value. Failure returns `Error(e)` before wrapping the input. A subsequent program violation of an established invariant remains a `PROGRAM_ERROR`.
3. An unannotated binding keeps the full result, even when success is proven. A context that independently requires an unambiguous `T` may extract one proven `Ok` layer. A false or unproven predicate in that context is a static error. In a result context, a known invalid literal yields the declared error, including during required constant evaluation.
4. The same admission rule applies to explicit construction and every raw entry at assignment, parameter passing, return, decoding or ABI adaptation. An implicit conversion to bare `T` requires proof. With unknown input the caller can invoke the constructor and handle its result. The expected type supplies no evidence.
5. A compiler may eliminate a predicate test only with proof that doing so preserves the declared result type, variant and payload, evaluation order and observable effects. Even with contract assertions disabled, an unknown input must be tested before an instance can be produced.
6. The wrapper is nominally distinct from its base type and its backing field is immutable. The Schema Provider exposes the predicate, for example the inclusive bounds 0 and 150 for `Age`.

### Constraint forms

| Form | Example | Semantics |
|------|---------|-----------|
| Direct predicate | `Int requires v >= 0 && v <= 150` | `v >= 0 && v <= 150` |
| Named predicate | `String requires matches(v, email)` | Referencing a named predicate function |
| Compound | `Int requires v > 0 && v % 2 == 0` | Arbitrary pure expression |

## Consequences

- **Positive:**
  - Eliminates 6 lines of boilerplate per domain primitive → 1 line
  - LLM Schema Provider exposes constraints directly — reduces hallucination
  - Zero new semantics — full decomposition to existing primitives
  - Every strategy provides the same constructor result under both v0.1 contract policies
  - Reversible — can be deprecated without ecosystem breakage (users keep the desugared form)

- **Negative:**
  - Adds syntax surface area (`type X = Base requires pred`) despite being sugar
  - Unknown inputs require a predicate test and a caller that handles the result
  - Limited to single-base-type constrained wrappers (not general purpose refinement)
  - Implicit raw entry requires static evidence at the boundary

## Compliance

Verification that this decision is followed:

1. Every constrained type must desugar to `struct` + `Callable` impl — no special compiler transformations beyond standard trait machinery
2. Constraint expressions must be pure (no side effects, no I/O)
3. Constraint is declared once on the type — never duplicated on consuming functions
4. Schema Provider must expose constraints in machine-readable format
5. Backing field must be immutable (no `var` on the wrapped value)
6. Under both `All` and `None`, verify the [admission cases](../../../what/concepts/CONSTRAINED_TYPES.md#construction) for valid, invalid and unknown inputs.

## Alternatives Considered

| Alternative | Rationale for Rejection |
|-------------|-------------------------|
| **Full refinement types (SMT)** | Compile-time SMT-proven refinement types. Rejected for v0.1: violates Minimal Core, requires Z3 or equivalent solver dependency. Viable for future milestone as enhanced enforcement. |
| **Pure library (`Bounded<T>`)** | Generic wrapper type without nominal identity — `Bounded<Int>` does not distinguish `Age` from `Score`. No special syntax. |
| **Contracts-only** | No change needed — use `struct` + manual validation. Rejected: boilerplate cost is real, LLM generability benefit is lost without schema exposure. |
| **Property wrappers** | Field-level validation without creating a new type. Rejected: does not solve the type identity problem (`Email` vs `String`). |

## Gate Validation

| Gate | Method | Verdict | Notes |
|------|--------|---------|-------|
| `USER_VALUE_GATE` | Working Backwards | Pass | Domain primitives with schema-visible constraints solve real LLM+programmer pain. |
| `LOGICAL_CONSISTENCY_GATE` | Socratic Method | Pass | Flag: mutation guard must be explicitly specified — backing field immutable by default. |
| `CONCEPTUAL_SIMPLICITY_GATE` | Scientific Method | Pass | The callable tests the predicate and packs the wrapper only on success. No new primitives. |
| `ARCHITECTURAL_INTEGRITY_GATE` | Logical Analysis | Pass | Level 2 Language Pattern — does not violate layered architecture. |
| `IMPLEMENTATION_INDEPENDENCE_GATE` | TRIZ | Pass | All strategies establish the invariant. Only proven redundancy permits check elimination. |
| `LONG_TERM_MAINTAINABILITY_GATE` | Einstein's Method | Pass | Reversible, zero conceptual debt, clear evolution path to SMT refinement. |
| `LLM_GENERABILITY_GATE` | Empirical Analysis | Pass | Schema-serializable, predictable, self-correctable via Static Analyser. |

**Gates not applied:** None.

**Detailed reasoning:** See `DECISION_LOG.md` entry [`CONSTRAINED_TYPES`](../../gates/DECISION_LOG.md#entry-constrained_types-edr-080) for per-gate reasoning trail.
