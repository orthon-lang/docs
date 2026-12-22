# Concept Pipeline — End-to-End Lifecycle

> Complete map of the Orthon concept lifecycle: from raw research to
> registered entry in `CORE_CONCEPTS.md`. Every concept that enters the
> language follows this pipeline.
>
> **See also:** [`how/concepts/README.md`](concepts/README.md) (short form),
> [`what/concepts/README.md`](../what/concepts/README.md) (accepted concepts),
> [`PROCESS_INVENTORY.md`](PROCESS_INVENTORY.md) (tool catalogue)

---

## Pipeline Overview

```mermaid
flowchart TD
    R["Research inbox<br/>Raw analysis; not Orthon specification"] --> P{"Decision Pipeline<br/>10-question pre-filter including typing and prior exclusions"}
    P -->|Accept for design| D["Primitive decomposition<br/>Check against the primitive set"]
    P -->|Library problem or existing primitives| X["Reject as language feature"]
    P -->|Syntactic sugar| S["Document as syntax variant"]
    P -->|Optimisation| O["Move to OPTIMIZATION_MODEL"]
    P -->|Inherent typing conflict or applicable exclusion| TQ["Reject or pause for amendment EDR"]
    P -->|Defer or reject| H["Defer or reject proposal"]
    D --> L["Semantic layer classification<br/>Data, primitives, patterns, or library"]
    L --> C["Concept Design Review: steps 1–6<br/>Problem, alternatives, solution, principles, examples, tooling"]
    C --> V{"Validation<br/>Applicable gates, fitness functions, and checklist including typing"}
    V -->|Fail or unresolved flag| C
    V -->|Pass| G{"Convergence Check<br/>Human Sign-off required"}
    G -->|Revise| C
    G -->|Approved| E["Architecture EDR<br/>Record the approved decision"]
    E --> A["Accepted concept document<br/>what/concepts/"]
    A --> I["Cross-Cutting Review<br/>Interactions and conflicts"]
    I --> Q["Registry entry<br/>what/CORE_CONCEPTS.md"]
    Q -->|Gap discovered| T{"Post-acceptance gap"}
    T -->|Type A: missing concept| R
    T -->|Type B: unresolved detail| B["Lightweight resolution in notes/"]
    T -->|Type C: cross-concept conflict| F["Record in CONFLICT_REGISTRY"]
```

---

## Stage Details

### 1. Research Inbox

**Location:** `how/concepts/research/{NAME}.md`
**Documents:** [`how/concepts/research/README.md`](concepts/research/README.md)

Raw analysis of a language concept from other languages (Python, Rust,
Java, etc.). Files here are **input material** — they ask *"how do other
languages solve this?"* rather than *"how does Orthon solve this?"*

**Format per file:**
1. Problem — what problem does this concept solve?
2. Examples — how do other languages solve it?
3. Implications for Orthon
4. Open Questions

**No gate required** — research is low-friction. Anyone can add a research file.

---

### 2. Decision Pipeline (10-Question Pre-Filter)

**Documents:** [`how/process/DECISION_PIPELINE.md`](process/DECISION_PIPELINE.md) (10-question pre-filter),
[`how/process/DECISION_PROCESS.md`](process/DECISION_PROCESS.md) (decision authority)

10 sequential questions determine whether a concept should exist
as a language feature. See [`DECISION_PIPELINE.md`](process/DECISION_PIPELINE.md) for the full list.

