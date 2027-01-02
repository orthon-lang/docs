---
gsd_state_version: "1.0"
milestone: v0.1
current_phase: "04.1"
current_phase_name: concepts-human-s-verification
status: verifying
stopped_at: Phase 04.1 — Q2 CONTEXT_LIMITED_MODULES summary check before teach-back, Q1 teach-back outstanding, UAT test 24 pending
last_updated: "2027-01-02T06:32:39.055Z"
last_activity: 2027-01-02
last_activity_desc: "Completed quick task 270102-d5v. Amended EDR-080 and resolved C-008."
state_head: a3dd1d5e07cbac8ba5d5d4ce23c7f1edf1397553
progress:
  total_phases: 15
  completed_phases: 4
  total_plans: 35
  completed_plans: 33
milestone_name: milestone
---

# Project State

## Project Reference

See: .planning/PROJECT.md (updated 2026-07-20)

**Core value:** A complete, self-consistent Orthon v0.1 specification — every concept accepted (no DRAFT), core architecture specs (IR, Parser, Type System, Name Resolution) filled in, all cross-references valid, and a final review confirming the result coheres as a real language specification.
**Current focus:** Phase 04.1 — concepts-human-s-verification

## Current Position

Phase: 04.1 (concepts-human-s-verification) — VERIFYING
Plan: 18 of 18
Status: Awaiting author review of the [04.1 discrepancies](phases/04.1-concepts-human-s-verification/04.1-DISCREPANCIES.md) and UAT test 24
Last activity: 2027-01-02 - Completed quick task 270102-d5v. Amended EDR-080 and resolved C-008.

Progress: [█████████░] 94%

