# Copy-on-Write Ownership

> **Historical research warning (2026-12-05):** The author has separated
> shared mutable identity from CoW. The `shared`, no-ownership-tracking,
> concurrency, and storage claims below are historical proposals, not the
> accepted scope recorded in EDR-106. See the clarified
> [CoW concept](../../../../what/concepts/COPY_ON_WRITE.md) and the separate
> [Synchronized Reference hypothesis](SYNCHRONIZED_REFERENCE.md).

> **⚠️ DRAFT — This document is a preliminary draft.**
> It was created as exploratory research material for the Concept Design Review
> process (Milestone 2). A concept is registered only after
> acceptance via EDR (Architecture category).
>
> **Last updated:** 2026-07-22
>
> **⚠️ Syntax note:** Code examples use abstract syntax. Final syntax is subject
> to language-wide agreement and will be specified in Phase 5 (Syntax).

## Issue (Why)

How does a language manage memory safely without forcing all programmers through a borrow checker learning curve?

Existing approaches each have drawbacks:
- **Borrow checking** (Rust) — compile-time memory safety, but a steep learning curve. Ownership, lifetimes, borrowing, and NLL (non-lexical lifetimes) take significant time to master. Simple patterns (linked lists, graphs, self-referential structs) require advanced techniques.
- **Tracing GC** (Java, Go, Python) — automatic, but runtime overhead, unpredictable pauses, and no deterministic destruction.
- **Reference counting** (Swift, Python) — automatic, but cycle leaks and performance overhead on every reference operation.

The core problem: **memory safety should be automatic for common patterns** and explicit only when the programmer deliberately chooses shared mutable state.

## Principles

1. **Value semantics by default** — Assignment copies by value. No hidden sharing.
2. **Copy-on-write (CoW)** — Standard collections (lists, maps, sets) use CoW: assignment is cheap (shares data), mutation triggers a clone only if the data is shared.
3. **No borrow checker** — Ownership tracking is not part of the language. Safety comes from CoW semantics, not from linear type analysis.
4. **Explicit sharing** — The `shared` keyword makes a value's identity visible. Shared values are reference-counted (automatic).
5. **Concurrency safety** — `shared` values are marked as `!Send` and `!Sync` by the compiler, preventing data races in concurrent code.
6. **Deterministic destruction** — Values are destroyed at end of scope. No GC pause.

## Policy Footprint

| Policy Type | Role in the concept |
|---|---|
| Ownership Policy | Determines whether ownership is tracked at compile time (borrow checker) or runtime (CoW / RC) |
| Mutability Policy | Governs when mutation creates a copy (CoW) vs mutates in place (shared) |
| Allocation Policy | Controls heap allocation strategy — arena, RC, or GC |
| Concurrency Safety Policy | Ensures `shared` values do not cross thread boundaries unsafely |
| Destruction Policy | Defines when destructors run (deterministic end-of-scope) |

## Model (What)

Assignment creates a logical copy, but the compiler optimises using **copy-on-write**: the underlying data is shared until one of the references mutates it.

```orthon
# Copy-on-write — cheap, no deep copy until mutation
data = [1, 2, 3]
data2 = data                    # shares the same buffer
data2.append(4)                 # CoW: data2 gets its own copy now
# data is still [1, 2, 3]
# data2 is [1, 2, 3, 4]

# Immutable binding — prevents all mutation
data3 := [1, 2, 3]             # := immutable — cannot mutate
# data3.append(4)              # compile error: data3 is immutable

# Explicit shared reference — identity is visible
shared_vec = shared [10, 20]    # shared mutable reference
v = shared_vec                  # v is a reference to the same buffer
v.append(30)                    # mutates the shared buffer
# shared_vec is now [10, 20, 30]

# Shared values cannot safely cross threads
# compiler treats shared<T> as !Send + !Sync
```

