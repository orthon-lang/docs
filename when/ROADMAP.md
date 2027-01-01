# ROADMAP — Orthon Language Design Roadmap

> Process-oriented milestones for the Orthon language design project.
> Each milestone represents a stage in the design process, from Vision
> to Language Specification Freeze.

> **Status contract:** This document is the **design contract** — it defines
> *what* each phase must deliver and *in what order*. It intentionally carries
> **no completion status**. Live status (done / current / next) is tracked
> exclusively in [`../.planning/ROADMAP.md`](../.planning/ROADMAP.md) and
> [`../.planning/STATE.md`](../.planning/STATE.md).

---

## Overview

The milestones define dependencies for the frozen specification and the
implementation release. M1 also includes an early implementation check.

```
M1 — Orthon Language Spec (v0.1)
    │
    ├── Within M1: first compile and run (v0.0.1)
    │
    ├──► M2 — Standard Library & FFI
    │
    └──► M3 — Build System & Tooling

M1 + M2 + M3 ──► M4 — Implementation Release
```

**Key principle: Design before implement.** Specify the behavior of the
first runnable program before implementing that slice. M2–M4 retain their
post-Freeze scope. See [EDR-103](../how/decision_records/process/EDR-103-first-run-during-m1.md).

---

## M1 — Orthon Language Spec (v0.1)

**Goal:** Deliver a frozen, self-consistent v0.1 language specification —
designed through a rigorous architectural pipeline: from vision and principles,
through semantic model and primitive blocks, to derived features, syntax,
cross-cutting verification, execution model, and final freeze.

M1 follows the **11-level engineering design hierarchy**: each level produces
concrete artifacts and gates before the next begins.

```
Phase 1 — Foundation
    │
    ▼
Phase 2 — Semantic Model
    │
    ▼
Phase 3 — Primitive Blocks
    │
    ▼
Phase 4 — Derived Features & Decision Pipeline
    │
    ├──────────────────┐
    ▼                  ▼
Phase 5 — Syntax   Phase 6 — Cross-Cutting
    │                  │
    └────────┬─────────┘
             ▼
    Phase 7 — Execution & Optimization Model
             │
             ▼
    Phase 8 — Evolution Model & Freeze
```

**Dependencies:** Nothing (initial milestone).

### First compile and run (v0.0.1)

During M1, specify a small language slice with one reference program, its
expected result, and at least one invalid program with its expected rejection.
Implement the slice in the separate implementation repository and record the
build and run commands and the observed results. Use the findings to inform
ongoing specification work.

The first run depends on the slice's specified behavior and the infrastructure
needed to compile and run it. It can proceed before Freeze and before the
standard library, FFI, build system, and tooling milestones are complete.

---

### Phase 1: Foundation

**Goal:** Fix architecture stubs, consolidate Vision into one coherent block,
lock Design Principles as the constitutional level. Establish process
infrastructure so subsequent phases have a defined acceptance procedure.

**Steps:**

1. **Remediate concerns** — resolve architecture gaps, tech debt, governance
   issues from current codebase audit:
   - Fill `IR.md`, `PARSER.md`, `TYPE_CHECKER.md`, `NAME_RESOLUTION.md` stubs
   - Archive stale templates (`_adr.md`, `EXECUTION_IMAGE.md`)
   - Date-stamp/freshness metadata on all concept and architecture documents
   - Complete `FITNESS_FUNCTIONS.md` catalogue
   - Expand documentation principles beyond stub
   - Repository-wide cross-reference link audit
   - Document Glossary maintenance workflow

2. **Consolidate Vision** — produce a compact canonical `VISION.md` structured as:
   **Vision · Mission · Non-goals · Target Audience · Success Criteria**
   Keep existing docs (`GOALS.md`, `MANIFESTO.md`, `ZEN.md`, `WORKING_BACKWARDS.md`)
   as reference expansions.

3. **Lock Design Principles** — `DESIGN_PRINCIPLES.md` declared **closed for
   modification** (changes only via EDR). Every subsequent design decision
   references specific principles.

4. **Process infrastructure:**
   - `DECISION_PROCESS.md` — one-page decision authority (from GAP-03)
   - Collapse 12-step Concept Design Review → 5-step pipeline for solo author
   - Add throughput fitness functions to `FITNESS_FUNCTIONS.md`

**Vision & Philosophy deliverables:**

| Area | Deliverables |
|------|-------------|
| **Vision & Philosophy** | `VISION.md` (consolidated), `MANIFESTO.md`, `ZEN.md`, `GOALS.md` |
| **Design Method** | `WORKING_BACKWARDS.md` |
| **Design Principles** | `DESIGN_PRINCIPLES.md` — locked as constitution |
| **Decision Infrastructure** | `DECISION_VALIDATION.md`, `_language-design.md`, `IMPLEMENTATION_POLICIES.md`, TDR-001–TDR-009 |
| **Validation Methods** | Socratic, Scientific, Logical Analysis, TRIZ, Einstein |
| **Templates** | EDR templates (Architecture, Process, base), Design review template, Concept template |
| **Meta** | `README.md`, `AGENTS.md`, `GLOSSARY.md`, Documentation Principles, Philosophy |

