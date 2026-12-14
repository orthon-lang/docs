# Synchronized Reference

> **Status:** Open research hypothesis; no accepted semantics or syntax.
> **Layer:** How — concept research.
> **Date:** 2026-12-05.
> **Tier:** important — a candidate abstraction for shared mutable access; admission as a Core primitive is a separate, unresolved claim.
> **Source:** Author review of `COPY_ON_WRITE` and `Reference`.

## Problem

Allow different callers to update the same data through a safe, explicit access contract without making them assemble lifetime management and synchronization machinery themselves. Determine whether one named abstraction is sufficient or whether the existing primitive set lacks a necessary semantic operation.

The author's proposed name is **Linear Reference**. This document uses **Synchronized Reference** as a provisional descriptive title, not an accepted term. In type theory, linearity concerns resource usage; it does not by itself establish mutual exclusion or linearizable concurrent operations. The [GHC linear-types guide](https://ghc.gitlab.haskell.org/ghc/doc/users_guide/exts/linear_types.html) illustrates the distinction through exactly-once consumption.

Additional author-proposed names: **Mutex Reference** and **Synchronized Shared Reference**. The former emphasizes mutual exclusion; the latter emphasizes shared access with synchronization. Neither name selects a lifetime model. `Mutex` should only be used if mutual exclusion is part of the promised contract; `shared` must distinguish shared access from shared ownership. No name is selected.

## Author Clarification and Accepted Baseline

The author clarified **Owning reference** as a **unique owner with the right to transfer ownership**. This is a working requirement for the proposal, not approval of a new primitive. Moving such a handle must invalidate the previous owner's handle; copying it must not silently create another owner. Outstanding borrow constraints still apply.

