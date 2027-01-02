# Static Facts

**Status.** Open v0.1 research under [EDR-114](../../../decision_records/architecture/EDR-114-provable-properties-in-everyday-code.md).
This review concerns semantic evidence. It leaves syntax, checker
representation and language acceptance open.

## Problem

In this pseudocode, assume a stable integer `x`.

```text
if x > 0 and x <= 255 {
    let byte: Uint<8> = x
    let quotient: Int = divide(1000, x)
}
```

The same branch supplies evidence for two uses. [Integer semantics](INTEGER_SEMANTICS.md#boundary-checking-and-inferred-widths)
explains why the value fits and why it excludes zero. Under the current
[Checked Application proposal](CHECKED_APPLICATION.md#single-declared-result),
the call still returns a Result. The expected Int and proof of Ok together
permit extraction. Both uses need a consistent account of which facts
reach them. A static fact is a property established at a program point.

## Q1. Shared and local responsibilities

**LOCKED for research by the author, 2027-01-02. Option C.** The shared
model governs when knowledge about a program is available and valid.
Each concept defines what its properties mean, how they are established
and how operations change them. For example, ownership determines what
access remains after a move. Knowing that a binding once owned a value
cannot authorize another move.

Independent analyses would duplicate the rules for reaching a use
through a branch. A universal proof system would require a common logic
for arithmetic and access rights. The shared model instead requires
each concept to identify the dependencies of the facts it contributes.
Compare the [predicate and proof trade-offs](../TYPE_SYSTEM_TRADEOFFS.md#predicates-effects-and-proofs)
and [static guarantees in interfaces](EFFECT_FOOTPRINT.md#static-guarantees-and-existing-contracts).
Reopen Q1 if a concrete interaction requires incompatible validity rules.

## Q2. Subjects of facts

**Open.** The following pseudocode assumes a mutable integer binding
`b` and an independent integer result on successful division.

```text
if b != 0 {
    let saved = b
    let result = divide(12, b)
    b = readInt()
    let q: Int = result
}
```

Test the candidate that a fact concerns the specific value, state,
access or relation it describes. Which of the original nonzero fact,
the fact about the copy and the established result variant can justify
a use after reassignment? Contrast rereading a changing source with
using a saved value. Compare a saved length with a bound on the current
collection and a valid index with a live borrow. Apply the
[reference boundary](DATA_MODEL.md#reference-boundary) independently
of storage sharing.

## Review queue

1. Shared responsibility and concept-specific rules — locked for research.
2. Subjects of facts — current. Stop after distinguishing the cases above.
3. Sources of evidence.
4. Propagation through control flow and composition.
5. Invalidation after changes.
6. Function, type and module boundaries.
7. Mandatory reasoning for v0.1.
8. Library and user extensibility.
9. Admissibility when evidence is missing.

**Exit criterion.** For each shared rule, identify two uses across
concepts and a case where reuse would be unsound. Explain the remaining
concept-specific obligations and the cost of conservative rejection.
