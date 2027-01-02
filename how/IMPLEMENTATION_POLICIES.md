# Implementation Policies

> A **Policy** is a declarative constraint or preference within a
> single domain-specific area of implementation. Each Policy makes
> decisions independently within its area of responsibility. Policies
> are not part of the language — they are implementation choices.

## Relationship to Strategy

A **Strategy** is a named set of Policies. Policies are the building
blocks; a Strategy assembles them into a coherent profile.

```
Language Specification
        │
        ▼
Implementation Strategy  ← named set of Policies
        │
        ├── Allocation Policy
        ├── Algorithm Policy
        ├── Evaluation Policy
        ├── Lifetime Policy
        ├── Concurrency Policy
        └── ...
        │
        ▼
Implementation
```

## The Declarative Principle

**A Policy is declarative, not procedural.**

A Policy states *what* is preferred, not *how* to achieve it.

| ❌ Procedural (avoid) | ✅ Declarative (preferred) |
|---|---|
| `if speed then TimSort else MergeSort` | `Algorithm Policy = Adaptive` |
| `if low_memory then malloc else mmap` | `Allocation Policy = Arena` |

This keeps Policies orthogonal, composable, and independent of the
concrete implementation beneath them.

## Copy-on-Write Boundary

The [CoW scope clarification](../what/concepts/COPY_ON_WRITE.md) is accepted
by [EDR-106](decision_records/architecture/EDR-106-copy-on-write-scope-and-reference-boundary.md). CoW implements independent collection values; Allocation,
Algorithm, and Lifetime Policies may determine its storage and bookkeeping
mechanisms. This adds no Policy type or value. Borrowing, mutation
exclusivity, and observable destruction remain language-level constraints;
no Policy may turn CoW into shared mutable reference semantics or permit a
borrow to outlive its referent.

## Policy Catalogue

Each Policy type relates to one or more language concepts. A Policy
type is added when its first corresponding concept is designed (see
[`DECISION_VALIDATION.md`](gates/DECISION_VALIDATION.md) —
`IMPLEMENTATION_INDEPENDENCE_GATE`).

> **Note:** The exact many-to-many mapping between concepts and Policy
> types is pending validation. When a concept is designed, its Policy
> footprint must be determined (see `_language-design.md` § Policy footprint).

### Allocation Policy

**Status:** Accepted ([EDR-034](../decision_records/architecture/EDR-034-allocation.md))

**Related Concepts:** [`concepts/research/ALLOCATION.md`](../concepts/research/ALLOCATION.md)

Controls memory acquisition and deallocation strategy. Classified as **Policy** per D-04: allocation is an implementation choice about HOW primitives (`literal`, `pack`, `identifier`, `reference`) are materialised in memory — not a Language construct.

| Value | Description |
|-------|-------------|
| `Heap` | General-purpose heap allocator (malloc/free) |
| `Arena` | Region-based allocation, bulk deallocation |
| `Linear` | Sequential bump allocation, no deallocation |
| `GC` | Tracing garbage collection |
| `Static` | Compile-time fixed allocation, no runtime allocator |

### Algorithm Policy

**Status:** *Pending concept design.*

Controls the choice of algorithm implementations (sorting, searching,
hashing, etc.) where multiple correct implementations exist.

| Possible Values | Description |
|-----------------|-------------|
| `Adaptive` | Selects algorithm based on input characteristics |
| `MemoryOptimized` | Prefers algorithms with minimal memory footprint |
| `Parallel` | Prefers algorithms that exploit parallelism |

*Specific values will be formalised when the corresponding language
concept is designed.*

### Evaluation Policy

**Status:** *Pending concept design.*

Controls when and how expressions are evaluated.

| Possible Values | Description |
|-----------------|-------------|
| `Lazy Defaults` | Default arguments and some expressions evaluated lazily |
| `Eager` | All expressions evaluated immediately |

*Specific values will be formalised when the corresponding language
concept is designed.*

### Collection Indexing Policy

**Status:** *Accepted (EDR-082).* Decision locked by
[`concepts/research/important/INDEXING_ONE_BASED.md`](concepts/research/important/INDEXING_ONE_BASED.md)
(blockers B1–B4 resolved 2026-08-05).

**Related Concepts:** [`concepts/research/important/INDEXING_ONE_BASED.md`](concepts/research/important/INDEXING_ONE_BASED.md), `ITERATION_LOOP.md` (EDR-053), `SPAN.md` (EDR-064), RANGE (EDR-083), FFI (Milestone 8)

Controls the index base of built-in collection types. Classified as **Policy** per D-04: the base is a HOW decision (how indices map to positions), not a WHAT decision (what indexing means). The semantic rule is strategy-independent — every strategy (Default, Embedded, High-Performance) implements the same mapping.

| Value | Description |
|-------|-------------|
| `OneBased` | First element at index 1; last at `len(coll)`; inclusive range norm `1..N` everywhere (index access, slices, iteration) |