**New artifacts:**
- `VISION.md` — consolidated (Vision · Mission · Non-goals · Audience · Success Criteria)
- `how/process/DECISION_PROCESS.md` — one-page decision authority
- `FITNESS_FUNCTIONS.md` — completed catalogue + throughput functions

**Exit criteria:**
- [ ] All concerns remediated or explicitly deferred
- [ ] Vision consolidated and approved
- [ ] Design Principles declared closed; change requires EDR
- [ ] Decision process documented and referenced from `AGENTS.md`
- [ ] All former `TODO.md` items migrated to tracked GSD requirements

---

### Phase 2: Semantic Model

**Goal:** Define *what a program means* at the foundational level — identity,
ownership, mutation, evaluation, visibility, lifetime — as a single unified
model. This is the most expensive part of language design; changing it later
is extremely costly.

**Steps:**

1. **Inventory existing semantic research:**
   - [Data Model](../how/concepts/research/essential/DATA_MODEL.md) — research under review.
     See the draft [Data Representation map](../what/DATA_REPRESENTATION.md) for current sources.
   - `OWNERSHIP.md` — ownership semantics
   - `MUTABILITY.md` — mutation model
   - `ALLOCATION.md` — memory allocation
   - `EQUALITY.md` — equality semantics
   - `FOUNDATIONAL_ABSTRACTIONS.md` — Data + Data Modifiers hypothesis

2. **Create `SEMANTIC_MODEL.md`:**
   Define each semantic dimension as a coherent whole:
   - **Identity** — What does it mean for two values to be "the same"?
   - **Ownership** — Who owns data? Linear, shared, borrowed?
   - **Mutation** — When and how do values change? Are data immutable by default?
   - **Evaluation** — When are expressions evaluated? Eager, lazy, mixed?
   - **Visibility** — What is visible where? Scoping rules, modules, privacy.
   - **Lifetime** — How long do values live? Stack, heap, arena, GC.

3. **Validate semantic model consistency:**
   - Check cross-dimension conflicts (e.g., ownership × mutation, evaluation × lifetime)
   - Check against all Design Principles
   - Write EDR accepting the Semantic Model

**New artifacts:**
- `what/SEMANTIC_MODEL.md` — unified semantic model
- EDR for Semantic Model acceptance

**Exit criteria:**
- [ ] All 6 semantic dimensions defined and internally consistent
- [ ] No contradictions with Design Principles
- [ ] Semantic Model EDR accepted

**Dependencies:** Phase 1 (Vision, Principles locked).

---

### Phase 3: Primitive Blocks

**Goal:** Identify the minimal orthogonal set of primitive building blocks.
Every derived feature must decompose into these. If a feature cannot be
decomposed, the primitive set is incomplete.

**Steps:**

1. **Analyse minimum viable set — starting hypothesis:**
   - `identifier` — named reference to a value
   - `literal` — inline value notation
   - `assignment` — bind value to name
   - `function` — parameterized computation
   - `call` — invoke a function
   - `attribute access` — access member of a composite value
   - `scope` — lexical boundary
   - `reference` — indirection to a value
   - `pack` — combine values into a composite
   - `unpack` — decompose a composite
   - `operator definition` — user-definable operator semantics

2. **Check for gaps:**
   - Each primitive must be orthogonal (no overlap, free composition)
   - Each primitive must be semantically justified (answers to Semantic Model)
   - Does any derived feature require a primitive not in the list?

3. **Create `PRIMITIVE_BLOCKS.md`:**
   - Full specification of each primitive
   - Composition rules (how primitives combine)
   - Verification: every concept research doc decomposes to primitives

4. **Write EDR accepting the Primitive Blocks set**

**New artifacts:**
- `what/PRIMITIVE_BLOCKS.md`
- EDR for Primitive Blocks acceptance

**Exit criteria:**
- [ ] All primitives are orthogonal (no overlap)
- [ ] Each primitive maps to Semantic Model
- [ ] Every known derived feature decomposes onto primitives
- [ ] Set is minimal — removing any primitive makes some feature inexpressible

**Dependencies:** Phase 2 (Semantic Model defines what primitives mean).

**Execution plans:** tracked in [`../.planning/ROADMAP.md`](../.planning/ROADMAP.md) (Phase 3).

---

### Phase 4: Derived Features & Decision Pipeline

**Goal:** Design every language feature through a rigorous pipeline — each one
decomposed to primitives, run through the 10-question Decision Pipeline,
classified as language/stdlib/external, and accepted via EDR.

**Steps:**

