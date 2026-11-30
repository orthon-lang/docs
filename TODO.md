# TODO — Orthon Language

> All items owned by **Solo Author** unless otherwise noted.

> **⚠ Urgent:** These items address systemic pipeline throughput gaps identified in
> `docs/notes/pipeline-throughput-gaps.md`. They should be prioritised before
> milestone work to unblock the design pipeline.
>
> **Tracking Model:** `.planning/REQUIREMENTS.md` is the canonical GSD requirement source.
> Future items should be tracked there. Items below link to their corresponding requirement IDs.

## Pipeline & Process Gaps

- [ ] **GAP-01:** Run ONE concept through the full pipeline — take `EQUALITY.md` or `DATA_MODEL.md`, push through a 3-step process (Problem → Principle Check → Examples), accept into `CORE_CONCEPTS.md`
  - **Owner:** Solo author
  - **Target:** Phase 4
  - **Ref:** `docs/notes/pipeline-throughput-gaps.md` § Top-5 #1
  - **Req:** CONCEPT-ESS-01 (Phase 4)
- [x] **GAP-02:** Collapse the concept design review to a 5-step pipeline suitable for solo authorship; reserve full gate mechanism for retroactive refinement
  - **Owner:** Solo author
  - **Target:** Phase 1.1
  - **Ref:** `docs/notes/pipeline-throughput-gaps.md` § Top-5 #2, § Minimal Pipeline
  - **Req:** PROC-02
  - **Superseded:** The 5-step collapse was an interim state. The canonical review is now the **8-step** procedure with a Convergence Check (Human Sign-off) as Step 7 — `docs/how/concept-design-review.md`, `docs/how/CONCEPT_PIPELINE.md` § 5.
- [x] **GAP-03:** Create `DECISION_PROCESS.md` — one-page decision authority extracted from `AGENTS.md` and `concept-design-review.md`; update `README.md` and `AGENTS.md` to reference it
  - **Owner:** Solo author
  - **Target:** Phase 1.1
  - **Ref:** `docs/notes/pipeline-throughput-gaps.md` § Top-5 #3
  - **Req:** PROC-05
- [x] **GAP-04:** Add throughput fitness functions to `FITNESS_FUNCTIONS.md` — minimum: concepts-in-flight, oldest open proposal age
  - **Owner:** Solo author
  - **Target:** Phase 1.1
  - **Ref:** `docs/notes/pipeline-throughput-gaps.md` § Top-5 #4
  - **Req:** FITNESS-01
- [x] **GAP-05:** The next EDR must be a language design decision (not meta-process) — reorient the EDR system to its stated purpose
  - **Owner:** Solo author
  - **Target:** Phase 2
  - **Ref:** `docs/notes/pipeline-throughput-gaps.md` § Top-5 #5
  - **Req:** SEM-03 (Phase 2)

## Documentation Debt

- [ ] **DOC-01:** Restore the correctness-by-construction glossary terms dropped by commit `8dcf201` — Boolean Blindness, Correctness by Construction (CbC), Frame Condition, Invariant Classification, Parse Don't Validate, Refinement Type
  - **Owner:** Solo author
  - **Target:** unscheduled
  - **Ref:** `.planning/todos/pending/restore-cbc-glossary-terms.md` (evidence: `git show 8dcf201 -- what/GLOSSARY.md`)
  - **Req:** DEBT-18
- [ ] **DOC-02:** Translate the remaining non-English content in repository files — ~170 Russian lines across five files: `how/concepts/research/essential/EXECUTION_POLICY_HYPOTHESIS.md` (14), `how/concepts/research/deferrable/DIALECTS.md` (1), `notes/idioms-overview.md` (35), `notes/idioms-deep-dive.md` (48), `notes/prototype-vs-trait.md` (72)
  - **Owner:** Solo author
  - **Target:** unscheduled
  - **Ref:** `.planning/todos/pending/translate-non-english-content.md` (scan: `git grep -lP '[\x{0400}-\x{04FF}]' -- '*.md'`)
  - **Req:** DEBT-19

- [ ] **DOC-03:** Replace `->` with `:` wherever it introduces a return type in Orthon function declarations across the documentation. For example, update `fun compute(a: Int, b: Int) -> Int` to `fun compute(a: Int, b: Int): Int`. Preserve arrows used for other purposes.
  - **Owner:** Solo author
  - **Target:** unscheduled

## Fitness Function Backlog

- [ ] **FITNESS-02:** Review existing fitness functions and create an individual EDR for each function that lacks one, following EDR-101.
  - **Owner:** Solo author
  - **Target:** unscheduled
  - **Ref:** `.planning/todos/pending/fitness-functions-individual-edrs.md`
  - **Req:** FITNESS-02