The accepted [reference primitive](../../../../what/PRIMITIVE_BLOCKS.md#326-reference) grants access without ownership transfer, with shared read-only and exclusive mutable modes. The [semantic model](../../../../what/SEMANTIC_MODEL.md) requires exclusive access for mutation and bounds borrowed-reference lifetime by referent lifetime. It separately permits explicit shared/reference identity. These statements do not yet provide a complete synchronized-handle contract.

The proposal distinguishes three responsibilities:

| Responsibility | Question | Candidate answers |
|---|---|---|
| Lifetime responsibility | Who keeps the data alive and destroys it? | Unique owner; scoped borrowing; explicitly shared lifetime management |
| Access capability | What may a caller do now? | Read; exclusively mutate; transfer ownership |
| Synchronization | How are conflicting requests coordinated? | Exclusive access region; reader/writer protocol; owner-context invocation; transaction |

Read-only access through one handle does not establish permanent immutability of the underlying data. A read borrow must nevertheless exclude conflicting mutation for its permitted duration.

## Hypothesis and Observable Contract

**One named handle could expose shared access to an identity-bearing object while granting exclusive, scoped access to its contents for each protected operation.** The contract should describe required behavior without prescribing reference counting, an OS mutex, or another implementation.

Illustrative protocol only; this is not Orthon syntax or a list of accepted forms:

```text
owner creates protected data
caller A requests access
A receives an exclusive access token
caller B requests conflicting access and waits
A updates the data and ends the access region
B receives access and observes A's completed update
```

Candidate obligations:

- Every conflicting access uses the same protection boundary; an untracked alias must not bypass it.
- An access token cannot be duplicated into overlapping exclusive permissions. Access derived from it ends before protection is released.
- A completed update is visible to a later successful acquisition according to a defined synchronization contract.
- The protected object remains alive while handles or active access regions require it. The destruction rule must be explicit.
- A complete protected operation may cover multiple reads and writes. Locking individual field accesses does not make a multi-step update atomic.
- Failure and cancellation must define both release and the resulting data state. Releasing protection does not automatically roll back partial changes.

Mutual exclusion alone does not guarantee freedom from deadlock, starvation, deterministic caller order, or successful completion. Each is a separate contract question.

### Proposed Access Boundary

**Author-proposed rule, awaiting validation:** A synchronized handle does
not itself grant access to the contents. Access is granted only within a
protected region. All derived borrows are bounded by that region, and
conflicting access that bypasses the region is forbidden.

Multiple handles therefore represent multiple opportunities to request
access, not simultaneous permissions to mutate. The candidate separates
static proof of access boundaries from runtime selection of the next
participant granted access. It does not require a deterministic selection
order or establish a fairness guarantee.

The boundary must compose with ordinary read and mutable borrows, including
borrows stored in returned aggregates or captured by closures. The owner
must not bypass protection merely because it owns the object. How Orthon
can enforce these obligations remains an open research question; stating
the rule does not demonstrate an implementation or accept new semantics.

### Discriminating Scenarios — Access Boundary

| Scenario | Required observation | Research coverage and unresolved obligation |
|---|---|---|
| Two participants hold handles; neither has acquired access | Both handles may coexist without granting content access | Handle coexistence is envisaged; the handle/access distinction is explicit in the proposed rule |
| Both participants request mutation | Exclusive permissions do not overlap | Mutual exclusion is envisaged; acquisition and release enforcement must be demonstrated |
| A has an ordinary read reference to the contents; B requests mutation | Mutation does not begin until read access ends, or the conflicting program is rejected | Interaction was unspecified; prove that ordinary reads participate in the same protection boundary and cannot race with a protected writer |
| A obtains a mutable reference within a protected operation and retains it outside | The reference must not escape the lifetime of the permission | Escape prohibition is now explicit as a proposal; prove it for direct returns, stored views, aggregates, and captures |
| The owner directly mutates the contents while B holds protected access | Conflicting access that bypasses protection is forbidden | General prohibition exists; demonstrate how the owner and other aliases are prevented from bypassing it |

The last three scenarios discriminate sound access control from a model
that merely serializes cooperative callers. A two-caller counter example
can succeed even if an ordinary borrow, escaped reference, or direct owner
access bypasses protection. Such an example is insufficient validation.
These rows are requirements for investigation, not passed tests or proof
that the proposed boundary is enforceable.

## Lifetime Alternatives

| Candidate | Relationship to the author's unique Owning reference | Unresolved issue |
|---|---|---|
| One owner, multiple scoped synchronized borrows | Retains exactly one owner; all callers borrow | Prove that callers and active access regions finish before destruction |
| One owning execution context, multiple invocation capabilities | Context owns the state; callers request operations | Compare with existing `delegate(obj)` rather than duplicating its responsibility |
| Multiple lifetime-retaining handles | Resembles `Arc<Mutex<T>>`; differs from unique Owning reference | Define shared lifetime responsibility explicitly; never call this unique ownership |

Selecting synchronization does not select one of these lifetime models. A unique owner plus borrowed handles can support concurrent callers without shared ownership.

### Common Descriptor Versus Lifetime Responsibility

The author's follow-up compares a common descriptor for all references with a descriptor associated only with the Owning reference. A descriptor here means a hypothetical shared bookkeeping record, distinct from each caller's handle. Sharing that record does not itself imply shared ownership. Its physical layout and allocation are implementation questions unless observable guarantees require otherwise.

| Lifetime policy | Benefit | Cost or constraint |
|---|---|---|
| Strong handles retain the data | Callers can outlive the original creator | Introduces shared lifetime responsibility; last-release cleanup and cycles need a contract |
| One owner with scope-bounded borrowed handles | Preserves unique ownership and statically bounded cleanup | All borrows and protected operations must finish before destruction; arbitrary escape is rejected |
| One owner with revocable, checked handles | Inactive handles may survive owner closure and report unavailability | Acquisition must be atomic with closure; cleanup must wait for active access or closure must be rejected; runtime bookkeeping and failure handling are required |

These are research alternatives, not accepted rules. In the second policy a common synchronization record may still serve all handles. In the third policy surviving handles need a safe way to discover closure; leaving an unchecked pointer to a destroyed owner is invalid. A liveness check followed by unprotected use is insufficient because destruction could occur between them.

### Working Direction — Scope-Bounded Borrowing

The author selected policy 2 above: one owner and scope-bounded borrowed handles, aligned with [Borrow Scopes](../essential/OWNERSHIP_BORROW_SCOPES.md). This remains a working direction for the Reference hypothesis, not acceptance of a new reference construct. The separate CoW scope boundary is LOCKED and recorded in EDR-106; it does not finalize this hypothesis's cleanup or synchronization protocol.

The prohibition is a static validity condition, not a runtime request to postpone destruction. Borrow scopes must end before owner cleanup. Cleanup then occurs at the owner's specified destruction point; ending the last borrow merely removes the restriction and does not itself destroy the object. A program whose borrow escapes past owner destruction is rejected. Moving ownership must preserve the existing lifetime obligations; invalidating an old binding is not destruction of the transferred object. Explicit early-close details remain in [Resource Lifecycle](../essential/OWNERSHIP_RESOURCE_LIFECYCLE.md).

For CoW, logical values and physical buffers must be distinguished. Independent value copies may temporarily share backing storage; destroying one value must not invalidate another, so an implementation must retain the backing storage as necessary. That internal retention does not turn a borrowed reference into a lifetime-retaining owner. Likewise, CoW does not authorize mutation through an owner while a conflicting read borrow of that same logical value is live. Any snapshot-reference alternative would require a separate semantic contract.

Rust [Weak](https://doc.rust-lang.org/std/sync/struct.Weak.html) is a partial precedent for checked non-owning handles: it does not keep the value alive, and successful upgrade returns a strong `Arc`. It is not a ready-made implementation of unique-owner revocation. Rust [scoped threads](https://doc.rust-lang.org/std/thread/fn.scope.html) illustrate how bounded concurrent work can borrow data safely; their automatic joining is not proposed as an Orthon scope-exit rule.

## Examples From Other Languages

These are verified precedents, not accepted Orthon mechanisms.

| Precedent | Contract and distinction | Primary source |
|---|---|---|
| Rust `Box<T>` | Owns a heap allocation; illustrates unique owning indirection. Its allocation model is not required by the author's proposal. | [Box](https://doc.rust-lang.org/std/boxed/index.html) |
| Rust `Arc<T>` | Shared ownership keeps an allocation alive until the last strong owner is dropped. Shared access does not itself synchronize arbitrary mutation. It is not equivalent to a borrowed read reference. | [Arc](https://doc.rust-lang.org/std/sync/struct.Arc.html) |
| Rust `Arc<Mutex<T>>` | Combines shared lifetime management with protected access. A guard represents an acquired lock and releases it on drop. Does not provide transaction rollback. | [Mutex](https://doc.rust-lang.org/std/sync/struct.Mutex.html), [MutexGuard](https://doc.rust-lang.org/std/sync/struct.MutexGuard.html) |
| Haskell `MVar` | A mutable location that is empty or full. Taking waits for a value; putting waits for an empty location. Supports synchronization and single-slot communication; arbitrary multi-variable transactions do not follow from it. | [MVar](https://downloads.haskell.org/ghc/9.12.3.20260311/docs/libraries/base-4.21.2.0-747f/Control-Concurrent-MVar.html) |
| Haskell `TVar` / STM | Transactional shared locations; updates participate in atomic transactions rather than exposing a mutex guard. | [TVar](https://downloads.haskell.org/ghc/8.4.3/docs/html/libraries/stm-2.4.5.0/Control-Concurrent-STM-TVar.html) |
| Clojure `Ref` / STM | Coordinates updates across transactional references; transaction code may be retried, constraining side effects. Not equivalent to simply locking each reference separately. | [Refs and Transactions](https://clojure.org/reference/refs) |
| Tokio semaphore | Counts access permits and may admit multiple callers. A general semaphore is not an exclusive mutable-reference contract. | [Semaphore](https://docs.rs/tokio/latest/tokio/sync/struct.Semaphore.html) |

The author's supplied comparison is input material, not an authority: in particular, `Arc` is shared ownership, STM is not universally a lock-management interface, and shared mutation need not require multiple owners. Scala/Akka and Java STM claims are not adopted here without a specific verified mechanism.

## Primitive Versus Named Abstraction

A single public type can hide a composition. API simplicity does not require semantic indivisibility.

### Protected Container Contract Candidate

Synchronized access may be a contract of a protected container that grants
ordinary borrows inside a protected operation, rather than a distinct kind
of reference. The handle requests an operation; the container controls the
contents and permission lifetime. This is a simplification candidate, not a
selected design or evidence that existing Orthon mechanisms are sufficient.

Before selecting it, demonstrate that the container can prevent direct
content access, enforce the proposed access boundary for all derived
borrows, and exclude conflicting aliases including owner access. Coordinate
the proof with [borrowing and exclusivity](../essential/OWNERSHIP_BORROWING_EXCLUSIVITY.md)
and [borrow scopes](../essential/OWNERSHIP_BORROW_SCOPES.md). Separately
establish the synchronization capability that grants runtime access.
Renaming the abstraction or wrapping data alone proves none of these
properties. If existing contracts cannot express an obligation, identify
the precise missing guarantee before proposing a new primitive.

### Architectural Comparison

Compare three candidates: a library type with an enforced access-region API; an existing single-owner execution context with invocation capabilities; and a new Core primitive. A library candidate's proposed decomposition is `reference` + ownership/lifetime + `scope` + `function`/`call`, **plus a synchronization capability whose availability must be established**. This is a proof obligation, not a claim that ordinary reference operations can implement synchronization unaided.

The [Core Inclusion Filter](../../../architecture/CORE_INCLUSION_FILTER.md) requires a demonstrated failure of library and pattern composition before admitting a primitive. Investigate whether exclusivity transfer, publication/visibility, or protected suspension requires a missing semantic operation. If one does, identify that minimal operation; it need not be the entire owning-and-synchronizing wrapper.

[EDR-085](../../../decision_records/architecture/EDR-085-execution-context-invocation.md) already gives `delegate(obj)` and `defer(obj)` single-owned state with serialized invocations. Compare callback scope, return values, waiting, reentrancy, cross-object operations, and ownership before claiming either equivalence or a necessary extension. Older concurrency documents must be interpreted through EDR-085.

## Decision Pipeline — Preliminary Assessment

| Question | Research disposition |
|---|---|
| 1. Problem | Safe shared updates with an explicit, usable contract |
| 2. Layer | Library/pattern first; Core claim unresolved |
| 3. Existing primitives | Borrowing and owner contexts supply part of the model; synchronization sufficiency needs proof |
| 4. Principles | Unique primitive claim must satisfy Orthogonality and Minimal Core; one named abstraction can still compose |
| 5. New semantics | Scoped exclusion and visibility require precise guarantees, even when provided by a library |
| 6. Composition | Compare the three candidates above with identical scenarios |
| 7. Sugar | Naming a wrapper is possible; keyword and syntax are not selected |
| 8. Optimization | Access rights and shared identity are semantic; lock algorithm and reference counting are implementation choices |
| 9. Compatibility | Check `reference`, ownership, EDR-038 representation modifiers, EDR-061, and EDR-085 before acceptance |
| 10. Worth adding | Worth researching; no feature or primitive is accepted |

## COPY_ON_WRITE Dependency and Foundation Handoff

The author clarified on 2026-12-05 that shared mutable state is outside CoW and no separate `shared CoW` facility is needed. [COPY_ON_WRITE](../../../../what/concepts/COPY_ON_WRITE.md), its registry summary, and glossary now describe only the value-preserving optimization. [EDR-106](../../../decision_records/architecture/EDR-106-copy-on-write-scope-and-reference-boundary.md) now supersedes EDR-061 and withdraws its bundled `shared` claims after explicit author LOCKED sign-off. Physical buffer sharing under CoW must remain observationally equivalent to independent values. Shared identity intentionally permits later operations to observe updates to the same entity. These are different contracts.

**Foundation must decide:** the distinction between borrowed references, unique owning handles, and shared-identity handles; the latter's lifetime responsibility, aliasing and mutation rules, cross-context eligibility, and whether synchronized access is supported through existing contexts, a library contract, or a missing primitive. It must also determine whether `shared` is a semantic type, a representation modifier, a keyword, or a historical spelling requiring amendment.

**COPY_ON_WRITE proceeds independently** as a value-preserving optimization; it does not need a new Reference decision to establish that boundary. G-04.1-1d is resolved by EDR-106 and the aligned concept text; the present Reference hypothesis remains open. Foundation owns the separate Reference/Ownership questions and must not reintroduce them as a CoW-specific facility. No checkbox constitutes acceptance of those separate semantics.

Routing: [ownership question tracker](../../../../notes/ownership-open-questions.md) and [04.1 discrepancy G-04.1-1d](../../../../.planning/phases/04.1-concepts-human-s-verification/04.1-DISCREPANCIES.md). This research does not amend an EDR or certify Human Sign-off.

## Open Questions and Review Criteria

1. Which lifetime alternative is required? Can the common case retain a unique owner?
2. Can the proposed access boundary enforce one protected operation, prevent derived-borrow escape, and coordinate ordinary reads with protected mutation?
3. What happens on nested access, reentrancy, waiting, failure, cancellation, or owner destruction?
4. What cross-context and visibility guarantees are required? Is fairness promised?
5. How do multi-object updates differ from transactions and owner-context calls?
6. Can a protected-container contract grant ordinary borrows inside operations and prevent bypass through owner access or other aliases? If not, demonstrate the smallest missing guarantee before considering a primitive.
7. Should the name emphasize synchronized access, serialized operations, or linear resource usage? No spelling is selected.

Review must apply the [access-boundary scenarios](#discriminating-scenarios--access-boundary), especially ordinary read versus protected mutation, mutable-view escape, and owner bypass. Also distinguish owner destruction with a live caller, nested acquisition, cancellation after partial mutation, and a two-object transfer. Compare all three architectural candidates on these scenarios. These are documented review cases, not executed tests or completed validation gates.
