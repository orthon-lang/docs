# Conflict Registry

> **Status** — Working register for Phase 6. Earlier phases may resolve
> conflicts before the full interaction matrix is assembled.
> **See also:** [`ROADMAP.md`](../when/ROADMAP.md) § Phase 6,
> [`CROSS_CUTTING.md`](CROSS_CUTTING.md)

---

## Open Conflicts

The [type system review](TYPE_SYSTEM.md#gaps-before-freeze) supplies the cases below. Proposed remedies require review.

| ID | Concepts Involved | Nature of Conflict | Resolution Plan | Status |
|----|-------------------|-------------------|-----------------|--------|
| C-004 | [Generics](concepts/GENERICS.md), [compile-time execution](concepts/COMPILE_TIME_EXECUTION.md) | EDR-031 makes types compile-time arguments. EDR-086 declares generic parameters with `<>`. [Decision 7](../.planning/notes/2026-10-18-graded-spec-growth.md#decisions) rules out first-class type values while allowing metadata queries. | [Phase 04.4](../when/ROADMAP.md#complete-the-minimum-type-system-review). Reconcile the EDRs and test whether metadata suffices for type identity and declaration generation. | Open |
| C-005 | [Inference](concepts/TYPE_INFERENCE.md), [literal types](concepts/LITERAL_TYPES.md) | Inference examples assign the base integer type to an immutable literal binding. Literal rules preserve the singleton. The difference affects generic arguments and unions. | Phase 04.4. Trace an immutable binding, a mutable binding and an expected numeric argument. Distinguish exact type from assignability. | Open |
| C-006 | [Pattern matching](concepts/PATTERN_MATCHING.md), [unions](concepts/UNION_INTERSECTION_TYPES.md) | A match expression needs a result on every path. Untagged unions lack ADT coverage guarantees. What justifies a member test for overlapping representations and what happens if no arm applies? | Phase 6. Compare a tagged sum, distinct members and overlapping literal and base types. Specify evidence and fallback or rejection. | Open |
| C-007 | [Static analyzer](concepts/COMPILER_AS_STATIC_ANALYZER.md), [coverage](concepts/PATTERN_MATCHING.md), [entry points](../how/decision_records/architecture/EDR-105-static-type-checking-in-scripts-and-the-repl.md) | EDR-030 describes Layer 6 as mandatory and also skips it in relaxed prototypes. A non-release artifact could lack a branch result. | Phase 6. Determine whether such an artifact can execute and how an incomplete closed match is prevented from reaching an undefined state. | Open |
| C-008 | [Constrained types](concepts/CONSTRAINED_TYPES.md), [contracts](concepts/CONTRACTS.md) | EDR-080 promises a predicate at each raw input boundary but illustrates release elision. | [Option C agreed in research](../how/concepts/research/essential/INTEGER_SEMANTICS.md#constrained-type-construction). Require proof or checked construction with `Result<T, E>` in every build. Amend EDR-080, reconcile literal diagnostics and verify all entry paths under both v0.1 policies. | Open (amendment pending) |
| C-009 | [Generics](concepts/GENERICS.md#v01-review-hidden-types-and-erasure), [traits](concepts/TRAITS.md) | Generic compilation preserves types while a dynamic handle hides its concrete implementation. The scope of erasure is unclear. | Phase 6. Specify caller-visible operations, associated types, retained compiler information and runtime evidence independently. | Open |
| C-010 | [Smart casts](../how/decision_records/architecture/EDR-060-smart-cast.md), [static checking](../how/decision_records/architecture/EDR-077-reject-dynamic-typing.md) | EDR-060 permits an unchecked assertion. What prevents a value with the wrong representation from reaching an operation on the asserted type? | Phase 04.4. Specify admissible evidence and failure semantics, or review withdrawal of the unchecked form. Test a false assertion before trusting any derived access. | Open |
| C-011 | [Error unions](concepts/ERROR_UNION.md), [public signatures](concepts/TYPE_INFERENCE.md) | The inferred set belongs to the result type and can change when the body changes. Consumers depend on explicit public contracts. | Phase 6. Compare two module versions differing by one propagated tag. Define what is exported and how a client detects the change without inspecting the body. | Open |

## Resolved Conflicts

<!-- To be filled during Phase 6 — one row per resolved conflict -->

| ID | Concepts Involved | Resolution | EDR |
|----|-------------------|------------|-----|
| C-003 | EXECUTION_CONTEXT_INVOCATION, `call` (EDR-016), CONCURRENCY_MODEL (EDR-033), ASYNC_AWAIT (EDR-047), DELEGATE, EXECUTION_MODEL, SYNTAX, GLOSSARY, CORE_CONCEPTS, DESIGN_PRINCIPLES, SCOPED_RESOURCE_LIFECYCLE, DECLARATIVE_CONSTRUCTS | Unified Invocation model adopted: `execution_context` added as the 10th primitive; `call` clarified as immediate (no context, not parameterised by an Execution Context); CONCURRENCY_MODEL (EDR-033) and ASYNC_AWAIT (EDR-047) superseded; DELEGATE rewritten as a context constructor; EXECUTION_MODEL/SYNTAX/GLOSSARY/CORE_CONCEPTS/DESIGN_PRINCIPLES updated; SCOPED_RESOURCE_LIFECYCLE superseded; DECLARATIVE_CONSTRUCTS § Resource Management rewritten (`using` = sugar over context + scope + destructor). Distribution operator glyph deferred to Phase 5 (non-blocking). | [EDR-085](../how/decision_records/architecture/EDR-085-execution-context-invocation.md) |
| C-001 | ITERATION_LOOP (EDR-053), ITERATOR_PROTOCOL (EDR-022), SPAN (EDR-064), INDEXING (EDR-082) | Adopted 1-based as the single base and inclusive-inclusive `1..N` as the single range norm; canonical index iteration `for i in 1..len(array)`; `enumerate` from 1; Span single-base 1-based. Amendments to EDR-053/EDR-022/EDR-064 and GLOSSARY examples applied at acceptance. | [EDR-082](../how/decision_records/architecture/EDR-082-1-based-indexing.md) |
| C-002 | RANGE (EDR-083), SLICE (EDR-084), ITERATOR_PROTOCOL (EDR-022), ITERATION_LOOP (EDR-053), INDEXING (EDR-082) | Range semantics delegated from EDR-022/EDR-053 to the RANGE concept; `..=` eliminated (single inclusive-inclusive `1..N` spelling); slicing specified as a Range applied to a random-access composite (SLICE, EDR-084); `enumerate` formula reconciled to `zip(1..len(items), items)`. | [EDR-083](../how/decision_records/architecture/EDR-083-range.md), [EDR-084](../how/decision_records/architecture/EDR-084-slice.md) |

**Goal:** Zero `Open` entries at end of Phase 6.
