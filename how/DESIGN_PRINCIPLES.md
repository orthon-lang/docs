# Language Design Principles

> **🔒 Closed for modification.**
> `DESIGN_PRINCIPLES.md` is locked as the project's constitutional design authority. Any future change requires a **Tier 1 EDR** (Architecture category) per [`DECISION_PROCESS.md`](../how/process/DECISION_PROCESS.md) Guiding Rule 2.

These design principles serve the project's goals defined in
[`GOALS.md`](../why/GOALS.md). Each principle exists to advance one or
more of those goals. When a principle is ambiguous or conflicts with
another, the resolution is guided by the goals it serves.

---

```
Core Philosophy
├── Data First
├── Data Is Immutable by Default
├── Schema Separate from Representation
├── Intent Over Implementation
├── Orthogonality
├── Semantic Purity
├── Simplicity
├── Explicitness
├── Consistency
├── Uniformity
├── Explicit Semantics
├── Declarative With Static Guarantees
├── Named Before Symbolic
├── Minimal Core
├── Justified Solutions
├── Transparency
├── Principle of Parsimony
├── Idempotent Generation

Language Consistency
├── Representation Symmetry
├── Deterministic Behavior
├── Stable Mental Model

Execution Model
├── Semantics Before Optimization
├── Explicit Optimization
├── Correctness Before Performance

Software Design Principles
├── SOLID
├── DRY (Don't Repeat Yourself)
├── POLA (Principle of Least Astonishment)
```

# Core Philosophy

## Data First

Data is the primary abstraction.

Language constructs operate by transforming data into different representations.

