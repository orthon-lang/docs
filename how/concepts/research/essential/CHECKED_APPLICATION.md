# Checked Application

> **Status — Open type system hypothesis.** Essential research tier.
> No call syntax, trait change or amendment to the accepted rules is assumed.
> Use the [concept template](../../../templates/_concept.md) for design review.

## Problem

**Agreed review baseline.** One declaration and one implementation support
two application rules. The operation exposes a recoverable input condition
and a typed rejection. Ordinary application requires static evidence and
returns R. Checked application returns `Result<R, E>`. The declaration
keeps `-> R` and specifies the recoverable condition and rejection
separately. Neither a second trait member nor a public wrapper is required.
Without an expected type, an immediate call defaults to checked application.
Static evidence alone never changes its type. The [call spelling](../../../syntax/CHECKED_APPLICATION_SYNTAX.md)
remains under review.

Consider division with a nonzero divisor. A caller inside a guarded branch
already has evidence. A caller processing external input needs a value
describing rejection. Both want the same quotient for the same valid
operands. Two public functions can share a body, but their signatures,
predicates, documentation and trait requirements can still drift.

[Integer semantics](INTEGER_SEMANTICS.md) explores a separate fallible
access operation. Use it as a comparison case. The same question
arises for slices, conversions and user-defined
operations with conditions relating multiple arguments.

## Review scope and progress