1. **Define the Decision Pipeline:**
   ```
   1. What problem are we solving?
   2. Is this a language problem or a library problem?
   3. Can it be solved with existing primitives?
   4. Does it violate any Design Principle?
   5. Does it add new semantics (vs. syntactic sugar)?
   6. Can it be expressed through composition?
   7. Can it be syntactic sugar over existing primitives?
   8. Is this an optimisation, not semantics?
   9. Does it affect backward compatibility?
   10. Is it worth adding at all?
   ```

2. **Create `DECISION_PIPELINE.md`** — the canonical decision flow.

3. **Classify and design all concepts:**
   For each concept in `how/concepts/research/`:
   - Run through Decision Pipeline
   - Decompose to Primitive Blocks (from Phase 3)
   - Classify: **Language** | **Standard Library** | **External Library**
   - If "Language": produce full concept design per Concept Design Review
   - Write EDR accepting the concept
   - Move accepted draft to `what/concepts/`

4. **Concepts in scope:**
   | Priority | Concepts |
   |----------|----------|
   | **Core** | `FUNCTIONS.md`, `ERROR_HANDLING.md`, `GENERICS.md`, `PATTERN_MATCHING.md`, `OWNERSHIP.md` |
   | **Control** | `ASYNC_AWAIT.md`, `CONCURRENCY.md`, `GENERATORS.md` |
   | **Data** | `SORTING.md`, `UNPACKING.md`, `OBJECT_INITIALIZATION.md`, `SPAN.md` |
   | **Meta** | `METAOBJECTS.md`, `LITERATE_PROGRAMMING.md`, `LLM_NATIVE_TOOLCHAIN.md` |
   | **Anti-pattern** | 10 `imperative-crutch-*.md` files (inform design) |

5. **Create `LIBRARY_BOUNDARY.md`:**
   - For each feature classified as "Standard Library": document boundary rationale
   - For "External Library": note as explicitly out of scope for M1
   - Canonical reference for language vs. stdlib vs. external

> **LLM Toolchain components** (Schema Provider, Code Completer, etc.)
> go through a parallel track with lighter gates:
> `ARCHITECTURAL_INTEGRITY_GATE`, `USER_VALUE_GATE`, `LLM_GENERABILITY_GATE`.

> **Existing partial concept docs** (`FOUNDATIONAL_ABSTRACTIONS.md`,
> `EQUALITY.md`, etc.) are considered **drafts / examples**. They will be
> formally reviewed through this Phase's process. A concept is
> registered only after acceptance via EDR (Architecture category).

> **Note on interactions:** This Phase only **identifies which concepts**
> each new concept interacts with. The detailed pair-wise interaction
> analysis is deferred to Phase 6 (Cross-Cutting), when the full set
> of accepted concepts is available.

**New artifacts:**
- `how/process/DECISION_PIPELINE.md` — the 10-question pipeline
- `what/LIBRARY_BOUNDARY.md` — language vs stdlib vs external classification
- Per accepted concept: `what/concepts/{NAME}.md` + EDR

**Exit criteria:**
- [ ] Decision Pipeline defined and applied to every feature
- [ ] Each feature decomposed to Primitive Blocks
- [ ] Each feature classified (Language / StdLib / External)
- [ ] All accepted concepts have EDRs
- [ ] Anti-pattern research completed and informs design

**Dependencies:** Phase 3 (Primitive Blocks must exist to decompose into).

---

#### Type system review

> **Proposed work only.** These items do not change phase exit criteria.
> See [EDR-107](../how/decision_records/process/EDR-107-type-system-reference.md).

Use the [type system](../what/TYPE_SYSTEM.md) to connect the Phase 4
follow-up work in the [planning roadmap](../.planning/ROADMAP.md) to
the M1 exit criteria. The [comparison](../how/concepts/research/TYPE_SYSTEM_TRADEOFFS.md)
supplies counterexamples. The [exclusions](../why/EXCLUDED_DIRECTIONS.md)
identify prior decisions.

- [ ] **04.4 — Primitive Closure Audit.** Derive the static rules for formation,
      identity, assignment, application, substitution, bounds and branches.
      Map the seven Representations to typing and access rules.
      Define the annotation boundary and local generalization restrictions.
      Resolve C-004, C-005 and C-010 in the [conflict register](../what/CONFLICT_REGISTRY.md).
      Test a false cast assertion against the static checking requirement.
      Document where inference terminates and where a principal type is claimed.