- [ ] **FITNESS-03:** Design and add the Interaction Coverage fitness function with its own EDR.
  - **Owner:** Solo author
  - **Target:** unscheduled
  - **Ref:** `.planning/todos/pending/fitness-function-interaction-coverage.md`
  - **Req:** FITNESS-03
- [ ] **FITNESS-04:** Design and add the Unresolved Conflict Age fitness function with its own EDR.
  - **Owner:** Solo author
  - **Target:** unscheduled
  - **Ref:** `.planning/todos/pending/fitness-function-unresolved-conflict-age.md`
  - **Req:** FITNESS-04
- [ ] **FITNESS-05:** Evaluate whether Composition Surface and Deterministic Behavior use useful, currently applicable measurements.
  - **Owner:** Solo author
  - **Target:** unscheduled
  - **Ref:** `.planning/todos/pending/review-composition-surface-and-deterministic-behavior.md`
  - **Req:** FITNESS-05

## Milestone 0 — Vision

- [x] review Manifesto (`docs/why/MANIFESTO.md`), Vision (`docs/why/VISION.md`), Zen (`docs/why/ZEN.md`) using Working Backwards rationale (`docs/why/WORKING_BACKWARDS.md`)
  - **Owner:** Solo author
  - **Target:** Phase 1.1
- [x] validate criteria-based algorithm selection idea (`docs/notes/criteria-based-algorithm-selection.md`)
  - **Owner:** Solo author
  - **Target:** Phase 1.1

## Milestone 1 — Language Inventory

- [ ] research Pattern Matching concept (`docs/how/concepts/research/PATTERN_MATCHING.md`)
  - **Owner:** Solo author
  - **Target:** Phase 3
- [ ] research Error Handling concept (`docs/how/concepts/research/ERROR_HANDLING.md`)
  - **Owner:** Solo author
  - **Target:** Phase 3
- [ ] research Ownership concept (`docs/how/concepts/research/OWNERSHIP.md`)
  - **Owner:** Solo author
  - **Target:** Phase 3
- [ ] research Generics / Traits concept (`docs/how/concepts/research/GENERICS.md`)
  - **Owner:** Solo author
  - **Target:** Phase 3
- [ ] research Async/Await concept (`docs/how/concepts/research/ASYNC_AWAIT.md`)
  - **Owner:** Solo author
  - **Target:** Phase 3
- [ ] research Object Initialization concept (`docs/how/concepts/research/OBJECT_INITIALIZATION.md`)
  - **Owner:** Solo author
  - **Target:** Phase 3
- [ ] research Concurrency / Actors concept (`docs/how/concepts/research/CONCURRENCY.md`)
  - **Owner:** Solo author
  - **Target:** Phase 3
- [ ] research Literate Programming concept (`docs/how/concepts/research/LITERATE_PROGRAMMING.md`)
  - **Owner:** Solo author
  - **Target:** Phase 3
- [ ] research Sorting Stability concept (`docs/how/concepts/research/SORTING.md`)
  - **Owner:** Solo author
  - **Target:** Phase 3
- [ ] research Unpacking / Destructuring concept (`docs/how/concepts/research/UNPACKING.md`)
  - **Owner:** Solo author
  - **Target:** Phase 3
- [ ] research Generators / Yield concept (`docs/how/concepts/research/GENERATORS.md`)
  - **Owner:** Solo author
  - **Target:** Phase 3
- [ ] research Metaobjects concept (`docs/how/concepts/research/METAOBJECTS.md`)
  - **Owner:** Solo author
  - **Target:** Phase 3
- [ ] research Span / Memory View concept (`docs/how/concepts/research/SPAN.md`)
  - **Owner:** Solo author
  - **Target:** Phase 3
- [ ] research Discriminated Unions with discriminator field concept
      (`docs/how/concepts/research/important/DISCRIMINATED_UNIONS.md`)
  - **Owner:** Solo author
  - **Target:** Phase 3
  - **Ref:** Pydantic `DiscriminatedUnion(discriminator='kind')` — an explicit discriminator for union types; LLM-native: the LLM knows exactly which field to write
- [ ] research Strict/Lax Modality concept
      (`docs/how/concepts/research/deferrable/STRICT_LAX_MODALITY.md`)
  - **Owner:** Solo author
  - **Target:** Phase 3
  - **Ref:** Pydantic `model_config(strict=True)` — an explicit strict/lax mode choice at the type or module level; overlaps with the Execution Model and `TYPE_SYSTEM.md`
