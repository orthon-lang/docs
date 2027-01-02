# Runtime-Constrained Types

> **✅ ACCEPTED — [EDR-080](../../how/decision_records/architecture/EDR-080-constrained-types.md).**
> Language Pattern (Level 2) — nominal type with type-level constraint predicate, decomposed via `struct` + `Callable` trait.
>
> **Status:** Accepted 2026-07-30.
> **See also:** [`CONTRACTS.md`](../../how/concepts/research/important/CONTRACTS.md),
> [`STRUCT_AS_NOMINAL_PRODUCT_TYPE.md`](../../how/concepts/research/important/STRUCT_AS_NOMINAL_PRODUCT_TYPE.md),
> [`PRIMITIVE_BLOCKS.md`](../PRIMITIVE_BLOCKS.md),
> [`CORE_CONCEPTS.md`](../CORE_CONCEPTS.md),
> [`GLOSSARY.md`](../GLOSSARY.md)

---

## Issue (Why)

A function signature describes what types flow in and out, but not what subset of values they contain. The programmer must encode domain constraints either in documentation (ignored by compiler) or in contracts on every consuming function (duplicated, caller-dependent).

For LLMs generating code, this gap is especially costly: an LLM given `fn set_age(a: Int)` has no information that valid ages are 0–150 and may generate nonsensical calls. A type that carries its constraint — `type Age = Int requires value where value >= 0 && value <= 150` — eliminates this ambiguity at the schema level.

Three concrete problems:

1. **No type-level constraint** — `Int` allows any integer. `Age`, `PositiveInt`, `Percentage` must be documented, not enforced.
2. **Boilerplate repetition** — Every domain primitive requires a wrapper struct with manual validation. The pattern is mechanical.
3. **LLM schema gap** — Without machine-readable constraints, LLMs rely on naming conventions and documentation, which are unreliable.

## Principles

1. **Composition over addition** — Constrained types decompose to existing primitives. No new semantics.
2. **Nominal identity** — `Age ≠ Int`. A constrained type is a distinct type, not a subtype.
3. **Immutability by default** — The backing value cannot be mutated after construction (consistent with SEMANTIC_MODEL.md § Mutation).
4. **Schema exposure** — Constraints are visible in machine-readable form (Schema Provider).
5. **Single declaration** — The constraint is declared once on the type and enforced at every boundary where a raw value enters the type. Consuming functions need no additional `requires`.
6. **Construction invariant** — Every construction establishes the predicate before exposing an instance. A runtime test may be eliminated only with proof of redundancy.

## Policy Footprint

| Policy Type | Role in the concept |
|---|---|
| **Contract Enforcement Policy** | Governs contract assertions. Constructor admission applies under both `All` and `None`. |
| **Allocation Policy** | Constrained types follow the same allocation rules as their desugared `struct` form |
| **Representation Policy** | The backing field's representation follows the base type's representation rules |

## Model (What)

### Syntax (abstract — final form deferred to Phase 5)

**Author review (2026-12-06): LOCKED direction; syntax hypothesis only.**

> Reviewed-by: mniedre · Date: 2026-12-06 · Verdict: LOCKED
> Scope: explicit input naming and preferred Phase 5 syntax hypothesis.

The checked input has an explicitly declared local name after `requires`.
Its type is inferred from the base type, and its scope is the constraint
expression. In the preferred candidate, `requires value where ...`, `value`
names the raw input being checked; it is not the backing field of an already
constructed instance. Authors may choose another name, such as `v` or `age`.
The name is a read-only binding, not an additional stored field.

The earlier examples used an implicit `v` for the input. Those spellings
remain historical in EDR-080; they are not the preferred candidate below.
The predicate must be pure and produce `Bool`.

