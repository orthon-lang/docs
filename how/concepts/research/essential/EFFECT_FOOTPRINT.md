# Effect Footprint (Hypothesis)

> **⚠️ HYPOTHESIS — open design hypothesis, not an accepted concept.**
> Home: `how/concepts/research/essential/` — semantic bedrock tier.
> Registered in the `how/concepts/research/README.md` tier table (2026-08-17).
>
> **Last updated:** 2026-12-31
>
> **Related:** `EXCLUSIVE_DECLARATIONS.md`, `CLOSURE_CAPTURE.md` (EDR-081),
> `FRAME_CONDITIONS.md`, `IDENTITY_BASED_SAFETY.md`,
> `../../../../what/SEMANTIC_MODEL.md` § Mutation,
> `../../../../what/SEMANTIC_MODEL.md` § Ownership,
> `OWNERSHIP_TRANSFER_OPERATOR.md`, `CONTRACTS.md` (EDR-056),
> `../../../../what/GLOSSARY.md`

## Declaring external effects

**E1 (Method Kinds D8) — LOCKED by the author, 2026-12-27.** Option A
uses one function declaration, `fn`, with a separate clause for external
effects. Parameter access, result type and external effects are independent.
[EDR-113](../../../decision_records/architecture/EDR-113-explicit-receiver-and-parameter-access-modes.md)
settled D1–D7. E1 records a research decision within this hypothesis.

Illustrative signatures only. The clause spelling is provisional.

```orthon
fn size(self) -> Int
fn append(~self, value: Byte)
fn save(self, path: String) effects io
```

