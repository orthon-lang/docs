# Handling Allocation Failure at a Computation Boundary

> **Status — Research hypothesis, essential tier.** The review of
> [Integer Semantics](INTEGER_SEMANTICS.md#range-compatibility) identified
> a dependency shared by arithmetic, iteration and collection growth.
> The mechanism, syntax and inclusion in v0.1 remain open.

## Problem

```orthon
# Pseudocode for the body of a computation with an explicit failure boundary
let subtotal = a + b
let total = subtotal * count
return total
```

All three inputs are exact integers. The sum can fit in the available
storage while the product requires more space than the arena has left.
The caller needs to handle this failure once for the calculation. Requiring
each operator to return a separate `Result` would change how formulas compose.

## Working hypothesis

**LOCKED for investigation.** Let the programmer declare a computation or
function boundary that reports recoverable allocation failure. Inside it,
ordinary integer expressions retain their usual types and exact arithmetic.
The example exposes one `Result<Int, AllocError>` to its caller. Success
delivers the exact product. Exhaustion at either operation stops the
calculation and reports the allocation error at that boundary. The caller
must handle or explicitly propagate the result.

The declared contract stays visible even when the compiler proves that
a particular call needs no allocation. A bound on the size of a result
alone does not prove that the arena has enough space for all live values.

The [`alloc` effect](EFFECT_FOOTPRINT.md#dynamic-allocation) records
whether a computation may allocate dynamically. The compiler can infer
it and the programmer can restrict it explicitly. Permission to allocate
provides no recovery mechanism by itself. The declared boundary specifies
how the caller receives a recoverable failure.

### Lazy iteration

```orthon
# Pseudocode. Resource declarations are omitted.
fn squares(start: Int, end: Int) -> Iterator<Int>:
    return (start..end).map(|x| x * x)

fn consume(items: Iterator<Int>):
    for square in items.take(2):
        process(square)

consume(squares(start, end))
```

**LOCKED in this hypothesis.** Handle a recoverable allocation failure
at the declared boundary of the computation that initiates the operation.
The factory covers work it performs before returning. The computation
that invokes `@iter()` covers iterator preparation. The computation that
requests an element through `@next()` covers advancing the source and
running any deferred callbacks required for that request.

The [iterator protocol](../../../../what/concepts/ITERATOR_PROTOCOL.md)
keeps `next() -> Option<T>`. A value yields `Some(value)` and normal
completion yields `None`. If the second square exhausts the arena, the
consumer's boundary reports the allocation error. Reporting success
with just the first square would silently truncate the result. Storage
needed only for a third square cannot cause this traversal to fail.

## Examples and alternatives

| Approach | What the programmer must know |
|---|---|
| Prove sufficient storage | Bound the live data and intermediate storage before execution. This works for a fixed batch of bounded integers. |
| Reserve capacity explicitly | [Rust's `Vec::try_reserve`](https://doc.rust-lang.org/std/vec/struct.Vec.html#method.try_reserve) lets the caller handle failure before growing a vector. The caller must estimate how much additional capacity to request. |
| Return a result from each operation | The caller can distinguish the failing operation but must compose every potentially allocating step explicitly. |
| Declare a computation boundary | The caller can reject one calculation as a unit. Review how execution stops and what earlier effects remain observable. |

## Implications for Orthon

- [System Error](../../../../what/concepts/SYSTEM_ERROR.md#allocation-failure-questions-folded-from-the-former-sysmem_error-hypothesis)
  owns failure classification. An exhausted `Arena` can report a domain
  error. True out-of-memory under `Heap` or GC remains a terminal
  `PLATFORM_ERROR`. The boundary cannot catch a system error.
- Under the [integer hypothesis](INTEGER_SEMANTICS.md#boundary-checking-and-inferred-widths),
  ordinary `Static` arithmetic still requires a proven memory budget.
  Declaring a boundary cannot supply a runtime allocator.
- [Checked Application](CHECKED_APPLICATION.md#nested-results) establishes
  input conditions. A proven nonzero divisor permits division, yet storage
  for the quotient can still run out after admission.
- [Error Handling](../../../../what/concepts/ERROR_HANDLING.md) requires
  visible fallibility and explicit propagation. Show how the boundary
  satisfies those rules without hidden exceptions or identify the
  amendment required before adoption.

## Open questions and review cases

1. What must a function declare if storage cannot be guaranteed? Compare
   a function signature with a marked expression that handles failure locally.
   Check that separate compilation preserves the contract.
2. If the computation updates a collection before a later allocation fails,
   which changes remain visible? Test cleanup and delivery of the error
   with no arena space left. A single result does not imply rollback.
3. How can a generic consumer of `IntoIterator<Int>` see resource
   requirements for preparation, advancement and deferred callbacks across
   a trait call? Compare a direct call, a generic call and dynamic dispatch
   where supported. Check a returned `map` chain and a `filter` that must
   inspect several inputs for one output. Coordinate with the open
   [effect review](EFFECT_FOOTPRINT.md#declaring-external-effects) and
   [module effect rules](../../../../what/concepts/CONTEXT_LIMITED_MODULES.md).
   Reopen the proposed Range integration if the contract cannot distinguish
   allocation failure from normal completion across a trait call.
4. Can explicit reservation and existing `Result` composition cover these
   cases at acceptable cost? Run the [Decision Pipeline](../../../process/DECISION_PIPELINE.md)
   before choosing a new language mechanism.