*No other value is permitted in v0.1 — a configurable index base (Pascal/Ada style) is rejected (violates Minimal Core and Orthogonality).*

### Range Semantics Policy

**Status:** *Accepted (EDR-083).* Decision locked by
[`concepts/research/essential/RANGE_SLICE.md`](concepts/research/essential/RANGE_SLICE.md)
and [`what/concepts/RANGE.md`](../../what/concepts/RANGE.md).

**Related Concepts:** RANGE (EDR-083), INDEXING (EDR-082), ITERATION_LOOP (EDR-053), ITERATOR_PROTOCOL (EDR-022), FFI (Milestone 8)

Controls the semantics of range literals. Inclusive-inclusive `1..N` is the only range semantic; `..=` is eliminated; `0..<N` is an FFI-boundary interop utility only.

| Value | Description |
|-------|-------------|
| `InclusiveInclusive` | `a..b` produces a..b inclusive (`b - a + 1` elements); empty range `end < start` is a value; step via `.step(n)` outside the literal |

*No other value is permitted in v0.1 — half-open or split exclusive/inclusive semantics contradict the EDR-082 norm.*

### Contract Enforcement Policy

**Status:** *Accepted inline (Tier 4, 2026-10-23)* by the CONTRACTS concept. No EDR; the decision does not change the behaviour of v0.1.

**Related Concepts:** [`what/concepts/CONTRACTS.md`](../what/concepts/CONTRACTS.md) § Contract Enforcement Policy

Controls which contract clauses are checked at run time. Classified as **Policy** per D-04: whether a check runs is a HOW decision; the meaning of a contract is the same under every value, and only what is detected changes. Granularity is staged: one value per build in v0.1, by kind of condition in v0.2, by position at a module boundary in v0.3.