**Preliminary type system check ([EDR-108](decision_records/process/EDR-108-type-compatibility-review.md)).**
At [Q4](process/DECISION_PIPELINE.md#q4-and-type-system-invariants), compare the
idea with [accepted typing rules](../what/TYPE_SYSTEM.md#accepted-rules).
Reject an inherently conflicting variant or pause for a separate amendment
EDR and repeat Q4 after approval. If compatibility depends on design details,
record the open question and continue. Resolve it at Stage 7.

**Prior exclusions ([EDR-109](decision_records/process/EDR-109-excluded-directions-review.md)).**
At [Q4 and Q10](process/DECISION_PIPELINE.md#prior-exclusions-at-q4-and-q10),
consult [Excluded Directions](../why/EXCLUDED_DIRECTIONS.md). At Q4 compare
behavior with the current source. Reject an excluded variant or pause for
separate review if material circumstances changed. At Q10 check version
scope, deferrals and open research. Resolve design-dependent questions at
Stage 7 or before taking a bypass.

**Exit paths:**
- **REJECT** — library problem, exists in primitives, violates principle or applicable exclusion
- **Syntactic sugar** — mark as sugar; no new semantics
- **Optimisation** — move to `what/OPTIMIZATION_MODEL.md`
- **ACCEPT** — proceeds to next stage
- **DEFER** — postpone until the conditions for reconsideration are met

**Status:** Pipeline definition finalized (Phase 1.1). Application log to be populated during Phase 4.

---

### 3. Primitive Decomposition Check

**Documents:** [`what/PRIMITIVE_BLOCKS.md`](../what/PRIMITIVE_BLOCKS.md),
[`what/SEMANTIC_MODEL.md`](../what/SEMANTIC_MODEL.md)

Verify that the concept decomposes into the minimal orthogonal set of
primitives (identifier, literal, assignment, function, call, attribute
access, scope, reference, pack, unpack, operator definition). If the
concept cannot be decomposed, the primitive set is incomplete — this
triggers a revision of either the concept or the primitives.

**Status:** Placeholder — `PRIMITIVE_BLOCKS.md` to be filled during M1 Phase 3.

---

### 4. Semantic Layer Classification

**Document:** [`how/gates/_language-design.md`](gates/_language-design.md) § Semantic layer classification

Every concept must be classified into the Semantic Dependency
Architecture:

| Level | What | Examples |
|-------|------|----------|
| **Level 0** — Data Model | What exists | Data, Data Modifiers, Representations |
| **Level 1** — Primitive Ops | Atomic, non-decomposable operations | (must justify why not decomposable) |
| **Level 2** — Language Patterns | Compositions of L0–L1 — no new semantics | (composition formula required) |
| **Level 3+** — Std Lib, Frameworks | Built on patterns; no special machinery | (library, not language) |

Level 1 claims require justification. Level 2 claims require a
composition formula. See EDR-012 for the full classification rule.

---

### 5. Concept Design Review

**Document:** [`how/concept-design-review.md`](concept-design-review.md)

The core design workflow. Steps 1–6 produce the design; validation and
the checklist follow, then Step 7. See
[`concept-design-review.md`](concept-design-review.md) for the full
procedure with step descriptions and gate mappings.

```mermaid
flowchart TD
    I["1. Idea / Problem"] --> A["2. Alternatives"]
    A --> M["3. Minimal Solution"]
    M --> P["4. Principle Check"]
    P --> E["5. Examples"]
    E --> T["6. Tooling Implications"]
    T --> V{"Validation gates, fitness functions,<br/>and Language Design Gate checklist"}
    V -->|Fail or unresolved flag| M
    V -->|Pass| C{"7. Convergence Check<br/>Human Sign-off"}
    C -->|Revise| M
    C -->|Approved| D["EDR: separate formal record"]
```

**Step 7 — Convergence Check (pre-EDR gate).** After validation and before writing the EDR,
verify the design is "baked". This is a lightweight checklist, not a
full validation gate — it prevents premature formalisation:

- [ ] **Validation complete** — applicable gates and fitness functions pass;
      the Language Design Gate checklist is complete
- [ ] **Alternatives documented** — Step 2 produced at least three
      candidates with a Selection row recorded before selection
- [ ] **Syntax reviewed** — no conflicts with existing syntax (Semantic Purity,
      `()` as call, occupied keywords, naming collisions)
- [ ] **Edge cases probed** — counterexamples considered: composition with
      existing concepts, mutation, boundary values, error paths
- [ ] **Desugaring verified** — if Level 2 (Language Pattern), the composition
      formula is shown and confirmed correct
- [ ] **Human sign-off** — the solo author explicitly confirms the design
      feels natural; no open "what about..." questions remain. Record:
      `Reviewed-by: <author> · Date: YYYY-MM-DD · Verdict: [LOCKED / changes]`.
      This field is **non-automatable**: agents/GSD flows must NOT
      self-certify it. Only the solo author's explicit confirmation counts.
- [ ] **No remaining ambiguity** — all terms defined; no "decide later"
      items that could change fundamental semantics

If any item fails → return to step 3 (Minimal Solution), iterate, and repeat
the affected checks. If fundamental semantics change after sign-off, repeat
the affected checks and obtain a new Human Sign-off before filing the EDR.
**Do NOT proceed to the EDR until the Human sign-off field is populated.**
EDR is a **record** of a stable, human-approved decision, not a draft
for iteration.

Convergence typically requires 1-3 dialogue cycles: first analysis
reveals surface-level issues, user probing reveals deeper constraints,
final review confirms no surprises remain.

**Convergence in practice.** Observations from accepted concepts
(CONSTRAINED_TYPES, 2026-07-30; confirmed by EXECUTION_CONTEXT_INVOCATION,
2026-08-06):

- **Do not formalise early.** In CONSTRAINED_TYPES the EDR was written before
  review converged, and the design (syntax, construction model) changed
  afterwards — the EDR had to be amended in place. A premature EDR is a draft
  by another name; resolve the open questions first.
- **Probe actively.** The agent is expected to attack its own proposal —
  "what if..." questions on syntax collisions, construction, mutation, and
  boundary values. The author's "one thing though..." reactions are the
  highest-value signal in the loop; treat them as findings, not objections.
- **Surface syntax before semantic depth.** The first questions tend to be about
  spelling and collisions (`()` ambiguity, an occupied keyword). Answer those
  first — they can invalidate a semantic discussion that assumed a spelling.
- **Amendment after acceptance.** If an issue surfaces after the EDR is filed
  but does not change the core decision, use the Type B path (§ Stage 10): log it
  with a gate-impact assessment; do not re-run the full pipeline.

The EDR is a separate formal record created after Human Sign-off.
Interactions analysis is deferred to Phase 6 (Cross-Cutting Review)
and is not part of the individual Concept Design Review.

---

### 6. Decision Validation Gates

**Document:** [`how/gates/DECISION_VALIDATION.md`](gates/DECISION_VALIDATION.md)

After design steps 1–6 and before Convergence Check, evaluate the concept
through the applicable validation gates and fitness functions. Each gate produces a binary verdict (pass / fail) or
a conditional flag. Any **fail** or unresolved **flag** means the
concept must be revised.

See [`DECISION_VALIDATION.md`](gates/DECISION_VALIDATION.md) for the gate
catalogue with criteria tables, and § Gate Selection for the matrix of
which gates apply to which decision type.

---

### 7. Language Design Gate Checklist

**Document:** [`how/gates/_language-design.md`](gates/_language-design.md)

Before Convergence Check, complete the operational criteria that operationalise the validation gates into
concrete yes/no checks. Every criterion must be satisfied before the
concept enters specification. Record the proposal, applied gates, verdict,
and notes in the [Decision Journal](gates/DECISION_VALIDATION.md#decision-journal).

**Mandatory type system check ([EDR-108](decision_records/process/EDR-108-type-compatibility-review.md)).**
Complete the [five typing checks](gates/_language-design.md#type-system-compatibility)
in Interaction analysis even when Q4 found no conflict. Resolve open Q4
questions using the concrete design and examples. Record a justified `N/A`
only for a proposal with no typing impact. Failure or unresolved uncertainty
blocks Convergence Check and human sign-off. Return to design Step 3
(Minimal Solution) and repeat validation. Stage 11 still checks interactions
between accepted concepts.

**Prior exclusions ([EDR-109](decision_records/process/EDR-109-excluded-directions-review.md)).**
Use the [Gate guard](gates/_language-design.md#prior-exclusions) to compare
the finished design with prior exclusions, including any questions left
open at Q4. An unresolved conflict blocks convergence. Return to Minimal
Solution or pause for a separate review of the original decision.

---

### 8. EDR — Engineering Decision Record

**Location:** `how/decision_records/architecture/EDR-NNN-{name}.md`
**Template:** [`how/templates/_edr-architecture.md`](templates/_edr-architecture.md)
**Index:** [`how/decision_records/INDEX.md`](decision_records/INDEX.md)

Formal decision record documenting:
- **Context** — why the decision was needed
- **Decision** — the choice made and why
- **Consequences** — positive and negative impacts
- **Alternatives** — what was considered and why rejected
- **Related Concepts** — links to the concept draft

The EDR number (`NNN`) is the next available sequence from the
unified EDR journal (`decision_records/INDEX.md`).

---

### 9. Accepted Concept Draft

**Location:** `what/concepts/{NAME}.md`
**Documents:** [`what/concepts/README.md`](../what/concepts/README.md)

The Orthon-specific design document — not raw research, but the
language's own specification for this concept. Follows the
[`_concept.md` template](templates/_concept.md):
Issue → Principles → Policy Footprint → Model → Default Strategy
→ Alternative Strategies → Open Questions → Decision History.

This is the first "official" Orthon artifact for the concept.

---

### 10. Post-Acceptance Gaps

**Purpose:** Handle open questions and unresolved details discovered
in concepts that have already passed through the full pipeline and been
accepted. The pipeline is linear, but language design is iterative —
gaps emerge after acceptance, and the process must accommodate them
without re-running the entire pipeline.

**Trigger:** An accepted concept (registered in `CORE_CONCEPTS.md`) has an
unresolved detail, boundary ambiguity, or missing sub-concept.

**Resolution by gap type:**

| Gap Type | Description | Resolution Path | Artifact |
|----------|-------------|-----------------|----------|
| **Type A — Missing concept** | A concept not present in any pipeline wave | Full pipeline from Stage 1 (Research Inbox) | `research/` file → Decision Pipeline → EDR |
| **Type B — Unresolved detail** | An open question within an already-accepted concept | Lightweight: document → decide → record | `notes/{CONCEPT}-open-questions.md` → inline decision or EDR amendment |
| **Type C — Cross-concept conflict** | Interaction issue between two+ accepted concepts | Route to CONFLICT_REGISTRY → resolve in Phase 6 | CONFLICT_REGISTRY entry → resolution EDR |

#### Type B Procedure (lightweight)

1. **Document** the open question in `notes/{CONCEPT}-open-questions.md`
   — what exactly is undefined, why it matters, what options exist
2. **Classify** the decision tier:
   - **Tier 4** (inline) — small detail within one concept → record inline in
     the concept's specification document
   - **Tier 2** (language concept amendment) — affects semantics or boundary
     → create an EDR that supersedes/amends the original concept EDR
3. **Record** the resolution — either as inline `> **Decision:**` note,
   or as EDR with `Supersedes:` field linking to original
4. **Update CORE_CONCEPTS.md** — move the entry from "Open Questions" to
   "Resolved" (see [`CORE_CONCEPTS.md`](../what/CORE_CONCEPTS.md) § Open Questions Tracking)

**Type B does NOT require:**
- Re-running the Decision Pipeline (the concept is already accepted)
- Re-doing the Concept Design Review (the core design is stable)
- Re-running all 7 Validation Gates (only the affected gates, if any)

**Implementation note:** The Type B path is deliberately lightweight.
Its purpose is to prevent accepted concepts from accumulating
unresolved ambiguity without imposing the overhead of a full
pipeline pass.

---

### 11. Cross-Cutting Review (Phase 6)

**Documents:** [`what/CROSS_CUTTING.md`](../what/CROSS_CUTTING.md),
[`what/CONFLICT_REGISTRY.md`](../what/CONFLICT_REGISTRY.md),
[`notes/interaction-matrix-format.md`](../notes/interaction-matrix-format.md)

Happens after multiple concepts are accepted (M1, Phase 6). Each concept's
interaction data from the concept design and validation feeds into the
pair-wise interaction matrix. Conflicts are tracked in the Conflict Registry
with resolution status. Goal: zero open conflicts at end of Phase 6.

**Required gates:** `ARCHITECTURAL_INTEGRITY_GATE`, `LOGICAL_CONSISTENCY_GATE`
reapplied at the interaction level.

---

### 12. Registry Entry

**Location:** `what/CORE_CONCEPTS.md`

The final step. The concept receives a brief registry entry in
`CORE_CONCEPTS.md` with:
- Concept name and one-line description
- Link to the full concept draft in `what/concepts/`
- Link to the acceptance EDR
- Status indicator (Accepted)

This is the public face of the concept — the registry that answers
*"what concepts does Orthon have?"*

---

## Rejection & Bypass Paths

Not every concept follows the full pipeline. The Decision Pipeline
(Stage 2) may redirect a proposal to one of these alternate paths:

```mermaid
flowchart TD
    P["Proposal"] --> D{"Decision Pipeline"}
    D -->|Inherent typing conflict or applicable exclusion| TQ["Reject or pause for amendment EDR"]
    D -->|Library problem| R["Reject as language feature"]
    D -->|Syntactic sugar| S["Document as syntax variant<br/>No new semantics"]
    D -->|Optimisation| O["what/OPTIMIZATION_MODEL.md"]
    D -->|Accept| A["Full pipeline: stages 3–11"]
    D -->|Defer| F["Postpone to a later milestone"]
```

A proposal can also be **DEFER**red — acknowledged as valuable but
postponed to a later milestone (recorded in `when/ROADMAP.md`).

---

## Milestone Context

| M1 Phase | Pipeline Stages Active |
|----------|----------------------|
| **Phase 1** — Foundation | Process infrastructure (Decision Process, Design Review collapsed) |
| **Phase 2** — Semantic Model | Stage 3 (Primitive Decomposition) input — `SEMANTIC_MODEL.md` |
| **Phase 3** — Primitive Blocks | Stage 3 input — `PRIMITIVE_BLOCKS.md` |
| **Phase 4** — Derived Features | **Stages 1–9** active — research → accepted drafts |
| **Phase 5** — Syntax | Syntax design (parallel to Phase 6) |
| **Phase 6** — Cross-Cutting | **Stage 11** — pair-wise interaction matrix, conflict resolution |
| **Phase 7** — Execution & Opt. | Optimisation bypass path active |
| **Phase 8** — Evolution & Freeze | All stages complete; final registry audit |

**See also:** [`when/ROADMAP.md`](../when/ROADMAP.md) for full milestone definitions.

---

## Cross-Reference Summary

Every stage links to its owning document inline above. For a complete
document map of the project, see [`AGENTS.md`](../AGENTS.md) §3.

**Key pipeline anchors:**
| Stage | Document |
|-------|----------|
| Research Inbox | [`how/concepts/research/README.md`](concepts/research/README.md) |
| Decision Pipeline | [`how/process/DECISION_PIPELINE.md`](process/DECISION_PIPELINE.md) |
| Primitive Decomposition | [`what/PRIMITIVE_BLOCKS.md`](../what/PRIMITIVE_BLOCKS.md) |
| Layer Classification | [`how/gates/_language-design.md`](gates/_language-design.md) §1 |
| Concept Design Review | [`how/concept-design-review.md`](concept-design-review.md) |
| Validation Gates | [`how/gates/DECISION_VALIDATION.md`](gates/DECISION_VALIDATION.md) |
| Language Design Gate | [`how/gates/_language-design.md`](gates/_language-design.md) |
| EDR (Architecture) | [`how/templates/_edr-architecture.md`](templates/_edr-architecture.md) |
| EDR Index | [`how/decision_records/INDEX.md`](decision_records/INDEX.md) |
| Accepted Concepts | [`what/concepts/README.md`](../what/concepts/README.md) |
| Cross-Cutting | [`what/CROSS_CUTTING.md`](../what/CROSS_CUTTING.md) |
| Registry | [`what/CORE_CONCEPTS.md`](../what/CORE_CONCEPTS.md) |
| — | — |
| Concept Template | [`how/templates/_concept.md`](templates/_concept.md) |
| Core Inclusion Filter | [`how/architecture/CORE_INCLUSION_FILTER.md`](architecture/CORE_INCLUSION_FILTER.md) |
| Process Inventory | [`PROCESS_INVENTORY.md`](PROCESS_INVENTORY.md) |
| Roadmap | [`when/ROADMAP.md`](../when/ROADMAP.md) |
