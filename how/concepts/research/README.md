# Concept Research Inbox

This directory contains raw research and analysis of language concepts
from various programming languages. Files here are **input material**,
not Orthon specification.

The [Data Model](essential/DATA_MODEL.md) hypothesis remains under author review.
Use the draft [Data Representation map](../../../what/DATA_REPRESENTATION.md)
to find the governing contracts. [String Interning](deferrable/STRING_INTERNING.md)
tracks scoped name sharing as deferred library research.

## Directory Structure

Research files are triaged by importance into tier directories.
A new concept must always be placed into the appropriate tier directory,
never directly into `research/` root.

| Directory | Priority | Description | Decision Pipeline |
|-----------|----------|-------------|-------------------|
| `essential/` | Must-have | Semantic bedrock — the language's skeleton. Without these, Orthon cannot exist. | Phase 4, first pass |
| `important/` | Important | Makes the language usable and expressive — the language's muscles. | Phase 4, second pass |
| `deferrable/` | Nice-to-have | Sugar, domains, tooling, or features deferrable to v0.2/v0.3 — the language's accessories. | Phase 4, deferred |
| `reject/` | Contradicts principles | Concepts that contradict Orthon's stated principles; candidates for formal rejection via EDR. | Phase 4, rejection decision |

**Note (2026-07-26):** `essential/` is not exclusively "Phase 4, first pass."
Roughly half of its files (~20 of ~42) define one of the six Semantic Model
dimensions or a primitive construct/composition rule and feed Phase 2 or Phase 3
directly instead of Phase 4; a further 3 are Policy-level material pending
relocation out of this pipeline entirely; a further 2 were moved into this tier
mid-cycle and still await a Phase 2/3/4 classification call. See
`.planning/notes/2026-07-26-tier-vs-phase-mapping.md` for the split.
`important/` and `deferrable/` remain entirely Phase 4 material as described
above.

The `research/` root itself contains only meta-files that are not feature
proposals:
- `README.md` — this file
- `imperative-crutch-*.md` — anti-pattern analysis (informs design, not a feature)
- `imperative-crutches-index.md` — index of anti-pattern analysis
- `language-llm-comparison.md` — language comparison reference
- `CONCURRENCY_APPROACHES_AND_TRENDS.md` — comparative concurrency research
  and implementation-strategy trends
- [Rattle and Orthon](RATTLE_COMPARISON.md) compares contract verification,
  ownership and effects, and proposes experiments for both languages.
- [Proof backends for Orthon contracts](CONTRACT_PROOF_BACKENDS.md) compares
  Viper, Verus, Aeneas and AnTT as candidates for optional contract checking.

> **Note (2026-08-15):** Syntax hypotheses previously kept here (for example
> `TYPE_ANNOTATION_SYNTAX.md`, `SHADOWING_SYNTAX.md`) and in `important/`
> (`FUNCTION_ARGUMENT_SYNTAX.md`, `FUNCTION_RETURN_SYNTAX.md`,
> `FUNCTION_RETURNING_FUNCTION.md`, `BOUNDS_IN_ANGLE_BRACKETS.md`) moved to
> [`../../syntax/`](../../syntax/) — the syntax hypothesis inbox (EDR-087).

