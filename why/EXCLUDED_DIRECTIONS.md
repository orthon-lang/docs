# Excluded Directions

> Derived index adopted under [EDR-109](../how/decision_records/process/EDR-109-excluded-directions-review.md).
> Derived from [Positioning](POSITIONING.md#4-what-we-give-up),
> [Goals](GOALS.md#non-goals) and the decisions below. Each exclusion has
> the scope of its source. This index creates no additional prohibition.

## How to decide

Presume that an applicable prior decision stands. Compare behavior even
when names or syntax differ. Verify the source, target version and any
later amendments before applying a row.

| Category | Effect on a proposal |
|---|---|
| Principle-level exclusion | Changing the principle requires a Tier 1 EDR first. EDR-075 applies across versions. |
| Rejected | The rejected behavior remains excluded within the source's scope. |
| Withdrawn | Check the reason for withdrawal and which provisions remain in force. |
| Semantic incompatibility | Preserve the guarantee or amend it before proceeding. |
| Strategic non-goal | Identify the goal the proposal would sacrifice. Incidental benefits alone do not conflict. |
| Version-scoped exclusion | Apply only to the named versions. Reassess the rationale for later versions. |
| Deferred | Check the conditions for resuming work. Deferral alone cannot justify rejection. |
| Open research | Evaluate the use case and costs through normal review. |

Reject a conflicting variant under the current design and cite the source.
Retain the underlying use case if it can be met within the boundary.
To reopen an applicable decision, identify its original reason and show
[materially changed circumstances](../how/decision_records/process/EDR-109-excluded-directions-review.md#grounds-for-reconsideration).
Evidence permits review only. The decision stands until explicitly amended.
Keep links to the original and successor decisions when updating this index.

For example, a plugin call that accepts any method name and trusts the
receiver to implement it bypasses checking. Reject that variant. A plugin
selected at runtime through a statically checked trait retains the call
contract. Review its lifetime and dispatch costs separately.

## Explicit rejections and withdrawals

| Reject this direction | What remains possible | Authority and scope |
|---|---|---|
| Prototype chains as the object model | Explicit composition and delegation | [EDR-075](../how/decision_records/architecture/EDR-075-reject-prototype.md) excludes prototypes across versions. |
| Indentation determining block structure | Formatting conventions with explicit delimiters | [EDR-076](../how/decision_records/architecture/EDR-076-reject-significant-whitespace.md), v0.1 |
| Unchecked member access, a dynamic escape type or an unchecked script mode | Inference, checked trait dispatch and typed external validation | [EDR-077](../how/decision_records/architecture/EDR-077-reject-dynamic-typing.md) and [EDR-105](../how/decision_records/architecture/EDR-105-static-type-checking-in-scripts-and-the-repl.md) cover every entry point. EDR-059 is superseded. |
| A privileged class or structure through which all composition must pass | Products, standalone functions and traits | [EDR-078](../how/decision_records/architecture/EDR-078-reject-class-or-structure-as-primary-composition.md) |
| Sending values back through generator suspension or adding a second emission keyword | One-way emission and a separate coroutine hypothesis | [EDR-091](../how/decision_records/architecture/EDR-091-withdraw-bidirectional-yield.md) withdrew bidirectional yield. |
| Multiplexing a stream and a differently typed final return through one channel | Separate the producer from the function that owns the final result. | [EDR-095](../how/decision_records/architecture/EDR-095-reject-emit-return-dual-channel.md) |

**Partial supersession.** [EDR-092](../how/decision_records/architecture/EDR-092-generator-expression-syntax.md)
replaced the rejection of `gen(...)` in EDR-091 item 3. One-way emission
still applies. [EDR-093](../how/decision_records/architecture/EDR-093-generator-expression-single-clause.md)
limits that expression to one clause in v0.1.

An unresolved case is the unchecked assertion in [EDR-060](../how/decision_records/architecture/EDR-060-smart-cast.md).
Review it under [C-010](../what/CONFLICT_REGISTRY.md#open-conflicts)
before relying on it as precedent for new unchecked operations.

## Conflicts with current semantics

These variants require revisiting an accepted guarantee. The examples in
the middle column show how to meet a narrower need under current rules.

| Conflicting requirement | Compatible direction | Guarantee at stake |
|---|---|---|
| Infer public signatures from downstream callers or silently choose an ambiguous type | Infer from the local expression and expected type. Request missing evidence. | [Local inference](../what/concepts/TYPE_INFERENCE.md) and independent module checking |
| Derive behavior from class inheritance or satisfy every trait by accidental shape | Use explicit implementations or declare a structural trait. | [Trait coherence](../what/concepts/TRAITS.md) and [opt-in structural matching](../what/concepts/STRUCTURAL_TYPING.md) |
| Widen a container that both consumes and produces its element type | Expose a producer with valid output variance. | [Safe substitution](../what/concepts/GENERICS.md#variance-rules) |
| Admit implicit null or hide recoverable failures in exceptions | Use optional values, declared results or error sets. | [Absence](../what/concepts/NULL_SAFETY.md) and [domain errors](../what/concepts/ERROR_HANDLING.md) |
| Let a storage optimization authorize aliasing, extend a borrow or change copy semantics | Share backing storage while preserving independent values. | [EDR-106](../how/decision_records/architecture/EDR-106-copy-on-write-scope-and-reference-boundary.md) |
| Expose arbitrary recursive type programs or user-defined type intrinsics | Compose the closed set or review a staged derivation. | [EDR-046](../how/decision_records/architecture/EDR-046-type-level-computation.md) |
| Require a specific allocator or scheduling implementation for ordinary program meaning | State the observable contract and delegate its realization. | [Layered architecture](../how/architecture/ARCHITECTURE.md) and [Execution Model](../what/EXECUTION_MODEL.md) |

## Strategic non-goals

Under [Vision](VISION.md), [Positioning](POSITIONING.md#4-what-we-give-up)
and [Goals](GOALS.md#non-goals), reject proposals that sacrifice a stated
goal solely to pursue one of these directions.

- **Replace C++ or reproduce another ecosystem.** Familiar notation,
  interoperability and migration tools can serve real users. Compatibility
  with another language cannot dictate Orthon semantics.
- **Maximize throughput or guarantee zero overhead everywhere.** An
  optimization must preserve observable guarantees. A faster unchecked
  release mode would lose the property that justified the abstraction.
- **Maximize ecosystem size or novelty.** Require an unmet use case before
  adding core machinery. Prefer composition and library evolution.
- **Design the language around a notebook or REPL.** Interactive use may
  shorten the feedback loop while retaining the Execution Program contract.
- **Inherit accidental complexity.** Avoid ambiguous scope, mandatory
  object wrappers, repetitive checked-exception declarations and a
  language-wide interpreter lock as the concurrency model.

## Version limits and open research

- Higher-kinded parameters and negative bounds in [Generics](../what/concepts/GENERICS.md),
  [intersection types](../what/concepts/UNION_INTERSECTION_TYPES.md) and
  [full static refinements](../how/decision_records/architecture/EDR-080-constrained-types.md)
  are outside the v0.1 baseline. Existing trait bounds and runtime predicates
  remain usable within their contracts.
- Mechanizing the entire language semantics is deferred under
  [Goals](GOALS.md#non-goals). Counterexamples and safety
  arguments still belong in specification review.
- General dependent types, totality and algebraic effects remain
  [open axes](../what/DIALECTICAL_TRADEOFFS.md#section-b--open-axes).
  Require a concrete use case and evaluate the cost before expanding the
  [type system](../what/TYPE_SYSTEM.md). An open axis cannot justify a veto.