Constructor admission for [constrained types](../what/concepts/CONSTRAINED_TYPES.md#construction) applies under both v0.1 values. Only proof of redundancy permits eliminating the predicate test.

| Value | Description |
|-------|-------------|
| `All` | Every clause not proved at compile time is checked (`requires`, `ensures`, `invariant`). Active in v0.1; the default of a debug build, selected in a release build by `--enforce-contracts` |
| `None` | Nothing is checked at run time; a violated contract is not detected. Active in v0.1; the default of a release build |
| `Preconditions` | Only `requires` is checked. **Reserved for v0.2** |
| `Boundary` | Only the clauses of the public functions of a module are checked. **Reserved for v0.3**; needs the definition of a module boundary and its rules |

*A reserved value cannot be selected in v0.1; selecting it is a build error with a hint that names the version. The choice is made by the build configuration, not in the text of the program.*

### Lifetime Policy

**Status:** *Pending concept design.*

Controls how object lifetimes are managed and when resources are
released.

| Value | Description |
|-------|-------------|
| `ReferenceCounting` | Reference-counted automatic memory management |
| `GarbageCollected` | Tracing garbage collection, deferred reclamation |
| `Manual` | Explicit allocation and deallocation by the programmer |
| `RegionBased` | Region- or arena-based bulk lifetime management |

*Specific values will be formalised when the corresponding language
concept is designed.*

### Region-Based Memory Sub-Policy (Allocation)

**Status:** Accepted ([EDR-035](../decision_records/architecture/EDR-035-region-based-memory-management.md))

**Related Concepts:** [`concepts/research/REGION_BASED_MEMORY_MANAGEMENT.md`](../concepts/research/REGION_BASED_MEMORY_MANAGEMENT.md)

Sub-policy within the Allocation Policy (EDR-034), effective when Allocation Policy is set to `Arena`. Defines how arena lifetimes are scoped and managed. Classified as **Policy** per D-04: region-based allocation refines HOW Arena allocation materialises memory, not WHAT allocation semantics are.

| Value | Description |
|-------|-------------|
| `ScopeRegion` | Arena lifetime inferred from lexical scope — arena created at scope entry, freed at scope exit. Compiler inserts arena operations automatically. |
| `ExplicitRegion` | Programmer explicitly declares arena lifetimes via annotations (`@arena`). Compiler validates. |
| `NoRegion` | No region-based allocation — falls back to another Allocation Policy value (Heap, GC, Static). |

### Execution Model Policy

**Status:** Accepted ([EDR-036](../decision_records/architecture/EDR-036-execution-program.md))

**Related Concepts:** [`concepts/research/EXECUTION_PROGRAM.md`](../concepts/research/EXECUTION_PROGRAM.md)

Controls how a fully-defined Execution Program is materialised and consumed. This is a *new* Policy type introduced by the Execution Program model. Classified as **Policy** per D-04: execution strategy is a HOW decision (how to run), not a WHAT decision (what the program means).

| Value | Description |
|-------|-------------|
| `Interpreted` | AST walking or bytecode VM — no compilation stage |
| `AOT` | Ahead-of-time compilation to native code |
| `JIT` | Just-in-time compilation, profile-guided optimisation |
| `WASM` | Compilation to WebAssembly |
| `Container` | Execution Program materialised as OCI container image (Docker-compatible) |

### Concurrency Policy

**Status:** *Pending concept design.*

Controls how concurrent tasks are scheduled and executed.

| Possible Values | Description |
|-----------------|-------------|
| `ThreadPool` | Fixed pool of worker threads |
| `WorkStealing` | Dynamic work distribution across threads |
| `EventLoop` | Single-threaded event-driven concurrency |
| `None` | Single-threaded execution, no concurrency |

*Specific values will be formalised when the corresponding language
concept is designed.*

### Syntax Policy

**Status:** *Pending concept design.*

Controls how syntax is parsed and interpreted, accommodating both
hand-written and LLM-generated code.

| Possible Values | Description |
|-----------------|-------------|
| `Strict` | Full parser; rejects any deviation from canonical syntax |
| `Lenient` | Tolerant parser; accepts common LLM-generated syntactic patterns (e.g., trailing commas, minor whitespace inconsistencies) |
| `Recovery` | Error-recovering parser; produces best-effort AST from malformed input |

*Specific values will be formalised when the corresponding language
concept is designed.*

### Verbosity Policy

**Status:** *Pending concept design.*

Controls the level of detail in generated code, error messages,
documentation, and diagnostic output.

| Possible Values | Description |
|-----------------|-------------|
| `Concise` | Minimal output; short identifiers, compact formatting |
| `Balanced` | Moderate verbosity; human-readable with sufficient context |
| `Explicit` | Full qualification, elaborated error messages, comprehensive diagnostics |

*Specific values will be formalised when the corresponding language
concept is designed.*

### Style Policy

**Status:** *Pending concept design.*

Controls code formatting and stylistic conventions, ensuring
consistent output from both human and LLM-generated code.

| Possible Values | Description |
|-----------------|-------------|
| `Canonical` | Enforces Orthon's canonical formatting rules |
| `Flexible` | Accepts stylistic variation within defined bounds |
| `LLMOptimized` | Prefers patterns that LLMs generate most predictably (e.g., explicit delimiters, consistent indentation, unambiguous grouping) |

*Specific values will be formalised when the corresponding language
concept is designed.*

### Toolchain Policy

**Status:** *Pending concept design.*

Controls which LLM Toolchain components are active and how they
interact with the language layer and execution environment.

| Possible Values | Description |
|-----------------|-------------|
| `Minimal` | Schema Provider only |
| `Standard` | Schema Provider + Code Completer + Static Analyser |
| `Full` | All Toolchain components enabled |
| `Offline` | No Toolchain components; no external LLM dependency |

*Specific values will be formalised when the corresponding language
concept is designed.*

### Error Policy

**Status:** *Pending concept design.*

Controls how errors are reported, formatted, and surfaced to the
programmer or LLM.

| Possible Values | Description |
|-----------------|-------------|
| `Human` | Natural-language error messages with suggestions and context |
| `Structured` | Machine-readable error codes and structured diagnostic data |
| `LLM` | Errors formatted for LLM consumption — structured context with actionable repair hints |

*Specific values will be formalised when the corresponding language
concept is designed.*

### Inference Policy

**Status:** *Pending concept design.*

Controls the depth and strategy of type and semantic inference
performed by the compiler and toolchain.

| Possible Values | Description |
|-----------------|-------------|
| `Local` | Inference limited to single expressions or statements |
| `Function` | Full function-body inference |
| `Global` | Cross-function and cross-module inference |
| `LLMAssisted` | Inference augmented by LLM-based semantic analysis for ambiguous or context-dependent cases |

*Specific values will be formalised when the corresponding language
concept is designed.*

## Extending the Catalogue

New Policy types are added as new language concepts are designed. Each
new Policy must:

1. Have at least one corresponding language concept (documented in
   `docs/how/concepts/research/`).
2. Pass the [`IMPLEMENTATION_INDEPENDENCE_GATE`](gates/DECISION_VALIDATION.md#gate-catalogue):
   the concept must be definable without reference to the Policy.
3. Define declarative values — not procedures.
4. Be added to this catalogue and cross-referenced from each
   related concept document.
5. If the Policy type already exists, verify compatibility with
   existing related concepts before adding new ones.

## See Also

- [`ARCHITECTURE.md`](architecture/ARCHITECTURE.md) § Implementation Strategy
- [`IMPLEMENTATION_STRATEGIES.md`](strategies/IMPLEMENTATION_STRATEGIES.md)
- [`DEFAULT_STRATEGY.md`](strategies/DEFAULT_STRATEGY.md)
- [`EMBEDDED_STRATEGY.md`](strategies/EMBEDDED_STRATEGY.md)
- [`HIGH_PERFORMANCE_STRATEGY.md`](strategies/HIGH_PERFORMANCE_STRATEGY.md)