> **Note (2026-08-17):** `EFFECT_FOOTPRINT.md` added to `essential/` — the
> unified effect-footprint model (read/mutate/consume × {self, capture,
> global}) unifying the declaration kinds, `using`, and `@modifies`.
>
> **Note (2026-08-17):** `TYPE_ALIAS.md` added to `important/` — type synonym
> hypothesis (same type, new name; syntactic sugar). Scopes `alias` to type
> synonyms only, excluding import aliasing (`USING_DIRECTIVES.md`) and
> refinement types (`REFINEMENT_TYPES.md`). See
> `../../../syntax/FUNCTION_RETURNING_FUNCTION.md` for the function-type
> synonym coupling.
>
> **Note (2026-08-23):** `SYSTEM_ERROR.md` added to `essential/` — failure
> taxonomy hypothesis: the domain/system boundary (representable-as-value vs
> defined-termination) and the SYSTEM_ERROR family classified by fault owner
> (PROGRAM_ERROR / EXECUTION_ERROR / PLATFORM_ERROR), with COMPILE_ERROR as
> a separate phase and LANGUAGE_ERROR as a forbidden meta-state. Allocation
> failure is policy-dependent: recoverable domain error under
> `Arena`/`Static`, terminal PLATFORM_ERROR under `Heap`/GC.
>
> **Note (2026-08-23):** `SYSMEM_ERROR.md` folded into `SYSTEM_ERROR.md` —
> allocation failure is not a separate class. Recoverable exhaustion
> (`Arena`/`Static`) is a domain error; terminal exhaustion (`Heap`/GC) is
> **PLATFORM_ERROR**. The classification rule and open questions now live in
> `SYSTEM_ERROR.md`; a dedicated MEMORY_ERROR class is deliberately not
> introduced.
>
> **Note (2026-08-23):** `SYSTEM_ERROR.md` **graduated** — accepted as an
> Orthon concept via [EDR-089](../../decision_records/architecture/EDR-089-system-error-taxonomy.md)
> (Concept Design Review, 2026-08-23). The accepted concept lives at
> [`what/concepts/SYSTEM_ERROR.md`](../../../what/concepts/SYSTEM_ERROR.md);
> this research file is retained as provenance.
>
> **Note (2026-10-18):** `TRAIT_CONTRACT_UNIFICATION.md` added to `essential/` —
> hypothesis that `trait` (type-level contract) and the function contract of
> EDR-056 (method-level contract) are one construct applied to different
> subjects: a function is sugar for a unique anonymous type with a callable
> member, conformance is declared with one keyword (provisionally `obeys`), and
> the kind of contract is decided by the application site. Coupled to
> `FUNCTIONS.md` open question 4 and to the `how/syntax/` decision queue; a
> contract-object EDR should not be filed before it is decided.
>
> **Note (2026-10-19):** `CONTRACT_OLD_STATE.md` added to `deferrable/` —
> deferred hypothesis: `old` (state at entry in postconditions) is not part of
> v0.1 contracts. The analysis is kept there: `old` matters only for state a
> callable mutates (`proc`, captures, globals), snapshot cost under
> copy-on-write, and the operator-versus-entry-binding options. The accepted
> `what/concepts/CONTRACTS.md` still describes `old` and is not amended by this
> deferral.
>
> **Note (2026-10-21):** `ERROR_REPRESENTATION_UNIFICATION.md` added to
> `essential/` — hypothesis that the error union `!T` is replaced by
> `Result<T, E>` where `E` may be a union of types and may be inferred, which
> also removes one of the several meanings of the symbol `!`. Builds on the
> union error types that `ERROR_HANDLING.md` already admits; would amend
> EDR-023 and EDR-020. Notation questions are coupled to the `how/syntax/`
> decision queue.
>
> **Note (2026-10-22):** `CONTRACT_DEFERRALS_V02.md` added to `deferrable/` —
> register of the items that [EDR-098](../../decision_records/architecture/EDR-098-trait-contract-unification.md)
> (Proposed) and `TRAIT_CONTRACT_UNIFICATION.md` defer out of v0.1: contracts
> through generics and function values, `obeys` on lambdas, multi-instance
> contracts, external imposition of rules, and a conditions-only contract. Each
> item has its reason and the trigger for reopening it; `old` stays in
> `CONTRACT_OLD_STATE.md`.

> **Note (2026-11-01):** Two `essential/` hypotheses follow up the open
> questions in EDR-085:
> [`EXECUTION_CONTEXT_ERROR_PROPAGATION.md`](essential/EXECUTION_CONTEXT_ERROR_PROPAGATION.md)
> examines recoverable and terminal failures across context boundaries;
> [`EXECUTION_CONTEXT_CANCELLATION.md`](essential/EXECUTION_CONTEXT_CANCELLATION.md)
> examines `stop()`, running work, and cancellation in single-owner contexts.
> Neither changes the accepted Invocation model.

> **Note (2026-11-17):** Four linked `important/` hypotheses, all
> **research/unverified**, capture the tail-call discussion:
> [H1 — TRE](important/TAIL_RECURSION_ELIMINATION.md),
> [H2 — PTC](important/PROPER_TAIL_CALLS.md),
> [H3 — Control Transfer](important/CONTROL_TRANSFER.md), and
> [H4 — Execution Contracts](important/EXECUTION_CONTRACTS.md).
> They compare automatic analysis, `@tailrec`, and resource guarantees.
> None changes accepted semantics or establishes a core requirement.

> The cross-hypothesis reasoning is summarized in
> [TAIL_CALL_HYPOTHESES_SUMMARY.md](important/TAIL_CALL_HYPOTHESES_SUMMARY.md).

> **Note (2026-11-17):**
> [Compiler-Managed Concurrency](important/COMPILER_MANAGED_CONCURRENCY.md)
> records one **research/unverified** hypothesis: existing Invocation and
> ownership boundaries may let explicitly selected compiler/runtime Strategies
> hide scheduling and internal synchronization machinery. Includes the
> virtual-thread analogy, EDR-085 constraints, open effect/alias questions,
> counterexamples, and measurable verification criteria. No semantics or syntax
> is accepted by this research.

> **Note (2026-12-02):** The [Annotated Type](deferrable/ANNOTATED_TYPE.md)
> hypothesis compares a dedicated annotation form with existing contracts,
> declaration attributes, and explicit schemas.

