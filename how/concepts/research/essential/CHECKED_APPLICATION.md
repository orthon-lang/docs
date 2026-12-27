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
| 4 | Agreed for review | [Which evidence is mandatory?](#minimum-static-evidence) Known values, enforced guarantees and stable control-flow facts with limited interval reasoning. |
| 5 | Agreed for review | Preserve [evaluation order](#application-and-evaluation), [ownership on rejection](#ownership-on-rejection), [borrowed results](#borrowed-results) and [nested results](#nested-results). Error composition is explicit. |
| 6 | Agreed for review | [What contract survives abstraction?](#function-values-and-traits) B. Plain callbacks expose only checked application. Trait members preserve the full contract across modules and dispatch modes. |
| 7 | Current | [Does v0.1 require this rule?](#core-inclusion-for-v01) First [test one indexing contract](#one-indexing-contract) without a public `try_get`. Then assess the smallest rule that passes. |

**Exit criteria for this research review**

- [x] Specify a result type or diagnostic for every selection case in
      question 3, including what changes when a guard is added or removed.
      Optimization must leave each outcome unchanged.
- [x] Demonstrate an admitted call, a required static rejection and a
      checked failure. Account for state changes, ownership and body errors.
- [x] Show that a caller cannot bypass a condition through a function value
      or change trait membership by supplying different values.
- [ ] Compare proven and fallible access with one public `@get`. Specify
      what changes for an unannotated access, an invalid index and a direct match.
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

**Question 5 — eight invariants agreed for immediate calls.** The following pseudocode
assumes that `readA()` and `readB()` each log a read and return an integer.
Treat each line as a separate program.

```text
let r = divide(readA(), readB())       // read A, read B, test b, run body only if admitted
let s = divide(readA(), 0)             // read A, then Error(DivisionByZero)
let t: Int = divide(readA(), 0)        // static rejection, no execution
```

**Before execution.** Resolve the declaration, bind argument positions
and select the application rule. Check types, access, effects and bounds.
For ordinary application, require proof for the inputs as they will reach
the body, accounting for effects of argument evaluation. Failure to prove
admission rejects the program before any effects. Proof success cannot
select another overload.

1. Evaluate the callee or receiver first, then supplied arguments in
   [left-to-right source order](../../../../what/SEMANTIC_MODEL.md#evaluation),
   including named arguments.
2. Evaluate each reached argument exactly once. An early exit through
   `?` skips the remaining arguments and the call.
3. Check admission after binding the arguments, immediately before body
   entry. Ordinary application already has proof.
4. Check recoverable conditions in declaration order. Stop at the first
   failure and construct only its error.
5. On rejection return `Error(e)` without executing the body.
6. On admission execute the body exactly once using the same bound inputs.
7. Preserve completed argument effects even when rejection is known statically.
8. Optimization must preserve observable behavior, including evaluation
   order, effects and the selected result type.

**Still under review.** For omitted parameters, evaluate
[call-time defaults](../../../decision_records/architecture/EDR-065-named-and-optional-parameters.md)
after supplied arguments in parameter declaration order. See
[nested results](#nested-results) for recoverable failures after admission.
Admission does not catch system errors.

| Review case | Proposed observable outcome |
|---|---|
| The first argument propagates an error with `?`. | The caller exits before the second argument, admission or the body. |
| Both recoverable conditions would fail. | Only the first condition and its error constructor run. |
| A resource moves into a call that rejects a later size argument. | The source stays moved. If the error carries no resource, ordinary cleanup releases it once. |
| Checked lookup returns a borrowed element. | A live successful borrow restricts conflicting access. An error containing only the index and length carries no borrow. |

Start with immediate [call](../../../../what/PRIMITIVE_BLOCKS.md#323-call).
The checked form can bind arguments, branch on admission and use the
existing call primitive on the successful branch only. This would add
a typing rule without requiring a second invocation primitive. Compare
the named form, a method and its operator spelling after desugaring.
Contextual invocation and the point at which it checks inputs remain open.

### Ownership on rejection

**Question 5 — agreed for review.** A completed move into an argument transfers
responsibility at argument evaluation. The source stays moved on both
paths. On rejection, an operation that promises recovery transfers the
resource into its declared [error payload](../../../../what/concepts/ERROR_HANDLING.md#core-result-type).
Otherwise the argument's owner performs ordinary
[cleanup](../../../../what/SEMANTIC_MODEL.md#lifetime) exactly once.

Pseudocode uses `$` to show transfers of a unique buffer. The
[transfer spelling](EXCLUSIVE_DECLARATIONS.md#amendment-boundary-and-checks)
remains under review.

```text
fn seal($buffer: Buffer, used: Int) -> Packet
    requires 0 <= used && used <= buffer.capacity
        else InvalidSize(used, $buffer)
    return Packet($buffer, used)

match seal($buffer, used) {
    Ok(packet)                         => send($packet)
    Error(InvalidSize(_, recovered))    => returnToPool($recovered)
}
// Reading the original buffer here is a static error on either path.
```

The predicate only observes the bound inputs. After it decides, exactly
one path can move the buffer onward. If recovery is promised for every
rejection, each reachable rejecting clause must return the resource.
The caller obtains a new owning binding by consuming the error. The
original binding never becomes valid again automatically.

| Boundary case | Proposed result |
|---|---|
| The contract declares only `InvalidSize(used)`. | The error owns no buffer. The moved argument is cleaned up on rejection. |
| `seal($buffer, readSize()?)` exits while reading the size. | Admission never ran. Clean up the already moved input. Evaluate the fallible size first in a separate statement to avoid moving before that decision. |
| The operation borrows a resource. | The caller remains the owner. See the [borrowed results proposal](#borrowed-results) for restrictions that can survive the call. |
| The body fails after admission. | Only the body's own contract can promise recovery at that point. |

An implicit rollback would make the source binding depend on the outcome,
including after storing or propagating a result. Automatically attaching
all inputs to every error would change E and retain unwanted resources.
Explicit recovery uses ordinary [ownership transfer](OWNERSHIP_TRANSFER.md)
and preserves `Result<R, E>`. Its cost is a payload-bearing error when a
caller needs to retry.

### Borrowed results

**Question 5 — agreed for review.** Suppose `header` borrows a buffer
and returns a shared [Span](../../../../what/concepts/SPAN.md) on success.
The rejection contains only a size. In this pseudocode, `inspect` retains
no view, `clear` needs exclusive access and no other borrows are active.

```text
match header(buffer, n) {
    Ok(view) => {
        inspect(view)
        // buffer.clear() would conflict with the named view here
    }
    Error(TooShort(size)) => {
        buffer.clear()                // allowed, size is independent
    }
}
buffer.clear()                        // allowed after either arm completes
```

Apply the [ordinary borrow rules](OWNERSHIP_BORROW_SCOPES.md) through
seven invariants.

1. **Lifetime.** A returned view cannot outlive its owner or permitted
   borrow scope. A temporary borrow covers every use during argument
   evaluation, admission, execution and cleanup.
2. **Wrapping.** Wrapping a view in `Result` preserves its source, access
   mode and lifetime limit.
3. **Before distinguishing variants.** A stored result must respect all
   possible source restrictions while it can contain the corresponding
   views. For example, reject `buffer.clear()` between
   `let r = header(buffer, n)` and a later use of `r`. The last read alone
   does not end a named borrow in the proposed lexical model.
4. **After a consuming match.** Check each arm against the dependencies
   its payload retains, including cleanup and any value passed onward.
   A named view restricts conflicting access through its lexical scope.
   An independent error leaves no restriction from the successful variant.
   A [borrowed match](../../../../what/concepts/PATTERN_MATCHING.md#binding-and-ownership)
   leaves the original result live and cannot discharge its restrictions.
5. **On propagation.** With `let view = header(buffer, n)?`, success carries
   the borrow into `view`. An error returned to the caller must satisfy
   the enclosing function's lifetime contract.
6. **Symmetry.** Both `Ok` and `Error` can carry borrowed views under
   the same rules. A moved buffer in an error is an owned payload.
7. **Static proof.** Reject any escape whose source, access or lifetime
   cannot be proved safe. Neither variant can return a view into a local
   buffer destroyed on exit.

| Change one condition | Expected outcome |
|---|---|
| Replace the independent size with a shared view in the error arm. | Reject clearing the buffer while that view is bound. |
| Return the matched view from the arm into an outer binding. | Preserve its dependency there if the owner and borrow scope permit the escape. Otherwise reject. |
| Replace the shared view with an exclusive view. | Also reject a competing read through the owner. |
| Read a named view for the last time before the end of its block. | Keep the restriction through block cleanup. Use a narrower block for earlier release. |

**Review dependency.** [Integer Semantics](INTEGER_SEMANTICS.md#indexing-compatibility)
uses last use for `Span`. The [Ownership review](OWNERSHIP_BORROW_SCOPES.md)
uses lexical boundaries for named views. Reconcile this difference before
convergence. Keep the same lifetime rule for a direct view and its checked
counterpart. [EDR-064](../../../decision_records/architecture/EDR-064-span.md)
requires a valid backing store under either choice.

### Nested results

**Question 5 — agreed for review.** Apply the same rule for every R.
When the body declares `R = Result<T, F>`, ordinary application yields
`Result<T, F>` with proof of admission. Checked application yields
`Result<Result<T, F>, E>`. The outer tag records whether the call was
admitted. Only the inner tag reports the outcome of an admitted body.

In this pseudocode a rejected destination returns the unsent packet.
A transport failure after admission can mean a lost acknowledgement.
Blindly retrying that case could duplicate a delivery.

```text
fn send($packet: Packet, address: String) -> Result<Receipt, TransportError>
    requires address != "" else Rejected($packet)
    return transmit($packet, address)

match send($packet, address) {
    Error(Rejected(unsent)) => keepForRetry($unsent)
    Ok(Error(failure))     => inspectDelivery(failure)
    Ok(Ok(receipt))        => record(receipt)
}
```

Check each case independently. Even a proven nonempty address cannot
guarantee delivery. With no expected type the outer layer remains present.
An expected `Result<Receipt, TransportError>` requires proof of admission.
An expected `Receipt` alone cannot remove either error obligation.

**Explicit composition.** Standard library operations may combine the
errors explicitly. No implicit flattening occurs, even when E and F
coincide. At an API boundary a caller may expose a single
[named sum](../../../../what/concepts/ALGEBRAIC_DATA_TYPES.md) for the
two errors. The following pseudocode consumes the stored result once.

```text
type SendError = Refused(Rejected) | Delivery(TransportError)

let outcome = send($packet, address)
let flat: Result<Receipt, SendError> = match outcome {
    Error(rejection) => Error(Refused($rejection))
    Ok(Error(f))     => Error(Delivery(f))
    Ok(Ok(receipt))  => Ok(receipt)
}
```

The conversion must preserve ownership and borrowing. A caller may also
choose a common error type that discards origin if its contract permits it.
When E and F coincide, the existing [result combinator](../../../../what/concepts/ERROR_HANDLING.md#result-combinators)
`outcome.and_then(identity)` suffices with a suitable identity function.
Implicit flattening would lose provenance in that case or require an
extra generated sum. It would also change the generic call rule when R
happens to specialize to a result.

One [propagation](../../../../what/concepts/ERROR_HANDLING.md#named-function-equivalents)
step on a stored checked outcome returns the inner result on admission
and propagates only the outer error to a compatible caller. It never
unwraps both layers. No new operator or implicit error conversion is proposed.

### Function values and traits

**Question 6 — B agreed for review.** Choose the application rule from the
statically visible interface. A caller can request R on proof only where
the declaration or trait member exposes the recoverable condition and its
typed rejection. Knowledge of a concrete implementation through inlining,
specialization or dispatch analysis grants no additional permission.

#### Plain function values

The following pseudocode assumes a uniquely resolved declaration of
`divide`. Each assignment is a separate case.

```text
let f = divide
let checked: (Int, Int) -> Result<Int, DivisionByZero> = divide
let unsafe: (Int, Int) -> Int = divide                     // reject

let r = f(12, 3)                                         // Result<Int, DivisionByZero>
let q: Int = f(12, 3)                                    // reject
let rejected = f(12, 0)                                  // Error(DivisionByZero)
```

Taking a recoverable operation as a plain function value exposes only
its checked application. For this example the meaning is
equivalent to a forwarding lambda accepting two integers and returning
`divide(a, b)` with an explicit `Result<Int, DivisionByZero>` result.
Taking the value runs no predicate. Each invocation enforces admission
once. The callback already returns the checked result, so invoking it
adds no further wrapper. Keep any nesting due to failures of the body.

Passing, returning or storing that value across a module boundary keeps
the same callable type. The callback type exposes the possible error but
does not state which inputs exclude it. Even a guard on the divisor cannot
unwrap its result. Reject an assignment to a plain total function type
at the boundary. A later caller could otherwise pass zero. Preserve access
modes, effects and borrow dependencies or reject the conversion if the
target cannot express them.

#### Trait members

Use an existing nominal trait when clients need both application rules.
This pseudocode shows the contract of one member and calls through it.

```text
trait Divider
    fn divide(self, a: Int, b: Int) -> Int
        requires b != 0 else DivisionByZero

let r = d.divide(a, b)                                   // Result<Int, DivisionByZero>
if b != 0 {
    let q: Int = d.divide(a, b)                          // proven
}
let bad: Int = d.divide(a, 0)                            // reject
```

Extend [unchanged precondition inheritance](../../../../what/concepts/CONTRACTS.md#inheritance-of-conditions)
to the entire recoverable clause, including clause order, error type,
payload construction and resource recovery. The implementation supplies
the body once. It cannot add a private restriction, replace the rejection
or attach a recoverable failure to a member promising an unconditional R.
There is no second trait member. The value of b never changes conformance.

Check the three calls above with a concrete receiver implementing the
member, a generic receiver bounded by `Divider` and a `dyn Divider`
receiver where [dynamic dispatch](../../../../what/concepts/TRAITS.md#static-vs-dynamic-dispatch)
is supported. All must agree even in a client module without the body.
Taking the bound member as a plain callback exposes only the checked
application, just as for a free function.

**Cost and version boundary.** A plain callback loses proof-based access
to R. Keeping both modes through arbitrary function parameters would
require expressing the condition in their interfaces and defining contract
compatibility. [Higher-order contracts](../../../../what/concepts/CONTRACTS.md#open-questions)
are deferred to v0.2. A bound on an ordinary receiver type already has
a visible member signature. The proposal assumes neither contract bounds
on function values nor acceptance of [EDR-098](../../../decision_records/architecture/EDR-098-trait-contract-unification.md).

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

**Question 4 — agreed minimum for the v0.1 review.** For an immediate call expecting R,
substitute the bound arguments into the declared condition. Require a
local proof from the following sources. An operation without a recoverable
condition keeps its existing call rules.

| Source | Minimum for review | Example |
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
  a read will succeed. Compare [nested results](#nested-results) with
  explicit composition at the caller's boundary.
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

## Core inclusion for v0.1

**Question 7 — open.** The original removal test below suggested deferral
because it allowed two public entry points. That assumption misses the
primary indexing goal. Sharing a body still leaves every collection author
responsible for keeping two public contracts consistent.

### One indexing contract

Use a collection of integers and a single scalar `@get` member. Its
recoverable condition is `1 <= i <= len(items)`. Rejection carries the
index and the length used for that check. Preserve [indexing equivalence](../../../../what/concepts/INDEXING.md)
in each mode. The following independent cases are pseudocode for C.
`checked_apply` denotes the [application rule](../../../syntax/CHECKED_APPLICATION_SYNTAX.md#candidates)
at the immediate call site. It selects the member before invoking it.

```text
if 1 <= i <= len(items) {
    let x = items[i]                    // Int
    let y = items@get(i)                // Int
}
let bad = items[0]                      // reject at compile time
let r = checked_apply(items@get, 0)     // Error(IndexOutOfBounds(0, len(items)))
match checked_apply(items@get, i) {
    case Ok(value) => use(value)
    case Error(IndexOutOfBounds(index, length)) => report(index, length)
}
```

| Option | Unannotated access under a valid guard | Unknown index without a guard | Cost |
|---|---|---|---|
| A. Keep the [integer draft](INTEGER_SEMANTICS.md#indexing-compatibility) | Element | Ordinary access rejected. Use a separate fallible operation. | A public `try_get` remains even if the body is shared. |
| B. Apply question 3 uniformly | `Result` | `Result` | One member and direct `match items[i]`. A caller wanting the element must supply its expected type. Known bad indices yield errors as values by default. |
| C. Default to ordinary application and request checking explicitly | Element | Ordinary access rejected. Request checking on the same member. | One member. A direct match on admission needs an explicit checked operand. Revisit question 3. |
| D. Let each contract declare its default | Element for an ordinary-default member | Depends on the declared default | One member. Defaults become a public compatibility and trait inheritance obligation. |

**Proposal for discussion — C.** Change only the missing-context default
for immediate recoverable calls. Keep an independently expected R as a
proof obligation and an expected `Result<R, E>` as a request for checking.
An explicit checked application always produces `Result<R, E>` even in
a guard. Missing proof never switches modes. Match arms do not select
the operand type. A plain callback from question 6 still returns its
declared result. For borrowed elements, apply the same access and lifetime
rules as ordinary access. A possible shrink invalidates the old upper bound.

Apply C equally to `12 / 3` and its named equivalent. Both yield `Int`.
Ordinary division by zero is rejected, while `checked_apply(divide, 12, 0)`
returns the typed error. No special rule for operators is needed.
Question 3 remains the baseline until the author approves a revision.
If revised, update its examples, direct matching, propagation and the
syntax comparison before closing question 7.

### Removal test

| Case | Smaller alternative | Cost of removing the rule |
|---|---|---|
| Integer division | Keep the [proposed proof requirement](INTEGER_SEMANTICS.md#working-hypothesis) for ordinary division. A fallible function checks the divisor and delegates to the same arithmetic under the guard. | Two public contracts must agree on the domain. The caller chooses the entry point. |
| Indexed access | Keep `a[i]` equivalent to `a@get(i)`. A [separate checked access](INTEGER_SEMANTICS.md#indexing-compatibility) tests the current bounds and returns the same access mode on success. | The two paths must agree on the collection state, borrow and bounds. A stale proof cannot justify either access. |
| Bounded buffer | A single method returning `Result` checks capacity before mutation and can return a moved resource in the error. | Even a caller that proves sufficient capacity must handle the result or use a second interface. |

The first two alternatives rely on operation-specific proof rules under
research. A library alone cannot enforce those rules. Each alternative
keeps one implementation of the successful operation and a typed failure.
The strongest case for inclusion is avoiding repeated rules. If several
operations need the same two modes, compare the cost of their separate
proof rules with the cost of one general rule for calls and callbacks.

**Compatibility test.** Assume `divide` is the named equivalent of `/`.
Apply [the same semantics](../../../DESIGN_PRINCIPLES.md#named-before-symbolic)
to both spellings. Each row is independent pseudocode.

| Expression | Integer Semantics draft | One recoverable contract under question 3 |
|---|---|---|
| `let q: Int = 12 / 3` | `Int` | `Int` |
| `let q = 12 / 3` | `Int` | `Result<Int, DivisionByZero>` containing `Ok(4)` |
| `let q = 12 / 0` | Static rejection | `Result<Int, DivisionByZero>` containing `Error(DivisionByZero)` |

Giving only the operator an implicit expectation of `Int` would break
equivalence. Keeping the ordinary operator and its named form together
with a separate fallible entry point preserves the integer draft but
forgoes the single public contract. The same test applies to an
unannotated `a[i]` and its [named form](../../../../what/concepts/INDEXING.md).

**Layer and reconsideration.** Under the [core inclusion filter](../../../architecture/CORE_INCLUSION_FILTER.md#filter-rule),
binding arguments once, branching, invoking the existing [call](../../../../what/PRIMITIVE_BLOCKS.md#323-call)
and constructing a result require no new primitive. The distinctive
language guarantee is that one visible contract determines both call
types, required evidence and rejection across dispatch boundaries.
A library cannot supply this guarantee for an arbitrary declaration.

Reconsider inclusion during Phase 04.5 if removing the rule breaks a
required [minimum type system](../../../../what/TYPE_SYSTEM.md#proposed-minimum-for-v01)
scenario or if a single public contract for both applications becomes
a release requirement. Before adoption, reconcile operator equivalence,
explicit fallibility and inheritance of the recoverable clause. Preserve
the [borrow checks](#borrowed-results) for both paths.

## Open questions

Resume at [question 7 — one indexing contract](#one-indexing-contract) in the
[review queue](#review-scope-and-progress).
[EDR-020](../../../decision_records/architecture/EDR-020-error-handling.md)
expects a fallible function to declare `Result` in its signature. With
`-> R`, only the recoverable clause exposes the admission error. Before
adoption, determine whether EDR-020 distinguishes failure of admission
from failure of the body.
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
- [Conditional return](../../../syntax/CONDITIONAL_RETURN_SYNTAX.md) —
  `return 0 if b == 0` should preserve the continuing path of the expanded
  guard. Its spelling is independent of the accepted review direction on evidence.
- [Syntax](../../../syntax/CHECKED_APPLICATION_SYNTAX.md) — resume spelling
  after selection semantics. The compound `?(` operator was withdrawn.
  The single `?` proposal conflicts with propagation followed by invocation.