- [ ] research Dual-Use Schema concept (validation + serialization + prompt generation)
      (`docs/how/concepts/research/deferrable/DUAL_USE_SCHEMA.md`)
  - **Owner:** Solo author
  - **Target:** Phase 3
  - **Ref:** Pydantic ships one model → `model_validate_json()` + `model_dump()` + JSON Schema; Orthon separates these concerns — a unified approach needs research

## Milestone 2 — Anti-pattern & Declarative Design Analysis

Analysis of imperative crutches (anti-patterns from Python/Java) and
projection of conclusions onto Orthon's design. Each topic has a file in
`docs/how/concepts/research/imperative-crutch-*.md`.

- [ ] research: Collections & Loops — implications for Orthon collection API
      (`docs/how/concepts/research/imperative-crutch-collections-loops.md`)
  - **Owner:** Solo author
  - **Target:** Phase 3
- [ ] research: Null handling — nullable types, safe navigation, Optional
      (`docs/how/concepts/research/imperative-crutch-null-handling.md`)
  - **Owner:** Solo author
  - **Target:** Phase 3
- [ ] research: Resource management — RAII / defer / context managers
      (`docs/how/concepts/research/imperative-crutch-resource-management.md`)
  - **Owner:** Solo author
  - **Target:** Phase 3
- [ ] research: Collection initialization — literal syntax, immutability defaults
      (`docs/how/concepts/research/imperative-crutch-collection-init.md`)
  - **Owner:** Solo author
  - **Target:** Phase 3
- [ ] research: Type checking & casting — pattern matching, structural typing
      (`docs/how/concepts/research/imperative-crutch-type-casting.md`)
  - **Owner:** Solo author
  - **Target:** Phase 3
- [ ] research: Date/time API — immutable types, thread-safety, formatters
      (`docs/how/concepts/research/imperative-crutch-datetime.md`)
  - **Owner:** Solo author
  - **Target:** Phase 3
- [ ] research: Lazy sequences & generators — yield, lazy pipelines
      (`docs/how/concepts/research/imperative-crutch-lazy-sequences.md`)
  - **Owner:** Solo author
  - **Target:** Phase 3
- [ ] research: Multi-key sorting — tuple ordering, composable comparators
      (`docs/how/concepts/research/imperative-crutch-sorting.md`)
  - **Owner:** Solo author
  - **Target:** Phase 3
- [ ] research: Metaprogramming & reflection — compile-time vs runtime
      (`docs/how/concepts/research/imperative-crutch-metaprogramming.md`)
  - **Owner:** Solo author
  - **Target:** Phase 3
- [ ] research: Serialization — auto-derive, validation, format-agnostic
      (`docs/how/concepts/research/imperative-crutch-serialization.md`)
  - **Owner:** Solo author
  - **Target:** Phase 3

## Milestone 3 — Cross-cutting Review

- [ ] investigate Interaction Matrix format and finalise (`docs/notes/interaction-matrix-format.md`)
  - **Owner:** Solo author
  - **Target:** Phase 4
- [ ] apply CBAM-lite (benefit × probability / design cost) when selecting v0.1 candidate concepts, esp. from the `deferrable/` tier
  - **Owner:** Solo author
  - **Target:** Phase 4
  - **Ref:** `docs/notes/atam-cbam-architecture-evaluation.md`, `docs/how/process/DECISION_PIPELINE.md`

## Milestone 6 — Naming

- [ ] verify whether the name «Orthon» fits the language being developed, or whether a more suitable name should be chosen
  - **Owner:** Solo author
  - **Target:** Phase 5

## Milestone 7 — Freeze

- [ ] resolve or defer all validation issues with documented rationale
  - **Owner:** Solo author
  - **Target:** Phase 5
- [ ] verify specification is self-consistent and complete
  - **Owner:** Solo author
  - **Target:** Phase 5
- [ ] tag version (e.g., Orthon 0.1 Specification)
  - **Owner:** Solo author
  - **Target:** Phase 5
- [ ] draft whitepaper(s) — revisit `docs/notes/whitepaper-strategy.md` and commission whitepapers
  - **Owner:** Solo author
  - **Target:** Phase 5
- [ ] define launch / announcement strategy (audience, channels, timing)
  - **Owner:** Solo author
  - **Target:** Phase 5
- [ ] run adapted ATAM-lite architecture self-audit before freeze — utility tree, scenario catalogue with measures, tradeoff/sensitivity points, risk themes
  - **Owner:** Solo author
  - **Target:** Phase 5
  - **Ref:** `docs/notes/atam-cbam-architecture-evaluation.md`, `docs/how/architecture/FITNESS_FUNCTIONS.md`, `docs/how/gates/DECISION_VALIDATION.md`

## Milestone 8 — Standard Library & FFI (post-Freeze)

- [ ] design standard library architecture — collections, I/O, formatting
  - **Owner:** Solo author
  - **Target:** Milestone 8
