# Checked Application

> **Status — Open type system hypothesis.** Essential research tier.
> No call syntax, trait change or amendment to the accepted rules is assumed.
> Use the [concept template](../../../templates/_concept.md) for design review.

## Problem

**Does checked application belong to a particular function, or can one
application rule serve every operation that exposes a suitable contract?**

Consider division with a nonzero divisor. A caller inside a guarded branch
already has evidence. A caller processing external input needs a value
describing rejection. Both want the same quotient for the same valid
operands. Two public functions can share a body, but their signatures,
predicates, documentation and trait requirements can still drift.

[Integer semantics](INTEGER_SEMANTICS.md) explores a separate fallible
access operation. Use it as a comparison case. The same question
arises for slices, conversions and user-defined
operations with conditions relating multiple arguments.

## Examples from other languages

- [Rust checked division](https://doc.rust-lang.org/std/primitive.i32.html#method.checked_div)
  gives the checked operation its own name. Its optional result covers both
  zero divisors and signed overflow. This separates the APIs and leaves
  the cause implicit.
- [Lean indexing](https://lean-lang.org/doc/reference/latest/Type-Classes/Basic-Classes/)
  pairs proof-directed lookup with optional lookup. The two forms use
  related type classes. Test whether Orthon can express the distinction
  with one existing member and a typed explanation of rejection.

## Hypothesis for Orthon

The operation declares its input domain and how to construct an expected
error outside it. The caller explicitly selects how to establish admission.
The following is a semantic sketch in pseudocode. The labels describe
the two judgments and propose no source spelling.

```text
operation divide(a: Int, b: Int) -> Int
    admission: b != 0
    rejection: DivisionByZero
    body: integer quotient of a and b

ordinary application of divide(a, b)   : Int
checked application of divide(a, b)    : Result<Int, DivisionByZero>
```

For an operation with inputs A, successful body result R and admission
error E, require a pure, terminating decision on the bound arguments.
Success establishes the predicate P for the body. Failure supplies a
value of E. An error type alone cannot supply a payload such as the
index and observed collection length.

| Evidence at the call site | Ordinary application | Explicit checked application |
|---|---|---|
| P established by the language rules | R | `Result<R, E>`, successful admission |
| P refuted | Reject the call | `Error(e)` of type `Result<R, E>` |
| P unknown | Require evidence or checked application | Decide P on the actual arguments and return `Result<R, E>` |

The table concerns admission alone. Argument typing, access rights,
effects and trait bounds remain mandatory for both forms. Missing trait
evidence cannot be handled by returning E.

### Application and evaluation

1. Resolve the same declaration using ordinary argument and receiver
   rules. Neither the expected result wrapper nor proof success selects
   a different implementation.
2. Evaluate arguments once in the ordinary order. Bind the receiver and
   arguments so the decision and body observe the same relevant state.
   Evidence expires across a mutation that can invalidate it.
3. For ordinary application, require evidence from a specified, decidable
   set of rules before accepting the program. Evaluate the body once.
4. For checked application, reject before entering the body on failed
   admission. Otherwise execute the same body once and wrap its result
   in `Ok`. Argument effects already performed are not rolled back.

An optimizer may remove a redundant test or fold a known rejection.
It cannot make an ordinary call legal, change its selected declaration
or change the checked expression's type.

Start with immediate [call](../../../../what/PRIMITIVE_BLOCKS.md#323-call).
The checked form can bind arguments, branch on admission and use the
existing call primitive on the successful branch only. This would add
a typing rule without requiring a second invocation primitive. Compare
the named form, a method and its operator spelling after desugaring.
Contextual invocation and the point at which it checks inputs remain open.

### Boundaries with accepted rules

- [Contracts](../../../../what/concepts/CONTRACTS.md#contract-enforcement-policy)
  allow assertion checks to be disabled. A plain `requires` violation is
  a program error. Only an explicitly declared recoverable input condition
  is a candidate for checked application. Its observable rejection must
  survive every build policy. Postcondition and invariant failures remain
  outside this rule.
- [Error handling](../../../../what/concepts/ERROR_HANDLING.md) exposes
  failures of the body in its result. Review whether EDR-020 needs an
  amendment to expose an admission error separately in the signature.
  A valid file path cannot prove that
  a read will succeed. If R is already `Result<T, F>`, direct composition
  yields `Result<Result<T, F>, E>`. Test whether that cost is acceptable.
  Never catch [system errors](../../../../what/concepts/SYSTEM_ERROR.md).
- [Traits](../../../../what/concepts/TRAITS.md) describe capabilities of
  types. A zero divisor cannot revoke an implementation for `Int`. Test
  a single member through direct, generic and dynamic calls. Only a
  contract visible at the use site can authorize either proof or checking.
  An implementation-private condition cannot strengthen the trait.
  Changing an existing public contract needs compatibility review.
- [Existing exclusions](../../../../why/EXCLUDED_DIRECTIONS.md#version-limits-and-open-research)
  keep full static refinements outside v0.1. Start with constants and
  stable branch facts. Unknown evidence has a defined outcome even when
  an optional solver could prove more.

## Alternatives and review cases

| Alternative | What it preserves | Cost to test |
|---|---|---|
| Separate library entry points sharing a helper | Ordinary function types and explicit errors | Two visible APIs and possible drift between predicates |
| Validated input type or witness | Reusable evidence across many calls | Relational conditions can depend on a particular receiver and its state |
| Always return `Result` | One declaration and one function type | Proven calls must still handle rejection |
| One declaration with two application rules | Shared implementation and stable call-site types | Contracts must cross abstraction boundaries |

Test each candidate against the same cases.

1. Divide under a nonzero guard, after reassignment, and with a known zero.
   Repeat with optimization disabled and enabled. Hold both result types fixed.
2. Access the first element of a nonempty collection, then permit a mutation
   that could empty it. A checked failure reports the index and current length.
   Success preserves the borrowing mode of the original access.
3. Use a user-defined operation that reserves space in a bounded buffer.
   A rejected request must leave the buffer unchanged. An effectful argument
   must run once. Specify what happens to a consumed argument on rejection.
4. Pass the operation as a function value across a module boundary. Compare
   a signature retaining the admission contract with a plain `A -> R`.
   Erasing the predicate must never authorize an unchecked call.

## Open questions

1. Should checked application be a shared call rule for declarations with
   recoverable admission, or should libraries provide independent functions?
2. What minimal evidence and executable predicates ensure termination and
   preserve the [static checking guarantees](../../../../what/TYPE_SYSTEM.md#checking-a-program)?
3. How should a signature expose admission through traits and function
   values? Can existing implementations retain their conformance?
4. How should multiple failed conditions, body errors, moves and borrowed
   outputs compose without duplicating the operation?