Key features:
- **`name = value`** — mutable binding, value semantics with CoW.
- **`name := value`** — immutable binding, no mutation allowed.
- **`shared value`** — explicitly shared mutable reference. RC-managed.
- **`shared<T>` is `!Send + !Sync`** — the compiler prevents data races by disallowing `shared` in concurrent contexts (or requiring explicit synchronisation).

### When does CoW trigger?

The compiler tracks the **reference count** of each value at runtime (or statically when possible). Mutation triggers a clone when:
1. The value has more than one live reference.
2. The binding is mutable (`=`).
3. Immutable bindings (`:=`) never trigger CoW — they reject mutation at compile time.

### Explicit sharing with `shared`

The `shared` keyword makes shared identity syntactically visible:

```orthon
# Without shared — value semantics
a = [1, 2, 3]
b = a              # logical copy, CoW internally
b[0] = 99          # only b changes

# With shared — reference semantics
a = shared [1, 2, 3]
b = a              # b is a reference to a
b[0] = 99          # a changes too
```

## Default Strategy

Copy-on-write for all standard collections. Primitive types (Int, Float, Bool, String) use value semantics with inline storage. `shared` uses reference counting with cycle detection (trial deletion or backup GC for cycles only).

## Alternative Strategies

| Strategy | Description |
|---|---|
| Borrow checker (Rust) | Compile-time ownership tracking. Zero runtime overhead, full memory safety. Higher cognitive load. |
| Tracing GC (Java, Go) | Stop-the-world or concurrent GC. No ownership annotations, but runtime overhead and pauses. |
| Automatic Reference Counting (Swift) | RC with compile-time optimisations. Cycle leaks need weak references. |
| Region-based (C++ arenas) | Manual region allocation. Deterministic, no overhead, but programmer-managed lifetimes. |

## Open Questions

1. Can CoW be optimised to purely static decisions in most cases? (Escape analysis, uniqueness inference.)
2. How to handle graph structures and cycles with CoW + shared?
3. Should `shared` use RC with cycle detection or defer to a backup GC?
4. Interaction with FFI — how does CoW data map to C memory layouts?
5. Should there be an `unsafe` escape hatch for bypassing CoW?

## Decision History

*To be filled during Concept Design Review (Milestone 2).*

## Review 2026-12-05 — EDR-061 Amendment Scope

This review is LOCKED and recorded in
[EDR-106](../../../decision_records/architecture/EDR-106-copy-on-write-scope-and-reference-boundary.md),
which supersedes EDR-061. Earlier sections remain historical provenance.
The updated [concept text](../../../../what/concepts/COPY_ON_WRITE.md) is the
accepted scope clarification. The separate Reference hypothesis remains open.

### Proposed Resolution

1. Retain CoW's classification as StdLib / Implementation Strategy for independent collection values.
2. Remove `shared` keywords, shared mutable identity, and their RC/cycle requirements from the CoW decision. No separate `shared CoW` facility or CoW-specific reference type is introduced.
3. Remove claims that CoW replaces ownership or borrow checking. Borrowed access still obeys the existing exclusivity and lifetime rules.
4. Distinguish logical-value destruction from retention of shared backing storage. Destroying one logical copy must not invalidate another.
5. Leave Reference/Ownership and synchronized access to Foundation and the [separate hypothesis](SYNCHRONIZED_REFERENCE.md). CoW's scope resolution does not depend on selecting that hypothesis's name or primitive status.
6. Retain strategy-level questions about collection coverage, copying granularity, allocation, and optimization. Their details do not introduce shared mutable reference semantics.

### Alternatives and Selection

| Alternative | Assessment |
|---|---|
| Keep shared mutable identity inside CoW | Rejected by the author: shared observable mutation changes semantics, while CoW preserves independence |
| Wait for all Reference decisions before clarifying CoW | Unnecessary for the scope boundary; access and lifetime rules remain external constraints |
| Separate value-preserving CoW from Reference/Ownership | Selected review direction; keeps responsibilities distinct without a new primitive |

### Review Evidence and Remaining Work

