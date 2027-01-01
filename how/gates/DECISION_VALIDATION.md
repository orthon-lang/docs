# Decision Validation

> Every language decision must pass a set of independent validation
> gates. Each gate examines the proposal from a different perspective
> using a dedicated method.

---

## Overview

A language design proposal is not complete when it works in one
context — it must be sound across multiple independent dimensions.
Decision Validation formalises this requirement: before a proposal
enters the formal specification, it is evaluated through a set of
**validation gates**, each with its own lens and method.

This gate structure is aligned with the **adapted ATAM** (Architecture
Tradeoff Analysis Method) evaluation approach: each gate acts as a
quality-attribute scenario with a lens, a method, and pass criteria.
Together with the
[fitness functions](../architecture/FITNESS_FUNCTIONS.md) they form
Orthon's architecture evaluation mechanism. See
[`notes/atam-cbam-architecture-evaluation.md`](../../notes/atam-cbam-architecture-evaluation.md)
for the full description and timeline.

| Gate | Core Question | Method |
|------|---------------|--------|
| `USER_VALUE_GATE` | Does this solve a real problem for the programmer? | [Working Backwards](methods/WORKING_BACKWARDS_METHOD.md) |
| `LOGICAL_CONSISTENCY_GATE` | Is the proposal internally consistent and free of contradictions? | [Socratic Method](methods/SOCRATIC_METHOD.md) |
| `CONCEPTUAL_SIMPLICITY_GATE` | Is the concept as simple as it can be? | [Scientific Method](methods/SCIENTIFIC_METHOD.md) |
| `ARCHITECTURAL_INTEGRITY_GATE` | Does it fit within the layered architecture? | [Logical Analysis](methods/LOGICAL_ANALYSIS_METHOD.md) |
| `IMPLEMENTATION_INDEPENDENCE_GATE` | Can it be defined without tying to a specific strategy? | [TRIZ](methods/TRIZ_METHOD.md) |
| `LONG_TERM_MAINTAINABILITY_GATE` | Will this decision age well? | [Einstein's Method](methods/EINSTEIN_METHOD.md) |
| `LLM_GENERABILITY_GATE` | Is the concept LLM-generable — can an LLM reliably produce correct code using this construct? | [Empirical analysis](methods/EMPIRICAL_ANALYSIS_METHOD.md) — structural analysis + schema round-trip |

These gates are **independent** — a proposal that passes one gate may
still fail another. Each gate produces a binary verdict (pass / fail)
or a conditional flag. A proposal with any **fail** or unresolved
**flag** must be revised before moving to specification.

---

## Gate Selection

Not every proposal needs to pass every gate. The set of required
gates depends on the **type of decision** being validated.

| Decision Type | Gates Typically Required | Optional Gates |
|---------------|-------------------------|----------------|
| New language construct | All **seven** | — |
| Syntax change | `LOGICAL_CONSISTENCY_GATE`, `CONCEPTUAL_SIMPLICITY_GATE`, `ARCHITECTURAL_INTEGRITY_GATE`, `LLM_GENERABILITY_GATE` | `USER_VALUE_GATE` (if purely syntactic sugar), `IMPLEMENTATION_INDEPENDENCE_GATE`, `LONG_TERM_MAINTAINABILITY_GATE` |
| LLM Toolchain component | `ARCHITECTURAL_INTEGRITY_GATE`, `LLM_GENERABILITY_GATE`, `USER_VALUE_GATE` | `CONCEPTUAL_SIMPLICITY_GATE`, `LOGICAL_CONSISTENCY_GATE`, `IMPLEMENTATION_INDEPENDENCE_GATE`, `LONG_TERM_MAINTAINABILITY_GATE` |
| Semantic refinement | `LOGICAL_CONSISTENCY_GATE`, `ARCHITECTURAL_INTEGRITY_GATE` | `CONCEPTUAL_SIMPLICITY_GATE` (if narrowing existing concept), `LLM_GENERABILITY_GATE` |
| Standard Library addition | `USER_VALUE_GATE`, `CONCEPTUAL_SIMPLICITY_GATE`, `LONG_TERM_MAINTAINABILITY_GATE` | `ARCHITECTURAL_INTEGRITY_GATE` (if within Library), `IMPLEMENTATION_INDEPENDENCE_GATE`, `LLM_GENERABILITY_GATE` |
| Compiler optimisation | `IMPLEMENTATION_INDEPENDENCE_GATE` | All others (optimisations do not change semantics) |

The default for any proposal that adds, changes, or removes a
language rule is **all seven gates**.

---

## Gate Catalogue

### `USER_VALUE_GATE`

**Perspective:** *Does this solve a real problem justified by the
project's Vision?*

A language feature must earn its place by serving a tangible
programmer need, not by being technically interesting. The burden of
proof is on the proposal.

**Method:** [Working Backwards](methods/WORKING_BACKWARDS_METHOD.md) —
start from the programmer's experience and reason backwards to the
language construct.

| Criterion | Pass | Flag | Fail |
|-----------|------|------|------|
| The problem is stated in user terms (not implementation terms) | Clearly described from the programmer's perspective | Partially user-stated | Stated only in implementation terms |
| The problem is justified by `../../why/VISION.md` | Directly serves a Vision pillar | Indirectly aligned | Contradicts or ignores Vision |
| A realistic code example shows the pain point | Concise, concrete example | Example exists but is contrived | No example provided |
| The benefit outweighs the cognitive cost | Obvious net gain | Marginal trade-off | Cognitive cost exceeds benefit |
| The problem is grounded in a known classical problem or evidence | Maps to a classical PLT problem (`what/LANGUAGE_PROBLEMS.md`) or has direct evidence | No classical analogue; plausible but unproven | Speculative — no evidence real code would need it |

**Fail conditions:**
- The problem does not exist outside the compiler implementer's
  experience.
- The feature could be implemented as a library without language
  changes.
- The use case is speculative (no evidence that real code would need
  it) — a proposal that maps to a known classical problem (see
  `what/LANGUAGE_PROBLEMS.md`) carries its evidence with it.

---

### `LOGICAL_CONSISTENCY_GATE`

**Perspective:** *Is the proposal internally consistent and free of
contradictions?*

A language concept must follow from its own definitions without
producing paradoxes, ambiguous cases, or context-dependent behaviour.

**Method:** [Socratic Method](methods/SOCRATIC_METHOD.md) —
disciplined questioning to expose hidden contradictions and tacit
assumptions.

| Criterion | Pass | Flag | Fail |
|-----------|------|------|------|
| All terms are precisely defined | Every term has a single, clear definition | One ambiguous term | Multiple undefined or contradictory terms |
| No self-referential paradoxes | Rules apply consistently to the concept itself | Edge case identified | Paradox exists (e.g., a rule that invalidates itself) |
| Behaviour is deterministic across contexts | Same input always produces same result | Context-dependent corner case | Behaviour changes by invisible context |
| Composition with existing concepts is defined | Interactions documented for all existing concepts | Partial coverage | Interactions ignored |

**Fail conditions:**
- The definition of the concept contradicts established definitions
  in `../../what/GLOSSARY.md`.
- Two different uses of the same construct produce different
  semantics without explicit syntactic distinction.
- The proposal introduces a special case that only exists to patch
  an inconsistency.

---

### `CONCEPTUAL_SIMPLICITY_GATE`

**Perspective:** *Is the concept as simple as it can be, or could it
be expressed through composition of existing concepts?*

This gate enforces Orthon's commitment to a minimal core. Every new
concept must justify its existence against the question: *"Can this
be achieved with what already exists?"*

**Method:** [Scientific Method](methods/SCIENTIFIC_METHOD.md) —
treat the claim of simplicity as a hypothesis; separate what is known
from what is assumed.

| Criterion | Pass | Flag | Fail |
|-----------|------|------|------|
| Expressible through composition | Cannot be built with existing concepts | Partial overlap with existing concepts | Fully expressible as composition |
| Single responsibility | Solves exactly one problem | Solves one problem with side effects | Solves multiple unrelated problems |
| No keyword or syntax bloat | No new keywords needed (or exactly one justified keyword) | One new keyword with weak justification | Multiple new keywords without justification |
| Minimal learning surface | Concept is learnable in isolation | Depends on understanding two+ other new concepts | Requires understanding a web of new concepts |

**Fail conditions:**
- A library function or existing modifier sequence can produce the
  same result.
- The feature duplicates the responsibility of an existing concept.
- The proposal introduces syntax sugar that could be a named
  function.

---

### `ARCHITECTURAL_INTEGRITY_GATE`

**Perspective:** *Does the proposal fit within Orthon's layered
architecture and compose freely with existing constructs?*

This gate ensures the decision does not violate the project's
architectural boundaries or introduce coupling between layers
that are meant to be independent.

**Method:** [Logical Analysis](methods/LOGICAL_ANALYSIS_METHOD.md) —
derive the consequences of the proposal from explicit premises and
verify consistency with the architecture.

| Criterion | Pass | Flag | Fail |
|-----------|------|------|------|
| Respects layer boundaries | Operates entirely within one architecture layer | Crosses layers with clear justification | Violates layer separation |
| Composes orthogonally | Combines freely with all existing constructs | One known incompatibility | Multiple special-case restrictions |
| No privileged position | Treats all constructs equally | Minor preferential treatment | Some constructs are "more equal" |
| Consistent with `../../how/architecture/ARCHITECTURE.md` | Fully aligned | Minor deviation documented | Contradicts the architecture |

**Fail conditions:**
- The proposal requires the Standard Library to know about compiler
  internals (or vice versa).
- An existing concept must be modified to accommodate the new one.
- The feature creates a layering violation that forces future
  proposals to work around it.

**See also:** `../../how/architecture/ARCHITECTURE.md` for the
layered architecture definition.

---

### `IMPLEMENTATION_INDEPENDENCE_GATE`

**Perspective:** *Can the concept be defined semantically without
tying it to a specific implementation strategy?*

Orthon separates *what* from *how*. A concept must be expressible as
a semantic definition that any implementation strategy can realise
without changing the programmer's mental model.

**Method:** [TRIZ](methods/TRIZ_METHOD.md) — systematically resolve
contradictions between semantic requirements and strategy constraints
without compromising either.

| Criterion | Pass | Flag | Fail |
|-----------|------|------|------|
| Semantic definition is strategy-agnostic | Behaviour fully defined without referencing implementation | Minor implementation leak | Definition requires specific strategy |
| All strategies can support it | All defined strategies can implement it naturally | One strategy requires workaround | At least one strategy cannot implement it |
| Performance is a strategy concern | Performance characteristics are documented as strategy-dependent | Performance implied in semantics | Behaviour changes by strategy |
| Consistent with `../../how/strategies/IMPLEMENTATION_STRATEGIES.md` | Fully aligned | Minor tension documented | Contradicts the strategy model |

**Fail conditions:**
- The proposal's semantics are expressed in terms of how the
  compiler or runtime works internally.
- Different implementation strategies would produce different
  observable behaviour (not just different performance).
- The concept cannot be implemented in at least one supported
  strategy.

**See also:** `../../how/strategies/IMPLEMENTATION_STRATEGIES.md`
for the strategy model, and individual strategy documents for
specific constraints.

---

### `LONG_TERM_MAINTAINABILITY_GATE`

**Perspective:** *Will this decision age well? Is the evolution path
clear, and does the proposal incur conceptual debt?*

A language lives for decades. This gate examines whether the decision
can survive evolution without becoming a constraint or a regret.

**Method:** [Einstein's Method](methods/EINSTEIN_METHOD.md) — radical
simplification as a maturity test: if you cannot explain a concept
simply, it is not yet ready.

| Criterion | Pass | Flag | Fail |
|-----------|------|------|------|
| Evolution path documented | Clear how the feature can be extended without breaking changes | Partial evolution path | No evolution path |
| Conceptual debt assessed | No conceptual debt | Minor debt with documented mitigation | Significant conceptual debt |
| Reversible decision | Decision can be deprecated without ecosystem breakage | Deprecation is costly but possible | Decision is irreversible once adopted |
| Compatibility impact is bounded | Affects only new or isolated scope | Affects existing syntax minimally | Breaks existing code or mental models |
| Precedent in other languages | Mechanism has working precedent in ≥1 production language (Rust, Haskell, ...) | Similar but unproven pattern | No precedent — novel, untested approach |

**Fail conditions:**
- The proposal paints the language into a corner where a desirable
  future feature would be impossible.
- Deprecating or removing the feature would break programs in
  unpredictable ways.
- The concept would need to be fundamentally rethought in the next
  major version.
- The proposal relies on a syntactic or semantic pattern that would
  block orthonormal extension.

---

### `LLM_GENERABILITY_GATE`

**Perspective:** *Is the concept LLM-generable — can an LLM reliably
produce correct code using this construct?*

Orthon is designed for the LLM era (see `../../why/VISION.md`).
This gate ensures that every language construct can be reliably
generated by LLMs, with predictable syntax, unambiguous semantics,
and a machine-readable schema that eliminates hallucination.

**Method:** Empirical analysis with two complementary approaches:

1. **Structural analysis** — examine the concept's grammar and
   semantics for known LLM-unfriendly patterns (ambiguity, special
   cases, context-dependent syntax, tokenizer misalignment).

2. **Schema round-trip** — verify that the concept can be fully
   expressed in a machine-readable schema (grammar + type system +
   stdlib contracts), and that an LLM consuming this schema would
   have enough information to generate correct code.

| Criterion | Pass | Flag | Fail |
|-----------|------|------|------|
| **Schema-serializable** — the concept is fully expressible in a machine-readable grammar/type schema | Full representation in schema without loss | Partial representation (minor loss of constraints) | Cannot be represented in schema |
| **Predictable generation** — LLM generates the construct correctly in ≥90% of attempts | No known ambiguity or special cases | One identified edge case where LLMs systematically err | Multiple failure modes identified |
| **No hallucination surface** — no ambiguous or confusable constructs | Every form has exactly one meaning | One ambiguous parse possible | Multiple ambiguous or confusable forms |
| **Strategy-aware default** — code generated by default is valid under any Implementation Strategy | Always valid without annotations | Valid under most strategies; requires explicit Policy annotation for some | Generated code systematically violates Strategy constraints |
| **Self-correctable** — Static Analyser can detect and report LLM-generation errors | Full diagnostic coverage (type errors, policy violations, strategy mismatches) | Partial coverage with silent gaps | No or minimal diagnostic support |

**Fail conditions:**
- The concept cannot be expressed in a machine-readable grammar
  schema without losing essential constraints.
- An LLM consuming only the canonical schema would systematically
  generate syntactically or semantically invalid code.
- The concept introduces ambiguity that different LLM runs resolve
  differently.
- Generated code silently behaves differently under different
  Implementation Strategies without explicit syntactic indication.

**See also:** `EDR-014-llm-generability-gate`, `../../how/concepts/research/LLM_NATIVE_TOOLCHAIN.md`,
`../../how/strategies/LLM_STRATEGY.md`

---

## Methods Overview

Each validation gate applies a distinct reasoning method. These are
not random techniques — they are chosen to cover complementary modes
of thinking, ensuring no single cognitive bias dominates the
validation process.

| Mode | Method | Gate | What it prevents |
|------|--------|------|------------------|
| Empathic | [Working Backwards](methods/WORKING_BACKWARDS_METHOD.md) | `USER_VALUE_GATE` | Building features nobody asked for |
| Critical | [Socratic Method](methods/SOCRATIC_METHOD.md) | `LOGICAL_CONSISTENCY_GATE` | Contradictions hidden by imprecise language |
| Empirical | [Scientific Method](methods/SCIENTIFIC_METHOD.md) | `CONCEPTUAL_SIMPLICITY_GATE` | Over-engineering disguised as completeness |
| Deductive | [Logical Analysis](methods/LOGICAL_ANALYSIS_METHOD.md) | `ARCHITECTURAL_INTEGRITY_GATE` | Layering violations that seem harmless |
| Analytical | [Empirical Analysis](methods/EMPIRICAL_ANALYSIS_METHOD.md) | `LLM_GENERABILITY_GATE` | Constructs that LLMs cannot generate reliably |
| Inventive | [TRIZ](methods/TRIZ_METHOD.md) | `IMPLEMENTATION_INDEPENDENCE_GATE` | Strategy-specific compromises accepted too early |
| Reductive | [Einstein's Method](methods/EINSTEIN_METHOD.md) | `LONG_TERM_MAINTAINABILITY_GATE` | Complexity that becomes permanent debt |

Each method is described in its own file under [`methods/`](methods/),
with the full technique, application steps, and the gate it serves.

### Supplemental Method: Nyquist Validation

[Nyquist Validation](methods/NYQUIST_VALIDATION_METHOD.md) audits whether
the selected evidence would actually reveal significant violations of
the proposal's semantic invariants. Apply it after problem framing and
while preparing or reviewing gate evidence, especially for interactions
between concepts, event-order cases, and behaviour across strategies.
Record the invariant, violation scenario, discriminating observation,
and uncovered cases. This is a cross-gate coverage audit; the seven
validation gates and their assigned methods remain unchanged.

---

## Gate Flow

The recommended sequence for a full validation (all six gates) is:

```mermaid
flowchart LR
    UV["USER_VALUE_GATE\nWorking Backwards"] --> LC["LOGICAL_CONSISTENCY_GATE\nSocratic Method"]
    LC --> CS["CONCEPTUAL_SIMPLICITY_GATE\nScientific Method"]
    CS --> AI["ARCHITECTURAL_INTEGRITY_GATE\nLogical Analysis"]
    AI --> II["IMPLEMENTATION_INDEPENDENCE_GATE\nTRIZ"]
    II --> LM["LONG_TERM_MAINTAINABILITY_GATE\nEinstein's Method"]
```

When gates are selectively applied (see [Gate Selection](#gate-selection)),
they should still follow this priority order: user value first,
long-term impact last.

**Preconditions:** Before entering certain gates, the proposal must
satisfy prerequisites established during the Concept Design Review
(see [Relationship to the Design Process](#relationship-to-the-design-process) § Gate Preconditions).

**Rules:**
- A **Fail** at any gate sends the proposal back for revision. The
  revision must address the specific fail condition before
  re-entering the same gate.
- A **Flag** means the proposal may proceed but the flagged issue
  must be resolved before the final gate.
- Gates may be revisited as the proposal evolves. A change that
  addresses a previous fail condition may surface new issues in a
  later gate.
- Optional gates are skipped only when the decision type explicitly
  does not concern that perspective. When in doubt, apply the gate.

### Tiebreaking: Principle of Parsimony

When all applied gates have been passed but the proposal remains
evenly balanced between competing alternatives — for example, when
two design options both pass with flags, or when the gate verdicts
point in conflicting directions — the **Principle of Parsimony**
resolves the tie.

**Rule:** Among competing solutions of equal merit, select the one
that introduces the fewest additional assumptions, entities, or
special cases. A solution that requires fewer new concepts, fewer
implicit rules, or fewer modifications to existing constructs is
preferred.

This principle applies to:

- **Concept design** — when two semantic models both satisfy all
  six gates, prefer the model with the smaller ontological footprint.
- **EDR resolution** — when evaluating alternative approaches in an
  Engineering Decision Record, the most parsimonious documented
  alternative is adopted unless a specific gate provides grounds to
  reject it.

The Principle of Parsimony is defined formally in
[`../DESIGN_PRINCIPLES.md`](../DESIGN_PRINCIPLES.md).

---

## Relationship to the Design Process

The validation gates are applied at specific stages of the design
process, defined in the [ROADMAP](../../when/ROADMAP.md). Each
milestone maps to a subset of gates relevant to the work at that
stage.

| Milestone | Primary Gates | Notes |
|-----------|--------------|-------|
| 0 — Vision | — (gates apply to concepts, not vision) | Vision sets the frame; gates operate within it |
| 1 — Inventory | — (cataloguing, not deciding) | No gates needed |
| 2 — Concept Design | All 6 gates per concept | Each concept validated independently |
| 3 — Cross-cutting | `ARCHITECTURAL_INTEGRITY_GATE`, `LOGICAL_CONSISTENCY_GATE` | Conflict detection at concept boundaries |
| 4 — Consistency | `CONCEPTUAL_SIMPLICITY_GATE`, `LONG_TERM_MAINTAINABILITY_GATE` | Language-wide audits, redundancy removal |
| 5–7 | — (specification, not decision) | Gates already passed |

### Gate Preconditions

Before entering certain gates, the proposal must satisfy prerequisites
established during the Concept Design Review (Milestone 2):

| Gate | Precondition |
|------|-------------|
| `USER_VALUE_GATE` | A clear **Problem statement** must exist (step 1 of Concept Design Review), including a mapping to a known classical PLT problem if one applies (see `what/LANGUAGE_PROBLEMS.md`). Without a well-defined problem, user value cannot be assessed. |
| `ARCHITECTURAL_INTEGRITY_GATE` | **Interactions** with all existing concepts must be documented during the Cross-Cutting Review (`CONCEPT_PIPELINE.md` Stage 11). The gate evaluates fit within the architecture, which requires knowing how the concept composes with existing ones. |

These preconditions ensure that no gate is applied in isolation — each
builds on analysis done earlier in the design process.

---

## Relationship to the Language Design Gate

The existing [`_language-design.md`](_language-design.md) is a
fill-in checklist that operationalises the validation gates into a
single concrete review form. While Decision Validation defines
*what* must be checked and *why*, the Language Design Gate provides
the *how* — a structured template for recording the outcome of each
check.

When using the Language Design Gate, each criterion in that checklist
should be traceable to one or more of the validation gates above.
This ensures broad coverage and prevents any single perspective from
dominating the review.

---

## Decision Journal

Use this table to record decisions validated through these gates.
Each row captures one proposal and its outcome across the applied
gates.

| Date | Proposal | Gates Applied | Verdict | Notes |
|------|----------|---------------|---------|-------|
| 2026-07-27 | [Semantic Model](../../what/SEMANTIC_MODEL.md) ([EDR-013](../decision_records/architecture/EDR-013-semantic-model.md)) | All 7 | 6 Pass, 1 Flag (`LLM_GENERABILITY_GATE`) | Flag root cause: Ownership's concrete transfer syntax deferred to Phase 5. Full per-gate reasoning: [`DECISION_LOG.md` § Semantic Model](DECISION_LOG.md#entry-semantic-model-edr-013). |
| 2026-07-30 | [Runtime-Constrained Types](../../what/concepts/CONSTRAINED_TYPES.md) ([EDR-080](../decision_records/architecture/EDR-080-constrained-types.md)) | All 7 | 7 Pass, 1 Flag | Flag: mutation guard on backing field must be explicitly specified. Full per-gate reasoning: [`DECISION_LOG.md` § CONSTRAINED_TYPES](DECISION_LOG.md#entry-constrained-types-edr-080). |
| 2026-08-06 | [Execution Context Invocation](../../how/concepts/research/essential/EXECUTION_CONTEXT_INVOCATION.md) ([EDR-085](../decision_records/architecture/EDR-085-execution-context-invocation.md)) | All 7 | 4 Pass, 3 Flag | Flags: constructor surface (Level 2), two-operator family debt, distribution glyph deferred to Phase 5. `execution_context` added as 10th primitive. Full per-gate reasoning: [`DECISION_LOG.md` § EXECUTION_CONTEXT_INVOCATION](DECISION_LOG.md#entry-execution-context-invocation). |
| 2026-12-05 | [Semantic Leverage (EDR-104)](../decision_records/architecture/EDR-104-semantic-leverage.md) | Logical Consistency, Architectural Integrity, Conceptual Simplicity | 3 Pass | Why-layer objective integrated into existing documents; no language-rule change. Author sign-off: 2026-12-05. Full per-gate reasoning: [Decision Log](DECISION_LOG.md#entry-semantic-leverage-edr-104). |
| 2026-12-05 | [CoW Scope (EDR-106)](../decision_records/architecture/EDR-106-copy-on-write-scope-and-reference-boundary.md) | Logical Consistency, Architectural Integrity, Implementation Independence, Conceptual Simplicity, Long-Term Maintainability | 5 Pass | Independent-value optimization only; no new Reference construct. Author LOCKED sign-off; G-04.1-1d resolved. [Full reasoning](DECISION_LOG.md#entry-copy-on-write-scope-and-reference-boundary-edr-106). |
| 2026-12-26 | [Follow Main Topic (EDR-110)](../decision_records/process/EDR-110-follow-main-topic.md) | User Value, Logical Consistency, Conceptual Simplicity, Long-Term Maintainability | 4 Pass | Agent-assisted reviews retain one subject and a point of return. [Full reasoning](DECISION_LOG.md#entry-follow-main-topic-edr-110). |
| 2026-12-26 | [One Question at a Time (EDR-111)](../decision_records/process/EDR-111-one-question-at-a-time.md) | User Value, Logical Consistency, Conceptual Simplicity, Long-Term Maintainability | 4 Pass | The author resolves one question at a time. [Full reasoning](DECISION_LOG.md#entry-one-question-at-a-time-edr-111). |
| 2026-12-26 | [Iteration Sync (EDR-112)](../decision_records/process/EDR-112-iteration-sync.md) | User Value, Logical Consistency, Conceptual Simplicity, Long-Term Maintainability | 4 Pass | Verify the published branch after writing iterations. [Full reasoning](DECISION_LOG.md#entry-iteration-sync-edr-112). |
| 2026-12-26 | [Explicit Receiver and Parameter Access Modes (EDR-113)](../decision_records/architecture/EDR-113-explicit-receiver-and-parameter-access-modes.md) | All 7 | 6 Pass, 1 Flag | A2 selected for named sources. The interpolation conflict remains open for syntax acceptance. [Review evidence](DECISION_LOG.md#method-kinds-review-evidence). |
| 2026-12-31 | [Provable Properties in Everyday Code (EDR-114)](../decision_records/architecture/EDR-114-provable-properties-in-everyday-code.md) | Logical Consistency, Architectural Integrity, Conceptual Simplicity | 3 Pass | Tier 1 design goal. [Decision Log](DECISION_LOG.md#entry-provable-properties-in-everyday-code-edr-114). |
| 2027-01-01 | [Data Representation Map (EDR-115)](../decision_records/process/EDR-115-data-representation-map.md) | User Value, Logical Consistency, Conceptual Simplicity, Long-Term Maintainability | Preliminary agent assessment | Proposed. Author review pending. [Review evidence](DECISION_LOG.md#entry-data-representation-map-edr-115). |