**Resume 04.1 explicitly.** Plan 17 governance follow-up. Use the
[manual queue](phases/04.1-concepts-human-s-verification/04.1-DISCREPANCIES.md#how-to-resume-in-gsd)
to verify the scope of prior author decisions. Resume at the Q2 summary
check, then the separate teach-back. Q3 COMPILER_AS_STATIC_ANALYZER is next.
The author confirmed the Q1 summary. Its separate teach-back remains open.
The [five criteria](ROADMAP.md#phase-041-concepts-humans-verification-inserted)
govern completion. Test 24 stays pending until the inventory is ready.
Legacy plan and summary names in Phases 1 and 2 can cause automatic
discovery to select an earlier phase. Check the explicit phase and queue
before resuming. The [v0.1 research handoff](notes/2027-01-01-v01-review-scope.md)
is outside 04.1.

## Performance Metrics

**Velocity:**

- Total plans completed: 26
- Phase 4: 9 plans (6 waves, ~58 concepts processed across all tiers)

**By Phase:**

| Phase | Plans | Status |
|-------|-------|--------|
| 01 | 1 | ✅ |
| 01.1 | 4 | ✅ |
| 02 | 1 | ✅ |
| 03 | 2 | ✅ |
| 04 | 9 | ✅ |
| 05 | - | ⏳ |
| 06 | - | ⏳ |
| 07 | - | ⏳ |
| 08 | - | ⏳ |

*Updated after each plan completion*
**Per-Plan Metrics:**

| Plan | Duration | Tasks | Files |
|------|----------|-------|-------|
| Phase 04.1 P00 | 10 | 2 tasks | 2 files |

## Accumulated Context

### Decisions

Decisions are logged in PROJECT.md Key Decisions table.
Recent decisions affecting current work:

- Roadmap: GSD roadmap scoped to Milestones 0-7 only (through Freeze); Milestones 8-10 and LLM Toolchain implementation deferred to v2.
- Roadmap: CONCERNS.md blockers/tech-debt regrouped into a dedicated Concerns Remediation phase (Phase 1) — now complete.
- Roadmap (2026-07-21): GSD roadmap restructured to mirror `when/ROADMAP.md`'s 8-phase architectural design pipeline (adopted 2026-07-21, commit `3ec6c8a`). Old Phase 2 (Foundations/Process/Vision) became inserted Phase 1.1 (Foundation Completion). Old Phase 3 (Language Inventory, Anti-Pattern Research & Concept Design Review) was split three ways: Phase 2 (Semantic Model), Phase 3 (Primitive Blocks), Phase 4 (Derived Features & Decision Pipeline). Two new phases were added that didn't exist before: Phase 5 (Syntax Design) and Phase 7 (Execution & Optimization Model). Old Phase 4 (Cross-Cutting Review) became Phase 6; old Phase 5 (Freeze & Naming) became Phase 8 (Evolution Model & Freeze). See ROADMAP.md's Overview note and REQUIREMENTS.md's 2026-07-21 changelog entry for the full requirement-ID remapping.
- Roadmap: former ANTIPAT-11 (Concept Design Review of all 22 concepts) retired in favor of DERIV-03 in Phase 4, same intent (zero DRAFT headers, all EDR-accepted), cleaner ID scheme under the new phase split.
- Quick task 260726-s6t: Reclassified CONTEXT_PARAMETERS.md and REPRESENTATION_MODIFIERS.md from important/ to essential/ tier — both describe semantic bedrock rather than ergonomic sugar, correcting a tier-classification mistake before Phase 4 planning treats the split as ground truth.
- Six semantic dimensions (Identity, Ownership, Mutation, Evaluation, Visibility, Lifetime) adopted as Orthon's complete Core-Language semantic contract via EDR-013; Ownership's concrete transfer syntax deferred to Phase 5
- **Phase 3 D-01 through D-10** (2026-07-27): Primitive set scope and granularity settled — 9 primitives (3 Data, 6 Data Modifier); pack/unpack as symmetric pair; function + call separate; operator definition, struct, class, delegate, namespace excluded with decomposition paths. See `03-CONTEXT.md` for full decision record.
- **Phase 3 D-06** (2026-07-27): `emit` is lazy by default — corrects Phase 2 D-04's assumption of eager emit. Eager production uses `return` with aggregate collection.
- **Phase 3 D-07** (2026-07-27): Metadata Protocol uses `@` prefix — all metadata and protocol methods accessed via `@`, not dunder methods.
- **Phase 3 D-09** (2026-07-27): `{ }` blocks require explicit `return` for value production — expression-oriented model applies only to `if`/`match`/`when`.
- **Phase 3 D-10** (2026-07-27): Interior mutability = derived (not primitive); closures immutable capture by default; one `mut` keyword for both binding-level and reference-level mutation marking.
- **EDR-016** (2026-07-27): Primitive Blocks set formally accepted — 9-primitive set as Level 1 of Semantic Dependency Architecture. Verified complete and minimal against ~132 concept research files.

### Pending Todos

- [2026-10-18] [general] Normalize lambda syntax: replace pipe-style examples with fn — [todo file](.planning/todos/pending/2026-10-18-normalize-lambda-syntax-replace-pipe-style-examples-with-fn.md)
- [unknown] [general] Reserve caret for exclusive borrow and replace provisional &mut spelling — [todo file](.planning/todos/pending/2026-11-02-reserve-caret-for-exclusive-borrow.md)
- [unknown] [general] Arbitrate consistency vs evolvability (library evolution) — [todo file](.planning/todos/pending/2026-11-06-arbitrate-consistency-vs-evolvability.md)
- [unknown] [general] Arbitrate explicitness vs Python-level expressiveness — [todo file](.planning/todos/pending/2026-11-06-arbitrate-explicitness-vs-expressiveness.md)
- [unknown] [general] Arbitrate minimal core vs LLM generability — [todo file](.planning/todos/pending/2026-11-06-arbitrate-minimal-core-vs-llm-generability.md)
- [unknown] [general] Decide dependent and refinement types — [todo file](.planning/todos/pending/2026-11-06-decide-dependent-and-refinement-types.md)
- [unknown] [general] Decide effect-tracking model — [todo file](.planning/todos/pending/2026-11-06-decide-effect-tracking-model.md)
- [unknown] [general] Decide evaluation strategy (strictness, totality) — [todo file](.planning/todos/pending/2026-11-06-decide-evaluation-strategy-strictness-totality.md)
- [unknown] [general] Decide evolution and compatibility model — [todo file](.planning/todos/pending/2026-11-06-decide-evolution-and-compatibility-model.md)
- [unknown] [general] Decide heterogeneous execution model — [todo file](.planning/todos/pending/2026-11-06-decide-heterogeneous-execution-model.md)
- [2026-11-30] [documentation] Clean up function return type annotations — [todo file](.planning/todos/pending/2026-11-30-clean-up-function-return-annotations.md)
- [unknown] [general] Research OCaml for candidate Orthon hypotheses — [todo file](.planning/todos/pending/2026-12-05-research-ocaml-for-orthon-hypotheses.md)
- [unknown] [general] Weigh selection cost at two narrow points, keep the three stages — [todo file](.planning/todos/pending/2026-12-08-weigh-selection-cost-at-two-points.md)
- [2027-01-01] [general] Evaluate Flix ideas for Orthon — [todo file](.planning/todos/pending/2027-01-01-evaluate-flix-ideas-for-orthon.md)
- [unknown] [general] Apply the comptime phase-marker decision (bake at call site) — [todo file](.planning/todos/pending/apply-comptime-bake-decision.md)
- [unknown] [general] Draft Process EDR - Evidence Survey (Step 2a) in Concept Design Review — [todo file](.planning/todos/pending/draft-evidence-survey-process-edr.md)
- [unknown] [general] Evidence backfill for accepted EDRs (separate phase) — [todo file](.planning/todos/pending/evidence-backfill-accepted-edrs.md)
- [unknown] [general] Add Interaction Coverage fitness function and EDR — [todo file](.planning/todos/pending/fitness-function-interaction-coverage.md)
- [unknown] [general] Add Unresolved Conflict Age fitness function and EDR — [todo file](.planning/todos/pending/fitness-function-unresolved-conflict-age.md)
- [unknown] [general] Record a separate EDR for each existing fitness function — [todo file](.planning/todos/pending/fitness-functions-individual-edrs.md)
- [unknown] [general] Fix stale "if Orthon adopts a dictionary literal" reference in TYPE_ANNOTATION_SYNTAX.md — [todo file](.planning/todos/pending/fix-colon-overload-stale-reference.md)
- [unknown] [general] Resolve the control-flow contradiction between PRIMITIVE_BLOCKS and ITERATION_LOOP — [todo file](.planning/todos/pending/fix-control-flow-primitive-contradiction.md)
- [unknown] [general] Move Policy-level essential-tier concepts out of the Semantic Model / Primitive Blocks / Decision Pipeline track — [todo file](.planning/todos/pending/move-policy-level-essential-concepts-out-of-pipeline.md)
- [unknown] [general] Restore correctness-by-construction glossary terms dropped by commit 8dcf201 — [todo file](.planning/todos/pending/restore-cbc-glossary-terms.md)
- [unknown] [general] Review Composition Surface and Deterministic Behavior fitness functions — [todo file](.planning/todos/pending/review-composition-surface-and-deterministic-behavior.md)
- [unknown] [general] Draft Tier 1 EDR to amend Semantic Purity from "one meaning" to "one semantic role" — [todo file](.planning/todos/pending/semantic-purity-tier1-edr.md)
- [unknown] [general] Translate the remaining non-English content in repository files — [todo file](.planning/todos/pending/translate-non-english-content.md)

### Blockers/Concerns

- Phase 5 (Syntax Design) is the next phase — derives concrete syntax from accepted semantics. Requires familiarity with all Phase 4 concept docs.
- Phase 4 is now complete: 58 concepts processed through Decision Pipeline, 61 EDRs created (EDR-017 through EDR-079), 48 concept docs in `what/concepts/`, 4 rejection EDRs, 50 deferrable concepts documented, LIBRARY_BOUNDARY.md created.
- Phase 1.1, Phase 2, and Phase 3 — all prerequisite phases — are now complete. No structural blockers remain for Phase 4.

### Quick Tasks Completed

| # | Description | Date | Commit | Directory |
|---|-------------|------|--------|-----------|
| 260720-cw4 | Move Naming from Phase 4 into Phase 5 | 2026-07-20 | b8c9cac | [260720-cw4-move-naming-from-phase-4-into-phase-5](./quick/260720-cw4-move-naming-from-phase-4-into-phase-5/) |
| 260720-dla | Broaden Phase 2 scope to all CONCERNS.md items, not just critical/high blockers | 2026-07-20 | bc9c749 | [260720-dla-phase-2-concerns-remediation-success-cri](./quick/260720-dla-phase-2-concerns-remediation-success-cri/) |
| 260720-e24 | Add LLM-native language research step to Phase 1, feeding a concept/idea shortlist into Phase 3 | 2026-07-20 | fc700df | [260720-e24-add-llm-native-language-research-step-to](./quick/260720-e24-add-llm-native-language-research-step-to/) |
| 260720-el7 | Swap Phase 1 and Phase 2 in ROADMAP.md — Concerns Remediation (leftovers) becomes Phase 1, Foundations/Process/Vision becomes Phase 2 | 2026-07-20 | ea1d988 | [260720-el7-swap-phase-1-and-phase-2-in-roadmap-md-c](./quick/260720-el7-swap-phase-1-and-phase-2-in-roadmap-md-c/) |
| 260722-q8g | Add CLASS_OR_STRUCTURE_AS_PRIMARY_COMPOSITION.md concept research (dataclass + stateless mixin + structural Protocol as a per-problem composition recipe) | 2026-07-22 | c523c3a | [260722-q8g-class-composition-concept](./quick/260722-q8g-class-composition-concept/) |
| 260722-r2m | Add OPEN_CLASSES.md and SINGLETON_CLASS.md DRAFT concept research (monkey patching and the eigenclass/method_missing, closing the last two Java-to-Ruby comparison table gaps) | 2026-07-22 | 7ac2ab3, 1149ff5 | [260722-r2m-add-concepts-from-java-to-ruby-compariso](./quick/260722-r2m-add-concepts-from-java-to-ruby-compariso/) |
| 260722-rge | Add COMPILE_TIME_EXECUTION.md DRAFT concept research (Zig's unified `comptime` mechanism — generics, duck-typed polymorphism, reflection, and metaprogramming collapsed into one compile-time execution model — closing the sole Java-to-Zig comparison table gap) | 2026-07-22 | 837f0a9 | [260722-rge-add-concepts-from-java-to-zig-comparison](./quick/260722-rge-add-concepts-from-java-to-zig-comparison/) |
| 260722-rcc | Add UNION_INTERSECTION_TYPES.md, LITERAL_TYPES.md, and TYPE_LEVEL_COMPUTATION.md DRAFT concept research (structural union/intersection combinators, value-as-type literals, and the bundled conditional/mapped/template-literal/keyof/typeof/infer type-computation cluster — closing the three genuine gaps in the Java-to-TypeScript comparison table) | 2026-07-22 | ecf6c28, cfcb206, 8152d41 | [260722-rcc-add-concepts-from-java-to-typescript-com](./quick/260722-rcc-add-concepts-from-java-to-typescript-com/) |
| 9 | Add Error Union concept research (Zig-style inferred, tag-only error union, distinct from ERROR_HANDLING.md's Result<T,E>) | 2026-07-22 | f8b6045 | — |
| 260726-s6t | Move CONTEXT_PARAMETERS.md and REPRESENTATION_MODIFIERS.md from important/ to essential/ tier and repair the three cross-references broken by the move | 2026-07-26 | bf0f10a, 83c47c0 | [260726-s6t-move-context-parameters-md-and-represent](./quick/260726-s6t-move-context-parameters-md-and-represent/) |
| 260726-s31 | Rewrite REQUIREMENTS.md Phase 2/3/4 sections to match actual concept inventory — SEM-01..03/PRIM-01..03 now name their 10 real essential-tier source files each, CONCEPT-01..13 (stale 13-item list) replaced with 4 tier-scaled requirements (CONCEPT-ESS-01/IMP-01/DEFER-01/REJECT-01), Traceability/Coverage corrected (a pre-existing 79-vs-66 miscount was also fixed), and caveat notes added to SEED-001 and the research README | 2026-07-26 | b99f075, 5978d7a, 8c2ee5d | [260726-s31-rewrite-requirements-md-phase-2-3-4-sect](./quick/260726-s31-rewrite-requirements-md-phase-2-3-4-sect/) |
| 260727-flc | Renumber duplicate EDR-011 architecture record (LLM Generability Gate) to EDR-014, repoint its 6 live cross-references, and index it in INDEX.md — resolves the ID collision flagged by 02-VERIFICATION.md | 2026-07-27 | 9bd7614 | [260727-flc-renumber-duplicate-edr-011-architecture-](./quick/260727-flc-renumber-duplicate-edr-011-architecture-/) |
| 260727-ge5 | Add missing how/gates/methods/EMPIRICAL_ANALYSIS_METHOD.md and fix stale note in DECISION_LOG.md section 7 | 2026-07-27 | dc39811, 4f5ee29 | [260727-ge5-add-missing-how-gates-methods-empirical-](./quick/260727-ge5-add-missing-how-gates-methods-empirical-/) |
| 14 | Add Phase 04.2 (Classical PLT Problem Mapping) to roadmap before Phase 5 — bind every accepted concept in what/concepts/ to the classical PLT problem it solves, establish scientific grounding, and register problems in what/LANGUAGE_PROBLEMS.md | 2026-08-24 | b97f2ca | — |
| 260928-9ah | Adopt gen(...) generator-expression production (EDR-092); rewrite GENERATORS.md (Variant-B delegation); resolve LAZY_SEQUENCE OQ2; repoint CORE_CONCEPTS; repo-wide fn->fun and [T]-><T> migrations | 2026-09-28 | 78697ed | [260928-9ah-implement-locked-generators-gen-decision](./quick/260928-9ah-implement-locked-generators-gen-decision/) |
| 260928-fcr | Complete Syntax Pipeline for gen(...) (EDR-087): reasoning trail (how/syntax), accepted record (what/syntax) + hub/queue provenance, PARSER grammar, EDR-092 validation-trail cite | 2026-09-28 | 81a5f6d | [260928-fcr-complete-syntax-pipeline-for-gen-generat](./quick/260928-fcr-complete-syntax-pipeline-for-gen-generat/) |
| 260928-mkv | EDR-093: narrow generator expressions to single-clause (multi-clause deferred to v1.x); add .flatten() iterator combinator; route flatten/cartesian to .flatten()/.flat_map() | 2026-09-28 | 70c6941 | [260928-mkv-amend-generator-expression-to-single-cla](./quick/260928-mkv-amend-generator-expression-to-single-cla/) |
| 260929-b2n | Add Architecture EDR amending EDR-053: for-expression returning Optional, reject for-else, iteration ownership model (matrix + source-side markers) | 2026-09-29 | 794510f | [260929-b2n-add-architecture-edr-amending-edr-053-fo](./quick/260929-b2n-add-architecture-edr-amending-edr-053-fo/) |
| 260929-bw8 | Fill what/SYNTAX.md with a for/while/loop syntax record (Phase 5) and what/EXECUTION_MODEL.md with an iteration semantics section (Phase 7), citing EDR-053/EDR-094 | 2026-09-29 | 0479e9e | [260929-bw8-fill-what-syntax-md-with-a-for-while-loo](./quick/260929-bw8-fill-what-syntax-md-with-a-for-while-loo/) |
| 261006-chn | Document the resolved nested-emit-function pattern (batches/Progress/track_batch example) in what/concepts/EMIT_AS_INTERMEDIATE_RESULT.md, flag the .final() dual-channel pattern as disputed/open, from a concept-review discussion | 2026-10-06 | f8caf0a | [261006-chn-document-the-resolved-nested-emit-functi](./quick/261006-chn-document-the-resolved-nested-emit-functi/) |
| 261006-d5x | Create a new superseding EDR (EDR-095, Architecture) that supersedes EDR-052: reject the emit+return dual-channel form and .final() accessor, adopt the split outer-fun/nested-emit-fun pattern, add emit-applicability criterion and compiler-diagnostic recommendation, retract EDR-052's push-model framing. Propagated into EMIT_AS_INTERMEDIATE_RESULT.md, INDEX.md, GLOSSARY.md. | 2026-10-06 | 883faf3 | [261006-d5x-create-a-new-superseding-edr-next-availa](./quick/261006-d5x-create-a-new-superseding-edr-next-availa/) |
| 261017-at6 | Create EDR-096 superseding EDR-055: redesigned Unpacking syntax (rest star, as-labels, tuple(a), keyword-free declaration) and propagate to affected docs | 2026-10-17 | 4301e44 | [261017-at6-create-edr-096-superseding-edr-055-redes](./quick/261017-at6-create-edr-096-superseding-edr-055-redes/) |
| 261018-i9n | Remove undefined ≈ from spec; sqrt example uses explicit abs tolerance + ensures result >= 0.0; rename future approx-equality operator ==~ to =~ in EQUALITY | 2026-10-18 | dd6005d | [261018-i9n-remove-undefined-from-spec-sqrt-example-](./quick/261018-i9n-remove-undefined-from-spec-sqrt-example-/) |
| 24 | Define fn as mini-function in GLOSSARY Lambda entry | 2026-10-18 | ec8f95e | — |
| 25 | Add TRAIT_CONTRACT_UNIFICATION hypothesis; register in research README and syntax queue | 2026-10-18 | dc26765 | — |
| 26 | Record result-naming decision (B) in TRAIT_CONTRACT_UNIFICATION | 2026-10-19 | e94be3a | — |
| 27 | Defer contract old as a hypothesis; record decision; fix Stack and Queue examples to proc | 2026-10-19 | e3d5447 | — |
| 28 | Mark old as deferred in accepted CONTRACTS.md | 2026-10-19 | e5c29da | — |
| 29 | Record business-rule use of contracts and decisions 11-13 in TRAIT_CONTRACT_UNIFICATION | 2026-10-19 | be5676f | — |
| 30 | Add CONFORMANCE_SYNTAX hypothesis; obeys as candidate to replace impl; register in syntax queue | 2026-10-19 | 11b1531 | — |
| 31 | Decision Pipeline run for TRAIT_CONTRACT_UNIFICATION | 2026-10-19 | 343ae67 | — |
| 32 | Defer contracts through generics and function values to v0.2; narrow F2 condition | 2026-10-20 | f68532a | — |
| 33 | Mark lambdas and related questions in CONFORMANCE_SYNTAX as deferred to v0.2 | 2026-10-20 | 413b855 | — |
| 34 | Drop lambdas from the conformance row of the syntax queue | 2026-10-20 | 04c02cb | — |
| 35 | Draft EDR-097 (Proposed): contracts result named in signature, old deferred | 2026-10-21 | 2b4078c | — |
| 36 | Run three gates for EDR-097 draft and record verdicts (Flag, Pass, Flag) | 2026-10-21 | 1cd6041 | — |
| 37 | Apply R1-R6 to EDR-097 draft; defer R7; sign-off untouched | 2026-10-21 | d4ceff0 | — |
| 261021-ir3 | Accept EDR-097 on the author's sign-off and apply Stage A of the CONTRACTS amendment | 2026-10-21 | 8f8464d | [261021-ir3-accept-edr-097-sign-off-by-author-and-ap](./quick/261021-ir3-accept-edr-097-sign-off-by-author-and-ap/) |
| 39 | Concept Design Review steps 0-5 for TRAIT_CONTRACT_UNIFICATION; LANGUAGE_PROBLEMS entry | 2026-10-21 | 0c8f27e | — |
| 40 | Record decision 18 on invariants and close Open Question 10 | 2026-10-21 | 965b30d | — |
| 41 | Step 6 part A: ORTHON-TEST tooling requirement, README row, Step 6 in the hypothesis | 2026-10-21 | e83df7a | — |
| 42 | Step 6 part B: contract notes in LANGUAGE_SERVER, ORTHON-DESCRIBE, ORTHON-PROVE | 2026-10-21 | 9496e15 | — |
| 43 | Add ERROR_REPRESENTATION_UNIFICATION hypothesis; register in research README and syntax queue | 2026-10-21 | 9105b7a | — |
| 44 | Add position candidate P1 to CONFORMANCE_SYNTAX | 2026-10-22 | 46a6a05 | — |
| 45 | TRAIT_CONTRACT_UNIFICATION Step 7 decisions D1-D6 recorded as Review decisions 19-24 | 2026-10-22 | 5bc9101 | — |
| 46 | TRAIT_CONTRACT_UNIFICATION receiver style, decision 24 in Model, naming deferral | 2026-10-22 | d4f3d34 | — |
| 47 | EDR-098 trait and function contract unification (Proposed) | 2026-10-22 | 9220008 | — |
| 48 | Examples catalog for decisions 19-24 (hypothesis Step 5, EDR-098 selection) | 2026-10-22 | f46c715 | — |
| 49 | Seven gates for EDR-098 recorded (1 Pass, 6 Flag) | 2026-10-22 | 2ca6c5d | — |
| 50 | EDR-098 gate resolutions R1-R4 applied (proposed) | 2026-10-22 | 8e5b464 | — |
| 261022-sjo | Add complexity-signal escalation rule to the Phase 04.5 grading Process EDR plan | 2026-10-22 | c9d37a6 | [261022-sjo-add-complexity-signal-escalation-rule-to](./quick/261022-sjo-add-complexity-signal-escalation-rule-to/) |
| 52 | EDR-098 gate resolutions R5-R8 applied (proposed) | 2026-10-22 | 34509ba | — |
| 53 | EDR-098 gate resolutions R9-R12 applied (proposed) | 2026-10-22 | 6be731c | — |
| 54 | EDR-098 gate resolutions R13-R15 applied (protocol written, not run) | 2026-10-22 | e98349d | — |
| 55 | LLM measurement protocol: pilot result recorded, protocol revised | 2026-10-23 | 82e7a68 | — |
| 56 | EDR-098 and DECISION_LOG: R13 pilot and protocol revision referenced | 2026-10-23 | c10800a | — |
| 57 | Contract enforcement granularity decision (Tier 4 inline) | 2026-10-23 | 3bec95e | — |
| 58 | Module invariants removed from v0.1 (Tier 4 inline) | 2026-10-23 | 811c5a3 | — |
| 59 | structural deferred to v0.3, survival criterion added | 2026-10-23 | 135a2dd | — |
| 60 | EDR-098 item 1: STRUCTURAL_TYPING stays a separate concept | 2026-10-23 | 216fe88 | — |
| 61 | Purity of contract expressions (Tier 4 inline) | 2026-10-23 | c04ebea | — |
| 62 | Contracts for generators and async (Tier 4 inline) | 2026-10-23 | 0821083 | — |
| 63 | Inheritance of contract conditions (Tier 4 inline) | 2026-10-23 | cec060b | — |
| 64 | Several contracts per element (Tier 4 inline) | 2026-10-31 | 08c96a4 | — |
| 261101-ntd | Add Nyquist Validation as a supplemental method | 2026-11-01 | 947476c | [261101-ntd-add-nyquist-validation-as-an-additional-](./quick/261101-ntd-add-nyquist-validation-as-an-additional-/) |
| 261102-ctl | Define syntax exceptions registry and integrate it into the Syntax Pipeline and project process | 2026-11-02 | f3fab28, 132c3dc | [261102-ctl-define-syntax-exceptions-registry-and-in](./quick/261102-ctl-define-syntax-exceptions-registry-and-in/) |
| 261106-3ja | Add dialectical axis tree and tradeoff ledger — DESIGN_INFLUENCES axes, DIALECTICAL_METHOD, DIALECTICAL_TRADEOFFS (concurrency pilot), EDR-102 new-contradiction field | 2026-11-06 | c007106, d15098a, 3c88538 | [261106-3ja-dialectical-axis-tree-and-tradeoff-ledge](./quick/261106-3ja-dialectical-axis-tree-and-tradeoff-ledge/) |
| 68 | Add detached function conformance verification example | 2026-11-17 | 53a524c | — |
| 69 | Track replacement of function return annotation arrows with colons | 2026-11-30 | 866f192 | — |
| 270102-d5v | Amend EDR-080 constrained construction | 2027-01-02 | a3dd1d5 | [270102-d5v-amend-edr-080-constrained-construction](./quick/270102-d5v-amend-edr-080-constrained-construction/) |

### Roadmap Evolution

- 2026-07-21: Full roadmap restructure — replaced old 5-phase structure with the 8-phase pipeline (+ inserted Phase 1.1) from `when/ROADMAP.md`, via `/gsd-phase` (phase.remove ×4, phase.insert ×1, phase.add ×7). Phase 1 preserved unchanged (already complete). See Decisions above for the full old→new phase mapping.
- Phase 04.1 inserted after Phase 4: Concepts Human's Verification (URGENT)
- Phase 04.3 inserted after Phase 04.2: Specification Integrity Infrastructure (spec-level complexity control: T1-T5, T7, T8; T6 moved to Phase 6 inputs, T9 after Phase 5)
- Phase 04.4 inserted after Phase 04.3: Primitive Closure Audit
- Phase 04.5 inserted after Phase 04.4: Concept Grading and MVP Slice

## Deferred Items

Items acknowledged and carried forward from previous milestone close:

| Category | Item | Status | Deferred At |
|----------|------|--------|-------------|
| Milestone 8 | Standard Library & FFI design | v2 (post-Freeze) | Roadmap creation 2026-07-20 |
| Milestone 9 | Build System & Tooling design | v2 (post-Freeze) | Roadmap creation 2026-07-20 |
| Milestone 10 | Compiler/runtime implementation | Separate repo | Roadmap creation 2026-07-20 |
| Orthon for LLM | Full LLM Toolchain implementation (beyond EDR-011 gate) | v2 (post-Freeze) | Roadmap creation 2026-07-20 |

## Session Continuity

Last session: 2027-01-01T20:37:58Z
Stopped at: Phase 04.1 — Q2 CONTEXT_LIMITED_MODULES summary check before teach-back, Q1 teach-back outstanding, UAT test 24 pending
Resume file: .planning/phases/04.1-concepts-human-s-verification/04.1-DISCREPANCIES.md
Next phase: 04.2 Classical PLT Problem Mapping after author confirmation of 04.1