The scope clarification aligns with Orthogonality, Minimal Core, and
Semantics Before Optimization. It introduces no syntax, so no new syntax
hypothesis or tooling requirement is needed. Checks cover independent
mutation of a copy, destruction of either logical copy, mutation with
exclusive storage, and rejection of conflicting access to a borrowed value.
The added glossary terms identify existing reference modes separately from
research terms; they do not accept a new type system.

These are document-level reasoning checks, not execution results. The
validation below covers this scope clarification; it does not validate a
complete CoW implementation or the separate Reference hypothesis. Formal
closure followed explicit Human Sign-off under
[AGENTS.md section 7.4](../../../../AGENTS.md#74-human-sign-off-mandatory-before-edr):
EDR-106 is filed, EDR-061 is marked superseded, both index tables and affected
status notes are updated, and G-04.1-1d is resolved. Other UAT findings and
Reference research are not closed by this review.

### Amendment Validation — 2026-12-05

**Decision type:** Semantic scope refinement plus preservation of the
existing optimization classification. This review does not introduce or
abolish a Reference construct globally; it withdraws Reference and
no-borrow-checker claims from the CoW decision. It does not change syntax.
Per [Gate Selection](../../../gates/DECISION_VALIDATION.md#gate-selection),
apply Logical Consistency and Architectural Integrity for semantic
refinement, Implementation Independence for the optimization boundary,
and optional Conceptual Simplicity and Long-Term Maintainability.

User Value is not repeated: no new user feature is proposed. LLM
Generability is not applied: no new grammar, type form, or schema is
introduced; abstract examples use existing operations. No empirical claim
about generated programs or compiler performance is made. The full seven
feature gates would be required for a new synchronized-reference construct,
which is outside this review.

| Gate | Method | Verdict for this amendment | Reasoning |
|---|---|---|---|
| Logical Consistency | Socratic Method | Pass | Two logical copies may share physical storage without sharing observable mutation. Dropping either cannot invalidate the other. Borrowing is access to a logical value and retains its exclusivity/lifetime obligations. The amended concept, registry, glossary, and persistent-collection comparison now agree on these distinctions. |
| Architectural Integrity | Logical Analysis | Pass | The semantic model owns value independence and borrowing; Strategy owns CoW storage realization. No new primitive, keyword, Policy type, or dependency from Core to a library is introduced. Foundation can decide shared identity without changing this boundary. |
| Implementation Independence | TRIZ | Pass | Separate the requirement of independent values from allocation and storage realization. Eager copying, CoW, uniqueness-based elision, and persistent storage may satisfy the same observable contract; CoW remains the selected default collection technique, not a mandatory reference-counting model. Embedded and other strategies need not adopt it to preserve value semantics. |
| Conceptual Simplicity | Scientific Method | Pass | The claim is limited to removing the CoW-specific sharing facility. The scenario matrix below distinguishes copy, borrow, and storage retention without adding a type or operation. Actual copy frequency and analysis precision remain unverified implementation questions. |
| Long-Term Maintainability | Einstein's Method | Pass | One sentence states the scope: CoW avoids unnecessary physical copying of independent values. Reference evolution and storage-algorithm evolution remain separate. The cost is retaining a precise boundary between logical lifetimes and physical storage, not adding another ownership mode. |

The relevant [language-design checklist](../../../gates/_language-design.md)
was reviewed for this amendment: classification is unchanged; no Core
addition is claimed; alternatives and source boundaries are explicit;
canonical syntax is unchanged; no syntax question or tooling requirement
was exposed. Allocation, Algorithm, and Lifetime are existing Policy names.
New reference terms in the glossary preserve their research status. English
and changed-link validation are part of the mechanical checks.

### Discriminating Scenarios

These are specification reasoning cases, not executed Orthon tests.

| Case | Required observation | Review result |
|---|---|---|
| Copy a collection, update the first element of the copy | The original stays unchanged; the example uses index 1 per EDR-082 | Pass after correcting index 0 in the concept and glossary |
| Update with exclusive backing storage | A physical copy is not required merely because mutation occurs | Pass; concept explicitly permits this |
| Destroy the original while a logical copy survives | The copy remains valid; internal storage is retained as necessary | Pass; independent lifetime is preserved |
| Destroy the copy while the original survives | The original remains valid | Pass by the same symmetric independence contract |
| Mutate a logical value with a conflicting live read borrow | Existing access rules reject the conflict; CoW is not permission to mutate | Pass; borrowed views are distinguished from copies |
| Use a shared mutable object or synchronized handle | Its contract is defined in Reference/Ownership, not by CoW | Pass; no CoW-specific handle is introduced |
| Retain an FFI pointer or copy a value containing resources | Existing lifetime/copyability obligations still apply; no blanket support is promised | Pass for scope; concrete APIs and representations remain open |

### Implementation Validator Report

**Goal:** Make CoW exclusively a value-preserving optimization and reconcile
the affected documentation without prematurely accepting Reference research.

| Check | Result | Evidence |
|---|---|---|
| CoW introduces no shared mutable semantics or new reference type | Pass | Concept, registry summary, glossary, and research routing agree |
| Borrowing and lifetime rules remain authoritative | Pass | Concept, policy boundary, strategy section, and trade-off ledger retain the existing obligations |
| Related collection description and example indexing agree | Pass | Removed reference-semantics wording for List and mandatory deep-copy wording for Tuple; corrected first-element examples to index 1 |
| Policy names and default-strategy boundary are documented | Pass | Footprint uses existing Allocation, Algorithm, and Lifetime Policies; mechanism details are explicitly open |
| Glossary research terms are not presented as accepted constructs | Pass | Owning and synchronized references carry explicit research status |
| Formal closure is complete | Pass | Explicit LOCKED sign-off recorded; EDR-106 filed, both index tables updated, and G-04.1-1d resolved |

**Overall:** Pass for the scoped amendment. EDR-106 resolves the historical
EDR discrepancy; remaining collection implementation and Reference research
questions are explicitly outside this closure.

### Concrete Amendment for Human Sign-off

Retain EDR-061's value-semantics optimization classification and default
collection strategy. Replace its CoW-specific `shared`, RC/cycle, and
no-borrow-checker assertions with the independent-value contract in the
updated concept. Retain removal of the old concept's inline-storage claims.
Scope the physical-storage copying cost to
cases where independent values still require the old storage. Treat eager
copying and copy elision as alternative realizations rather than rejecting
ownership checking or requiring GC/RC. Preserve existing borrow, lifetime,
and copyability constraints. Record the implementation work in the strategy
and policies without accepting pending Policy values. Shared mutable
identity and the new reference hypotheses remain separate Foundation work.

**Human Sign-off:** Reviewed-by: mniedre · Date: 2026-12-05 · Verdict: LOCKED.
The author explicitly replied LOCKED after reviewing the checked amendment.

**Formal outcome:** [EDR-106](../../../decision_records/architecture/EDR-106-copy-on-write-scope-and-reference-boundary.md)
supersedes EDR-061; G-04.1-1d is resolved. No new reference construct is accepted.

---

### Affected Documents (Historical Research Checklist)

The current closure and affected-document status are recorded in the
[accepted concept](../../../../what/concepts/COPY_ON_WRITE.md#affected-documents).
The original checklist below is retained as research provenance.

- [ ] `what/CORE_CONCEPTS.md`
- [ ] `what/SEMANTIC_MODEL.md`
- [ ] `what/PRIMITIVE_BLOCKS.md`
- [ ] `what/SYNTAX.md`
- [ ] `what/EXECUTION_MODEL.md`
- [ ] `what/GLOSSARY.md`
- [ ] `how/DESIGN_PRINCIPLES.md`
- [ ] `how/IMPLEMENTATION_POLICIES.md`
- [ ] `how/strategies/DEFAULT_STRATEGY.md`
- [ ] Other: `how/concepts/research/OWNERSHIP.md`, `how/concepts/research/MUTABILITY.md`, `how/concepts/research/ALLOCATION.md`, `how/concepts/research/CONCURRENCY.md`