**Lineage — Data-Oriented Programming.** Orthon's data model is an explicit
instance of the **Data-Oriented Programming (DOP)** paradigm (Yehonathan
Sharvit, *Data-Oriented Programming*, 2022). DOP's four principles and their
realization in Orthon: separate code from data (Data vs. Data Modifier),
represent data with generic structures (the seven Representations), data is
immutable ([Data Is Immutable by Default](#data-is-immutable-by-default)),
and schema is separate from representation
([Schema Separate from Representation](#schema-separate-from-representation)).
See [EDR-090](../how/decision_records/architecture/EDR-090-data-oriented-programming.md)
and [`GLOSSARY.md`](../what/GLOSSARY.md) § Data-Oriented Programming.


## Data Is Immutable by Default

Data does not mutate. Transforming data produces a new version of it; the
original remains unchanged.

Immutable-by-default is the semantic baseline for all bindings and values
([`SEMANTIC_MODEL.md`](../what/SEMANTIC_MODEL.md) § Mutation). Mutation is an
explicit, opt-in exception marked with `mut`, and — per Explicitness — a
mutation that does occur must be visible in the surface form of the code.
The compiler may use copy-on-write, structural sharing, or another
implementation as long as observable behaviour matches immutability
([EDR-106](../how/decision_records/architecture/EDR-106-copy-on-write-scope-and-reference-boundary.md),
[EDR-069](../how/decision_records/architecture/EDR-069-persistent-data-structures.md)).

Consequences: equality can be structural by default
([`EQUALITY.md`](../what/concepts/EQUALITY.md)), collections are immutable
by default ([EDR-041](../how/decision_records/architecture/EDR-041-collection-literal-syntax.md)),
and value semantics — assignment copies — holds without hidden aliasing
([`SEMANTIC_MODEL.md`](../what/SEMANTIC_MODEL.md) § Identity).


## Schema Separate from Representation

The schema imposed on data is separate from the data's representation.

Two orthogonal axes must not be conflated:

- **Representation** — the structural shape of data (Value, Tuple,
  Reference, Sequence, Set, Option, Result). Representation is always
  present and transparent: it is part of the type and visible in the type
  signature (see the [Data Representation map](../what/DATA_REPRESENTATION.md#seven-representations)).
- **Schema** — the nominal or constraint label imposed on data (an ADT
  variant, a trait bound, a Constrained Type). Schema is optional and is
  applied at the boundary — construction, assignment, parameter passing —
  never embedded in the representation itself.

Data carries no imposed semantic meaning until a Data Modifier or a schema
at a boundary interprets it. Type inference
([EDR-027](../how/decision_records/architecture/EDR-027-type-inference.md))
allows some annotations to be omitted. Constrained types
([EDR-080](../how/decision_records/architecture/EDR-080-constrained-types.md))
place validation at entry boundaries only. This principle makes the
schema/representation split explicit and reconciles it with transparent
representation.


## Intent Over Implementation

The programmer describes what should happen.

The compiler decides how to implement it efficiently.


## Orthogonality

Each language construct should solve exactly one problem.

Language features should be composable rather than overlapping. Complex
behavior should emerge from combining simple, orthogonal building
blocks.


## Semantic Purity

Each symbol or syntactic construct has exactly one meaning, independent of context.

```
.   user-defined properties
@   metadata
*   pack/unpack
()  call
[]  indexing
{}  mapping/literal
```

No exceptions. A symbol must never change its meaning depending on surrounding tokens or syntactic position.


## Simplicity

A language should be simple to learn, read, and reason about.

Every feature carries a cognitive cost. Simplicity is achieved not by limiting expressiveness, but by ensuring each construct earns its place.
Complexity belongs in the compiler, not the programmer.


## Explicitness

The meaning of code should be apparent from its surface form.

Behavior-changing operations — ownership transfer, mutability,
allocation — must be visible in the syntax. Code should not depend on hidden rules or implicit heuristics.

Explicitness is the goal; **Explicit Semantics** is the rule that enforces it.


## Consistency

Similar concepts should look similar. Different concepts should look different.

A consistent language reduces the learning surface area: once a pattern is learned in one context, it applies in all analogous contexts.

Consistency is the foundation of a **Stable Mental Model**.


## Uniformity

Equivalent concepts should be expressed in equivalent ways.

Once a user learns a language pattern, the same pattern should apply
consistently throughout the language.

All **immediate** invocations use the same call syntax, regardless of
what is being invoked:

```
fn()
method()
context()
decorator()
```

Invocation **in context** uses the closed two-operator family uniformly
(EDR-085): `ctx <- fn(args)` for a single owner (serialised, in order),
and the distribution operator for stateless workers (parallel; glyph
deferred to Phase 5). The same function is invoked in either form —
functions are colourless, so no construct gets its own calling convention.

All system-introspection access uses the same syntax:

```
obj@type
obj@name
obj@module
```

No construct gets its own special calling convention. No concept introduces a new access pattern that already exists under a different name.


## Explicit Semantics

Whenever an operation changes the meaning, lifetime, ownership, or
behavior of data, it should be expressed explicitly in the syntax.

The language should avoid hidden conversions and implicit semantic
changes.

## Declarative With Static Guarantees

The language provides declarative abstractions whose semantic guarantees
are verified at compile time — never left to the programmer's manual
discipline.

The language itself bears the burden of complexity. When a recurring
pattern can be captured as a declarative construct with a
statically-checkable contract, the language prefers this over an
imperative idiom that shifts correctness responsibility to the
programmer.

Modern language features — list comprehensions, context managers, Stream
API, Optional, pattern matching, records, coroutines — succeed because
they move incidental complexity from the programmer's manual discipline
to the language's automatic enforcement. Orthon follows this principle
systematically: what can be guaranteed statically should be guaranteed
statically.

Declarative abstractions are not merely syntactic sugar over imperative
code. They represent a transfer of responsibility: imperative code
requires the programmer to get every detail right every time; a
declarative abstraction with static guarantees transfers that
responsibility to the compiler.

## Named Before Symbolic

Every symbolic operator should have an equivalent named function.

Symbols improve brevity.

Named functions improve readability.

Both represent exactly the same semantics.


## Minimal Core

Orthon follows a **RISC-like design philosophy** for its core: a
minimal set of powerful, orthogonal primitives from which complex
behaviour emerges through composition. Adding specialised constructs
directly to the core — the "CISC approach" to language design —
is actively resisted. The language earns its expressiveness through
its Pattern and Library layers, not through core expansion.

See [`CORE_INCLUSION_FILTER.md`](architecture/CORE_INCLUSION_FILTER.md)
for the procedural decision rule that determines what belongs in the
core versus what should be composed at a higher layer.

The language must have a **minimal, but sufficient, core** that does not
require change as new technologies, platforms, or optimisation techniques
emerge.

Language evolution occurs not through changes to the Core, but through
development of:

- **Implementation Strategy** — how semantics are realised
- **Standard Library** — higher-level abstractions built on primitives

Program semantics remain unchanged as implementations evolve freely.

### Responsibility Separation

```
User Program
       │
       ▼
Core Language — semantic primitives (what the program means)
       │
       ▼
Implementation Strategy — named set of Policies (how it is realised)
       │
       ▼
Standard Library — interface contracts (high-level abstractions)
       │
       ▼
Platform Implementation — concrete compiler, runtime, platform
```

Each level is responsible for its own domain.

- **Core** defines the meaning of the program — the semantic primitives.
- **Implementation Strategy** defines how each concern is realised
  through declarative Policies.
- **Standard Library** provides high-level abstractions and interface
  contracts built on Core primitives.
- **Implementation** leverages the capabilities of a specific platform.

### Consequence

The emergence of a new capability must not require changing the language.

For example, when GPU computing emerged:

```
sort(data)
```

does not change. The **Strategy** changes — an `Algorithm Policy` selects a
GPU-optimised sorting implementation. The same applies to NUMA, quantum
computing, new sorting algorithms, new garbage collectors, or a different
allocator: the **Strategy and Library** adapt. The **Core remains the same**.

Orthon Core should become a **stable interface between any program and
any implementation** — a semantic instruction set for the programmer.

### Core Change Criterion

**The Core changes only when new semantics cannot be expressed through
composition of existing Core primitives.**

In all other cases, the solution must live at the level of:

- Implementation Strategy (Policies)
- Standard Library (new abstractions on existing primitives)
- Platform Implementation (concrete realisation)

This rule protects the language from gradual specification bloat. If
enforced strictly, after many years the language specification remains
nearly unchanged, while implementations continue to evolve — similar to
RISC architectures: a small, stable set of primitives, with evolution
happening around them. In Orthon's case, these primitives are the
**Orthon Primitive Blocks** — the immutable foundation upon which
implementation strategies and the standard library are built.

The Core is not "assembly for the machine." It is a **Semantic ISA** —
a semantic instruction set for the programmer. The compiler translates
this semantics into concrete implementation.

### Semantic Dependency Hierarchy

The language enforces a strict **Dependency Flow** rule: each level in
the Semantic Dependency Architecture depends only on levels below it.
This is formalised as a 6-level pyramid in the architecture document:

```
Applications     ─── depends on ─── Frameworks
Frameworks       ─── depends on ─── Standard Library
Standard Library ─── depends on ─── Language Patterns
Language Patterns ─── depends on ─── Primitive Operations
Primitive Operations ─── depends on ─── Data Model
```

- **Level 0 (Data Model):** What exists — Data, Data Modifiers,
  Representations.
- **Level 1 (Primitive Operations):** Atomic language operations
  — variables, functions, call, pack/unpack, attribute access,
  metadata access, condition, loop, closure, exceptions.
- **Level 2 (Language Patterns):** Compositions of Level 0–1
  constructs — `context`, `decorator`, `property`, pattern
  matching, `async`/`await`, generators.
- **Level 3+:** Standard Library, Frameworks, Applications —
  increasingly higher abstractions built on the layers below.

This hierarchy ensures orthogonality is maintained by construction:
no Language Pattern can introduce a dependency on a Framework,
and no Primitive Operation can depend on a Language Pattern.

For the full architecture, see
[`ARCHITECTURE.md`](../how/architecture/ARCHITECTURE.md) § Semantic Dependency Architecture.

**Related:**

## Justified Solutions

Every problem deserves its own tool.

A solution is justified by being the right match for the specific problem — not by familiarity, fashion, or convenience.


## Transparency

Every design decision must be traceable from its originating idea through
to the final decision.

When a new concept is introduced or an existing one is modified, the full
path must be documented:

- **Origin** — what idea, problem, or gap prompted the change
- **Considered alternatives** — what other approaches were evaluated
- **Rationale** — why the chosen solution was selected over alternatives
- **Gate review** — how the decision satisfies the Language Design Gate
- **Impact** — which existing concepts, documents, or decisions are affected

Transparency serves both as a process guard and an architecture health
metric:

**Gate guard.** If a proposal is similar to one already rejected by the
Language Design Gate, the record of that rejection must be consulted
before re-opening the discussion. Re-opening requires the proponent to
explicitly state what circumstances have changed and why the original
grounds for rejection no longer apply. A proposal that rehashes a
rejected idea without new context is dismissed without review.

**Architecture metric.** A concept that requires more than one
substantive semantic change after its initial Gate approval triggers a
mandatory architectural review. Frequent revision of a single concept
suggests poor factoring in the architecture itself, not merely an
incomplete design. Clarifications, documentation improvements, and
additive scope extensions do not count toward this threshold — only
changes that alter previously approved semantics.

Traceability without a decision journal is impossible. See
[`docs/how/gates/_language-design.md`](../how/gates/_language-design.md)
for the Gate checklist and
[`docs/how/architecture/FITNESS_FUNCTIONS.md`](../how/architecture/FITNESS_FUNCTIONS.md)
for the architecture fitness functions catalogue.

A design decision without a traceable path is indistinguishable from
arbitrary choice.


## Principle of Parsimony

When multiple valid solutions exist for a given problem, prefer the one
that introduces the fewest additional assumptions or entities.

Parsimony serves as the tiebreaker when the Language Design Gate and
Decision Validation gates produce ambiguous or evenly balanced results.
A solution that requires fewer new concepts, fewer special cases, or
fewer implicit rules is preferred over one that requires more — all else
being equal.

This principle also applies when evaluating controversial Engineering
Decision Records (EDRs): among competing alternatives with comparable
merit, the most parsimonious explanation and solution should be adopted.

> *Entia non sunt multiplicanda praeter necessitatem.*
> (Entities must not be multiplied beyond necessity.)


## Idempotent Generation

The language and standard library are designed so that the same
specification (expressed as a prompt, schema, or code fragment)
produces semantically equivalent code across repeated generations.

This principle serves the LLM-native development paradigm: when an LLM
generates the same function twice, the result must be semantically
equivalent — same preconditions, postconditions, observable behaviour,
and type structure. Cosmetic variation (variable names, comments,
formatting) is acceptable; semantic variation is not.

### Enforcement

1. **No hidden global state affecting semantics** — implicit mutable
   global state, process-wide singletons, and ambient authority are
   prohibited or require explicit declaration.

2. **Deterministic iteration** — built-in collections iterate in a
   documented, stable order. Non-deterministic iteration requires
   explicit opt-in.

3. **Explicit time and randomness** — time- and entropy-dependent
   functions receive their source explicitly (clock, RNG), not from
   ambient state.

4. **Import-order independence** — module initialisation order does
   not affect runtime semantics. Module-level side effects are
   prohibited.

5. **Canonical compilation** — the same source always produces the
   same compiled output. No build-timestamp, hostname, or path
   dependencies in the binary output.

See [`IDEMPOTENT_GENERATION.md`](concepts/research/IDEMPOTENT_GENERATION.md)
for the full research concept.

---

# Language Consistency

## Representation Symmetry

Reversible transformations should use symmetric syntax.

Unary operators transform **representations**, not values.

-   Prefix form creates an alternative representation.
-   Postfix form restores the original representation.

Examples:

``` text
&value   → Reference
ref&     → Value

*values  → Pack
pack*    → Values
```

Any reversible transformation of a representation should be expressed
using symmetric syntax.

------------------------------------------------------------------------

## Deterministic Behavior

The same source code should behave identically across optimization
levels and implementations.

Program behavior must not depend on hidden implementation details such
as object interning, escape analysis, copy elision, object pooling, or
implementation-specific caching.

Only performance characteristics may differ.

------------------------------------------------------------------------

## Stable Mental Model

Programmers should reason about language semantics, not compiler
internals.

Users should never need to understand implementation details to predict
program behavior.

# Execution Model

## Semantics Before Optimization

Language semantics are independent of optimization.

A correct Orthon program must produce the same observable behavior
regardless of optimization level. Optimization may improve performance,
memory usage, or code generation, but it must never alter the program's
meaning.

------------------------------------------------------------------------

## Explicit Optimization

Optimization is explicit, never implicit.

Performance-oriented execution strategies are enabled intentionally by
the programmer rather than silently applied by the language.
\nThe default execution model favors predictability over performance.

------------------------------------------------------------------------

## Correctness Before Performance

Correctness always takes precedence over performance.

Performance improvements are valuable only when they preserve clarity, determinism, and the defined semantics of the language.

---

# Software Design Principles

## SOLID

The same SOLID principles that guide good software engineering also guide the design of Orthon itself.

-   **Single Responsibility** — Core, Standard Library, and
    Implementation Strategy each have one responsibility.
-   **Open/Closed** — The Core Language is closed for modification;
    behavior is extended through the Standard Library (new contracts)
    and Implementation Strategies (new realisations).
-   **Liskov Substitution** — Different implementation strategies are interchangeable without changing program semantics.
-   **Interface Segregation** — Programs depend on a minimal, coherent language interface.
-   **Dependency Inversion** — High-level code depends on language abstractions, not runtime implementation details.

This architecture makes the language maintainable, evolvable, and implementation-independent.

## DRY (Don't Repeat Yourself)

No construct should exist twice.

If a concept can be expressed through a single mechanism, the language
must provide exactly one way to express it. Duplicate mechanisms for
the same concept introduce unnecessary cognitive load, violate
orthogonality, and create confusion about which form to use.

For example, Python provides both `*args` and `**kwargs` to express
variable-positional and variable-keyword arguments — two distinct
syntactic mechanisms for the same underlying idea: variable-argument
functions. In Orthon, `*` is universal: a single operator handles all
variable-argument patterns, eliminating the redundancy.

A language that violates DRY forces its users to violate it too.

## POLA (Principle of Least Astonishment)

An operator always means the same thing.

The meaning of an operator must not depend on syntactic context or
surrounding tokens. Context-dependent role reversal — where the same
symbol means opposite things depending on where it appears — violates the
Principle of Least Astonishment. The programmer should never need to check
context to determine what an operator does.

One case is permitted: direction may be determined by position when the
construct form and the destruct form are mirror images of each other
(Representation Symmetry). Prefix `*x` collects when it appears in a
receiving position (parameters, patterns) and spreads when it appears in a
sending position (call arguments, literals), exactly as `(x, y)` builds a
tuple on one side of `=` and takes it apart on the other. The two roles are
one mirrored form, not two meanings. Role reversal between constructs that
are not mirror images remains a POLA violation.

The interplay between prefix `*` and numeric multiplication is an open
question, because no arithmetic operators are formally specified yet; see
[EDR-096](decision_records/architecture/EDR-096-redesigned-unpacking-syntax.md).

POLA follows from **Consistency** and **Uniformity**: once a user learns
what `*` means, that meaning is preserved everywhere.

---

# Documentation Principles

See [DOCUMENTATION_PRINCIPLES.md](../how/DOCUMENTATION_PRINCIPLES.md).
