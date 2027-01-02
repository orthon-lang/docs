# Checked Application

> **Status — Reopened for v0.1 research.** The [single declared result](#single-declared-result)
> replaces the two application rules. The earlier reviews and teach-backs
> below document the previous proposal. Revalidate affected decisions
> before formal amendments or the Phase 04.5 removal test.
> Use the [concept template](../../../templates/_concept.md) for design review.

## Problem

### Single declared result

**LOCKED for research.** An operation with recoverable preconditions
declares one complete result type `Result<T, E>`. Every call has that type.
Static proof of the `Ok` variant permits safe extraction of `T`. An expected
type alone supplies no proof. Direct matching consumes the same result.
Keep one declaration and one implementation.

For constrained constructors, [EDR-080](../../../decision_records/architecture/EDR-080-constrained-types.md#key-semantic-rules) adopts this rule. `let r = Age(42)` keeps the declared result. In `let a: Age = Age(42)`, the known value proves success and permits extraction. The remaining questions below concern the general call rule.

**Reopened questions in order**

1. **LOCKED for research — option C.** Satisfying all `requires` clauses
   guarantees admission and an outer `Ok` on normal return. The first
   failed clause produces the outer `Error` and skips the body. Proof
   justifies extracting exactly one layer. For division this yields
   `Int`. For a read whose body returns `Result<Bytes, IOError>`, a
   nonempty path still permits `Ok(Error(ioError))`.
2. **LOCKED for research.** One ordered group of preconditions contributes
   exactly one outer `Result<R, E>`. All rejection expressions must have
   the same type `E`. Distinct causes can use variants of one sum type.
   Keep the body result `R` intact. For `R = Result<T, F>`, the full type
   is `Result<Result<T, F>, E>` even when `E` and `F` coincide.
3. **LOCKED for research.** An unannotated binding retains `Result<T, E>`
   even with proof of `Ok`. Preserve the original value when it fits.
   Automatically extract one layer only when the context independently
   requires an unambiguous `T` and static facts prove `Ok`. Preserve the
   usual access and ownership rules.
   **Next.** Test `x + 10` and `10 + x` under trait dispatch, including
   a direct implementation for the original operand types. Then test
   indexing, plain callbacks and trait members across module boundaries.
4. Recheck EDR-056 and whether EDR-020 still needs an amendment. Repeat
   the summary and teach-back before formal review. Route
   [declaration shorthand](../../../syntax/CHECKED_APPLICATION_SYNTAX.md#declaration)
   to Phase 5.

**Exit criterion.** Callers can determine the full result and justify each
extraction from the public contract and stable facts alone, including
when admission succeeds but execution can fail.

Consider division with a nonzero divisor. A caller inside a guarded branch
already has evidence. A caller processing external input needs a value
describing rejection. Both want the same quotient for the same valid
operands. Two public functions can share a body, but their signatures,
predicates, documentation and trait requirements can still drift.

The motivating case is [indexed access](INTEGER_SEMANTICS.md#indexing-compatibility).
One public `@get` must support both proven and checked access without a
second `try_get` member. A shared implementation alone would still leave
two public contracts. Slices, conversions and user-defined operations
provide further comparison cases.

## Review scope and progress

The remaining sections record the previous two-rule proposal and its
compatibility work. The [reopened queue](#single-declared-result) takes precedence.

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
| 3 | Agreed for review | [Which rule applies without an expected type?](#one-call-form-under-review) C replaces B after question 7.1. Require proof for ordinary calls. Request checking explicitly or through the exact expected checked result. |
| 4 | Agreed for review | [Which evidence is mandatory?](#minimum-static-evidence) Known values, enforced guarantees and stable control-flow facts with limited interval reasoning. |
| 5 | Agreed for review | Preserve [evaluation order](#application-and-evaluation), [ownership on rejection](#ownership-on-rejection), [borrowed results](#borrowed-results) and [nested results](#nested-results). Error composition is explicit. |
| 6 | Agreed for review | [What contract survives abstraction?](#function-values-and-traits) B. Plain callbacks expose only checked application. Trait members preserve the full contract across modules and dispatch modes. |
| 7 | Agreed for review | [Does v0.1 require this rule?](#core-inclusion-for-v01) Include it under application and compatibility in the proposed mandatory core. Repeat the [removal test](#removal-test) in Phase 04.5. |

**Exit criteria for this research review**

- [x] Specify a result type or diagnostic for every selection case in
      question 3, including what changes when a guard is added or removed.
      Optimization must leave each outcome unchanged.
- [x] Demonstrate an admitted call, a required static rejection and a
      checked failure. Account for state changes, ownership and body errors.
- [x] Show that a caller cannot bypass a condition through a function value
      or change trait membership by supplying different values.
- [x] Compare proven and fallible access with one public `@get`. Specify
      what changes for an unannotated access, an invalid index and a direct match.
- [x] Recommend retaining, revising, deferring or rejecting the mechanism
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
recoverable condition. See the [default error rule](#recoverable-preconditions-amendment-review)
for the proposed shorthand. The labels below the
declaration distinguish the two application rules.

```text
fn divide(a: Int, b: Int) -> Int
    requires b != 0 else DivisionByZero
    // Compute the quotient toward zero.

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

In the examples, `checked_apply` marks a checked request on one immediate
call. It is [pseudocode](../../../syntax/CHECKED_APPLICATION_SYNTAX.md#candidates).
It neither evaluates the call first nor converts the callee to a callback.

### Application and evaluation

**Question 5 — eight invariants agreed for immediate calls.** The following pseudocode
assumes that `readA()` and `readB()` each log a read and return an integer.
Treat each line as a separate program.

```text
let r = checked_apply(divide, readA(), readB())  // read A, read B, then test b
let s = checked_apply(divide, readA(), 0)        // read A, then Error(DivisionByZero)
let t = divide(readA(), 0)                       // static rejection, no execution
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

Pseudocode uses `$` to mark transfer from a named owner under
[EDR-113](../../../decision_records/architecture/EDR-113-explicit-receiver-and-parameter-access-modes.md).

```text
fn seal($buffer: Buffer, used: Int) -> Packet
    requires 0 <= used && used <= buffer.capacity
        else InvalidSize(used, $buffer)
    return Packet($buffer, used)

match checked_apply(seal, $buffer, used) {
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
| `checked_apply(seal, $buffer, readSize()?)` exits while reading the size. | Admission never ran. Clean up the already moved input. Evaluate the fallible size first in a separate statement to avoid moving before that decision. |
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
match checked_apply(header, buffer, n) {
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
   `let r = checked_apply(header, buffer, n)` and a later use of `r`. The last read alone
   does not end a named borrow in the proposed lexical model.
4. **After a consuming match.** Check each arm against the dependencies
   its payload retains, including cleanup and any value passed onward.
   A named view restricts conflicting access through its lexical scope.
   An independent error leaves no restriction from the successful variant.
   A [borrowed match](../../../../what/concepts/PATTERN_MATCHING.md#binding-and-ownership)
   leaves the original result live and cannot discharge its restrictions.
5. **On propagation.** With `let view = checked_apply(header, buffer, n)?`, success carries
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

**Aligned for v0.1 research.** [Integer Semantics](INTEGER_SEMANTICS.md#indexing-compatibility)
and the [Ownership review](OWNERSHIP_BORROW_SCOPES.md) use lexical scope
for named views. A temporary borrow ends when the operation using it
finishes if no dependency survives. Direct and checked views follow the
same rule. [EDR-064](../../../decision_records/architecture/EDR-064-span.md)
requires valid backing storage throughout the borrow.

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

match checked_apply(send, $packet, address) {
    Error(Rejected(unsent)) => keepForRetry($unsent)
    Ok(Error(failure))     => inspectDelivery(failure)
    Ok(Ok(receipt))        => record(receipt)
}
```

Check each case independently. Even a proven nonempty address cannot
guarantee delivery. An unmarked call with no expected type requires
admission proof and yields only the body result. Expecting exactly
`Result<Receipt, TransportError>` also selects ordinary application.
Only an explicit checked request or an expectation of the entire nested
type adds the outer layer.
An expected `Receipt` alone cannot remove either error obligation.

**Explicit composition.** Standard library operations may combine the
errors explicitly. No implicit flattening occurs, even when E and F
coincide. At an API boundary a caller may expose a single
[named sum](../../../../what/concepts/ALGEBRAIC_DATA_TYPES.md) for the
two errors. The following pseudocode consumes the stored result once.

```text
type SendError = Refused(Rejected) | Delivery(TransportError)

let outcome = checked_apply(send, $packet, address)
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

let r = checked_apply(d.divide, a, b)                    // Result<Int, DivisionByZero>
if b != 0 {
    let q = d.divide(a, b)                               // Int, proven
}
let bad: Int = d.divide(a, 0)                            // reject
```

**Amendment review, option A — LOCKED for research.** Extend
[unchanged precondition inheritance](../../../../what/concepts/CONTRACTS.md#inheritance-of-conditions)
to the full recoverable contract in v0.1.

1. The trait alone declares admission for its member.
2. Implementations inherit the clauses automatically without restating them.
3. Implementations cannot strengthen, weaken, add or remove conditions.
   Even weakening can turn a promised rejection into success.
4. Preserve clause order, the fixed error type and the construction of
   each error value. An implementation cannot replace the default
   `PreconditionViolation` with a more specific error.
5. Preserve ownership, resource recovery and borrowing guarantees.
6. After type substitution, concrete, generic and supported dynamic calls
   expose the same contract.
7. Implementations supply the body and may add postconditions under the
   existing inheritance rules.

There is no second trait member. The value of b never changes conformance.
Defer using an associated type to vary admission errors until the trait
can guarantee payload construction and a known checked type across dispatch.
These rules apply independently of the [open keyword choice](../../../syntax/CHECKED_APPLICATION_SYNTAX.md#declaration).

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

**Question 3 — C agreed in question 7.1.** An unmarked immediate
application with no expected type is ordinary. A missing proof produces
a diagnostic. It never makes the compiler try a different result type.
Each line below is an independent pseudocode case.

```text
let q = divide(12, 3)                              // Int
let bad = divide(12, 0)                            // reject, condition false
let unknown = divide(a, b)                         // reject without proof
let r: Result<Int, DivisionByZero> = divide(a, b)   // checked
let rejected = checked_apply(divide, 12, 0)        // Error(DivisionByZero)
if b != 0 {
    let value = divide(a, b)                       // Int
    let safe = checked_apply(divide, a, b)         // Ok(value)
}
```

| Request after resolving the operation | Rule | Obligation |
|---|---|---|
| Unmarked, no expected type or exact R | Ordinary | Prove P and yield R. Reject both missing and refuted evidence. |
| Unmarked, exact expected `Result<R, E>` | Checked | Check P and yield `Result<R, E>`, even with a proof. |
| Explicit checked application | Checked | Yield `Result<R, E>`. Reject an incompatible expectation of R. |

Resolve the operation and its types independently of proof. Compare the
entire expected type, including [nested results](#nested-results). An
unresolved type variable alone cannot request checking. Use existing
[local inference](../../../../what/concepts/TYPE_INFERENCE.md#inference-boundaries)
and require clarification for ambiguity. Never infer the mode from a
later use, unwrap a stored result or retry an overload after proof fails.

The next cases assume a compatible enclosing error type for propagation.

```text
match checked_apply(divide, a, b) {
    case Ok(value) => print(value)
    case Error(DivisionByZero) => print("Invalid divisor")
}
let value = checked_apply(divide, a, b)?           // propagate rejection
```

Type the operand before inspecting [match arms](../../../../what/concepts/PATTERN_MATCHING.md#match-expression).
Neither matching nor postfix `?` requests checked application. Removing
a guard can invalidate an ordinary call but cannot change its type.
The checked cases above remain valid inside and outside the guard.

**Alternatives.** Selecting by proof would let an added guard change the
type of an existing expression. The previous checked default kept types
stable but wrapped even a proven unannotated index and returned a value
for ordinary division by zero. [Question 7.1](#one-indexing-contract)
retains stability at the cost of an explicit request for direct matching.

### Minimum static evidence

**Question 4 — agreed minimum for the v0.1 review.** For ordinary application,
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

The following pseudocode contrasts three ordinary calls with an explicit
check. Assume `b` can be reassigned and `readInt()` returns an unknown integer.

```text
let known: Int = divide(a, 3)           // proven
if b > 0 {
    let guarded: Int = divide(a, b)     // proven
    b = readInt()
    let stale: Int = divide(a, b)       // reject, evidence expired
    let checked = checked_apply(divide, a, b)  // Result<Int, DivisionByZero>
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
  failures of the body in its result. The proposed [EDR-020 amendment](#explicit-fallibility)
  exposes admission separately in the signature.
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

**Question 7 — agreed for review.** Include the two
application rules for immediate calls with a declared recoverable condition
in the proposed [v0.1 minimum](../../../../what/TYPE_SYSTEM.md#proposed-minimum-for-v01).
This decision assumes the same guarantee for a user-defined
collection as for a built-in one. One public member must support both
proven access and typed rejection without a second declaration.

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
let a: Result<Int, IndexOutOfBounds> = items[i]
let b: Result<Int, IndexOutOfBounds> = items@get(i)
let unknown = items[i]                  // reject without current bounds evidence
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
| B. Former checked default | `Result` | `Result` | One member and direct `match items[i]`. A caller wanting the element must supply its expected type. Known bad indices yield errors as values by default. |
| C. Default to ordinary application and request checking explicitly | Element | Ordinary access rejected. Request checking on the same member. | One member. A direct match on admission needs an explicit checked operand. This replaces the former default. |
| D. Let each contract declare its default | Element for an ordinary-default member | Depends on the declared default | One member. Defaults become a public compatibility and trait inheritance obligation. |

**Question 7.1 — C agreed for review.** The [revised selection rule](#one-call-form-under-review)
applies equally to a named operation and its symbolic form. Both annotated
accesses above request checking on the same member. For a borrowed element,
preserve its access mode and lifetime in the successful variant. A possible
shrink invalidates the old upper bound. Ordinary access then needs fresh
evidence, while checked access tests the current length once.

### Removal test

| Case | Smaller alternative | Cost of removing the rule |
|---|---|---|
| Integer division | Keep the [proposed proof requirement](INTEGER_SEMANTICS.md#working-hypothesis) for ordinary division. A fallible function checks the divisor and delegates to the same arithmetic under the guard. | Two public contracts must agree on the domain. The caller chooses the entry point. |
| Indexed access | Keep `a[i]` equivalent to `a@get(i)`. A [separate checked access](INTEGER_SEMANTICS.md#indexing-compatibility) tests the current bounds and returns the same access mode on success. | The two paths must agree on the collection state, borrow and bounds. A stale proof cannot justify either access. |
| Bounded buffer | A single method returning `Result` checks capacity before mutation and can return a moved resource in the error. | Even a caller that proves sufficient capacity must handle the result or use a second interface. |

The earlier recommendation to defer allowed two public entry points.
That alternative preserves safety but fails the one-member requirement.
Even a default trait implementation of `try_get` adds a public member.
Giving only `@get` two modes would need a special typing rule for indexing
and leave division and user-defined operations without the same guarantee.
A library helper can check a particular collection before ordinary access.
It cannot derive the rejection payload and proof obligation from an
arbitrary member across modules without a visible contract. A single
`Result`-returning member also falls short. Even a proven access still
returns a result that the caller must handle.

**Compatibility test.** Assume `divide` is the [named equivalent](../../../DESIGN_PRINCIPLES.md#named-before-symbolic)
of `/`. Compare independent pseudocode cases under C.

| Symbolic form | Named form | Outcome for both |
|---|---|---|
| `let q = 12 / 3` | `let q = divide(12, 3)` | `Int` |
| `let q = 12 / 0` | `let q = divide(12, 0)` | Static rejection |
| `let q = a / b` | `let q = divide(a, b)` | Reject without proof that b is nonzero |
| `let r: Result<Int, DivisionByZero> = 12 / 0` | `let r: Result<Int, DivisionByZero> = divide(12, 0)` | Checked rejection with `DivisionByZero` |

The first three cases preserve the integer draft for ordinary division.
The last extends that draft by making an exact checked expectation an
explicit request. A bare `12 / 0` remains invalid. Apply the same distinction
to scalar indexing. The integer review still owns changes to its draft.

### Proposed minimum and limits

Under the [core inclusion filter](../../../architecture/CORE_INCLUSION_FILTER.md#filter-rule),
evaluate inputs once, branch on admission, invoke the existing
[call](../../../../what/PRIMITIVE_BLOCKS.md#323-call) on success and construct the
result. This decomposition needs no new execution primitive. The language
must define which immediate calls are legal and which result they produce.

- Require a visible recoverable clause with a decidable predicate and typed
  rejection. Keep ordinary assertion contracts unchanged.
- Use the [selection rule](#one-call-form-under-review) and [minimum evidence](#minimum-static-evidence)
  before optimization. Enforce [evaluation order](#application-and-evaluation),
  ownership, borrows and nested results in either mode.
- Preserve both modes on a declared trait member. A plain [callback](#plain-function-values)
  exposes only checked application. A proof cannot change conformance.

Leave error combination to the library. Keep general proof search,
higher-order contracts and delayed invocation outside this minimum.
The rule addresses admission only. Failure to allocate an iterator
buffer after valid input still belongs to the body.

### Phase 04.5 minimality check

Use a user-defined collection through a generic bound in a client module
that sees only the single public `@get` contract. Repeat the following
cases after removing the proposed rule.

| Case | Required outcome |
|---|---|
| Guard establishes current bounds | Unannotated ordinary access yields the element with its declared access mode. |
| A possible shrink invalidates the upper bound | Reject ordinary access without renewed evidence. Never switch it to a checked call. |
| A checked request supplies index zero | Return `IndexOutOfBounds` with zero and the length observed at the check. Skip the body. |
| Checked access succeeds with a borrowed element | Preserve the source and lifetime. Reject an escape that ordinary access would reject. |

Record the smallest alternative, its dependencies and the public contracts
that would need rewriting if the rule were deferred. Reopen inclusion if
a smaller mechanism preserves all four outcomes with one member, if a
dependency cannot fit the proposed minimum or if the single-contract
requirement changes. No release grade is assigned by this review.

### Teach-back

The author confirmed the decision summary and its assumptions. The
explanation connected evidence from a type or a guard to ordinary
division and described requesting a checked result on the same operation.
This preserves the original goal of one public `@get` without `try_get`.

**Teach-back completed.** The author distinguished a rejected ordinary
call from a valid checked call for a divisor known only at runtime.
Under the [selection rule](#one-call-form-under-review), the compiler
knows the ordinary result type `Int` but rejects `let x = divide(12, b)`
without proof of `b != 0`. An exact expectation of
`Result<Int, DivisionByZero>` selects checked application. If the input
is zero, the check returns `Error(DivisionByZero)` as a value and skips
the division body. No exception is raised.

## Recoverable preconditions amendment review

This review prepares changes to [EDR-056](../../../decision_records/architecture/EDR-056-contracts.md)
and [EDR-020](../../../decision_records/architecture/EDR-020-error-handling.md).
The [accepted rules](#boundaries-with-accepted-rules) remain in force until
formal amendment.

1. **LOCKED for research — option C.** In the v0.1 proposal every operation
   precondition specifies a typed rejection, illustrated by `requires P else e`.
   Drop assertion-only preconditions. Use parameter types for
   guarantees they can express. This leaves no general way to demand
   proof-only admission for arbitrary relations between arguments.
   Postconditions and invariants retain their separate roles.
2. **LOCKED for research.** All preconditions of one operation share one
   admission error type `E`. The [first failed clause](#application-and-evaluation)
   selects a value of `E`. Proving some clauses keeps the checked result
   `Result<R, E>` unchanged. A shared sum type can distinguish causes.
   A custom error type may be reused. Referenced names must
   [resolve in scope](../../../architecture/NAME_RESOLUTION.md#name-resolution-invariants)
   before type checking.
3. **LOCKED for research — option C.** Restore the short spelling only as
   [shorthand](../../../syntax/CHECKED_APPLICATION_SYNTAX.md#declaration).
   Expand `requires P` to `requires P else PreconditionViolation` before
   checking the shared error type. This standard library error carries
   no payload. An omitted error and an explicit error of another type
   therefore conflict at declaration time. The caller cannot override
   the default by expecting a different result. For checked construction
   of a constrained type, [Integer Semantics](INTEGER_SEMANTICS.md#constrained-type-errors)
   retains the separate default `ConstraintViolation<T>`.
4. **LOCKED for research — option B.** Apply the six rules for
   [rejection expressions](#rejection-expressions). The spelling
   [remains open](../../../syntax/CHECKED_APPLICATION_SYNTAX.md#declaration).
5. **LOCKED for research — option A.** Apply the seven rules for
   [trait members](#trait-members). Keep the admission error fixed.
6. **LOCKED for research — option C.** Distinguish admission failure
   from execution failure under [explicit fallibility](#explicit-fallibility).

**Decision Summary Check confirmed. Teach-back completed.** The author
confirmed all six decisions and explained why a nonempty path permits
a read attempt while an I/O failure remains possible. With admission
proven, ordinary division yields `Int` and ordinary file reading yields
`Result<Bytes, IOError>`. A `let` binding preserves the declared result.

**Reopened.** Reassess these proposed amendments under the
[single declared result](#single-declared-result) before validation.

The review is complete when callers can determine the application type
and observable rejection from the public contract in every build, and
the required amendments and compatibility cases are identified.

### Explicit fallibility

Proposed amendment to EDR-020. Every expected failure crossing an
operation boundary must be visible in its public contract.

- **Admission failure.** Recoverable preconditions declare the rejection
  type `E` and how to construct it before body entry. Ordinary application
  requires proof and yields the declared `R`. Checked application yields
  `Result<R, E>` even with proof. No rejection executes the body.
- **Execution failure.** The declared return type `R` exposes expected
  failures of the admitted body. Admission proof never discharges them.
  When `R` is `Result<T, F>`, checked application preserves
  [both layers](#nested-results) as `Result<Result<T, F>, E>`, even if
  `E` and `F` coincide. Only explicit composition may combine them.

Keep compiler-enforced handling and the existing system error boundary.
Checked application neither catches system errors nor turns invariant
violations into recoverable rejections.

### Rejection expressions

In `requires P else e`, the following rules govern `e` regardless of
the eventual keyword.

1. **Type.** Construct a value of the shared `E`. Checked application
   supplies the outer `Error` variant.
2. **Purity.** Compute deterministically without external mutation,
   I/O or other observable side effects.
3. **Totality.** Construction must terminate without a secondary failure.
   In v0.1 compose literals, constants, accessible inputs and fields,
   direct product and sum construction, and operations with guaranteed
   termination and proven admissibility. Purity alone cannot justify an
   arbitrary helper call. Exclude propagation, traps and unproven recursion.
4. **Context.** For clause i, assume all earlier predicates hold and
   predicate i is false. Later predicates, body locals and the successful
   result supply no evidence or values.
5. **Ownership.** Allow explicit [resource recovery](#ownership-on-rejection)
   into the selected payload. Preserve ordinary move and
   [borrow restrictions](#borrowed-results). The predicate only observes.
6. **Evaluation.** Evaluate only the first failed clause's expression,
   exactly once. Successful admission evaluates none.

## Open questions

The [research queue](#review-scope-and-progress) has no remaining design
question for this round. The following work remains for language acceptance.
If an accepted rule must change, pause the affected variant for amendment.

| Area | What still needs agreement or evidence |
|---|---|
| [EDR-020](../../../decision_records/architecture/EDR-020-error-handling.md) and [contracts](#boundaries-with-accepted-rules) | Validate the proposed amendments and obtain human sign-off. Verify mandatory admission across build policies and preserve handling of body failures. |
| [Call typing](#one-call-form-under-review) and [traits](#function-values-and-traits) | Check ambiguous generic calls, overloads and exact nested result expectations. Verify inheritance of the entire clause, including payload and access obligations, through generic and dynamic dispatch across modules. |
| [Evaluation](#application-and-evaluation) | Settle the order of omitted argument defaults relative to supplied arguments and admission. Check effects and early exits. |
| [Integer Semantics](INTEGER_SEMANTICS.md#indexing-compatibility) | Reconcile separate fallible entry points with a single member. Check explicit result expectations on named and symbolic division, remainder, indexing and slices. Preserve diagnostics on ordinary calls and error payloads on checked calls. |
| [Borrowed results](#borrowed-results) | Verify the same lexical boundary for directly bound views and named checked success payloads. Test temporary views with and without a surviving dependency. |
| [Syntax queue](../../../syntax/README.md#decision-queue) | Choose the recoverable clause and explicit request spellings. Test direct matching and propagation. The [single `?` collision](../../../SYNTAX_EXCEPTIONS.md#active-entries) remains open. `checked_apply` is pseudocode. |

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