The preferred spelling is recorded in
[CONSTRAINED_TYPE_SYNTAX.md](../../how/syntax/CONSTRAINED_TYPE_SYNTAX.md)
and the [Phase 5 Decision Queue](../../how/syntax/README.md#decision-queue).
Final grammar and syntax acceptance remain Phase 5 work; this clarification
does not accept a new syntax record or change enforcement policy.

```orthon
// Direct predicate
type Age = Int requires value where value >= 0 && value <= 150

// Named predicate
type Email = String requires value where matches(value, email_pattern)

// Compound expression
type NonEmptyString = String requires value where value.length >= 1
```

### Desugaring

The type supplies one callable constructor. Its internal packing operation is available only after the predicate holds. In pseudocode:

```text
Age(v: Int) -> Result<Age, ConstraintViolation<Age>>
    if 0 <= v and v <= 150:
        return Ok(pack Age with value v)
    return Error(ConstraintViolation<Age>)
```

### Type Identity

Constrained types are **nominally distinct** from their base type and from each other:

```orthon
type Age = Int requires value where value >= 0 && value <= 150
type Score = Int requires value where value >= 0 && value <= 100

let a: Age = Age(42)       // ✅ ok — proven Ok extracted in an Age context
let s: Score = Score(85)    // ✅ ok
let x: Age = Score(85)      // ❌ type error: Score ≠ Age
let y: Int = Age(42)        // ❌ type error: Age ≠ Int
```

### Construction

Each row is an independent example in pseudocode. Assume `x: Int` with no known bounds and the default error type for `Age`.

| Input | Binding the constructor result | Context requiring an `Age` |
|---|---|---|
| Proven valid | `let r = Age(42)` retains the full result containing `Ok`. | `let a: Age = Age(42)` extracts the proven value. A stable proof that `x` is in `0..150` suffices too. |
| Proven invalid | `let r = Age(200)` yields `Error(ConstraintViolation<Age>)`, including in a constant context. | `let a: Age = Age(200)` is a compile-time error. |
| Unknown | `let r = Age(x)` tests the bound input once and returns `Ok` or `Error`. Matching `Ok(a)` gives the caller a valid `Age`. | `let a: Age = Age(x)` is a compile-time error without proof of success. |

Every call has type `Result<Age, ConstraintViolation<Age>>`. An unambiguous expected `Age` permits extraction of one layer only with static proof of `Ok`. A type author may declare a different error type and how to construct its payload. The caller cannot select that type.

Raw assignment, parameter passing and return into a bare `Age` require proof of the same predicate. For example, passing raw `42` to an `Age` parameter succeeds, while passing unknown `x` requires handling `Age(x)` first. Decoders and ABI adapters must establish the invariant before exposing an `Age`. Forwarding an existing `Age` needs no repeated check.

### Access

The backing value is accessed via the field name (consistent with struct field access):

```orthon
fun is_adult(age: Age) -> Bool
    return age.value >= 18
```

### Constraint Expressions

Constraint expressions are **pure** — same rules as contract expressions:

- No mutation of captured variables
- No I/O operations
- No non-deterministic functions
- May only reference the explicitly bound input and pure functions

### Constraint Forms Reference

| Form | Syntax | Semantics | Notes |
|------|--------|-----------|-------|
| Direct predicate | `Int requires value where value >= 0 && value <= 150` | `value >= 0 && value <= 150` | Explicit input binding; type inferred as `Int` |
| Named predicate | `String requires value where matches(value, p)` | `matches(value, p)` | References a named pure function |
| Compound | `Int requires v where v > 0 && v % 2 == 0` | `v > 0 && v % 2 == 0` | Author-selected input name; pure expression |

## Default Strategy

Debug, Test and Release have identical constructor semantics. Under either v0.1 Contract Enforcement Policy (`All` or `None`), an unknown input must be validated. A failed predicate returns the constructor's declared error before any instance exists.

## Alternative Strategies

A strategy may eliminate the test only when it proves the same outcome for the actual input. Constant folding must preserve the result type, variant and payload. For an effectful input such as `Age(read_int())`, evaluation order and observable effects, including the single read, must also be preserved.

## Open Questions

1. Should constrained types support generic base types (e.g., `type Positive<T: Numeric> = T requires v where v > 0`)? Currently deferred — Phase 5 syntax scope.
2. Explicit input naming is the author-confirmed direction (2026-12-06). The preferred `requires name where predicate` spelling, brace alternative, and keyword coupling remain in the [Phase 5 syntax hypothesis](../../how/syntax/CONSTRAINED_TYPE_SYNTAX.md).
3. Should constraint expressions be referentially transparent within the Schema Provider (i.e., can the LLM see the actual expression)? Yes — the constraint AST should be serialized into the schema.

## Decision History

| Decision | Date | Rationale |
|----------|------|-----------|
| Accepted as Language Pattern (Level 2) | 2026-07-30 | Fully decomposable to struct + Callable trait. No new primitives. |
| Constraint on type, not on methods | 2026-07-30 | Boundary enforcement avoids duplicating constraints across consuming functions. Simpler compiler. |
| Construction via Callable trait | 2026-07-30 | Consistent with uniform call syntax (Semantic Purity). No new/make keyword needed. |
| Immutable backing field | 2026-07-30 | Consistent with SEMANTIC_MODEL.md § Mutation. Prevents constraint bypass. |
| Nominal identity (no subtyping) | 2026-07-30 | Consistent with struct semantics. `Age ≠ Int` is the source of type safety. |
| Explicit input naming; preferred syntax hypothesis | 2026-12-06 | Author confirmed `requires name where predicate` as the preferred Phase 5 candidate; no syntax acceptance or enforcement change. |
| Construction invariant across builds | 2027-01-02 | C-008. One constructor result preserves typed rejection under every policy. |

---

### Affected Documents

- [x] `what/CORE_CONCEPTS.md`
- [x] `what/GLOSSARY.md`
- [x] `what/SYNTAX.md` — new syntactic form
- [x] `what/LIBRARY_BOUNDARY.md` — clarify constrained types are language, not library
- [ ] `how/DESIGN_PRINCIPLES.md`
- [ ] `how/IMPLEMENTATION_POLICIES.md`
- [x] `how/concepts/research/important/CONTRACTS.md` — note relationship
- [x] `how/concepts/research/important/STRUCT_AS_NOMINAL_PRODUCT_TYPE.md` — note relationship
- [x] `how/decision_records/INDEX.md`
- [x] `how/gates/DECISION_LOG.md`
- [x] `how/gates/DECISION_VALIDATION.md` — Decision Journal entry

- [x] [CONSTRAINED_TYPE_SYNTAX.md](../../how/syntax/CONSTRAINED_TYPE_SYNTAX.md) and [Decision Queue](../../how/syntax/README.md#decision-queue) — explicit input naming routed to Phase 5.
