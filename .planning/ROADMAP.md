# Roadmap: Orthon Language Specification

## Overview

This roadmap takes the v0.1 specification from its current state — Phase 1
(Concerns Remediation) complete, architecture stubs filled, and a redesigned
8-phase architectural design pipeline (see `when/ROADMAP.md`) — through to a
frozen, self-consistent v0.1 language specification. It mirrors the
**11-level engineering design hierarchy** adopted in `when/ROADMAP.md`:
finish the remaining Foundation work — vision consolidation, locking Design
Principles, and process infrastructure (Phase 1.1) — then define the
Semantic Model (Phase 2) and the minimal Primitive Blocks that decompose
from it (Phase 3), design every outstanding concept through the Decision
Pipeline (Phase 4), derive Syntax from the semantic model (Phase 5), verify
Cross-Cutting interactions (Phase 6), define the Execution & Optimization
boundary (Phase 7), and finally define the Evolution Model and Freeze v0.1
(Phase 8), followed by onboarding materials (Phase 9). This repository
contains the design artifacts. The [first compile and run](../when/ROADMAP.md#first-compile-and-run-v001)
can proceed during M1 in the separate implementation repository once its
slice is specified, independently of M2 and M3.

**Note on Phase 1.1:** this phase was inserted to carry forward the
"Foundations, Process & Vision" work that was previously tracked as a
separate Phase 2 before the roadmap was restructured on 2026-07-21 to match
`when/ROADMAP.md`'s 8-phase pipeline. It corresponds to the remainder of
`when/ROADMAP.md`'s Phase 1 ("Foundation") not already covered by the
completed Phase 1 (Concerns Remediation) below.

## Phases

**Phase Numbering:**

- Integer phases (1, 2, 3): Planned milestone work
- Decimal phases (1.1, 2.1): Urgent insertions (marked with INSERTED)

Decimal phases appear between their surrounding integers in numeric order.

- [x] **Phase 1: Concerns Remediation** - Fill the four empty architecture specs and resolve the tech-debt items flagged in CONCERNS.md
- [x] **Phase 1.1: Foundation Completion** (INSERTED) - Consolidate Vision, lock Design Principles as constitutional, build process infrastructure
- [x] **Phase 2: Semantic Model** - Define identity, ownership, mutation, evaluation, visibility, and lifetime as one unified model (completed 2026-07-27)
- [x] **Phase 3: Primitive Blocks** - Identify the minimal orthogonal set of primitive building blocks
- [x] **Phase 4: Derived Features & Decision Pipeline** - Design every outstanding concept through the Decision Pipeline and accept via EDR
- [ ] **Phase 04.1: Concepts Human's Verification** (INSERTED) - Verify author evidence for 55 registry IDs, reconcile governance and obtain the author's verdict on UAT 24 before 04.2.
- [ ] **Phase 04.2: Classical PLT Problem Mapping** (INSERTED) - Bind every accepted concept in `what/concepts/` to the classical programming-language theory (PLT) problem it solves, establish its scientific grounding, and register each problem in `what/LANGUAGE_PROBLEMS.md` before Phase 5
- [ ] **Phase 04.3: Specification Integrity Infrastructure** (INSERTED) - Make the specification's own growth controllable before syntax work: executable integrity checks, one normative home per concept, controlled glossary, machine-readable dependency and traceability metadata
- [ ] **Phase 04.4: Primitive Closure Audit** (INSERTED) - Verify layer by layer (dynamic core, static semantics, staging) that each layer has a closed kernel set and every accepted concept is derivable from it, before concepts are graded
- [ ] **Phase 04.5: Concept Grading and MVP Slice** (INSERTED) - Grade every accepted concept 1/2/3 by cost of deferral and rescope v0.1 (Core Value, Phases 5-8) to grade 1, so the specification grows MVP-first
- [ ] **Phase 5: Syntax Design** - Derive syntax from the semantic model for every accepted concept
- [ ] **Phase 6: Cross-Cutting Review** - Build the concept interaction matrix and resolve boundary conflicts
- [ ] **Phase 7: Execution & Optimization Model** - Define the boundary between language semantics and implementation
- [ ] **Phase 8: Evolution Model & Freeze** - Define versioning/deprecation policy, produce the canonical spec, validate, and freeze v0.1
- [ ] **Phase 9: Onboarding Material (post-Freeze, pre-M2)** - Produce developer-facing learning materials (tutorial, language tour, cookbook) consistent with the frozen SPEC.md

## Phase Details

### Phase 1: Concerns Remediation

**Goal**: Every finding in CONCERNS.md — not only the critical and high-severity blockers, but every tech-debt, governance, and maintenance item on its Summary Table — is resolved or has an explicit, documented remediation, so later architecture-dependent work (Freeze, and any concept design that references parsing/type/name-resolution behavior) rests on real content instead of placeholders, and no unresolved concern is silently carried past this phase.
**Depends on**: Nothing (first phase)
**Requirements**: DEBT-01, DEBT-02, DEBT-03, DEBT-04, DEBT-05, DEBT-06, DEBT-07, DEBT-08, DEBT-09, DEBT-10, DEBT-11, DEBT-12, DEBT-13, DEBT-14, DEBT-15, DEBT-16, DEBT-17
**Status**: Complete (executed and verified 2026-07-20 — see `.planning/phases/01-concerns-remediation/01-01-SUMMARY.md`)
**Success Criteria** (what must be TRUE):

  1. `docs/how/architecture/IR.md`, `PARSER.md`, `TYPE_CHECKER.md`, and `NAME_RESOLUTION.md` are each filled with a real design (intermediate representation format, parsing/grammar strategy, type inference/checking rules, and scoping/symbol-resolution rules respectively) — none remain at 0 lines.
  2. `docs/how/templates/_adr.md` is archived or removed, and no live document references it as the current template.
  3. Zero references to the superseded `EXECUTION_IMAGE.md` remain in active documents (e.g., `docs/how/concepts/research/imperative-crutch-lazy-sequences.md`, `imperative-crutch-resource-management.md`); all such cross-references point to `EXECUTION_PROGRAM.md`, and `EXECUTION_IMAGE.md` itself is archived.
  4. Concept and architecture documents carry date-stamp/freshness metadata (e.g., a `last_updated` field), addressing the "only 2 files have date stamps" finding.
  5. The EDR-008/009 numbering gap and TDR→EDR migration are documented in `how/decision_records/INDEX.md` (or EDR-001); `docs/how/architecture/FITNESS_FUNCTIONS.md` contains a full fitness-functions catalogue (not just 2 examples); `docs/how/DOCUMENTATION_PRINCIPLES.md` is expanded beyond its current template stub.
  6. All 22 concept documents have been audited against the `_concept.md` 8-section template; the under-developed 21-35 line drafts (`EQUALITY.md`, `FUNCTIONS.md`, `MUTABILITY.md`, `ALLOCATION.md`) are either brought to compliant depth or carry an explicit, tracked remediation plan, and the audit results (a produced gap list) demonstrate the template-compliance enforcement mechanism is actually applied, not just defined.
  7. Every tracked TODO/requirement item has an assigned owner and target-completion metadata, replacing unowned freeform checkboxes — resolving the "unclear milestone ownership" finding.
  8. A repository-wide cross-reference / "See also" link audit has been performed, all broken or superseded links found are fixed, and a link-validation approach for future changes is documented.
  9. A glossary maintenance workflow (how/when new terms get registered in `GLOSSARY.md`) and a versioning/change-log policy for large monolithic documents (`EXECUTION_PROGRAM.md`, `GLOSSARY.md`, `ARCHITECTURE.md`, `DESIGN_PRINCIPLES.md`, `AGENTS.md`) are both documented, and a documentation growth / information-architecture plan exists for scaling `how/concepts/research/` and future stdlib/tooling directories.

**Plans**: `01-concerns-remediation/PLAN.md` (executed, 1 summary)

---

### Phase 1.1: Foundation Completion (INSERTED) ✅

**Status**: Complete (executed and verified 2026-07-21 — see `.planning/phases/01.1-foundation-completion-consolidate-vision-lock-design-princip/01.1-04-SUMMARY.md`)
**Goal**: The remaining "Foundation" work from `when/ROADMAP.md` Phase 1 — beyond concerns remediation, which is already done — is complete: Vision is consolidated into one canonical block, Design Principles are locked as the project's constitution, and process infrastructure (a one-page decision authority, a collapsed review pipeline, and throughput fitness functions) exists — so Phase 2 (Semantic Model) has a stable foundation and Phase 4 (Derived Features) has a defined, lightweight acceptance gate instead of stalling on undefined process.
**Depends on**: Phase 1
**Requirements**: PROC-01, PROC-02, PROC-03, PROC-04, PROC-05, VISION-01, VISION-02, VISION-03, PRINC-01, FITNESS-01
**Success Criteria** (what must be TRUE):

  1. A concept acceptance gate is documented — the DRAFT → Accepted transition, its owner, criteria, and EDR linkage (`docs/how/concept-design-review.md` is no longer a stub).
  2. `docs/how/concept-design-review.md` is collapsed from its former 12-step procedure to the pipeline-throughput-gaps-recommended 3-5 step process for solo authorship, and every former TODO.md milestone item is represented as a tracked GSD requirement with explicit status.
  3. `docs/how/process/DECISION_PROCESS.md` moves from its current DRAFT status to Accepted (referenced from `AGENTS.md` and `README.md` as the single source of decision authority), and `docs/how/process/DECISION_PIPELINE.md` (the 10-question feature pipeline) is finalized alongside it.
  4. `why/MANIFESTO.md`, `why/VISION.md`, and `why/ZEN.md` each show evidence of review against `why/WORKING_BACKWARDS.md` rationale, and are consolidated into a compact canonical `VISION.md` (Vision · Mission · Non-goals · Target Audience · Success Criteria), keeping the existing docs as reference expansions.
  5. `docs/notes/criteria-based-algorithm-selection.md` carries an explicit validation verdict (accepted / revised / rejected), and the LLM-native language research shortlist (`docs/notes/llm-native-concept-shortlist.md` or equivalent) is complete and ready to inform Phase 4's concept prioritization.
  6. `docs/how/DESIGN_PRINCIPLES.md` is declared closed for modification — any future change requires a Tier 1 EDR — and this rule is stated in the document itself.
  7. `docs/how/architecture/FITNESS_FUNCTIONS.md` includes throughput fitness functions (at minimum: concepts-in-flight, oldest-open-proposal age), per the `docs/notes/pipeline-throughput-gaps.md` analysis.

**Plans**: 4 plans (3 waves)

```
Plans:

- [x] 01.1-01-PLAN.md — Wave 1: Vision consolidation (review evidence, algorithm selection, LLM-native shortlist)
- [x] 01.1-02-PLAN.md — Wave 1: Principles lock and throughput fitness functions
- [x] 01.1-03-PLAN.md — Wave 2: Concept review collapse, acceptance gate, process doc finalization
- [x] 01.1-04-PLAN.md — Wave 3: TODO.md edit (depends on D-01/D-03/D-10 landing)

```

---

### Phase 2: Semantic Model ✅

**Status**: Complete (executed and verified 2026-07-27 — see `.planning/phases/02-semantic-model-define-identity-ownership-mutation-evaluation/02-02-SUMMARY.md`)
**Goal**: Define *what a program means* at the foundational level — identity, ownership, mutation, evaluation, visibility, lifetime — as a single unified, internally consistent model in `what/SEMANTIC_MODEL.md`, replacing its current DRAFT placeholder. This is the most expensive part of language design to get wrong; every derived feature in Phase 4 depends on it being settled first.
**Depends on**: Phase 1.1 (Design Principles locked, Vision consolidated)
**Requirements**: SEM-01, SEM-02, SEM-03
**Success Criteria** (what must be TRUE):

  1. `what/SEMANTIC_MODEL.md` defines all 6 semantic dimensions (Identity, Ownership, Mutation, Evaluation, Visibility, Lifetime) as a coherent whole, synthesizing the 10 essential-tier source files identified as Semantic-Model raw material (`DATA_MODEL.md`, `OWNERSHIP.md`, `OWNERSHIP_METAPROPERTY.md`, `OWNERSHIP_TRANSFER_OPERATOR.md`, `MUTABILITY.md`, `VALUE_SEMANTICS.md`, `IDENTITY_BASED_SAFETY.md`, `VISIBILITY_AND_ENCAPSULATION.md`, `SCOPED_RESOURCE_LIFECYCLE.md`, `EXPRESSION_ORIENTED_LANGUAGE.md` — see `.planning/notes/2026-07-26-tier-vs-phase-mapping.md`) — the document is no longer a placeholder.
  2. Cross-dimension conflicts are checked and resolved (e.g., ownership × mutation, evaluation × lifetime), and the model is validated against every Design Principle with no contradictions found.
  3. An EDR (Architecture category) accepts the Semantic Model.

**Plans**: 1 plan (executed)

```
Plans:

- [x] 02-PLAN.md — Write SEMANTIC_MODEL.md and accept via EDR

```

---

### Phase 3: Primitive Blocks ✅

**Status**: Complete (executed and verified 2026-07-27 — see `.planning/phases/03-primitive-blocks-identify-the-minimal-orthogonal-set-of-prim/03-01-SUMMARY.md` and `03-02-SUMMARY.md`)
**Goal**: Identify the minimal orthogonal set of primitive building blocks in `what/PRIMITIVE_BLOCKS.md`, replacing its current DRAFT placeholder. Every derived feature designed in Phase 4 must decompose into these; if a feature cannot be decomposed, the primitive set is incomplete and must be revisited before Phase 4 proceeds.
**Depends on**: Phase 2 (primitives are defined in terms of the Semantic Model)
**Requirements**: PRIM-01, PRIM-02, PRIM-03
**Success Criteria** (what must be TRUE):

  1. `what/PRIMITIVE_BLOCKS.md` fully specifies the minimal candidate set (identifier, literal, assignment, function, call, attribute access, scope, reference, pack, unpack, operator definition) plus composition rules, synthesizing the 10 essential-tier source files identified as Primitive-Block raw material (`FOUNDATIONAL_ABSTRACTIONS.md`, `EXCLUSIVE_DECLARATIONS.md`, `STRUCT_AS_VALUE_TYPE.md`, `CLASS_WITH_ACT.md`, `ACT_AS_FUNCTION.md`, `FUNCTIONS.md`, `FINAL_BY_DEFAULT.md`, `NAMESPACES.md`, `DELEGATE.md`, `COMPOSITION_OVER_INHERITANCE.md` — see `.planning/notes/2026-07-26-tier-vs-phase-mapping.md`), each primitive orthogonal (no overlap) and mapped to the Semantic Model.
  2. Every concept research doc across all tiers (`how/concepts/research/{essential,important,deferrable,reject}/`, ~132 files) is verified to decompose onto the primitive set; the set is confirmed minimal — removing any primitive makes some known feature inexpressible.
  3. An EDR (Architecture category) accepts the Primitive Blocks set.

**Plans**: 2 plans (executed)

```
Plans:

- [x] 03-01-PLAN.md — Write PRIMITIVE_BLOCKS.md (PRIM-01)
- [x] 03-02-PLAN.md — Verification run + EDR-016 (PRIM-02, PRIM-03)

```

---

### Phase 4: Derived Features & Decision Pipeline

**Goal**: Every outstanding language concept is fully designed — run through the 10-question Decision Pipeline (`how/process/DECISION_PIPELINE.md`), decomposed onto Primitive Blocks, classified as Language/Standard Library/External, and accepted via EDR — informed by anti-pattern research into imperative crutches and Phase 1.1's LLM-native concept shortlist. Zero `DRAFT` headers remain in `how/concepts/research/` when this phase completes.
**Depends on**: Phase 3 (Primitive Blocks must exist to decompose into)
**Requirements**: DERIV-01, DERIV-02, DERIV-03, CONCEPT-ESS-01, CONCEPT-IMP-01, CONCEPT-DEFER-01, CONCEPT-REJECT-01, ANTIPAT-01, ANTIPAT-02, ANTIPAT-03, ANTIPAT-04, ANTIPAT-05, ANTIPAT-06, ANTIPAT-07, ANTIPAT-08, ANTIPAT-09, ANTIPAT-10
**Status**: Complete (executed and verified 2026-07-27 — see `.planning/phases/04-derived-features-and-decision-pipeline-run-every-outstanding/04-09-SUMMARY.md`)
**Success Criteria** (what must be TRUE):

  1. `how/process/DECISION_PIPELINE.md` (the 10-question pipeline) is finalized and applied, essential-tier first per `SEED-001`'s sequencing, to the real ~112-file Phase 4 input: the 22 essential-tier concepts not already consumed by Phase 2/3 (`CONCEPT-ESS-01`), all important-tier concepts (`CONCEPT-IMP-01`, ~36 files), all deferrable-tier concepts explicitly deferred to v0.2/v0.3 with documented rationale (`CONCEPT-DEFER-01`, ~54 files), and the 4 principle-contradicting concepts evaluated for formal rejection via EDR (`CONCEPT-REJECT-01`) — replacing the prior hardcoded 13-concept list scoped when `how/concepts/research/` held ~22 files total; see `.planning/notes/2026-07-26-tier-vs-phase-mapping.md` and `.planning/REQUIREMENTS.md`'s Phase 4 section for the full file-to-requirement mapping.
  2. All 10 `docs/how/concepts/research/imperative-crutch-*.md` research topics are completed with documented findings, and those implications are reflected in the relevant concept designs.
  3. `what/LIBRARY_BOUNDARY.md` documents the language-vs-stdlib-vs-external classification rationale for every feature classified as Standard Library or External.
  4. Every feature classified "Language" has a corresponding EDR (Architecture category) and moves to `what/concepts/`; zero `⚠️ DRAFT` headers remain across `how/concepts/research/`.

**Plans**: 9 plans (6 waves)

```
Plans:

- [x] 04-01-PLAN.md — Wave 1: Essential Core — Semantic Foundation (EQUALITY, NULL_SAFETY, TRAITS, ERROR_HANDLING, LAZY_SEQUENCE_GENERATORS, ITERATOR_PROTOCOL)
- [x] 04-02-PLAN.md — Wave 2: Essential Core — Type System & Pattern Matching (GENERICS, PATTERN_MATCHING, TYPE_INFERENCE, TYPE_LEVEL_NULL_SAFETY, PATTERN_MATCHING_DISPATCH, ERROR_UNION) [depends on 04-01]
- [x] 04-03-PLAN.md — Wave 2: Essential — Remaining Core (AST_MACROS, COMPILER_AS_STATIC_ANALYZER, COMPILE_TIME_EXECUTION, COMPOSABLE_COLLECTION_OPS, CONCURRENCY_MODEL) [depends on 04-01]
- [x] 04-04-PLAN.md — Wave 3: Policy-Level + Borderline Concepts (ALLOCATION, REGION_BASED_MEMORY, EXECUTION_PROGRAM, CONTEXT_PARAMETERS, REPRESENTATION_MODIFIERS) [depends on 04-01/02/03]
- [x] 04-05-PLAN.md — Wave 4: Important Tier — Data & Type System (8 concepts: ADTs, ENUM_ALTERNATIVES, COLLECTION_LITERAL_SYNTAX, DATACLASSES, LITERAL_TYPES, STRUCTURAL_TYPING, UNION_INTERSECTION_TYPES, TYPE_LEVEL_COMPUTATION)
- [x] 04-06-PLAN.md — Wave 4: Important Tier — Control & Async (9 concepts: ASYNC_AWAIT, ASYNC_MODIFIER, CONCURRENCY, GENERATORS, PUSH_STREAMS, EMIT_INTERMEDIATE, ITERATION_LOOP, OBJECT_INIT, UNPACKING)
- [x] 04-07-PLAN.md — Wave 4: Important Tier — Remaining (19 concepts: CONTRACTS, DELEGATION, EXTENSION_FUNCTIONS, GRADUAL_TYPING, SMART_CAST, COPY_ON_WRITE, PROPERTIES, SLOTS, SPAN, NAMED_PARAMS, SORTING, MULTI_KEY_SORT, DATE_TIME, PERSISTENT_DATA, DERIVE_SERIALIZATION, COMMAND_PATTERN, CONTEXT_MODULES, DECLARATIVE, DECLARATION_BY_ASSIGNMENT)
- [x] 04-08-PLAN.md — Wave 5: Rejections + Deferrals (4 rejection EDRs + 54 deferral rationales)
- [x] 04-09-PLAN.md — Wave 6: Finalization (LIBRARY_BOUNDARY.md, aggregating EDR, pipeline log completion, human verification checkpoint)

```

---

### Phase 04.1: Concepts Human's Verification (INSERTED)

**Goal:** Verify the scope of human review of existing semantics for 55 registry IDs. Resume from the current row in the manual queue. Reconcile the historical five-check findings and governance before handing the inventory to 04.2. Exclude new language design, syntax, derivation, release grading and pairwise review.
**Requirements**: CONCEPT-ESS-01, CONCEPT-IMP-01, DERIV-02, DERIV-03
**Depends on:** Phase 4
**Plans:** 18/18 plans executed

**Success Criteria** (what must be TRUE):

  1. All 55 distinct registry IDs have exactly one evidence row with the applicable decision and a scoped author outcome or attributable prior disposition. Zero uncovered IDs or duplicate counts.
  2. All 45 rows flagged by the audit have dispositions across 9 targeted checks, 17 scope checks, 7 evidence checks and 12 library boundaries. The 10 reused outcomes retain their original scope. The reference check stays within the existing Copy-on-Write finding.
  3. Every outstanding dispute or warning has a resolution or an author-confirmed destination, owner and reopening example. Zero unresolved blockers to identifying the reviewed baseline.
  4. Reconcile all four historical file failures, four UAT findings, 12 G4 inputs, G1–G6, the G7/G8 ambiguity and the listed registry discrepancies. Zero unexplained differences between the corrected inventory and its sources.
  5. The author explicitly passes UAT test 24 on the reconciled inventory. Zero pending UAT tests. Preserve open amendments for their owners.

**Verification remains open.** The 49 files were the historical input.
See the [manual verification queue](phases/04.1-concepts-human-s-verification/04.1-DISCREPANCIES.md) for the
55 registry IDs. The [evidence table](phases/04.1-concepts-human-s-verification/04.1-DISCREPANCIES.md#evidence-for-all-55-entries)
identifies 10 reusable outcomes and 45 checks at the audit baseline.
Use the live queue for remaining counts. UAT test 24 remains open.
Use the [exit checks](phases/04.1-concepts-human-s-verification/04.1-DISCREPANCIES.md#exit-criterion)
before presenting test 24. The [v0.1 research and checks](#v01-research-and-checks)
stay outside 04.1.

Plans:

- [x] 04.1-00-PLAN.md — Wave 0: G6 consolidation (reconstruct 4 missing Phase 4 summaries)
- [x] 04.1-01-PLAN.md — Wave 1: VB1 — Equality and Value Semantics (EQUALITY, COPY_ON_WRITE, PERSISTENT_DATA_STRUCTURES)
- [x] 04.1-02-PLAN.md — Wave 1: VB2 — Null Safety and Flow Analysis (NULL_SAFETY, TYPE_LEVEL_NULL_SAFETY, SMART_CAST)
- [x] 04.1-03-PLAN.md — Wave 1: VB3 — Error Handling (ERROR_HANDLING, ERROR_UNION)
- [x] 04.1-04-PLAN.md — Wave 1: VB4 — Traits and Polymorphism (TRAITS, GENERICS, STRUCTURAL_TYPING, EXTENSION_FUNCTIONS, GRADUAL_TYPING)
- [x] 04.1-05-PLAN.md — Wave 2: VB5 — Pattern Matching and Dispatch
- [x] 04.1-06-PLAN.md — Wave 2: VB8 — Lazy Sequences and Iteration
- [x] 04.1-07-PLAN.md — Wave 2: VB10 — Concurrency and Async (G1, D-04)
- [x] 04.1-08-PLAN.md — Wave 2: VB13 — Memory and Data Layout (D-04)
- [x] 04.1-09-PLAN.md — Wave 2: VB15 — Modules and Dependencies (G3, D-04)
- [x] 04.1-10-PLAN.md — Wave 3: VB6 — Type System Extensions (G2)
- [x] 04.1-11-PLAN.md — Wave 3: VB7 — Type Inference and Static Analysis
- [x] 04.1-12-PLAN.md — Wave 3: VB9 — Sequence Emission and Composition (G1)
- [x] 04.1-13-PLAN.md — Wave 3: VB11 — Functions and Construction (G1)
- [x] 04.1-14-PLAN.md — Wave 3: VB14 — Contracts and Declarative
- [x] 04.1-15-PLAN.md — Wave 4: VB12 — Data Structures StdLib
- [x] 04.1-16-PLAN.md — Wave 4: VB16 — Metaprogramming and Derive
- [x] 04.1-17-PLAN.md — Wave 5: Governance sync (G1-G5 closure, G4 inventory, registry updates, human sign-off)

---

### Phase 04.2: Classical PLT Problem Mapping (INSERTED)

**Goal**: Every accepted concept in `what/concepts/` is bound to the classical programming-language theory (PLT) problem it solves — identify the problem, establish its scientific grounding, and register it in `what/LANGUAGE_PROBLEMS.md` — so Phase 5 (Syntax Design) and all downstream phases reference concepts with an explicit, verifiable theoretical lineage instead of relying on informal motivation.
**Depends on**: Phase 04.1 (verified concept inventory), Phase 4 (concepts accepted via EDR)
**Requirements**: CONCEPT-ESS-01, CONCEPT-IMP-01
**Plans**: TBD

**Success Criteria** (what must be TRUE):

  1. Every accepted concept in `what/concepts/` is mapped to at least one classical PLT problem, or is explicitly recorded in `what/LANGUAGE_PROBLEMS.md` as solving no classical problem (with rationale), and each mapping is confirmed against the concept's own research document and EDR(s).
  2. Each registered problem carries verified scientific grounding — a named origin (author, year, paper/formalisation) — traced to the cited concept docs and EDRs, not merely asserted.
  3. `what/LANGUAGE_PROBLEMS.md` follows its documented conventions (one problem per entry; Problem, Orthon's solution, Mechanisms, EDRs, Scientific grounding, Analogies in other languages, Status) and cross-references each mapped concept back to its `what/concepts/` document.
  4. The registry is complete before Phase 5 begins — the Decision Pipeline (Q1) and Concept Design Review (Step 1) pointers to `what/LANGUAGE_PROBLEMS.md` resolve to a populated registry, and any concept that introduces a new classical problem registers it.

### Phase 04.3: Specification Integrity Infrastructure (INSERTED)

**Goal**: The specification's own growth is controllable before Phase 5 multiplies the document set — cascading changes between decisions are measurable instead of discovered at the final review. This phase builds executable integrity checks, a single normative home per concept, a controlled glossary vocabulary, machine-readable dependency and traceability metadata, and explicit semantic contracts for language constructs, turning the manually-applied Fitness Functions (`how/architecture/FITNESS_FUNCTIONS.md`) into repeatable measurements and making construct responsibilities reviewable before concrete syntax is chosen. Source analysis: `.planning/notes/2026-10-17-spec-level-complexity-management.md` (tasks T1-T5, T7, T8).
**Depends on**: Phase 04.2 (the verified concept inventory and the populated `what/LANGUAGE_PROBLEMS.md` registry are inputs to dependency metadata and glossary lint), Phase 04.1
**Requirements**: TBD (to be added to `.planning/REQUIREMENTS.md` when the phase is planned)
**Plans**: TBD

**Success Criteria** (what must be TRUE):

  1. A Process EDR records where validation tooling lives (GSD tooling, a `tools/` directory, or the future implementation repository) and why it is consistent with the documentation-only, no-build-tools constraint; every executable check below runs from that location. The EDR also records the storage rule for the specification graph: the front matter of the concept files is the single source of truth, a deterministic script builds the graph in memory, and any graph database is an optional read-only projection (see `.planning/notes/2026-10-18-graded-spec-growth.md` Decision 13).
  2. (T1) The cross-reference validity check from `how/architecture/FITNESS_FUNCTIONS.md` is executable and repeatable; every finding is triaged as fixed or recorded as a documented false positive, and zero real broken relative links remain.
  3. (T2) Every accepted concept has exactly one normative home in `what/concepts/`; its research copy under `how/concepts/research/` carries a documented provenance marker, and no link outside Decision History points to a provenance copy.
  4. (T3) `what/GLOSSARY.md` distinguishes the three meanings of "Tier" (EDR decision weight, invariant class, research priority) and the naming of "Level 3"; the glossary lint reports zero overloaded or undefined terms.
  5. (T4) Every EDR and accepted concept carries machine-readable dependency metadata (`depends_on`, `supersedes`, `defines_terms`, `subsystem`, plus the per-idea structure validated by spikes 001-004 in `.planning/spikes/` (`layer`, `grade`, `ideas` with `forms` / `derives_from` / `gap` / `residue`, `symbols`, and `depends_on` with edge `strength` normative or see_also, curated rather than mined from links); "what must change if EDR-X changes" is answered by a reproducible query, and coupling metrics (fan-in, fan-out, instability) are reported per concept, replacing the manual "Layered Isolation" and "Concept Stability" checks.
  6. (T5) A traceability matrix (goal, principle, gate, EDR, concept, glossary term) is generated rather than hand-written, with an orphan report that is empty or whose every entry is justified.
  7. (T7) Every accepted concept belongs to exactly one named specification subsystem; cross-subsystem dependency edges are counted and bounded.
  8. (T8) A document schema lint passes on all EDRs and accepted concepts (Status values, required template sections, required EDR fields).
  9. A Tier 3 Process EDR adopts a semantic contract format per distinct semantic operation, not merely per concept document. The format specifies purpose and responsibility boundaries, preconditions, results and guarantees, changes to and preservation of the applicable semantic dimensions (Identity, Ownership, Mutation, Evaluation, Visibility, Lifetime), composition constraints, invalid cases, and references to canonical forms. One primary responsibility does not imply affecting only one semantic dimension. The EDR records the adoption and maintenance procedure; `how/templates/_concept.md`, `how/concept-design-review.md`, and the existing validation gates and language-design checklist are updated together, without introducing a separate gate or contract registry.
  10. Every distinct semantic operation of accepted language constructs has a populated contract in its concept's normative home under `what/concepts/`, linked to the per-idea metadata from criterion 5 where applicable. Existing normative definitions are referenced rather than duplicated. Review checks responsibility boundaries and consistency with the semantic model; the document schema lint checks contract coverage and required fields, without treating structural completeness as proof of semantic correctness or improved LLM generability. These contracts are inputs to Phase 04.4's primitive derivation audit and Phase 5's syntax design.

**Out of scope** (placed elsewhere, see analysis note): T6 (composability matrix) is an input to Phase 6, which owns `what/CROSS_CUTTING.md`; T9 (end-to-end scenario programs) requires Phase 5 syntax and is scheduled after it. Concrete syntax for semantic contracts remains owned by Phase 5: before syntax acceptance, contracts use explicitly labelled abstract notation; afterwards, they reference accepted syntax records rather than define competing forms. Empirical LLM generation tests remain part of Phase 8; contract adoption alone does not demonstrate improved LLM generability.

Plans:
- [ ] TBD (run /gsd-plan-phase 04.3 to break down)

> **Proposed type system work for Phases 04.4–8** — see the [review backlog](../when/ROADMAP.md#type-system-review). Phase success criteria remain unchanged pending review.

### Phase 04.4: Primitive Closure Audit (INSERTED)

**Goal**: The claim "every accepted concept is built from a closed set of primitives" becomes falsifiable and verified, layer by layer, before concepts are graded. Each of three layers (dynamic core: values, calls, control; static semantics: types; staging: macros and comptime) gets a fixed kernel (a fully-expanded-program grammar), and every construct of every accepted concept is shown to derive from its layer's kernel or is recorded as a new-primitive candidate. Source analysis: `.planning/notes/2026-10-18-graded-spec-growth.md`; first concrete finding: `.planning/todos/pending/fix-control-flow-primitive-contradiction.md`.
**Depends on**: Phase 04.1 (verified concept inventory), Phase 04.2 (concepts bound to the problems they solve), Phase 04.3 (the machine-readable metadata schema in which the derivation table and the form inventory are recorded, so that semantic metrics K, F, R, D, C can be computed deterministically)
**Requirements**: TBD (to be added to `.planning/REQUIREMENTS.md` when the phase is planned)
**Plans**: TBD

**Success Criteria** (what must be TRUE):

  1. A kernel is fixed for the dynamic core and for static semantics; staging is specified as a translator whose output must lie in the lower layers and whose expansion terminates. The layer order is strict and one-way (dynamic core ← static semantics ← staging; lower layers never depend on staging), and the EDR-031 / EDR-086 conflict (`comptime T: type` against `<>` generics) is resolved so that no type is a comptime value (EDR-031 amendment; `GENERICS.md` and `COMPILE_TIME_EXECUTION` OQ 4 reconciled).
  2. A derivation table covers every construct of every accepted concept in `what/concepts/`: construct, expression over its layer's kernel, and residue class (pure composition, StdLib, type level, staging, static analysis, or new-primitive candidate). The "Primitive Decomposition" rows of `what/CORE_CONCEPTS.md` agree with the table.
  3. The control-flow contradiction between `what/PRIMITIVE_BLOCKS.md` § 10.3 and `ITERATION_LOOP` is resolved, either by amending the primitive set (new EDR in the style of EDR-085, minimality proof re-run) or by showing the derivation.
  4. Every new-primitive candidate is resolved (primitive added by EDR, derivation shown, or construct moved to another layer); none remains open.
  5. An adversarial set of constructs (coroutines, re-entrant exceptions, effect handlers, transactions, channel select) has been attempted against the kernels and the outcome is recorded.
  6. An amendment procedure for a primitive gap found after the audit is written down.

**Subtask for criteria 1–2** — [Complete the minimum type system review](../when/ROADMAP.md#complete-the-minimum-type-system-review).
Resume with admissibility of recursive type definitions.

Plans:
- [ ] TBD (run /gsd-plan-phase 04.4 to break down)

### Phase 04.5: Concept Grading and MVP Slice (INSERTED)

**Goal**: The specification grows MVP-first. Every accepted concept receives a grade (1: maximally necessary, 2: important, 3: useful but not required) determined by the cost of deferring it (what would be rewritten if it arrived one grade later), and v0.1 is rescoped to grade 1, with grades 2 and 3 scheduled for later versions. Source analysis: `.planning/notes/2026-10-18-graded-spec-growth.md`.
**Depends on**: Phase 04.3 (dependency metadata for the monotonicity check), Phase 04.4 (residue classes feed the cost-of-deferral assessment)
**Requirements**: TBD (to be added to `.planning/REQUIREMENTS.md` when the phase is planned)
**Plans**: TBD

**Success Criteria** (what must be TRUE):

  1. A Process EDR (Tier 3, `how/decision_records/process/`, filed at the start of the phase) records the grade mechanism: definition, the cost-of-deferral assessment question, the survival criterion (a concept the language can live without is not grade 1; decided 2026-10-23), the status format, the pre-release gate, the promotion rule, the relation to Decision Pipeline Q10, and the complexity-signal escalation rule (a concept that exceeds the semantic budget threshold returns to redesign through a plane shift, never admitted with a recorded exception; the thresholds and the down-versus-sideways criterion are stated as open). A term for the grading concept is defined in `what/GLOSSARY.md` and does not collide with the existing meanings of "Tier"; the assessment question is applied identically to every concept.
  2. Every accepted concept in `what/concepts/` carries a grade with a one-line cost-of-deferral rationale.
  3. The grade assignment is monotone: no grade-1 concept depends on a grade-2 or grade-3 concept (checked against the curated `normative` dependency edges). Concepts that form a dependency cycle share a grade (assigned per strongly connected component); the spike found 7 such components in the mined link graph (largest 6, an upper bound until `see_also` edges are separated). Grades are assignable per idea where a concept bundles ideas of different deferral cost.
  4. Grade 1 is closed: a set of scenario programs written with grade 1 alone demonstrates that non-trivial programs are expressible.
  5. Syntax space needed by grade 2 and 3 concepts is reserved so that adding them later does not break grade 1 programs.
  6. Accepted grade 2 and 3 concepts keep their Accepted status, recorded in the registry as `Accepted (grade N, target vX)`, with a pre-release gate (the Concept Design Review gates are re-run against the then-current specification before a concept ships in its own version); a concept that grade 1 would have to be designed around is promoted, not reopened. Only after criterion 4 holds (grade 1 closure demonstrated), `.planning/PROJECT.md` Core Value and its copies (the Key Decisions "Definition of Done", the `.planning/REQUIREMENTS.md` header, the M1 goal and Phase 8 in `when/ROADMAP.md`) and the scope of Phases 5-8 are rescoped to grade 1.

Plans:
- [ ] TBD (run /gsd-plan-phase 04.5 to break down)

### Phase 5: Syntax Design

**Goal**: Design syntax as the external interface of the semantic model — derived from semantics, not designed independently — for every concept accepted in Phase 4.
**Depends on**: Phase 4 (concepts must be accepted before syntax is designed)
**Requirements**: SYNTAX-01, SYNTAX-02, SYNTAX-03, SYNTAX-04
**Success Criteria** (what must be TRUE):

  1. Syntax principles are established and documented (one concept → one syntax, one symbol → one context-independent meaning, no significant whitespace, named forms preferred over symbolic where ambiguity risk exists).
  2. `what/SYNTAX.md` documents syntax for every accepted Language concept, with all canonical forms shown together (per AGENTS.md §4.2), consistent across concepts.
  3. Syntax is validated: no ambiguous or context-dependent parses, LLM generability check passed, and a readability check confirms a human can predict the syntax from semantics alone.
  4. `how/architecture/PARSER.md` is updated with the concrete grammar.
  5. Keyword decisions deferred from concept reviews are resolved and recorded in `what/syntax/` — the trait-object dispatch marker (provisional `dyn`) and the trait-implementation keyword (`impl` vs `implement`).

**Deferred keyword decisions (Phase 5 input — from the STRUCTURAL_TYPING review, 2026-09-06):**

  - **Trait-object dispatch marker** (`dyn Trait`). Choose the spelling for a statically checked handle with runtime dispatch. [EDR-105](../how/decision_records/architecture/EDR-105-static-type-checking-in-scripts-and-the-repl.md) withdrew the untyped mode, removing the earlier naming dependency. See [Traits](../what/concepts/TRAITS.md#open-questions).
  - **Trait-implementation keyword** (`impl` vs `implement`). No recorded decision exists; `impl` is Rust-inherited abstract syntax from the EDR-019 trait model. Decide and record the concrete keyword. Source: `what/concepts/TRAITS.md` and `what/concepts/STRUCTURAL_TYPING.md` (EDR-019/044 syntax).

**Plans**: TBD

---

### Phase 6: Cross-Cutting Review

**Goal**: Verify that all accepted concepts work together without conflicts — produce the full pairwise Interaction Matrix and resolve every concept-boundary conflict — finalizing the format investigation from `docs/notes/interaction-matrix-format.md`.
**Depends on**: Phase 4 (all concepts designed), Phase 5 (syntax stable enough to check interactions)
**Inputs carried in** (from `.planning/notes/2026-10-17-spec-level-complexity-management.md`):
  - T6 — the composability matrix (concept x concept) that the "Orthogonality" Fitness Function refers to is produced here as part of the Interaction Matrix; Phase 04.3 dependency metadata (T4) supplies the list of interacting pairs by query instead of by manual enumeration.
  - T9 — end-to-end scenario programs that cross several concepts, written in Phase 5 syntax, serve as cross-concept acceptance tests and seed a future conformance suite. Task starts after Phase 5.
  - Graded scope (from Phase 04.5, `.planning/notes/2026-10-18-graded-spec-growth.md` Decision 8): pairs of two grade-1 concepts get the full analysis; a pair with one grade-1 and one later-grade concept gets a boundary check (does resolving it require changing grade 1 semantics or syntax?); pairs of two later-grade concepts are checked at the pre-release gate of the earlier version. `what/CONFLICT_REGISTRY.md` records the grade pair.

**Requirements**: XCUT-01, XCUT-02
**Success Criteria** (what must be TRUE):

  1. `docs/notes/interaction-matrix-format.md` research is finalized into a concrete, adopted Interaction Matrix format, and `what/CROSS_CUTTING.md` contains the full pairwise analysis for every concept pair Phase 4 identified as interacting (e.g., Generator × Error Handling, Pattern Matching × Types, Async/Await × Error Handling, Ownership × Mutation, Generics × Pattern Matching).
  2. `what/CONFLICT_REGISTRY.md` records every open conflict found; all are resolved or carry a documented EDR deferral rationale — no unresolvable contradictions remain.

**Plans**: TBD

---

### Phase 7: Execution & Optimization Model

**Goal**: Define the boundary between language semantics and implementation — what the language guarantees about *how* a program executes vs. what is an optimisation choice left to the Implementation Strategy.
**Depends on**: Phase 6 (stable concept set), Phase 2 (Semantic Model)
**Requirements**: EXEC-01, EXEC-02, EXEC-03
**Success Criteria** (what must be TRUE):

  1. `what/EXECUTION_MODEL.md` defines execution semantics, formalizes the Execution Program concept via EDR, and documents supported execution targets (Interpreter, AOT, JIT, LLVM, WASM, Container).
  2. `what/OPTIMIZATION_MODEL.md` catalogues optimisations (inlining, constant folding, escape analysis, dead code elimination, evaluation order, memory layout), each explicitly classified as Optimisation, Semantics, or Strategy-dependent.
  3. `DEFAULT_STRATEGY.md`, `EMBEDDED_STRATEGY.md`, `HIGH_PERFORMANCE_STRATEGY.md`, and `LLM_STRATEGY.md` are all reconciled and consistent with the Execution/Optimization Model.

**Plans**: TBD

---

### Phase 8: Evolution Model & Freeze

**Goal**: Define how the language evolves over time, then freeze Orthon v0.1 as a complete, self-consistent language specification — every concept Accepted, architecture specs filled, cross-references valid, the "Orthon" name settled, and the version tagged with a whitepaper and launch plan ready to execute.
**Depends on**: Phase 7 (Execution Model part of frozen spec), Phase 6 (cross-cutting issues resolved), Phase 5 (syntax resolved), Phase 4 (concepts designed)
**Requirements**: EVOL-01, SPEC-01, VALID-01, NAME-01, FREEZE-01, FREEZE-02, FREEZE-03, FREEZE-04, FREEZE-05, FREEZE-06, FREEZE-07
**Success Criteria** (what must be TRUE):

  1. `how/EVOLUTION_MODEL.md` documents the versioning scheme, deprecation policy, experimental/feature-gate mechanism, and breaking-change policy, approved via EDR.
  2. A global consistency review passes — syntax, naming, and operator uniformity checked; no special cases; global minimality verified (no concept duplicates another's responsibility) — and the canonical `SPEC.md` plus machine-readable `SCHEMA.md` are produced.
  3. Reference examples/programs are written, LLM generation tests and schema round-trip tests pass, and any friction points are documented with new EDRs raised for issues discovered.
  4. A documented decision (EDR or equivalent) confirms "Orthon" as the final project name, or names a replacement with rationale.
  5. Every open validation issue tracked across the project (concept review notes, CONCERNS.md items, Open Questions sections) has either been resolved or carries an explicit, documented deferral rationale.
  6. A link-check of all "See also" and cross-reference links across the repository reports zero dangling references.
  7. A version tag (e.g., "Orthon 0.1 Specification") exists, marking the frozen spec.
  8. Whitepaper strategy in `docs/notes/whitepaper-strategy.md` has been revisited with at least one whitepaper commissioned or drafted, and a launch/announcement strategy (audience, channels, timing) is documented.

**Plans**: TBD

---

### Phase 9: Onboarding Material (post-Freeze, pre-M2)

**Goal**: Produce developer-facing learning materials so that someone encountering Orthon for the first time can read, write, and understand idiomatic programs without reading the full specification.
**Depends on**: Phase 8 (frozen SPEC.md is the source of truth)
**Requirements**: ONBOARD-01, ONBOARD-02, ONBOARD-03, ONBOARD-04
**Success Criteria** (what must be TRUE):

  1. Tutorial covers every accepted concept with runnable examples (`docs/tutorial/GETTING_STARTED.md`).
  2. Language Tour walks through each concept in learnability order, not specification order (`docs/tutorial/LANGUAGE_TOUR.md`).
  3. Cookbook demonstrates idiomatic solutions for at least 5 common programming tasks (`docs/cookbook/`).
  4. All examples consistent with frozen `SPEC.md`; no undefined terms — every concept used in examples is defined in `GLOSSARY.md` or the tutorial itself.

**Plans**: TBD

## v0.1 research and checks

After 04.1, use the [research handoff](notes/2027-01-01-v01-review-scope.md)
to prepare candidate contracts before 04.4. The timing of the seven
research topics is proposed. Keep this work separate from the 04.2 and
04.3 deliverables. The 13 requested scenario checks feed v0.1 evaluation.
They grant no release grade or language acceptance. The goals and success
criteria of 04.4 and 04.5 remain unchanged.

## Progress

**Execution Order:**
Phases execute in numeric order: 1 → 1.1 → 2 → 3 → 4 → 4.1 → 4.2 → 4.3 → 4.4 → 4.5 → 5 → 6 → 7 → 8 → 9

| Phase | Plans Complete | Status | Completed |
|-------|-----------------|--------|-----------|
| 1. Concerns Remediation | 1/1 | Complete | 2026-07-20 |
| 1.1. Foundation Completion (INSERTED) | 4/4 | Complete | 2026-07-26 |
| 2. Semantic Model | 1/1 | Complete    | 2026-07-27 |
| 3. Primitive Blocks | 0/TBD | Not started | - |
| 4. Derived Features & Decision Pipeline | 0/TBD | Not started | - |
| 4.1. Concepts Human's Verification (INSERTED) | 18/18 | Verifying (UAT 24 pending) | - |
| 4.2. Classical PLT Problem Mapping (INSERTED) | 0/TBD | Not started | - |
| 4.3. Specification Integrity Infrastructure (INSERTED) | 0/TBD | Not started | - |
| 4.4. Primitive Closure Audit (INSERTED) | 0/TBD | Not started | - |
| 4.5. Concept Grading and MVP Slice (INSERTED) | 0/TBD | Not started | - |
| 5. Syntax Design | 0/TBD | Not started | - |
| 6. Cross-Cutting Review | 0/TBD | Not started | - |
| 7. Execution & Optimization Model | 0/TBD | Not started | - |
| 8. Evolution Model & Freeze | 0/TBD | Not started | - |
| 9. Onboarding Material | 0/TBD | Not started | - |
