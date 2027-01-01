# EDR-107: Authority of the Type System Specification

**Status:** Accepted

**Date:** 2026-12-22

**Category:** Process

**Scope:** Project

**Amended by:** [EDR-115](EDR-115-data-representation-map.md) on 2027-01-01
to identify the derived Data Representation map and its source boundaries.

### Context

The checker overview and accepted concepts gave different accounts of inference and structural matching. A second problem arises when individually valid constructs interact. A generic function may return the requested type while the returned borrow outlives its source. Reviewers need a common rule for the combination.

### Decision

Adopt [what/TYPE_SYSTEM.md](../../../what/TYPE_SYSTEM.md) as the normative specification of general static admissibility rules for every language concept. Rename the architecture document to [TYPE_CHECKER.md](../../architecture/TYPE_CHECKER.md).

#### Authority and hierarchy

The [Data Representation map](../../../what/DATA_REPRESENTATION.md) is a
companion to this hierarchy. It locates the sources for each representation
without adding a fourth level of authority. The reviewed Data Model draft
records the origin of the claims. When a summary diverges, correct it from
the governing sources below under [EDR-115](EDR-115-data-representation-map.md).

Each row constrains the rows below it. Each document is authoritative within its own scope.

| Order | Source of truth | Responsibility |
|---|---|---|
| 1 | [Semantic Model](../../../what/SEMANTIC_MODEL.md) ([EDR-013](../architecture/EDR-013-semantic-model.md)) | Defines program meaning and the invariants of identity, ownership, mutation, evaluation, visibility and lifetime. Some obligations may require runtime checks. |
| 2 | [Type System](../../../what/TYPE_SYSTEM.md) | Defines which programs are statically admissible, including combinations of constructs. Owns type formation and identity, compatibility and conversion, typing judgments, inference limits, polymorphism and bounds, static access and lifetime guarantees, and the boundary with runtime checks. |
| 3 | [Type Checker](../../architecture/TYPE_CHECKER.md) | Defines how the checker enforces those rules. Owns inputs, outputs, analysis interfaces, diagnostics and implementation obligations. A checker strategy cannot change admissibility. |

[Concept specifications](../../../what/CORE_CONCEPTS.md) define individual constructs within the first two contracts. Accepted EDRs record the decisions that establish or amend those contracts, their rationale and any explicit supersession.

For example, a move transfers ownership under the semantic model. The type system rejects a subsequent read through the invalidated binding. The checker tracks that state along control flow and identifies the offending read.

#### Conflict resolution

1. Identify the disputed behavior and the governing documents. Check the accepted decisions and their explicit amendments or supersessions. An editorial discrepancy can be corrected against an unambiguous decision. Record a substantive disagreement between accepted sources under step 5.
2. If checker architecture diverges from a typing rule, correct the architecture. Implementation convenience cannot weaken or strengthen the language contract.
3. If a proposed concept violates a general typing rule, revise or reject the proposal. If a proposed typing rule violates the semantic model, revise or reject the rule.
4. If the intended behavior requires changing a higher-level contract, first obtain a separate EDR amending that contract. Update the affected specifications and checker description together with the decision before accepting dependent changes.
5. If accepted sources genuinely disagree, record both sources, the affected programs and the unresolved outcome in the [Conflict Registry](../../../what/CONFLICT_REGISTRY.md). Resolve by a separate EDR, identify the superseded provisions and synchronize the affected documents. This hierarchy alone cannot retroactively repeal an accepted decision.

#### Scope of acceptance

This process decision establishes authority. Only rules supported by accepted language decisions carry normative force. Keep proposed release scope, examples and unresolved claims distinct. New semantic guarantees require their own architecture decisions. The proposed v0.1 minimum and phase exit criteria require separate decisions. [EDR-108](EDR-108-type-compatibility-review.md) governs the concept review procedure.

### Without It

Readers could infer structural compatibility for all traits from an older architecture description and accept a call that requires an explicit implementation.

### Consequences

A general rule has one normative home across concepts. Authors changing it must update that specification and cite the deciding EDR in the same change.

**New contradiction** — Central rules make interactions visible, while repeated explanations in concept and checker documents can drift. Link to the rule and state only the local consequence.

### Evolution

Any transfer of normative responsibility requires an explicit process amendment naming the successor and preserving decision history.

### Compliance

Trace nominal trait satisfaction to EDR-044 and script checking to EDR-105. Verify that C-010 remains open until a resolution EDR settles the unchecked assertion.

### Alternatives Considered

| Alternative | Reason for rejection |
|---|---|
| Give the checker authority over typing | A change in implementation could redefine valid programs. |
| Keep a navigation index alone | It cannot settle which general rule applies across concepts. |
| Fold typing into the semantic model | It obscures which semantic obligations static checking guarantees. |

### Gate Validation

| Gate | Method | Verdict | Evidence |
|---|---|---|---|
| User value | Working Backwards | Pass | The trait example identifies the source to consult when checking a call. |
| Logical consistency | Socratic Method | Pass | The move example separates meaning, admissibility and enforcement. Existing conflicts require explicit resolution. |
| Conceptual simplicity | Scientific Method | Flag | Check for duplicate rules at the next concept amendment. |
| Long-term maintainability | Einstein's Method | Flag | Check that the next typing amendment updates the specification and links its decision. |

Language amendments remain subject to their own design gates.