`append` permits a write through the receiver. `save` borrows the receiver
for reading and declares I/O. The word `fn` alone makes no purity promise.
A separate `proc` would make effects visible earlier in a declaration but
would duplicate the clause. A binary distinction alone would hide which
effects are permitted. The author did not select a kind granting unspecified
effects. The [syntax queue](../../../syntax/README.md#decision-queue)
retains clause placement and spelling.

### External state and resources

**E2.1 — LOCKED by the author, 2026-12-28.** Option B counts both
observing and changing external state, including interaction with an
external resource. Passing a handle as an argument, storing it in a
field, capturing it or supplying it through a dependency slot leaves
the effect of the operation unchanged.

| Operation | What the caller needs to know |
|---|---|
| Compute elapsed time from two timestamps | Both inputs are ordinary data. |
| Read the current time from a supplied system clock | The result depends on external time even when the call writes nothing. |
| Write bytes into an existing in-memory buffer | The parameter mode covers the write to the buffer. |
| Write bytes through a supplied file handle | The same parameter mode can also accompany an external file write. |

Local computation, access to ordinary arguments within their modes and
ownership transfer alone introduce no external effect. Check any further
operations they trigger separately. Counting writes alone would hide clock
reads. Counting every parameter write would duplicate the access modes.
The [purity rules for contract expressions](../../../../what/concepts/CONTRACTS.md#contract-expressions)
also restrict mutation of caller state.

### Dynamic allocation

**Allocation case of E2.2 and E4 — LOCKED in this hypothesis.** The
computation contract tracks possible dynamic allocation as a distinct
resource effect, `alloc`. It can occur without observing or changing
external state under E2.1. The compiler may infer it automatically. A programmer
may explicitly restrict it, including ruling out dynamic allocation.
The compiler must check that restriction. Inference must respect the
[module's permitted effects](../../../../what/concepts/CONTEXT_LIMITED_MODULES.md).

For example, two computations can both return `Int`. One can use a
fixed amount of storage for a bounded sum. The other may need to grow
the representation of an exact product. Both retain the same result
type. The `alloc` effect describes a possibility, regardless of whether
a given invocation actually allocates. It gives no byte budget.
[Handling recoverable exhaustion](ALLOCATION_FAILURE_BOUNDARY.md#working-hypothesis)
is a separate obligation.

E3 covers omission. E4 covers how an importing client sees the bound.

### Effect compatibility

**E6.1 — LOCKED in this hypothesis, 2026-12-28.** Compare each operation
with its corresponding contract after substituting any bound parameters.

```text
Effects(implementation) ⊆ Effects(contract)
```

Each set is an upper bound on possible effects, including resource effects
such as `alloc`. An implementation can promise fewer effects. Adding an
effect outside the bound would break callers relying on its exclusion.
Requiring equality would discard stronger guarantees. Check [parameter
access](../../../../what/concepts/TRAITS.md#receiver-and-parameter-access),
results and other obligations independently.

| Contract for `next()` | Implementation bound | Effect check |
|---|---|---|
| `{alloc}` | `∅` | Pass |
| `{alloc}` | `{alloc}` | Pass |
| `{alloc}` | `{io}` or `{alloc, io}` | Reject the additional I/O |
| `∅` | `{alloc}` | Reject possible allocation |

### Iterator allocation through a trait

**E6.2 — LOCKED by the author in this hypothesis, 2026-12-28.** Option C
automatically associates an effect bound with each trait operation.
The compiler can infer how a generic function depends on the bounds of
the operations it calls. Programmers can constrain those bounds explicitly
without declaring a separate member such as `NextEffects`.

```orthon
# Pseudocode. Assume the iterator is already prepared.
trait Iterator<T>
    fn next(~self) -> Option<T>

fn first<T, I: Iterator<T>>(~items: I) -> Option<T>
    items@next()
```

The body of `first` calls only `@next()` and adds no effects. Its inferred
bound depends on the selected implementation of that operation.

```text
Effects(first<I>) = Effects(I.next)
```

When the consumer forbids dynamic allocation, a fixed-storage array
iterator with an empty bound passes. A bound containing `alloc` cannot
justify the same call on its own. Both iterators can still implement
the trait. Check [preparation and advancement](ALLOCATION_FAILURE_BOUNDARY.md#lazy-iteration)
separately. The result of `next()` remains `Option<T>`.

One fixed bound allowing `alloc` loses the array guarantee. Excluding
`alloc` from that bound rules out the growing implementation. Explicit
members analogous to [associated types](../../../../what/concepts/TRAITS.md#associated-types)
retain precision but require a name for each operation's effect set.
Automatic association requires the checker to preserve the dependency.
E6.3.1 covers the evidence available through generic bounds and `dyn`.

Test two ranges of the same type. A single bound for their shared
implementation cannot distinguish small bounds from bounds requiring
integer growth. Any more precise proof for a particular call needs its
own justification. Keep [Range conformance and the storage proof](INTEGER_SEMANTICS.md#collection-indices-and-lazy-ranges)
separate. The [conflict with accepted range guarantees](INTEGER_SEMANTICS.md#range-compatibility)
remains open.

### Omitted effect clauses

**E3 — LOCKED by the author in this hypothesis, 2026-12-29.** Option D
requires a function to declare its own external effects. Omitting the
clause grants none. The compiler may infer resource effects and dependencies
on the effects of supplied operations. Both remain part of the checked
contract and must satisfy explicit restrictions. The rule applies at
every visibility level.

```text
Effects(f) = DeclaredExternal(f) ∪ InferredResource(f) ∪ DependentEffects(f)
Omitted clause ⇒ DeclaredExternal(f) = ∅
```

| Body with no effect clause | Expected check |
|---|---|
| Square an exact integer whose representation may grow. | Allow inferred `alloc` where the resource limits permit it. |
| Call `items@next()` in `first` above. | Retain the dependency on `Effects(I.next)` under E6.2. |
| Add a file log to `first`, directly or through a fixed helper. | Reject the undeclared I/O even if a particular iterator also performs I/O. |
| Write to a file supplied as a concrete handle. | Require the known I/O effect under E2.1. |

The distinction depends on the contract of the operation. A generic
writer can forward the effect bound of its supplied write operation.
Passing data to a known file operation leaves its I/O obligation with
the calling function. Requiring an empty total bound would exclude
ordinary exact arithmetic and generic forwarding. Inferring every
external effect would allow a new log write without a declaration.

### Public effect contracts

**E4 — LOCKED by the author in this hypothesis, 2026-12-29.** Option C
exports a complete, checkable effect contract for each public operation.
The compiler includes inferred resource effects and preserves dependent
effects as expressions over public parameters and operations. Authors
can state explicit restrictions or an upper bound. The compiler checks
the implementation against those promises and exposes them to clients.

An importing client substitutes the supplied operations' public bounds
using [visible signatures](../../../../what/TYPE_SYSTEM.md#checking-a-program)
alone. It needs no access to the exporting module's implementation.
For the `first` example, compare two versions of the exported bound.

| Exported bound | Caller forbids allocation and `I.next` has bound `∅` | Same caller and `I.next` permits `alloc` |
|---|---|---|
| `Effects(I.next)` | Allow | Reject |
| `{alloc} ∪ Effects(I.next)` | Reject | Reject |

Adding a dynamic buffer to `first` can cause the second bound to replace
the first even when the source signature stays unchanged. A change to
the exported bound requires a compatibility check. Here the first caller
loses a guarantee. If the author explicitly fixed the original bound,
reject the new implementation for exceeding it under a valid substitution.

Manual repetition of all inferred effects would burden ordinary generic
code. Automatic export with explicit limits lets authors protect a stable
guarantee when an implementation changes.

Keep the [module's effect limits](../../../../what/concepts/CONTEXT_LIMITED_MODULES.md)
separate from the bound of each export. The physical layout of a
[module header file](../MODULE_HEADER_FILE.md) remains a separate hypothesis.

### Propagation through calls

**E5.1 — LOCKED by the author in this hypothesis, 2026-12-29.** Option B
propagates effects transitively through calls that may execute during the
current computation. Combine the effects of its own operations with the
visible bounds of those calls after substitution. Include the work of
[evaluating arguments](../../../../what/SEMANTIC_MODEL.md#evaluation).
The union records possibilities. Evaluation rules still determine order.

| Operation | Effect of a file logger on the current computation |
|---|---|
| Call the logger directly or through a fixed helper. | Include I/O and require its declaration under E3. |
| Invoke a supplied callback. | Retain the dependency on the callback. Substituting the logger contributes I/O. |
| Pass, store or return the logger without invoking it. | Preserve its invocation contract on the value. Account separately for any work needed to transfer or store it. |
| Build a lazy iterator that logs each element. | Keep the logger's I/O in the bound of the operation that requests an element. |

Check closure creation and invocation separately. Reading a clock before
capturing a timestamp contributes a clock effect to the creator. A closure
that only returns the captured timestamp can do so without reading the
clock again. A clock read inside the body contributes to the invocation
bound. The [capture notation](CLOSURE_CAPTURE.md#open-questions) remains open.

Charging every recipient for a callback's body would overstate the
effects of storage. Dropping its bound would let a later call escape
checking. Preserve that bound across [module boundaries](CHECKED_APPLICATION.md#function-values-and-traits)
and through [lazy iteration](ALLOCATION_FAILURE_BOUNDARY.md#lazy-iteration).

### Conditional execution

**E5.2 — LOCKED by the author in this hypothesis, 2026-12-29.** Option B
takes the union of effects on every potentially reachable path. Include
evaluation of guards and arguments wherever they can run. Exclude an
operation's contribution only when mandatory static rules prove it
unreachable. Keep the effect when evidence is insufficient.

Use the [local evidence model](CHECKED_APPLICATION.md#minimum-static-evidence)
for literals, required constant evaluation, enforced bounds and stable
control-flow facts. Discard facts that reassignment, aliases or intervening
calls can invalidate. Other static checks and diagnostics still apply to
unreachable code. [Optional optimizations](../../../../what/OPTIMIZATION_MODEL.md#classification)
cannot change admissibility or the exported contract.

| Case | Required effects |
|---|---|
| An unknown flag selects a file write or a network request. | Include both possibilities and any effects of evaluating the flag. |
| A literal false guard skips a log call. | The skipped call contributes no I/O. |
| Return when `x == 0`, then log only when the unchanged integer `x == 0`. | The earlier exit rules out the log call on the continuing path. |
| Compare `false && probe()` with `probe() && false`. | Only the second expression includes the effects of `probe`. Both results are false. |

Check a call against its visible bound. If `execute_if` exposes the
effects of its callback, `execute_if(false, log)` retains the logger's
I/O bound even when inlining would remove the call. Revisit public
effect predicates over argument values only if callers need that
distinction across module boundaries. E5.2 introduces no such predicates.

### Mutable captures

**E5.3 — LOCKED by the author in this hypothesis, 2026-12-29.** Option C
applies the [parameter access rules](../../../../what/SEMANTIC_MODEL.md#parameter-access-modes)
to the captured environment. Preserve the access required to invoke a
function value across callback and module boundaries, independently of
its external effects. The [explicit mutable capture rule](../../../../what/PRIMITIVE_BLOCKS.md#52-mutation-in-closures)
still applies.

| Counter used by the closure | Invocation contract |
|---|---|
| Owned exclusively by the closure | Updating the counter requires exclusive access to the environment. The update alone adds no external effect. |
| Borrowed exclusively from the caller | The same rule applies while the borrow is valid. Preserve the caller's ownership and the borrow's lifetime. |
| Independently accessible and mutable through a shared handle | Account for observing or changing external state under E2.1, even when the handle itself is immutable. |

Two successive calls can return different counts. The [purity check](../../../../what/concepts/CONTRACTS.md#contract-expressions)
excludes both mutating closures even if their external effect sets are
empty. A blanket mutation effect would duplicate exclusive access checks.
Exempting every explicit capture would hide external interactions such
as a write through a captured file handle.

[Capture and ownership transfer](CLOSURE_CAPTURE.md#capture-and-ownership-transfer)
asks whether capture can reuse the binding rules for `$param`. E5.3
leaves that mechanism open.

### Deferred execution

**E5.4.1 — LOCKED by the author in this hypothesis, 2026-12-29.** Option B
keeps a separate effect bound for each operation. Creating, transferring
or returning a value accounts for work that can run during that operation.
The public interface preserves the bounds of future operations on the
result under E4. No special effect for deferral is needed.

| Operation | Work contributing to its bound |
|---|---|
| Create and return a logger | Evaluate inputs, form the environment and open a file if the factory does so. |
| Invoke the returned logger | Include the file write and any other work the body can initiate. |
| Build a lazy chain and prepare an iterator | Account separately for construction and any work done by `@iter()`. Retain callback bounds for later requests. |
| Request an element with `@next()` | Combine the source request, reachable callbacks and the adapter's own work. |
| Collect the results | Include the requests the consumer may initiate and the cost of materialization, including possible `alloc`. |

For [lazy iteration](../../../../what/EXECUTION_MODEL.md#language-guarantees),
one request to `source.filter(p).map(f)` may read several inputs. If
every input fails the predicate, the source can still perform I/O before
returning `None`. Keep the effects of `f` in the static bound unless E5.2
rules out its invocation. Stopping after one result must preserve the
[requested prefix](INTEGER_SEMANTICS.md#collection-indices-and-lazy-ranges).
Charging all effects at construction would overstate the factory's work.
Charging only the final consumer would miss effects of preparation.

### Automatic cleanup

**E5.4.2 — LOCKED by the author in this hypothesis, 2026-12-30.** Option B
checks automatic destruction as an ordinary operation with its own effect
bound. On each reachable exit, include the effects of releasing resources
still owned by the scopes being left. A move transfers responsibility
without destroying the resource. Ending a borrow alone leaves the resource
with its owner. No separate `cleanup` effect is needed.

Consider an iterator that serves buffered data and closes a file on
destruction. Its close can require I/O even if no element is requested.

| Path | Contribution from automatic cleanup |
|---|---|
| A loop owns the iterator and finishes normally or exits via `break`. | Include the close when the iterator's scope ends. |
| A loop borrows an iterator from an enclosing scope and exits early. | Account for the loop's own temporaries. The enclosing owner retains responsibility for the iterator. |
| An iteration ends via `continue`. | Release iteration-local resources. The iterator survives. |
| A return or propagated error leaves several scopes. | Include cleanup in each exited scope, excluding resources transferred into the result or error. |
| Only one branch transfers the resource out. | Include the possible release on the other branch under E5.2. |

Under E3, a known file close requires a declared I/O effect. For a
generic operation that takes ownership of a value of type `T` and lets
it drop, infer and export the dependency on the destruction bound of
`T` under E4. Ignoring implicit calls could hide I/O. Requiring a manual
close on every exit would duplicate [scope-based lifetime](../../../../what/SEMANTIC_MODEL.md#lifetime)
and [resource lifecycle](../../../../what/EXECUTION_MODEL.md#resource-lifecycle)
rules. Apply the same reasoning to [ownership on rejection](CHECKED_APPLICATION.md#ownership-on-rejection).
Keep the [cleanup protocol and failure ordering](OWNERSHIP_RESOURCE_LIFECYCLE.md#v01-decisions-and-dependencies)
with the resource lifecycle review.

### Recursive calls

**E5.5 — LOCKED by the author in this hypothesis, 2026-12-30.** Option B
uses the least fixed point of the effect requirements for a recursive
function or mutually recursive group. Include each member's own work,
reachable calls after argument substitution, callback dependencies and
automatic cleanup on reachable exits. A recursive edge adds no effect
of its own. Termination and [stack guarantees](../important/EXECUTION_CONTRACTS.md)
remain separate questions.

Suppose `a` can call `b`, and `b` can call `a` or write to a file.
Assume no other effects or wider declared bounds.

```text
Required(a) = Required(b)
Required(b) = {io} ∪ Required(a)
Least solution: Required(a) = Required(b) = {io}
```

Check each member against its declarations and restrictions. Under E3,
both functions must declare I/O. Reject a missing declaration on either
member. A cycle with no effect source needs the empty set. If the file
write is replaced by invoking a callback forwarded unchanged around the
cycle, retain the callback's symbolic bound for both functions under E4.
Include a file close reachable only in the base case. Exclude a call
that E5.2 proves unreachable.

If inference cannot produce a finite contract, require an explicit upper
bound and check it against the recursive definitions. Reject a bound the
checker cannot establish. This fallback preserves ordinary inference
without silently dropping dependencies or widening to the module's
permissions. Use published bounds for imports under [independent module
checking](../../../../what/TYPE_SYSTEM.md#checking-a-program). The rule
specifies the result of analysis and leaves the algorithm open.

The [tail-recursion cleanup case](../important/TAIL_RECURSION_ELIMINATION.md#ownership-and-pending-cleanup)
compares two traces with the same effect set. Check observable order
and ownership separately when assessing a tail-call transformation.
[Proper tail calls](../important/PROPER_TAIL_CALLS.md) remain an open
question for mutual and indirect calls.

### Dispatch guarantees

**E6.3.1 — LOCKED by the author in this hypothesis, 2026-12-30.** Option C
preserves a statically checked upper bound for each exposed operation
when a [trait handle](../../../../what/concepts/TRAITS.md#static-vs-dynamic-dispatch)
hides the implementation.

| Call on a prepared iterator | Visible bound for advancement | Caller forbids allocation |
|---|---|---|
| Direct call on a fixed-storage array iterator | The concrete operation publishes `∅`. | Allow |
| Generic `first<I>` | Substitute the public bound of `I.next` under E6.2. | Allow if the bound excludes `alloc`. |
| Dynamic call through a handle promising `∅` for `next` | `∅` | Allow |
| Dynamic call through a handle permitting `{alloc}` for `next` | `{alloc}` | Reject even if the handle currently holds the array iterator. |

When forming a handle, check E6.1 for each operation. A handle permitting
`{alloc}` for `next` can hold the array iterator or an iterator whose
advancement may allocate. Reject a file iterator with bound `{alloc, io}`.
The same check applies when converting an existing handle using its
visible bounds.

Clients in any module check calls against the handle's contract. No
runtime effect test is needed. Learning the target during optimization
cannot change admissibility. Discarding all bounds would lose the array
guarantee. A single fixed ceiling for every implementation would force
the trade-off in E6.2.

Check the [access contract](../../../../what/TYPE_SYSTEM.md#parameter-access-compatibility),
result and lifetime independently. An owning handle must also expose a
checked destruction bound for the responsible owner under E5.4.2.

### Bounds on dynamic trait handles

**E6.3.2 — LOCKED by the author in this hypothesis, 2026-12-30.** Option C
infers a bound for each operation and preserves dependencies on supplied
operations. Bare `dyn Trait` adds no restriction beyond the trait contract.
Omission alone provides no evidence that an operation is effect-free.

Consider prepared iterators whose `next` bounds are `∅` for an array,
`{alloc}` for a growing iterator and `{alloc, io}` for a file.

| Use of `dyn Iterator<Int>` | Bound available to the client |
|---|---|
| Local handle formed from the array | `∅` for `next`. |
| Local choice between the array and the growing iterator | Union the reachable alternatives under E5.2, giving `{alloc}` for `next`. |
| Public factory returning either of those iterators | Export `{alloc}` for the result's `next` under E4. Adding the file as a reachable result widens the bound and requires a compatibility check. |
| Borrowed parameter of `first` whose body only calls `items@next()` | Export `Effects(first) = Effects(items.next)`. Substitute the argument's visible bound at each call. |

The last case gives `first` effect polymorphism without a type parameter.
The checker preserves the dependency without enumerating callers or
implementations. Under E3, calling a locally selected file operation still
requires declaring I/O. Hiding its type cannot turn that fixed effect
into a dependency on an argument.

An explicit upper bound applies to every source under E6.1. A limit of
`{alloc}` for `next` admits the array and the growing iterator and excludes
the file. A limit of `∅` admits only the array among these three. A handle
already widened to `{alloc}` cannot satisfy the empty bound. If inference
cannot establish a required guarantee, require a verifiable explicit
bound or reject the use. Check creation, advancement and destruction
separately under E5.4.1 and E5.4.2.

This keeps ordinary uses concise at the cost of carrying inferred bounds
in public interfaces. Defaulting to the broadest bound loses precision.
Defaulting to the empty set or requiring explicit bounds burdens ordinary
effectful iterators. The [syntax queue](../../../syntax/README.md#decision-queue)
tracks the spelling of explicit bounds.

### Module limits

**E7.1 — LOCKED by the author in this hypothesis, 2026-12-30.** Option C
distinguishes the module's ordinary effect declaration from an explicit
restriction on the entire computation.

Suppose `storage` permits I/O and publishes `size` with bound `∅` and
`save` with bound `{io}`. A client without I/O permission can import
`storage` and call `size`. A fixed call to `save` requires I/O permission
in the client module and an I/O declaration on the calling function
under E3. Adding a fixed call to `save` inside `size` violates its contract
even though `storage` permits I/O.

Check each function's own effects and the effects of fixed calls against
its module declaration. An import grants no permissions. Preserve
dependencies on supplied operations in the function contract under E4.
Substitute their visible bounds at each call. Charge any effects that
become fixed there to the calling context. Forward dependencies that
still refer to its parameters.

Consider an `algorithms` module that omits I/O. Assume traversal itself
has an empty bound and the application supplies a file logger.

| Operation in `algorithms` | Effect check |
|---|---|
| Forward the logger without invoking it | Preserve its invocation bound. Check any transfer and cleanup separately. |
| Invoke the supplied action in `for_each` | Export `Effects(for_each) = Effects(action)`. The application needs I/O permission for the file logger. |
| Call a fixed file logger inside `for_each` | Reject the helper's own I/O even when the supplied action also logs. |
| Invoke the supplied action under an explicit prohibition of I/O | Expose the restriction on the action and reject the file logger at the call site. |

A strict restriction on a function or module applies to the full bound
after substitution, including callbacks, iterator advancement, dynamic
dispatch and automatic cleanup. Check it statically for every permitted
substitution. A dependent call must carry enough evidence to satisfy it.
Deferred operations are checked when invoked under E5.4.1.

Applying every module limit transitively would force general algorithms
to anticipate their clients' effects. Checking only fixed effects would
leave no way to exclude I/O through callbacks. The distinction above
requires a [syntax decision](../../../syntax/README.md#decision-queue)
and clarification of [EDR-072](../../../decision_records/architecture/EDR-072-context-limited-modules.md)
before acceptance. Under this hypothesis, omitting I/O alone cannot
guarantee that an invocation performs no I/O. The accepted record remains
unchanged.

### Contract purity

**E7.2.1 — LOCKED by the author in this hypothesis, 2026-12-30.** Option B
derives observational purity from the visible guarantees of the entire
expression in `requires`, `ensures` or `invariant`.

| Operation in a condition | Purity check |
|---|---|
| Read a stored length through a deterministic read-only member | Pass if the member excludes external effects. |
| Call `next(~self)` on the caller's iterator | Reject advancement even when the effect bound is empty. |
| Invoke a closure that increments its captured counter | Reject the change to the environment under E5.3. |
| Read a clock through a read-only handle | Reject observation of external state under E2.1. |
| Sum the inputs using a local accumulator and exact arithmetic | Local mutation and possible `alloc` are compatible with purity. Check resources separately. |
| Release a temporary that flushes a file | Reject the I/O during cleanup under E5.4.2. |

A pure condition is deterministic for the same inputs, has no external
effects and preserves caller state, caller ownership and captured state.
It may create, modify and consume its own temporaries. Check every
potentially executed operation transitively, including argument
evaluation and cleanup. Apply the same test to callbacks, generic calls
and dynamic dispatch after substituting the visible bounds. Reject a
use when the guarantees cannot be established.

An empty effect bound alone misses changes through exclusive access.
Requiring an empty resource bound would also exclude ordinary arithmetic.
Deriving purity avoids a separate `pure` declaration. Resource limits,
failure and termination remain independent obligations. The [v0.1
rules for conditions](../../../../what/concepts/CONTRACTS.md#what-a-condition-may-call)
remain in force pending acceptance of the effect model.

### Allocation in optional contract checks

**E7.2.2 — LOCKED by the author in this hypothesis, 2026-12-30.** Option C
permits temporary allocation in a pure optional condition only when the
language rules and the selected implementation strategy establish that
checking a satisfied condition preserves the program's resource guarantees
under both `All` and `None` [enforcement](../../../../what/concepts/CONTRACTS.md#contract-enforcement-policy).

Consider `requires x * y <= limit` with exact integers. Even when the
inequality holds, computing the product can exhaust an arena. A successful
check can also change the outcome. With 100 bytes available, a temporary
that retains 40 bytes until the arena resets leaves only 60 for a body
that needs 80. Eliding the check would let that body succeed.

Require evidence that the check can meet its peak storage demand without
introducing [recoverable exhaustion](ALLOCATION_FAILURE_BOUNDARY.md#working-hypothesis)
and that it preserves the resources guaranteed to subsequent computation.
Reject the condition if either guarantee is missing. A static proof of
fixed storage, a sufficiently provisioned separate budget or temporary
use with guaranteed restoration can supply the evidence. Include the
cost of any reservation when establishing the application's budget.
The strategy chooses the mechanism. Unrecoverable [platform failure](../../../../what/concepts/SYSTEM_ERROR.md#allocation-failure-classification-follows-the-allocation-policy)
retains its existing classification.

A blanket ban would exclude safe arithmetic. Purity alone would admit
both arena failures. The `alloc` bound records a possibility and supplies
no proof of capacity.

### Public effects of contract checks

**E7.2.2.1 — LOCKED by the author in this hypothesis, 2026-12-30.**
Option B uses one [public effect bound](#public-effect-contracts) across
enforcement policies. Include resource effects of every potentially
executed condition, including inherited clauses and temporary cleanup.

```text
Required(f) = Effects(body) ∪ Effects(requires)
            ∪ Effects(ensures) ∪ Effects(applicable invariants)
```

If only `requires x * y > 0` may allocate, the inferred bound includes
`alloc` under both `All` and `None`. Only mandatory static evidence under
E5.2 can exclude that contribution. Disabling checks or optimizing the
product away cannot narrow the public contract. Resource isolation under
E7.2.2 still permits actual allocation, so a strict ban under E7.1 rules
out this call even with a separate budget for checks.

An implementation that [adds a postcondition](../../../../what/concepts/CONTRACTS.md#inheritance-of-conditions)
must still satisfy E6.1. Reject an added check that may allocate when
the trait operation excludes allocation. For an inferred public bound,
check any widening for compatibility under E4.

A policy-dependent bound could change which clients compile. Separate
public bounds would require tracking both through indirect calls.
Diagnostics can still identify the clause and operation responsible for
each effect within the single bound.

### Failure and termination of contract checks

**E7.2.3 — LOCKED by the author in this hypothesis, 2026-12-31.** Option B
requires static proof of [totality](../../../../what/GLOSSARY.md#totality)
for every `requires`, `ensures` and `invariant` expression under every
enforcement policy. On each input that can reach the check, evaluation
must be defined, terminate and yield a `Bool`. This includes inputs that
violate the condition. Purity and resource safety remain separate checks.

| Condition or operation | Required evidence |
|---|---|
| `x / y > 0` | Establish a [nonzero divisor](INTEGER_SEMANTICS.md#nonzero-evidence) on every path reaching the division. |
| `y != 0 and x / y > 0` | With short-circuit evaluation and stable inputs, the guard proves the division safe. Zero yields `false`. |
| A helper with a precondition | Establish the precondition at the call. An optional assertion alone supplies no mandatory guarantee. |
| A checked operation returning a recoverable error | Handle every reachable outcome within the predicate. The author decides what each outcome means for the condition. |
| A loop or recursive call | Prove termination, including cycles through nested checks. An empty [recursive effect bound](#recursive-calls) gives no such proof. |

Check all potentially executed operations transitively, including
callbacks and cleanup. A predicate that calls itself with unchanged
arguments through its own precondition fails this check even if its body
immediately returns. Ordinary functions outside this use retain their
existing rules. Keep [mandatory admission and optional assertions](CHECKED_APPLICATION.md#boundaries-with-accepted-rules)
distinct. Platform failures retain their existing classification.

A predicate returning `false` has successfully evaluated a violated
condition. Reject a predicate whose evaluation cannot be proved total,
even if it would finish in practice. Runtime diagnostics cannot prevent
divergence, and a timeout can interrupt a valid computation. Reconcile
this static rejection with the separate runtime diagnostic for a failed
evaluation in decision 22 of [proposed EDR-098](../../../decision_records/architecture/EDR-098-trait-contract-unification.md#decision)
before acceptance.

### Minimum evidence for termination

**E7.2.3.1 — LOCKED by the author in this hypothesis, 2026-12-31.**
Option C infers totality and lets authors explicitly require it. Every
compiler must recognize the following minimum proof rules. Apply them
transitively with E7.2.3, including nested conditions and cleanup.

| Rule | Required evidence |
|---|---|
| T1. Elementary operations | Each operation terminates on its domain. Establish its input requirements with [stable local evidence](CHECKED_APPLICATION.md#minimum-static-evidence). |
| T2. Composition | A finite sequence of calls and every reachable branch terminate. Outputs satisfy the next operation's input requirements. |
| T3. Finite traversal | The source is finite, each step terminates and advances toward exhaustion, and each iteration body terminates. The exact length may be unknown at compile time. |
| T4. Monotone loops | A bounded-below integer measure decreases strictly on every path that repeats the loop, including `continue`. |
| T5. Structural recursion | Every recursive call takes a strict substructure of a finite acyclic value. Each branch of a tree may be visited. |
| T6. Numeric recursion | Each recursive call strictly decreases a simple integer measure with an established lower bound. |
| T7. Mutual recursion | Every internal call in the recursive group strictly decreases a common well-founded measure. |

For example, decrementing a positive unsigned counter until zero satisfies
T6. Decrementing an arbitrary signed integer until zero lacks a lower
bound on the negative path. T7 covers mutually recursive even and odd
predicates that both decrement the same positive counter. The minimum
leaves lexicographic measures and synthesis of complex loop invariants
for later review.

Proof checking must terminate and use language-defined rules. Optional
analysis cannot change which programs are admitted. Export inferred
guarantees for [independent module checking](../../../../what/TYPE_SYSTEM.md#checking-a-program).
Preserve dependencies on supplied callbacks, generic operations and
trait members. A dynamic call can rely only on the visible guarantee,
which every implementation must satisfy. For example, a total finite
array traversal can depend on totality of its supplied predicate.

An explicit requirement obliges the compiler to check the definition.
Without it, insufficient evidence leaves an ordinary function available
but precludes uses requiring totality. Mandatory annotations on every
helper would duplicate inference. Inference alone would leave authors
unable to protect a public guarantee against changes to the body.
Keep purity, stack bounds and other resource guarantees separate. The
[syntax queue](../../../syntax/README.md#decision-queue) tracks spelling.

### Termination of lazy traversal

**E7.2.3.2 — LOCKED by the author in this hypothesis, 2026-12-31.**
Option C infers two independent guarantees and combines them to prove
finite traversal under T3. A [Sequence](../../../../what/GLOSSARY.md#sequence)
may be infinite. For a prepared [iterator](../../../../what/concepts/ITERATOR_PROTOCOL.md#model-what),
consider requests from its current state through the first `None`.

| Guarantee | Meaning |
|---|---|
| [Cardinality bound](../../../../what/GLOSSARY.md#cardinality-bound) | At most N more requests can yield `Some`. N may depend on the inputs. |
| [Step totality](../../../../what/GLOSSARY.md#step-totality) | Every valid request in a reachable state terminates with `Some` or `None`. |
| [Finite traversal](../../../../what/GLOSSARY.md#finite-traversal) | Repeated requests reach `None` in finitely many steps. A finite bound N and step totality suffice, since at most N + 1 requests are needed. |

An infinite counter can answer every request. Filtering it with an
always-false predicate can produce no elements and still search forever
on the first request. Taking ten results after that filter cannot make
the search finish. Taking ten inputs before filtering lets the filter
return `None` after inspecting ten inputs. Taking zero results makes no
source request. Construction and cleanup still require separate checks.

Infer guarantees from the source, operation, arguments and reachable
callbacks. A consumer requesting only the first item needs evidence for
that request. A full traversal needs evidence of exhaustion. Check
preparation, the consumer's work, early exits and cleanup under E5.4.
Preserve the dependencies in public interfaces and rely only on visible
guarantees after type erasure. Missing evidence leaves ordinary use
available but cannot establish a required guarantee of totality.

A single finite or infinite classification loses the distinction between
output count and progress. Separate iterator types would complicate
composition. Keep the evidence independent of optional optimization and
the iterator's concrete representation.

### Guarantees of lazy combinators

**E7.2.3.2.1 — LOCKED by the author in this hypothesis, 2026-12-31.**
Option C combines automatic inference with explicit, statically checked
guarantees. Use the same rules for [standard combinators](../../../../what/concepts/ITERATOR_PROTOCOL.md#standard-combinators-stdlib)
and user-defined adapters. No rule depends on a function's name or
on which library declares it.

Consider two wrappers over an infinite counter whose steps are total.
Let N be a positive integer and P a total predicate.

| Composition | Bound on outputs | Evidence for a request |
|---|---|---|
| Take N inputs, then filter by P | At most N | Each search finishes because at most N inputs remain to inspect. |
| Filter by P, then take N matches | At most N | The bound alone cannot prove that the first search finishes. P may reject every input. |

Infer the relationships between sources, arguments, callbacks and
operations on the returned iterator by composing their visible
guarantees. Export verified dependencies so an [importing client](../../../../what/TYPE_SYSTEM.md#checking-a-program)
can derive these conclusions without either wrapper's body. Keep
construction separate from future requests under E5.4.1.

For a hand-written adapter promising at most N results, one proof uses
a private counter initialized to N. Establish that every yield decreases
the nonnegative counter, no other transition replenishes it and zero
precludes another yield. A version that repeatedly yields from an
infinite counter without decrementing its own counter breaks the promise.
Reject the explicit claim at the definition. An assertion that the
[enforcement policy](../../../../what/concepts/CONTRACTS.md#contract-enforcement-policy)
can disable supplies no proof on its own.

Inference alone may miss a stateful adapter's intended bound. Requiring
declarations on every wrapper would duplicate composition. If evidence
is missing and no promise was made, leave the property unknown. Reject
uses that require it. Apply the mandatory proof rules in every build.

### Static guarantees and existing contracts

**E7.2.3.2.2 — LOCKED by the author in this hypothesis, 2026-12-31.**
Option C integrates [static guarantees](../../../../what/GLOSSARY.md#static-guarantee)
about operations and values into the type system. Include verified
properties and their dependencies in the public interface. Each property
retains its own meaning and rules for inference, verification, composition
and substitution. Authors can require a guarantee explicitly. Reject an
unproved promise at its definition.

| Obligation | Evidence available to a client |
|---|---|
| A result is nonnegative on successful return | An `ensures` clause describes the relation. Using it as mandatory static evidence requires an independent proof that holds in every build. |
| A call returns a defined result for each input in its domain | Check totality under E7.2.3. A postcondition alone says nothing about a call that never returns. |
| A returned iterator can yield at most N values | Carry the verified bound on the result. Checking it by draining the iterator would consume the value. |
| An operation excludes dynamic allocation | Use its effect bound, including checks under E7.2.2.1. |

Keep [preconditions, postconditions](../../../../what/concepts/CONTRACTS.md#function-contracts)
and [invariants](../../../../what/concepts/CONTRACTS.md#type-invariants) in
their existing roles. The compiler checks their admissibility. An
assertion that the build can omit cannot by itself justify a mandatory
static conclusion. Access and ownership retain their own checks.

Extending postconditions alone would miss termination. A second
universal specification language would duplicate existing obligations.
`guarantees` remains a possible [spelling](../../../syntax/README.md#decision-queue)
for grouping requirements. This choice leaves the feasibility of
[stack and other resource bounds](../important/EXECUTION_CONTRACTS.md#open-questions)
open.

### Extensibility of static properties

**E7.2.3.2.3 — open.** Can a library give a name to the combination
of step totality and an output bound of 100? Compare that definition
with introducing a new fact about element ordering and a new rule for
proving it. What may users and the standard library define while
preserving independent checking and termination of the checker? Check
the boundary with [type-level computation](../../../decision_records/architecture/EDR-046-type-level-computation.md#decision).
The minimum set of expressible relations remains open.

### Review queue

| Item | Question | Status |
|---|---|---|
| E1 (D8) | Does an effectful function need its own declaration kind? | LOCKED · A |
| E2.1 | Which operations count as external effects? | LOCKED · B |
| E2.2 | How do boundary cases fit the rule? | Allocation and mutable captures LOCKED. Review remaining shared state, FFI and concurrency one at a time. |
| E2.3 | How fine-grained should the categories be? | Open |
| E3 | What does an omitted effect clause mean? | LOCKED · D. No additional external effects. Resource and dependent effects may be inferred. |
| E4 | How does the public module interface represent inferred effects? | LOCKED · C. Automatic export with explicit limits. |
| E5.1 | How do effects propagate through calls, callbacks and closures? | LOCKED · B. Propagate on possible execution. |
| E5.2 | How do conditions, branches and unreachable code affect the bound? | LOCKED · B. Exclude only paths ruled out by mandatory static evidence. |
| E5.3 | How does mutable captured state affect the contract? | LOCKED · C. Preserve environment access and classify the state independently. |
| E5.4.1 | How do lazy chains and returned functions expose deferred effects? | LOCKED · B. Separate bounds for creation and later operations. |
| E5.4.2 | Which scope accounts for automatic cleanup on normal and early exits? | LOCKED · B. Check destruction where the responsible owner releases the resource. |
| E5.5 | How are recursive and mutually recursive calls checked? | LOCKED · B. Least fixed point with a checked explicit bound when needed. |
| E6.1 | Which implementations satisfy an interface's effect bound? | LOCKED · Subset |
| E6.2 | How does a trait operation carry its effect bound? | LOCKED · C. Automatic association per operation. |
| E6.3.1 | Which guarantees survive generic and dynamic dispatch? | LOCKED · C. Preserve checked bounds per operation across type erasure. |
| E6.3.2 | How are operation bounds inferred or constrained, and what does bare `dyn Trait` mean? | LOCKED · C. Infer per operation, preserve dependencies and check explicit limits. |
| E7.1 | How do module limits constrain fixed and dependent effects? | LOCKED · C. Bound fixed effects by default. Apply explicit strict limits to the whole computation. |
| E7.2.1 | Which visible guarantees establish purity in a condition? | LOCKED · B. Derive observational purity and check resource limits separately. |
| E7.2.2 | When may an optional contract check allocate? | LOCKED · C. Require sufficient storage and preserve the program's resource guarantees. |
| E7.2.2.1 | Do optional checks contribute to the public effect bound? | LOCKED · B. Include potential resource effects under every enforcement policy. |
| E7.2.3 | How do other failures and nontermination affect optional checks? | LOCKED · B. Require static proof of totality on every reachable input. |
| E7.2.3.1 | Which termination proofs are mandatory and when must authors state a guarantee? | LOCKED · C. Infer and export totality using T1–T7. Check explicit requirements. |
| E7.2.3.2 | How can the checker establish progress and termination of lazy traversals? | LOCKED · C. Infer cardinality bounds and step totality independently and compose them. |
| E7.2.3.2.1 | How do libraries express and verify conditional guarantees for lazy combinators? | LOCKED · C. Infer and export dependencies. Verify explicit promises under the same rules for all libraries. |
| E7.2.3.2.2 | Do static guarantees need a separate mechanism beyond contracts, effect bounds and types? | LOCKED · C. Integrate verified properties into the type system. Spelling remains open. |
| E7.2.3.2.3 | Which static properties and proof rules can libraries and users define? | Current |

**Exit criteria.** A client can determine permitted external effects from
the visible contract across direct and indirect calls. Check the rules
against module isolation and [contract purity](../../../../what/concepts/CONTRACTS.md#contract-expressions).

Keep [module effects](../../../../what/concepts/CONTEXT_LIMITED_MODULES.md)
separate from permission to mutate an explicit parameter.
Revisit Method Kinds only if the effect rule changes parameter access.

## Problem

> **Historical model below.** EDR-113 replaces the receiver kinds used in this draft. See the review queue above for the current scope.

A callable contract (`requires`/`ensures`/`invariant`) states *what* a
callable guarantees, but not *what it does not touch* — and not *what it
does touch*. Orthon needs a single model for declaring a callable's effect
on state, so that the **ownership axis** (what a method does to `self`)
and the **effect axis** (whether a callable affects anything beyond its
arguments) are not conflated. Fragmented effect declarations — a method
kind here, a capture clause there, a doc annotation elsewhere — make it
harder for both humans and LLMs to reason about whether a call is safe.

## Model (What)

The **effect footprint** of a callable is the set of state it reads,
mutates, or consumes beyond its return value:

```
footprint = { self: mode?, captures: {name: mode}, globals: {name: mode} }
mode ∈ {read, mutate, consume}
```

One operation — read / mutate / consume — applies uniformly to every piece
of state a callable touches. The state is partitioned by **origin**, and
each origin has its own declaration position:

| State origin | Declaration position | read | mutate | consume |
|--------------|----------------------|------|--------|---------|
| `self` (methods only) | declaration kind | `fun` / `trans` | `proc` | `into` |
| capture | `using` clause | body reads the binding | body mutates the binding | (move) |
| global / I/O | `@modifies` (or effect system) | — | declared | — |

```orthon
fun  len() -> Int            # footprint = { self: read }
proc append(x: T)            # footprint = { self: mutate }
trans sorted() -> List<T>    # footprint = { self: read }  + returns a new value
into iter() -> Iterator<T>   # footprint = { self: consume }

|impure| total += x using total   # footprint = { captures: { total: mutate } }

fun sqrt(x: Float) -> Float  # footprint = {} — pure

fun len() -> Int
    log.trace("len")         # footprint = { self: read, globals: { log: mutate } }
    self.items.len()
```

## The Two Axes (orthogonal, not alternatives)

The footprint model rests on two orthogonal axes that were previously
conflated:

1. **Ownership axis (`self`).** What a method does to its receiver:
   read / mutate / consume. Encoded in the declaration kind
   (`fun`/`proc`/`trans`/`into`). Applies to methods only. This axis is
   what the no-borrow-checker ownership model depends on: only `proc`
   requires exclusive access to `self`; `fun`/`trans` allow shared
   access; `into` transfers ownership.
2. **Effect axis (outward).** Whether a callable touches anything besides
   `self` and its arguments: captures (`using`) and globals/I/O
   (`@modifies`). Applies to every callable, including methods.

The seed of this separation already exists in `IDENTITY_BASED_SAFETY.md`:
side effects that do not affect `self` are not `self`-mutation, and the
language may distinguish `read-only(self)` from `pure(world)` — the two
are orthogonal to memory safety.

## Purity

A callable is **pure** if and only if its footprint contains no `mutate`
or `consume` entry — regardless of whether the target is `self`, a
capture, or a global:

| Callable | Footprint | Pure? |
|----------|-----------|-------|
| `fun len()` | `self: read` | ✅ |
| `proc append()` | `self: mutate` | ❌ |
| `\|x\| total += x using total` | `captures: { total: mutate }` | ❌ |
| `fun sqrt(x)` | `{}` | ✅ |
| `fun len()` + `log.trace` | `globals: { log: mutate }` | ❌ |

## Callables without `self`

Lambdas, anonymous functions, and free functions have no receiver, so the
ownership axis is empty for them: the four declaration kinds do not
classify them. Their external link is expressed by `using` (captures) and
`@modifies` (globals/I/O). A lambda with no `using` clause is pure by
default.

## Why `self` gets a declaration kind

`self` is the implicit dispatch receiver, and its ownership fate
(share / mutate / consume) is the safety-critical contract of the
no-borrow-checker model. A binary pure/impure split cannot distinguish
`consume` from `borrow` — a `fun` and an `into` are both "pure" in the
mutation sense, yet one leaves the receiver alive and the other destroys
it. The kind exists because the receiver is the most common and most
safety-critical target of effects.

## Relation to Existing Mechanisms

- **Kinds** (`EXCLUSIVE_DECLARATIONS.md`, `SEMANTIC_MODEL.md` § Mutation)
  are the frame condition on `self`.
- **`using`** (`CLOSURE_CAPTURE.md`, EDR-081) is the frame condition on
  captures.
- **`@modifies`** (`FRAME_CONDITIONS.md`, Alternative B) is the frame
  condition on globals/I/O. A full effect system (Alternative C) is
  deferred to v0.2+.

## Policy Footprint

| Policy Type | Role in the concept |
|---|---|
| Ownership Policy | Declaration kinds govern the receiver mode (share / mutate / consume) |
| Mutability Policy | `proc` requires exclusive access; `fun`/`trans`/`into` do not mutate |
| Documentation Policy | Defines `@modifies` annotation conventions for globals/I/O |
| Lint Policy | Optional lint: warn on suspected non-local mutation in a pure callable |

## Open Questions

1. Should `@modifies` be enforced by a lint rule, or remain purely
   documentary in v0.1?
2. Does `using`/`@modifies` interact with `require` dependency slots (does
   a function "modify" a provided context)?
3. Should the `@modifies` annotation be standardized in the doc-comment
   grammar (Phase 5, Syntax)?
4. Is a full effect system (Alternative C) the eventual v0.2+
   generalization?
5. Should the term "effect footprint" be added to `what/GLOSSARY.md`?

## See also

- [`EXCLUSIVE_DECLARATIONS.md`](EXCLUSIVE_DECLARATIONS.md) — the declaration kinds
- [`CLOSURE_CAPTURE.md`](CLOSURE_CAPTURE.md) — `using` slots (EDR-081)
- [`FRAME_CONDITIONS.md`](../deferrable/FRAME_CONDITIONS.md) — `@modifies` for globals/I/O
- [`IDENTITY_BASED_SAFETY.md`](IDENTITY_BASED_SAFETY.md) — `read-only(self)` vs `pure(world)`
- [`../../../../what/SEMANTIC_MODEL.md`](../../../../what/SEMANTIC_MODEL.md) § Mutation — receiver kinds
- [`OWNERSHIP_TRANSFER_OPERATOR.md`](OWNERSHIP_TRANSFER_OPERATOR.md) — use-site `$` for arguments/bindings
- [`../../../../what/concepts/CONTRACTS.md`](../../../../what/concepts/CONTRACTS.md) — `requires`/`ensures`/`invariant` (EDR-056)
