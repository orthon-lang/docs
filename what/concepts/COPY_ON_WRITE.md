# Copy-on-Write

> **Accepted clarification:** [EDR-106](../../how/decision_records/architecture/EDR-106-copy-on-write-scope-and-reference-boundary.md),
> 2026-12-05; supersedes EDR-061. Human Sign-off:
> Reviewed-by: mniedre · Date: 2026-12-05 · Verdict: LOCKED.
> CoW preserves independent values and introduces no shared mutable identity.

## Issue (Why)

Independent collection values must remain independent after copying, but
eagerly duplicating their backing storage can be expensive. Copy-on-write
avoids physical copying until a permitted mutation requires separate storage.

## Principles

1. **Independent values** — Copying a value creates a logically independent value.
2. **Unobservable storage sharing** — Implementations may share backing storage only while preserving the behavior of independent values.
3. **Copy before conflicting storage mutation** — A permitted mutation must not change another logical value that still uses the same storage.
4. **Existing access rules apply** — CoW does not replace ownership, borrowing, lifetime, or concurrency checks.
5. **No CoW-specific reference type** — The optimization introduces no `shared` keyword or reference semantics.

## Policy Footprint

| Policy Type | Role in the concept |
|---|---|
| Allocation Policy | Determines how backing storage and any required copies are allocated |
| Algorithm Policy | Selects how permitted collection copies and updates preserve independent values |
| Lifetime Policy | Tracks backing-storage retention and release while preserving language-level lifetime guarantees |

## Model (What)

Illustrative abstract notation; this example does not accept new binding or collection syntax:

```orthon
var data = [1, 2, 3]
var data2 = data          # independent logical value; storage may be shared
data2[1] = 99             # first element; copy storage if necessary
# data remains [1, 2, 3]
# data2 is [99, 2, 3]
```

The observable contract is value independence. CoW is one implementation
technique for fulfilling that contract. If backing storage is already
exclusive, mutation need not copy it. The detection mechanism is an
implementation concern, not a programmer-visible reference capability.

### Boundary with Reference and Ownership

A borrowed reference accesses an existing logical value without owning it.
A CoW-backed copy is an independent logical value even when its physical
storage is temporarily shared. Internal storage bookkeeping must not be
confused with programmer-visible borrowed references.

Destroying one logical value must not invalidate another. An implementation
retains their backing storage as necessary. This does not make a borrowed
reference an owner or allow it to outlive its referent. CoW also does not
permit mutation that conflicts with a live read borrow of the same logical
value. See the [semantic model](../SEMANTIC_MODEL.md).

Shared mutable identity, synchronized access, and the lifetime of their
handles are separate Reference/Ownership questions. The open
[Synchronized Reference hypothesis](../../how/concepts/research/important/SYNCHRONIZED_REFERENCE.md)
investigates those questions. CoW does not require their resolution to define
its own value-preserving contract.

## Default Strategy

EDR-106 retains CoW for standard collections in the default strategy.
The [Default Strategy](../../how/strategies/DEFAULT_STRATEGY.md#collection-value-storage)
records the value-preserving boundary; collection coverage,
storage-retention mechanisms, and copying granularity remain strategy work.
This concept does not prescribe inline storage for particular types or
reference counting for shared mutable objects.

## Alternative Strategies

| Strategy | Trade-off |
|---|---|
| Eager physical copying | Simple storage independence; may copy data that is never mutated |
| Copy elision and uniqueness analysis | Avoid copies where independence can be proved; depends on analysis precision |
| Persistent structures | Can share unchanged structure; representation and update costs differ |

Borrow checking, allocation, and collection representation address distinct
responsibilities and can coexist with CoW.

## Open Questions

1. When can uniqueness and copy elision be proved statically?
2. Which collections use CoW, and what is their copying granularity?
3. How do nested values preserve their declared copy and ownership contracts?
4. How do FFI and raw storage access preserve value independence and borrow validity?

## Decision History

- **EDR-061:** Accepted CoW as StdLib / Implementation Strategy for value-semantics collections.
- **Author review, 2026-12-05:** Shared mutable state is outside CoW; no separate `shared CoW` facility or CoW-specific reference type is needed. The concept text, registry summary, and glossary are clarified accordingly. EDR-106 supersedes EDR-061 and withdraws its bundled `shared` and no-borrow-checker claims; the original record remains historical provenance.
- **Alternatives considered:** Retaining `shared` within CoW was rejected in the review because it changes observable aliasing semantics, whereas CoW preserves value independence.
- **Review boundary:** Classification and decomposition remain StdLib / Implementation Strategy over existing value operations. No new primitive or syntax is proposed. Five applicable gates passed; the author explicitly signed off LOCKED, and EDR-106 records the scope correction.

---

### Affected Documents

- [x] [Core Concepts](../CORE_CONCEPTS.md)
- [x] [Glossary](../GLOSSARY.md)
- [x] [Implementation Policies](../../how/IMPLEMENTATION_POLICIES.md) — scope boundary recorded; no new Policy type
- [x] [Default Strategy](../../how/strategies/DEFAULT_STRATEGY.md) — CoW boundary recorded; mechanism details remain open
- [x] [EDR-106](../../how/decision_records/architecture/EDR-106-copy-on-write-scope-and-reference-boundary.md) — supersedes historical EDR-061
