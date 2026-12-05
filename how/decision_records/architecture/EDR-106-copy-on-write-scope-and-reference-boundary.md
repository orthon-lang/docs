# EDR-106: Copy-on-Write Scope and Reference Boundary

**Status:** Accepted

**Date:** 2026-12-05

**Category:** Architecture

**Scope:** Subsystem (Collection Storage)

**Human Sign-off:** Reviewed-by: mniedre · Date: 2026-12-05 · Verdict: LOCKED

**Supersedes:** [EDR-061](EDR-061-copy-on-write.md)

### Context

EDR-061 classified CoW as a value-preserving implementation technique but
also introduced `shared` mutable identity, RC/cycle requirements, and claims
that CoW replaces borrow checking. UAT finding G-04.1-1d identified the
classification conflict. The [author review](../../concepts/research/important/COPY_ON_WRITE.md#review-2026-12-05--edr-061-amendment-scope)
separated these responsibilities and received explicit LOCKED sign-off.

The [semantic model](../../../what/SEMANTIC_MODEL.md) already defines value
independence, ownership, exclusive mutation, and borrowed-reference lifetime.
This decision narrows CoW to implementing that existing contract, consistent
with Orthogonality and Semantics Before Optimization in
[Design Principles](../../DESIGN_PRINCIPLES.md).

### Decision

1. Retain CoW as **StdLib / Implementation Strategy**, with CoW selected for
   standard collections in the Default Strategy. Other strategies may
   realize the same value contract differently.
2. Ordinary copies are independent logical values. Implementations may share
   backing storage and copy it before a permitted update when necessary to
   preserve another logical value. Exclusive storage need not be copied.
3. CoW introduces no `shared` keyword, shared mutable identity, or special
   reference type. This decision does not decide whether a separately
   specified Reference construct may provide shared identity.
4. CoW does not replace ownership, borrowing, copyability, or concurrency
   checking. A storage optimization cannot authorize conflicting access or
   allow a borrow to outlive its referent.
5. Destroying either logical copy must not invalidate the other. Internal
   backing-storage retention is distinct from logical-value lifetime and
   programmer-visible ownership. No particular RC, GC, inline-storage, or
   cycle-handling mechanism is required by CoW.
6. Allocation, Algorithm, and Lifetime Policies may realize storage and
   bookkeeping subject to existing language guarantees. No Policy type or
   value is added or accepted here.
7. Shared mutable state, unique owning handles, synchronized access, and
   their names remain separate Foundation work. The
   [Synchronized Reference hypothesis](../../concepts/research/important/SYNCHRONIZED_REFERENCE.md)
   remains research, not a construct accepted by this EDR.

The canonical concept is [Copy-on-Write](../../../what/concepts/COPY_ON_WRITE.md).
Collection coverage, copying granularity, uniqueness analysis, nested-value
handling, and FFI/storage interfaces remain implementation design questions.
They must preserve the contract rather than introduce shared mutation.

### Consequences

- **Positive:** CoW has one responsibility and no programmer-visible sharing
  facility. Reference evolution is independent of this optimization.
- **Negative:** The implementation must preserve value independence across
  mutation, storage retention, and any exposed views; CoW alone is not a
  complete memory-safety model.
- **New contradiction:** Hidden storage sharing reduces eager copying but
  makes mutation cost depend on storage use not directly expressed in source.
  Borrowed views and FFI additionally constrain when storage can change.

### Compliance

- Ordinary copy/update examples preserve the original; first-element access
  uses index 1 under EDR-082.
- Destroying either logical copy leaves the other valid.
- Conflicting mutation during a live borrow follows existing access rules.
- The registry, glossary, collection comparison, policy boundary, and Default
  Strategy agree that CoW is neither reference semantics nor an ownership mode.
- UAT finding G-04.1-1d is resolved by removing the CoW-specific `shared`
  claims, not by accepting an unfinished Reference design.
- The [review scenario matrix](../../concepts/research/important/COPY_ON_WRITE.md#discriminating-scenarios)
  records specification reasoning; no compiler/runtime test or performance
  claim is made in this documentation-only project.

### Alternatives Considered

| Alternative | Assessment |
|---|---|
| Keep shared mutable identity inside CoW | Rejected by the author: shared observable mutation changes semantics, while CoW preserves independence |
| Wait for all Reference decisions before clarifying CoW | Unnecessary for the scope boundary; access and lifetime rules remain external constraints |
| Separate value-preserving CoW from Reference/Ownership | Selected review direction; keeps responsibilities distinct without a new primitive |

### Gate Validation

| Gate | Method | Verdict | Notes |
|---|---|---|---|
| `LOGICAL_CONSISTENCY_GATE` | Socratic Method | Pass | Logical copies, borrows, and backing storage have distinct contracts. |
| `ARCHITECTURAL_INTEGRITY_GATE` | Logical Analysis | Pass | Core semantics constrain Strategy realization; no new primitive or Policy type. |
| `IMPLEMENTATION_INDEPENDENCE_GATE` | TRIZ | Pass | Value independence requires neither CoW everywhere nor RC/GC. |
| `CONCEPTUAL_SIMPLICITY_GATE` | Scientific Method | Pass | Removes a CoW-specific sharing facility; scenario reasoning needs no new operation. |
| `LONG_TERM_MAINTAINABILITY_GATE` | Einstein's Method | Pass | Reference and storage evolution remain separate. |

**Gates not applied:** User Value and LLM Generability: this semantic scope
refinement introduces no new user feature, grammar, type form, or schema.
It does not abolish a Reference construct globally. The selection follows
[Decision Validation](../../gates/DECISION_VALIDATION.md#gate-selection);
a new synchronized-reference construct requires its own feature review.

**Detailed reasoning:** [Decision Log](../../gates/DECISION_LOG.md#entry-copy-on-write-scope-and-reference-boundary-edr-106).