## Types and Semantics Review Priorities for v0.1

The [Static Facts](essential/STATIC_FACTS.md) hypothesis examines when
evidence established by one concept is available to another.
The [Boolean Semantics](essential/BOOLEAN_SEMANTICS.md) hypothesis examines
the two values of Bool, strict conditions, short-circuit evaluation and
the facts available on each control-flow path.
The [Integer Semantics](essential/INTEGER_SEMANTICS.md) hypothesis compares
portable fixed-width and arbitrary-precision models for `Int`, with review
questions for overflow, division, conversions, and inclusive range cardinality.
The [Allocation Failure Boundary](essential/ALLOCATION_FAILURE_BOUNDARY.md)
hypothesis asks how a computation or function can report recoverable
memory exhaustion while preserving ordinary arithmetic inside it.
The [Checked Application](essential/CHECKED_APPLICATION.md) hypothesis is
part of the proposed mandatory v0.1 core. One contract supports ordinary
calls with proof and checked calls returning a typed result. The
[Phase 04.5 test](essential/CHECKED_APPLICATION.md#phase-045-minimality-check)
uses a single public indexing member. Language acceptance remains open.
The [Non-Integer Numeric Semantics](essential/NON_INTEGER_NUMBERS.md) hypothesis
compares Float, Decimal, and Rational contracts for rounding, exactness, and conversion.
The [Bytes](essential/BYTES.md) hypothesis examines octets, integer representation, and binary slices.
The [Unicode Text](essential/UNICODE_TEXT.md) hypothesis covers String and Char, UTF-8 decoding, scalar and grapheme positions, and text equality.

The proposed review order is ownership, inference boundaries, semantic safety
questions, implementation hiding, then recursive types. This is a research
sequence, not an amendment to the accepted roadmap or language semantics.

1. [Ownership categories](essential/OWNERSHIP_TYPE_CATEGORIES.md) and
   [resource lifecycle](essential/OWNERSHIP_RESOURCE_LIFECYCLE.md): capability
   propagation and responsibility across scopes and containers.
2. [Type inference](../../../what/concepts/TYPE_INFERENCE.md): inference,
   required annotations, and ambiguity; justify the guarantees in the
   [Type Checker](../../architecture/TYPE_CHECKER.md).
3. [Preservation and Progress](essential/PRESERVATION_AND_PROGRESS.md): new
   essential-tier review hypothesis for construct and interaction safety.
4. [Existential Types](important/EXISTENTIAL_TYPES.md): new important-tier
   hypothesis clarifying existing implementation hiding and erasure terminology.
5. [Recursive ADTs](../../../what/concepts/ALGEBRAIC_DATA_TYPES.md): distinguish
   admissible definitions, finite representation, and program termination.

Parametricity is an additional tool for analyzing generics, with assumptions
about effects and type inspection stated explicitly. Automatic resource-bound
inference, a polynomial-time restriction on all programs, and full formal
verification are outside this proposed v0.1 work scope. These research priorities
do not themselves accept features or certify any validation gate.

## Adding Research

> **Note (2026-12-05):**
> [Synchronized Reference](important/SYNCHRONIZED_REFERENCE.md) records the
> author's proposed `Linear Reference`, unique transferable Owning reference,
> synchronization alternatives, and the Foundation dependency of
> `COPY_ON_WRITE`'s `shared` semantics. It is open research; neither a new
> primitive nor a spelling is accepted.

> **Note (2026-12-05):**
> [Dynamic Field Extension](deferrable/DYNAMIC_FIELD_EXTENSION.md) preserves
> the deferred possibility of adding fields at runtime. `dynamic` is only
> a provisional spelling. The author retained declared-field checking and
> deferred both extension and the `Slot` storage annotation; the
> [SLOTS amendment draft](important/SLOTS.md#review-2026-12-05--proposed-edr-amendment)
> awaits formal Human Sign-off before an EDR is filed.

To add a new concept research document:

1. Determine its tier (essential / important / deferrable) based on how
   foundational the concept is to Orthon's semantic identity.
2. Place it in the corresponding subdirectory.
3. Follow the research format below.
4. Reference [`_concept.md`](../../templates/_concept.md) for the eventual design stage.

**Rule:** Do NOT place new concept files directly into `research/` root.
They must go into a tier directory.

## Research Format

Each research file should include:

1. **Problem** — what problem does this concept solve?
2. **Examples** — how do other languages (Python, Rust, Java, etc.) solve it?
3. **Implications for Orthon** — what does this mean for Orthon's design?
4. **Open Questions** — what needs further investigation?

## Graduation

When a concept passes Concept Design Review:

1. Create an EDR in `how/decision_records/architecture/`
2. Create an Orthon-specific concept draft in `what/concepts/`
3. Add an entry to `what/CORE_CONCEPTS.md`
