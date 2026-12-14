# Existential Types and Implementation Hiding

> **Status:** Open research hypothesis; no new type constructor is accepted.
> **Layer:** How — concept research. **Target:** clarify existing v0.1 abstraction boundaries.

## Problem

A caller may need to use a value through a declared interface while its concrete
implementation type remains hidden. Orthon already has opt-in `dyn Trait`;
its relationship to the "No type erasure" principle needs clarification.

## Examples

A package can contain a hidden representation and operations that construct and
consume it. A caller can use those operations without naming the representation,
but cannot assume two independently hidden representations are the same type.
Existential types express this pattern in typed calculi.

In Orthon, compare an existing generic parameter constrained by a trait with a
`dyn Trait` value. The generic body works for each admissible concrete type;
the dynamic handle hides its implementation behind the trait interface. This
comparison does not prescribe allocation, a new package syntax, or mandatory
runtime type metadata.

## Accepted Baseline and Ambiguity

[Generics](../../../../what/concepts/GENERICS.md) states "No type erasure" while
its dynamic-dispatch section says the concrete type is erased.
[Traits](../../../../what/concepts/TRAITS.md) already describes `dyn Trait` as
an existential type position. The ambiguity concerns three distinct questions:

1. Is the concrete type hidden from the caller's static interface?
2. Does compilation retain the information needed for checking and code generation?
3. Is concrete type identity or metadata available at runtime?

None of these answers follows automatically from the others. Clarification must
reconcile the accepted documents rather than introduce a second abstraction
mechanism by default.

## Alternatives and Implications for Orthon

Compare clarifying `dyn Trait` using an existential interpretation, adding a
general package/unpack mechanism, and relying only on generic abstraction.
The first is the minimal v0.1 research candidate. A general existential package
would need a demonstrated use case that existing traits and module visibility
cannot express. Parametricity is a useful additional lens for generic behavior,
but effects, divergence, metadata access, and trait bounds constrain its claims.

## Open Questions

1. Which of the three meanings of erasure does the generics principle prohibit?
2. What operations and metadata are available through a dynamic trait handle?
3. Must associated types be fixed at the interface boundary, and how are
   incompatible hidden representations prevented from mixing?
4. How do hidden values preserve move-only ownership and valid borrow lifetimes?
5. Is any v0.1 use case impossible with existing `dyn Trait` and visibility rules?

## Discriminating Scenarios

| Scenario | Required review outcome |
|---|---|
| Call a declared operation through a dynamic handle | State the available contract and dispatch behavior. |
| Access an implementation-specific member | State why it is unavailable unless an explicit accepted mechanism exposes it. |
| Combine values from independently hidden representations | Do not assume their types are equal without evidence. |
| Hide a move-only resource | Preserve responsibility and lifetime restrictions through the interface. |
| Request a concrete type name through metadata | Define what is exposed; do not infer an answer from "No type erasure". |

## Pipeline Screening and Validation

Under the [Decision Pipeline](../../../process/DECISION_PIPELINE.md), this is
initially a language-contract clarification using existing type, trait, and
visibility mechanisms. It adds no primitive or syntax and is not an optimization.
Composition and minimality favor clarifying existing handles. A general package
mechanism would add semantics and require a separate full pipeline, compatibility
assessment, and review; it is not accepted here.

- [ ] Resolve the erasure terminology consistently in Generics and Traits.
- [ ] Specify associated-type, metadata, ownership, and lifetime boundaries.
- [ ] Record expected acceptance or rejection for the scenarios above.
- [ ] Apply the [Language Design Gate](../../../gates/_language-design.md)
      before any semantic amendment; do not treat this hypothesis as sign-off.

## Sources

- [CMU 15-814 lecture schedule](https://www.cs.cmu.edu/~janh/courses/814/26/schedule/):
  existential types and data abstraction; parametricity and its applications.
- Robert Harper, [Practical Foundations for Programming Languages, second edition](https://www.cs.cmu.edu/~rwh/pfpl/index.html):
  data abstraction and existential types. The book's website also provides
  supplementary material on dynamic dispatch as an abstract type.