- [ ] design FFI & interoperability — C ABI, embedding API
  - **Owner:** Solo author
  - **Target:** Milestone 8
- [ ] implement LLM Toolchain — Schema Provider, Code Completer, Code Generator, Static Analyser
  - **Owner:** Solo author
  - **Target:** Milestone 8
- [ ] write standard library whitepaper if stdlib design introduces novel concepts
  - **Owner:** Solo author
  - **Target:** Milestone 8

## Milestone 9 — Build System & Tooling (post-Freeze)

- [ ] design build system & package manager
  - **Owner:** Solo author
  - **Target:** Milestone 9
- [ ] design developer tooling — formatter, linter, LSP (Language Server Protocol)
  - **Owner:** Solo author
  - **Target:** Milestone 9
- [ ] evaluate whether build system whitepaper would benefit early adopters
  - **Owner:** Solo author
  - **Target:** Milestone 9

## Milestone 10 — Implementation (separate repo)

- [ ] spin up compiler implementation repository
  - **Owner:** Solo author
  - **Target:** Milestone 10
- [ ] implement core compiler
  - **Owner:** Solo author
  - **Target:** Milestone 10
- [ ] implement runtime library
  - **Owner:** Solo author
  - **Target:** Milestone 10
- [ ] publish launch whitepaper(s) alongside initial release
  - **Owner:** Solo author
  - **Target:** Milestone 10

## Orthon for LLM

- [x] design: LLM_GENERABILITY_GATE — 7th gate for Decision Validation
      (`docs/notes/llm-generability-gate.md`, recorded in
      `EDR-014-llm-generability-gate.md`)
  - **Owner:** Solo author
  - **Target:** Phase 2
- [ ] research: what makes a grammar ML-friendly? (tokenizer alignment, ambiguity metrics)
  - **Owner:** Solo author
  - **Target:** Phase 2
- [ ] research: common LLM error patterns across programming languages
  - **Owner:** Solo author
  - **Target:** Phase 2
- [ ] design: Literate Programming as LLM-native interface
  - **Owner:** Solo author
  - **Target:** Phase 3
- [ ] decide: Opinionated Code Generation mode (lint-level constraints for LLM output)
  - **Owner:** Solo author
  - **Target:** Phase 3
- [ ] decide: structured error format for LLM consumption (JSON schema)
  - **Owner:** Solo author
  - **Target:** Phase 3
- [ ] research: Dependency Injection for AI agents — PydanticAI `Dep()` pattern
      (`docs/how/concepts/research/important/AGENT_DEPENDENCY_INJECTION.md`)
  - **Owner:** Solo author
  - **Target:** Phase 3
  - **Ref:** PydanticAI `Dep()` / `RunContext[Deps]`; overlaps with the Execution Program Model (program semantics decoupled from the strategy used to obtain resources)

## Post-Acceptance — ITERATOR_PROTOCOL review (2026-08-05)

- [ ] **IP-B1:** Replace `fn` with `fun`/`proc`/`new` in method signatures across
      EDRs and concept docs (systematic sweep). Includes `Iterator<T>::next` → `proc`
      and `IntoIterator<T>::iter` → `fun` in `what/concepts/ITERATOR_PROTOCOL.md`,
      `what/concepts/TRAITS.md`, and related EDRs.
  - **Owner:** Solo author
  - **Ref:** ITERATOR_PROTOCOL review 2026-08-05 (items A2, B1)
  - **Hypotheses:** `how/concepts/research/important/MUTABLE_ITERATOR.md`

## Post-Acceptance — 1-Based Indexing example audit (EDR-082, 2026-08-05)

- [ ] **IX-B1:** Sweep remaining 0-based index examples (`0..`, `[0]`, `0..len(array)`) to the
      1-based canonical forms per EDR-082 (cross-concept amendment C-001). The range sections of
      `what/concepts/ITERATION_LOOP.md` and `what/concepts/ITERATOR_PROTOCOL.md` were rewritten
      under the inclusive-inclusive `1..N` norm by the Range/Slice package (EDR-083/EDR-084,
      2026-08-05) — no longer in scope here. Remaining: `what/GLOSSARY.md` § For Loop
      (`for i in 0..len(array)` → `for i in 1..len(array)`), `what/concepts/SPAN.md`
      (`span[0]`, `data[0] = 42`, `arr[1..3]` re-read under the inclusive norm), and any other
      doc with `0..`/`[0]` index usage.
  - **Owner:** Solo author
  - **Ref:** EDR-082 (Compliance), `CONFLICT_REGISTRY.md` C-001, `DECISION_LOG.md` B5-3
  - **Spec:** `what/concepts/INDEXING.md`