- [ ] **04.5 — MVP grading.** Test the proposed minimum with a typed lookup,
      an absent key, invalid input, a generic bound and a borrowed result.
      Record which ground types, recursive forms and access rules the scenarios
      require. Remove each candidate in turn and document the failed use case
      or the smaller equivalent. Verify dependency closure before assigning
      release scope.
  - [ ] Run the [Checked Application removal test](../how/concepts/research/essential/CHECKED_APPLICATION.md#phase-045-minimality-check)
        across modules. Compare one generic `@get` with the smallest
        alternative. Record the four outcomes, dependencies and cost of deferral.

- [ ] **Phase 5.** Show required annotations and disambiguation for generic calls,
      trait handles, closed variants and untagged unions. Check the
      [existing syntax queue](../how/syntax/README.md#decision-queue).
- [ ] **Phase 6.** Resolve [C-006 through C-009 and C-011](../what/CONFLICT_REGISTRY.md#open-conflicts)
      or record an explicit scope deferral. Test generalization with shared
      state, branch-dependent moves, escaping captures and public error sets.
      Record expected diagnostics and surviving access on each path.
- [ ] **Phase 7.** Trace preservation and progress for the selected examples. Distinguish
      finite representation from traversal termination. Compare view lifetime,
      predicate enforcement and declared allocation failures across strategies.
- [ ] **Phase 8.** Reconcile [typing gaps](../what/TYPE_SYSTEM.md#gaps-before-freeze) with
      the checker contract, specification and schema. Give each retained rule
      a successful case and a diagnostic or defined failure. Document the scope
      of soundness, completeness and principal-type claims and any deferrals.

##### Complete the minimum type system review

- [ ] **Subtask of [Phase 04.4 — Primitive Closure Audit](../.planning/ROADMAP.md#phase-044-primitive-closure-audit-inserted), criteria 1–2.**
      Complete the [five-part review](../what/TYPE_SYSTEM.md#proposed-minimum-for-v01)
      and supply the candidate minimum for Phase 04.5. The review has reached
      type formation and identity. Resume with the admissibility of
      [recursive type definitions](../what/concepts/ALGEBRAIC_DATA_TYPES.md#v01-review-three-questions-about-recursion).
  - [x] Agree on the review baseline. `Type` belongs to static semantics.
        `TypeInfo` is a first-class compile-time value.
  - [x] Agree on the order of introspection, AST generation and checking.
        Macros cannot depend on one another's expansion results.
  - [x] Agree on the [termination guarantee](../what/DIALECTICAL_TRADEOFFS.md#10-metaprogramming).
        A finite deterministic budget bounds compile-time evaluation.
  - [x] Use logical steps with selective charging.
  - [x] Agree on Iteration, Invocation and Built-in Work. Every infinite
        evaluation path must incur unbounded total cost.
  - [x] Agree on semantic costs for Built-in Work. Derived operations
        inherit the cost of their canonical decomposition.
  - [x] Give each independent required root evaluation its own budget.
        Nested work shares it. Optional folding cannot consume it.
  - [x] Use one fixed limit per specification version for all roots.
        Source code, build options and strategies cannot override it.
  - [x] Agree on the mandatory exhaustion diagnostic. Traces and
        profiling remain optional.
  - [x] Limit roots to a finite set determined by the source program.
        Derived evaluation inherits its budget. Dependencies between
        roots must be acyclic.
  - [x] Require decidable static checking without a separate semantic
        budget. Require finite-state progress or a decreasing structural
        measure. Keep rules lacking a termination argument outside the core.
  - [ ] Test direct and mutual recursion, transparent aliases and growing
        type arguments. Separate admissible definitions, finite value
        representation and termination of a traversal.
  - [ ] Justify termination of specialization, inference, trait resolution
        and associated type normalization together. Include repeated
        requests and chains of distinct requests with growing arguments.
  - [ ] Test exact exhaustion, a charge larger than the remaining
        budget and failure during AST generation. Check the diagnostic
        identifies both the root and the operation that could not run.
  - [ ] Specify cost rules for the remaining variable-cost primitives.
        Check that optimizations preserve budget outcomes.
  - [ ] Calibrate the limit against representative workloads before
        selecting a number. Include TypeInfo queries, nested schemas,
        AST generation and constant tables. Test both sides of the limit.
  - [ ] Verify that execution cannot continue indefinitely between
        charges. Include implicit calls,
        a lazy filter that rejects every input from an infinite source,
        and loops with an early `continue`.
  - [ ] Test shared constants, dependency cycles and successive
        specializations. Verify that generated initializers keep the
        originating macro's budget across phases.
  - [ ] Check required evaluation with optional folding enabled and disabled.
        Test a finite field projection, an infinite loop, mutually recursive
        helpers and excessive AST output. Verify that caching and expansion
        order cannot change the outcome.
  - [ ] Test the boundary of introspection before
        [macro expansion](../what/concepts/AST_MACROS.md#expansion-order).
        Compare two transformations inside one macro with a request for a
        different macro's output. Check name resolution for ordinary source
        code using generated declarations and diagnostics for cyclic requests.
  - [ ] Resolve [C-004](../what/CONFLICT_REGISTRY.md#open-conflicts) against
        [Decision 7](../.planning/notes/2026-10-18-graded-spec-growth.md#decisions).
        Reconcile EDR-031 with EDR-086. Specify what `TypeInfo` can expose,
        compare and carry into a declaration without introducing a dependency
        from static semantics on staging. Test hidden fields, recursive types
        and one-pass generation of a derived record.
  - [ ] Review the [named equality operations](../what/concepts/EQUALITY.md#named-function-equivalents)
        under EDR-017. Check type identity with `===` and `equal`, semantic
        equality with `==` and `eq`, and unchanged reference identity. Use
        a custom `Eq` example where switching the names changes the result.
  - [ ] Settle nominal and structural identity, aliases, function signatures,
        generic arguments, empty products and sums, and admissible recursion.
  - [x] Agree on the [Checked Application](../how/concepts/research/essential/CHECKED_APPLICATION.md)
        review baseline. One declaration with success type R and one
        implementation support ordinary and checked application.
  - [x] Agree on [default call inference](../how/concepts/research/essential/CHECKED_APPLICATION.md#one-call-form-under-review).
        Question 7.1 revised the default to ordinary application with proof.
        An explicit checked request or an exact expected `Result<R, E>`
        selects checking. Missing proof never switches the mode.
  - [x] Agree on [minimum evidence](../how/concepts/research/essential/CHECKED_APPLICATION.md#minimum-static-evidence)
        for the review. Use known values, enforced guarantees and stable
        control-flow facts with limited interval reasoning.
  - [x] Agree on the [eight evaluation invariants](../how/concepts/research/essential/CHECKED_APPLICATION.md#application-and-evaluation).
        Rejection skips the body and preserves completed argument effects.
  - [x] Agree on [ownership on rejection](../how/concepts/research/essential/CHECKED_APPLICATION.md#ownership-on-rejection).
        A completed move stands. An operation can return the resource in its typed error.
  - [x] Agree on [seven borrow invariants](../how/concepts/research/essential/CHECKED_APPLICATION.md#borrowed-results).
        Both result variants preserve the ordinary lifetime and access rules.
  - [x] Agree to preserve [nested results](../how/concepts/research/essential/CHECKED_APPLICATION.md#nested-results)
        for admission and body errors. Combining the errors is an explicit library operation.
  - [x] Agree on [function values and traits](../how/concepts/research/essential/CHECKED_APPLICATION.md#function-values-and-traits).
        Plain callbacks retain only the checked result. Trait members preserve
        the full contract through generic and dynamic dispatch across modules.
  - [x] Agree on [one indexing contract](../how/concepts/research/essential/CHECKED_APPLICATION.md#one-indexing-contract)
        under C. Ordinary `items[i]` and `items@get(i)` require the same
        evidence. Both modes use one declaration without a public `try_get`.
  - [x] Include [Checked Application](../how/concepts/research/essential/CHECKED_APPLICATION.md#proposed-minimum-and-limits)
        in the proposed mandatory v0.1 core under application and compatibility.
        Phase 04.5 will test minimality before release grading.
  - [x] Confirm the [decision summary](../how/process/ONE_QUESTION_AT_A_TIME.md#decision-summary-check)
        and its assumptions for all seven Checked Application decisions.
  - [x] Complete [teach-back](../how/concepts/research/essential/CHECKED_APPLICATION.md#teach-back).
        Missing proof rejects ordinary division. A checked call can return
        a typed error for a zero divisor.
  - [ ] Resolve the [remaining compatibility questions](../how/concepts/research/essential/CHECKED_APPLICATION.md#open-questions)
        before language acceptance. Cover explicit fallibility, contracts,
        inference, traits, default arguments, integer operations and borrowed
        results. Route spelling to the [syntax review](../how/syntax/CHECKED_APPLICATION_SYNTAX.md).
  - [ ] Review the proposed retirement of unions and singleton types against
        EDR-027, EDR-043, EDR-045, EDR-080 and EDR-086. Test known and unknown
        inputs against finite constraints. Account for each of the eight
        EDR-046 operations with a derivation, a documented loss or a deferral.
  - [ ] Complete compatibility and inference, closed alternatives and coverage,
        polymorphism and bounds, ownership and lifetime. Check each retained
        guarantee with a valid use and a counterexample. Record the limits
        of the safety claims and the cost of removing each mechanism.
  - [ ] After author sign-off, file the applicable amendments and synchronize
        the specifications, glossary, theses, syntax queue and conflict records.
        Hand off the remaining scope decisions to Phase 04.5.

### Phase 5: Syntax Design

**Goal:** Design syntax as the *external interface* of the semantic model —
not as an independent creative exercise. Syntax is derived from semantics,
not the reverse. Acceptance is governed by
[`how/SYNTAX_PIPELINE.md`](../how/SYNTAX_PIPELINE.md) (EDR-087).

**Steps:**

1. **Inventory and resolve all deferred syntax decisions.** Sweep the open
   syntax hypotheses in [`how/syntax/`](../how/syntax/) (decision queue) and
   close each one through the Syntax Pipeline **before** any per-concept
   syntax is produced. No deferred decision may be designed ad hoc.
2. **Establish syntax principles:**
   - One concept → one syntax
   - One symbol → one meaning (context-independent)
   - No significant whitespace
   - Named forms preferred over symbolic (when ambiguity risk)
   - Syntax is derived from semantics, not vice versa
3. **Produce syntax for each accepted Language concept:**
   - All canonical forms documented together (per AGENTS.md §4.2)
   - Syntax must be consistent across all concepts
   - Accepted syntax lands in `what/syntax/` (one record per construct)
4. **Validate syntax:**
   - No ambiguous parses
   - No context-dependent syntax
   - LLM generability check
   - Readability check — can a human predict the syntax from semantics alone?
5. **Update the hub and grammar:** `what/SYNTAX.md` (hub — principles +
   pointers), `what/syntax/` (records), `how/architecture/PARSER.md`
   (concrete grammar). Mark each resolved hypothesis in `how/syntax/` as
   "Resolved — see `SYNTAX.md` § …".

**Primary gates applied:** Syntax Acceptance Gates per
`DECISION_VALIDATION.md` § Gate Selection ("Syntax change" row):
`LOGICAL_CONSISTENCY_GATE`, `CONCEPTUAL_SIMPLICITY_GATE`,
`ARCHITECTURAL_INTEGRITY_GATE`, `LLM_GENERABILITY_GATE`
(see [`SYNTAX_PIPELINE.md`](../how/SYNTAX_PIPELINE.md)).

**New artifacts:**
- `how/syntax/` — open syntax hypotheses + decision queue
- `how/SYNTAX_PIPELINE.md` — syntax acceptance pipeline (EDR-087)
- `what/syntax/` — accepted syntax records (one per construct)
- `what/SYNTAX.md` — hub (principles + pointers)
- `how/architecture/PARSER.md` — updated with concrete grammar

**Exit criteria:**
- [ ] All open syntax hypotheses in `how/syntax/` resolved and folded into `SYNTAX.md`
- [ ] Every language concept has defined syntax
- [ ] No ambiguous or context-dependent syntax
- [ ] LLM generability gate passed for all syntax
- [ ] Syntax consistent across all concepts

**Dependencies:** Phase 4 (concepts must be accepted before syntax is designed).

---

### Phase 6: Cross-Cutting Review

**Goal:** Verify that all accepted concepts work together without conflicts.
Produce the Interaction Matrix and resolve all concept-boundary conflicts.

**Steps:**

1. **Build Interaction Matrix — key pairs to investigate:**

   | Pair | Risk |
   |------|------|
   | Generator × Error Handling | Resource lifetime across suspension points |
   | Pattern Matching × Types | Exhaustiveness with nominal vs structural |
   | Modules × Visibility | Cross-module access control |
   | Blocks × Closures | Variable capture and scope boundaries |
   | Async/Await × Error Handling | Exception propagation across async |
   | Ownership × Mutation | Shared mutation semantics |
   | Generics × Pattern Matching | Type parameter destructuring |

2. **Create `CROSS_CUTTING.md`** — full pair-wise interaction matrix

3. **Create `CONFLICT_REGISTRY.md`** — open conflicts and resolutions

4. **Resolve all conflicts before Phase 8**

**Primary gates applied:** `ARCHITECTURAL_INTEGRITY_GATE`,
`LOGICAL_CONSISTENCY_GATE`.

**New artifacts:**
- `what/CROSS_CUTTING.md` — interaction matrix
- `what/CONFLICT_REGISTRY.md` — conflicts and resolutions

**Exit criteria:**
- [ ] All concept pairs analysed
- [ ] All conflicts resolved or documented with EDR deferral rationale
- [ ] No unresolvable contradictions

**Dependencies:** Phase 4 (all concepts designed).

> **Input from Phase 4:** Each concept's Interactions section identifies which
> other concepts it interacts with. This Phase receives that list of affected
> pairs and performs the full pair-wise analysis.

> **Note on format:** The exact format of the interaction matrix requires
> separate investigation (see `docs/notes/interaction-matrix-format.md`).

---

### Phase 7: Execution & Optimization Model

**Goal:** Define the boundary between language semantics and implementation.
Document what is guaranteed by the language vs. what is an optimisation choice.

**Steps:**

1. **Create `EXECUTION_MODEL.md`:**
   - Define execution semantics — what the language guarantees about *how*
     a program executes
   - Execution Program as the semantics/execution boundary (see
     [`EXECUTION_PROGRAM.md`](../how/concepts/research/EXECUTION_PROGRAM.md))
   - Supported execution targets: Interpreter, AOT, JIT, LLVM, WASM, Container

2. **Create `OPTIMIZATION_MODEL.md`:**
   - Catalogue optimisations by category:
     | Category | Examples | Classification |
     |----------|----------|----------------|
     | Inlining | Function inlining | Optimisation |
     | Constant folding | Compile-time evaluation | Optimisation |
     | Escape analysis | Stack vs heap allocation | Optimisation |
     | Dead code elimination | Unused code removal | Optimisation |
     | Evaluation order | Expression sequencing | **Semantics** |
     | Memory layout | Struct field ordering | Depends on strategy |

3. **Reconcile with Implementation Strategies:**
   - Ensure `DEFAULT_STRATEGY.md`, `EMBEDDED_STRATEGY.md`,
     `HIGH_PERFORMANCE_STRATEGY.md`, `LLM_STRATEGY.md` are consistent
   - The "Semantics Before Optimization" principle now has a concrete reference

**Primary gates applied:** `IMPLEMENTATION_INDEPENDENCE_GATE`,
`LONG_TERM_MAINTAINABILITY_GATE`.

**New artifacts:**
- `what/EXECUTION_MODEL.md`
- `what/OPTIMIZATION_MODEL.md`

**Exit criteria:**
- [ ] Semantics vs. Optimisation boundary is explicit and unambiguous
- [ ] Every optimisation is classified
- [ ] All Implementation Strategies consistent with the model
- [ ] Execution Program concept formalised via EDR

**Dependencies:** Phase 6 (stable concept set), Phase 2 (Semantic Model).

---

### Phase 8: Evolution Model & Freeze

**Goal:** Define how the language evolves over time, then freeze v0.1.

**Step 8.1 — Evolution Model:**

- Versioning scheme (SemVer for language? Date-based?)
- Deprecation policy — how features are deprecated, removal timeline
- Experimental mechanism — opt-in, feature gates
- Breaking change policy — what constitutes breaking, migration path requirement
- Create `how/EVOLUTION_MODEL.md`

**Step 8.2 — Consistency Review:**
Review the language as a whole for uniformity, minimality, and absence of
special cases.

- Syntax consistency — similar constructs look similar
- No special cases — context-dependent behaviour is eliminated
- Naming uniformity — consistent naming conventions
- Operator uniformity — consistent operator semantics
- **Global minimality** — no concept duplicates another's responsibility.
  This is distinct from Phase 4's *internal* minimality (is each individual
  concept lean?). This checks *global* minimality — does the language as a
  whole have redundant, overlapping concepts?
  > *This is where approximately half of "interesting" features are removed.*

**Primary gates applied:** `CONCEPTUAL_SIMPLICITY_GATE`,
`LONG_TERM_MAINTAINABILITY_GATE`.

**Step 8.3 — Language Specification:**
Produce the canonical specification. No alternatives or rationale — it fixes
the language. Each section contains:
- Description • Syntax • Semantics • Constraints • Examples • Links to EDRs

**Deliverables:**
- `SPEC.md` — canonical language specification
- `SCHEMA.md` — machine-readable language schema (grammar, types, contracts)
  consumable by the LLM Toolchain

**Step 8.4 — Validation:**
Test the language design in practice before freezing.

- Write reference examples and real programs
- Implement known algorithms to find ergonomic issues
- **LLM generation tests** — validate that LLMs can generate correct Orthon
  code for each concept
- **Schema round-trip tests** — verify schema → generation → validation cycle
- Document ambiguities and friction points
- **Conformance test suite** — create `tests/` directory with Orthon
  programs covering every accepted concept, all canonical forms, edge
  cases, and interaction pairs from the Interaction Matrix; each test
  annotated with expected behaviour
- Produce new EDRs for issues discovered


**Step 8.5 — Freeze:**
Freeze the first version of the language specification.

- All validation issues resolved or deferred with documented EDR rationale
- A documented decision (EDR) confirms the final project name or alternative
- Specification is self-consistent and complete
- Version tagged (Orthon v0.1 Specification)
- Full link audit — zero dangling cross-references across the entire repository

**New artifacts:**
- `how/EVOLUTION_MODEL.md` — versioning, deprecation, experimental, feature gates
- `SPEC.md` — canonical frozen specification
- `SCHEMA.md` — machine-readable schema
- `docs/notes/whitepaper-strategy.md` — whitepaper plan finalised

**Exit criteria:**
- [ ] Evolution model documented and approved via EDR
- [ ] Global consistency review passed
- [ ] Validation programs written and reviewed
- [ ] LLM generation tests passed
- [ ] Zero dangling cross-references
- [ ] Specification frozen and tagged

**Dependencies:** Phase 7 (Execution Model part of frozen spec),
Phase 6 (cross-cutting issues resolved), Phase 5 (syntax resolved),
Phase 4 (concepts designed).

---

### Phase 9: Onboarding Material (post-Freeze, pre-M2)

**Goal:** Produce developer-facing learning materials so that someone
encountering Orthon for the first time can read, write, and understand
idiomatic programs without reading the full specification.

**Steps:**

1. **Tutorial / Getting Started** — `docs/tutorial/GETTING_STARTED.md`:
   write your first Orthon program, step by step.
2. **Language Tour** — `docs/tutorial/LANGUAGE_TOUR.md`: walk through
   each concept in learnability order, not specification order, with
   runnable examples.
3. **Cookbook / Idioms** — `docs/cookbook/`: idiomatic solutions to
   common problems (iteration, error handling, concurrency, etc.),
   serving as both documentation and a validation of the language's
   expressiveness.
4. **Cross-reference consistency check** — verify that all tutorial
   and cookbook examples are consistent with the frozen `SPEC.md`.

**New artifacts:**
- `docs/tutorial/` — getting-started guide and language tour
- `docs/cookbook/` — idiom-by-example reference

**Exit criteria:**
- [ ] Tutorial covers every accepted concept with runnable examples
- [ ] Cookbook demonstrates idiomatic solutions for at least 5 common
      programming tasks
- [ ] All examples consistent with frozen `SPEC.md`
- [ ] No undefined terms — every concept used in examples is defined
      in `GLOSSARY.md` or the tutorial itself

**Dependencies:** Phase 8 (frozen SPEC.md is the source of truth).

---

## M2 — Standard Library & FFI (post-Freeze)

**Goal:** Define the standard library architecture and foreign-function
interface.

| # | Item | Description |
|---|------|-------------|
| 8.1 | Standard Library | Collections, I/O, formatting, etc. |
| 8.2 | FFI & Interoperability | C ABI, embedding API |
| 8.3 | LLM Toolchain | Schema Provider, Code Completer, Code Generator, Static Analyser implementation |

> **C ABI consideration (deferred from M1):** C-interoperability problems
> and proposed solutions — platform C ABI as native ABI, native C-header
> parsing, C-header emission for own exports — are captured in
> [`../notes/c-abi-interop-consideration.md`](../notes/c-abi-interop-consideration.md).
> Deliberately deferred until this milestone; not semantic-core or syntax
> design.

**Dependencies:** M1 (stdlib and FFI depend on the complete language
specification).

---

## M3 — Build System & Tooling (post-Freeze)

**Goal:** Design the developer toolchain.

| # | Item | Description |
|---|------|-------------|
| 9.1 | Build System | Build system & package manager design |
| 9.2 | Tooling | Formatter, linter, LSP (Language Server Protocol) |

> **Tooling requirements collected during M1 design phases** are
> catalogued in [`how/tooling/`](../how/tooling/README.md). Each entry
> includes priority, language feature dependencies, and spec impact.
> Review this catalogue during M3 planning — it is the input for the
> Tooling milestone.

**Dependencies:** M1 (tooling depends on the frozen specification).

---

## M4 — Implementation Release (post-Freeze)

**Goal:** Bring the compiler and runtime to release readiness in the separate
implementation repository.

| # | Item | Description |
|---|------|-------------|
| 10.1 | Compiler | Compiler implementation |
| 10.2 | Runtime | Runtime library |
| 10.3 | Whitepapers | Publish launch whitepaper(s) alongside initial release |

**Release dependencies:** M1–M3. The first compile and run follows the M1
checkpoint above.

---

## Reference Documents

The following documents are **project reference materials**, available
throughout all milestones. They are not deliverables of any specific
milestone.

| Document | Purpose |
|----------|---------|
| `ARCHITECTURE.md` | Layered architecture definition |
| `FITNESS_FUNCTIONS.md` | Architectural fitness functions — measurable checks guarding against design decay |
| `whitepaper-strategy.md` (notes) | Whitepaper publication plan — timing, topics, and audience per milestone |
| `IMPLEMENTATION_STRATEGIES.md` | Strategy model: Default, Embedded, High-Performance |
| `DEFAULT_STRATEGY.md` | Default implementation strategy profile |
| `EMBEDDED_STRATEGY.md` | Embedded implementation strategy profile |
| `HIGH_PERFORMANCE_STRATEGY.md` | High-performance strategy profile |
| `LLM_STRATEGY.md` | LLM strategy profile — maximum LLM assistance during development |
| `PROCESS_INVENTORY.md` | Process-lens catalogue of all tools, methods, and approaches |
| `how/tooling/` | Forward-looking tooling requirements collected during language design |

> Concept-specific architecture documents (Parser, Type System, Name
> Resolution, IR) are initial stubs and will be designed through
> the Concept Design Review process (Epic 3).

---

## Guiding Principles

- **One milestone at a time.** Each milestone should be substantially
  complete before the next begins (unless explicitly scoped otherwise).
- **Design before implement.** Specify the behavior of a slice before
  implementing it. The frozen specification precedes M2–M4.
- **ADRs as you go (EDRs).** Engineering Decision Records are created alongside
  concept design decisions in Phase 4, not deferred.
- **Docs drive, code follows.** This repository contains *only* design
  documentation. The compiler and runtime live in a separate repository.