**Subject and goal.** Determine whether immediate calls in v0.1 can use
one operation contract for both applications with a predictable static
result and a visible, typed rejection. Compare the cost with separate
library entry points. The [Decision Pipeline](../../../gates/DECISION_LOG.md#entry-checked-application-decision-pipeline)
supports continued research. The language rule remains open.

**Scope.** Cover admission, local inference, evaluation and preservation
of the contract at call boundaries. Use division and indexing as tests.
Leave general proof search, library redesign and final grammar to the
[related reviews](#related-reviews).

| # | State | Question and evidence |
|---|---|---|
| 1 | Agreed for review | How many declarations and bodies? One of each, with ordinary and checked application rules. |
| 2 | Agreed for review | What does the arrow declare? The success type R, with a separate recoverable condition and typed error E. |
| 3 | Agreed for review | [Which rule applies without an expected type?](#one-call-form-under-review) Infer `Result<R, E>` even when admission is proven. A context requiring R needs evidence. |
| 4 | Current | [Which evidence is mandatory and decidable?](#minimum-static-evidence) Test an unchanged guard and a write that invalidates it. Check ambiguity, overloads and generic arguments. |
| 5 | Pending | What executes on each path? Test single evaluation, multiple failing predicates, error payloads, body failures, effects, moves and borrowed results. |
| 6 | Pending | What contract survives abstraction? Test a function value, a trait member, generic and dynamic calls, and a contract hidden across a module boundary. |
| 7 | Pending | Is the rule worth retaining for v0.1? Compare library alternatives and verify named, method and operator forms against existing guarantees. Identify required amendments. |

**Exit criteria for this research review**

- [x] Specify a result type or diagnostic for every selection case in
      question 3, including what changes when a guard is added or removed.
      Optimization must leave each outcome unchanged.
- [ ] Demonstrate an admitted call, a required static rejection and a
      checked failure. Account for state changes, ownership and body errors.
- [ ] Show that a caller cannot bypass a condition through a function value
      or change trait membership by supplying different values.
- [ ] Recommend retaining, revising, deferring or rejecting the mechanism
      against the library alternative. Identify affected decisions, blockers
      and conditions for reopening. Resolve blockers for this stage before
      the decision summary. Adoption requires a separate language review.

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
error outside it. In this pseudocode, `requires ... else` illustrates the
recoverable condition. Its spelling remains open. The labels below the
declaration distinguish the two application rules.

```text
fn divide(a: Int, b: Int) -> Int
    requires b != 0 else DivisionByZero
    return a / b

ordinary application of divide(a, b)   : Int
checked application of divide(a, b)    : Result<Int, DivisionByZero>
```

For an operation with inputs A, successful body result R and admission
error E, require a pure, terminating decision on the bound arguments.
Success establishes the predicate P for the body. Failure supplies a
value of E. An error type alone cannot supply a payload such as the
index and observed collection length.

| Evidence at the call site | Ordinary application | Checked application |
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

### One call form under review

**Agreed for review — B.** The expected type selects the application rule.
Evidence determines whether ordinary application is admissible. Without
an expected type, checked application preserves the same result type
when a guard is added or removed. The cost is that an unannotated proven
quotient stays wrapped. An argument or return position can supply R
without a local annotation. Each call has one static type.

| Immediate call in pseudocode | A. Infer ordinary application when proven | B. Default to checked application |
|---|---|---|
| `let x = divide(12, 3)` | `Int` | `Result<Int, DivisionByZero>` |
| `if b != 0 { let x = divide(a, b) }` | `Int` while the fact holds | `Result<Int, DivisionByZero>` |
| `let x = divide(a, b)` with unknown b | `Result<Int, DivisionByZero>` | `Result<Int, DivisionByZero>` |
| `let x = divide(12, 0)` | `Error(DivisionByZero)` | `Error(DivisionByZero)` |
| `let x: Int = divide(12, 0)` | Static rejection | Static rejection |
| `let x: Int = divide(a, b)` | Proof required | Proof required |
| `let x: Result<Int, DivisionByZero> = divide(12, 3)` | `Ok(4)` | `Ok(4)` |

**Reason for rejecting A.** Moving a direct match into a guarded branch
would turn its operand into `Int`, invalidating the result patterns.
Likewise, postfix propagation would lose its result operand. Under B
both remain valid. A known rejection still has type `Result<R, E>`.

The following pseudocode illustrates B.

```text
let r = divide(12, 3)                  // Result<Int, DivisionByZero>
let q: Int = divide(12, 3)             // proof succeeds
let bad: Int = divide(12, 0)           // proof fails
let rejected = divide(12, 0)           // Error(DivisionByZero)

if b != 0 {
    let n: Int = divide(a, b)          // stable branch fact
    let guarded = divide(a, b)         // Result<Int, DivisionByZero>
    let value = divide(a, b)?          // Int in a compatible caller
    match divide(a, b) {
        case Ok(value) => print(value)
        case Error(DivisionByZero) => print("Invalid divisor")
    }
}
```

1. Resolve a unique operation and its contract independently of the
   admission proof. For an operation declaring recoverable admission,
   infer `Result<R, E>` in the absence of an expected type. This includes
   the operand of a [direct match](../../../../what/concepts/PATTERN_MATCHING.md#match-expression).
   Type the operand before inspecting the arms. Preserve its type when
   moving the match into or out of the guarded branch.
2. If the context independently requires exactly R, select ordinary
   application and require a static proof. Reject missing proof without
   retrying another overload. This rule applies only to the immediate application. It
   cannot unwrap a stored `Result` or suppress failures of the body.
3. With an expected `Result<R, E>`, keep checked application even when
   the compiler proves success. Postfix `?` propagates an existing
   failure from its operand in a compatible caller. No new operator
   is required. Plain assertion contracts retain their existing meaning.

Both candidates treat unannotated division by a known zero as a checked
failure. The integer hypothesis rejects a known zero in ordinary `/`.
Reconcile the named and operator forms in question 7 before extending
the call rule to operators.

Test [local inference](../../../../what/concepts/TYPE_INFERENCE.md#inference-boundaries)
with unknown generic arguments and overloads. An unresolved choice
requires clarification. Also test an operation whose R is itself a
result, where the caller must be able to distinguish the two failures.

### Minimum static evidence

**Question 4 — proposal for v0.1.** For an immediate call expecting R,
substitute the bound arguments into the declared condition. Require a
local proof from the following sources. An operation without a recoverable
condition keeps its existing call rules.

| Source | Proposed minimum | Example |
|---|---|---|
| Known values | Literals and mandatory constant results, including unchanged local bindings to those values. Optional folding supplies no evidence. | `3 != 0` holds and `0 != 0` fails. |
| Enforced guarantees | Visible type bounds and conditions established on every entry to the current body, through proof or a mandatory successful check. | A bounded unsigned integer is nonnegative but may be zero. Inside `divide`, admission establishes `b != 0`. |
| Local control flow | Stable facts from a branch, the continuing path after an early exit, short-circuit conjunctions, matched variants and bounded loop indices. | After `if b == 0 { return 0 }`, the continuing path establishes `b != 0`. |

Reuse an identical tested predicate only for the same deterministic,
side-effect-free operation on unchanged inputs and observed state.
For example, a guard `isValid(x)` proves that exact condition. Deriving
`x != 0` from the implementation of `isValid` is outside this proposal.
For built-in integers, combine conjunctions, direct comparisons and
interval containment. Either `b > 0` or `b < 0` implies `b != 0`.
Keep explicit disequalities even when a single interval cannot express
them. A loop over `1..len(xs)` supplies bounds for that collection only.
See the [integer evidence model](INTEGER_SEMANTICS.md#boundary-checking-and-inferred-widths)
and [index stability cases](INTEGER_SEMANTICS.md#indexing-compatibility).

Apply the [smart cast stability rule](../../../../what/concepts/SMART_CAST.md#principles).
Retain only facts valid on every incoming path. Drop a fact if reassignment,
an alias or an intervening call could invalidate it, including during
argument evaluation. Recheck a length bound after possible shrinkage.
An assertion that a build may omit cannot supply a mandatory guarantee.

The following pseudocode contrasts three ordinary calls with the checked
default. Assume `b` can be reassigned and `readInt()` returns an unknown integer.

```text
let known: Int = divide(a, 3)           // proven
if b > 0 {
    let guarded: Int = divide(a, b)     // proven
    b = readInt()
    let stale: Int = divide(a, b)       // reject, evidence expired
    let checked = divide(a, b)          // Result<Int, DivisionByZero>
}
```

Use a finite set of facts from the signature and local expressions.
Do not unfold arbitrary function bodies, synthesize loop invariants or
search for algebraic identities. An optional solver cannot admit extra
programs. For an ordinary call, distinguish a refuted condition from
insufficient evidence in the diagnostic. Neither permits a silent fallback
to a different overload or result type. Resolve generic arguments and
ambiguities by the existing local inference rules before proving admission.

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

Resume at [question 4](#minimum-static-evidence) in the
[review queue](#review-scope-and-progress). The review must also
determine whether a separate rejection clause satisfies the explicit
fallibility requirement of [EDR-020](../../../decision_records/architecture/EDR-020-error-handling.md).
If a change to an accepted rule is required, pause that variant for amendment.

## Related reviews

Use these as compatibility checks or points of return. The owning reviews
retain their own scope.

- [Integer Semantics](INTEGER_SEMANTICS.md) — recheck `/`, `%`, bounded
  conversion and shifts if proof changes an ordinary result or diagnostic.
- [Indexing](../../../../what/concepts/INDEXING.md) and [slicing](../../../../what/concepts/SLICE.md)
  — compare checked access, bounds errors and preservation of borrowed access.
- [Range](INTEGER_SEMANTICS.md#range-compatibility) — revisit `step(0)`
  and duplicate `try_*` APIs. Separate a failed input condition from an
  iterator preparation failure that valid arguments cannot rule out.
- [Type inference](../../../../what/concepts/TYPE_INFERENCE.md#inference-boundaries)
  and [static checking](../../../../what/TYPE_SYSTEM.md#checking-a-program)
  — verify local context, ambiguity and termination. Leave general
  [refinement types](../deferrable/REFINEMENT_TYPES.md) outside this review.
- [Contracts](../../../../what/concepts/CONTRACTS.md) and
  [error handling](../../../../what/concepts/ERROR_HANDLING.md) — distinguish
  admission, assertions, body errors, matching and propagation.
- [Functions](FUNCTIONS.md) and [traits](../../../../what/concepts/TRAITS.md)
  — check contract visibility without assuming the proposed
  [EDR-098](../../../decision_records/architecture/EDR-098-trait-contract-unification.md).
- [Ownership](OWNERSHIP.md) — revisit evidence after mutation, moves on
  rejection and borrowed outputs when access rules change.
- [Contextual invocation](EXECUTION_CONTEXT_INVOCATION.md) — defer the timing
  of admission for delayed execution until immediate calls are settled.
- [Syntax](../../../syntax/CHECKED_APPLICATION_SYNTAX.md) — resume spelling
  after selection semantics. The compound `?(` operator was withdrawn.
  The single `?` proposal conflicts with propagation followed by invocation.
