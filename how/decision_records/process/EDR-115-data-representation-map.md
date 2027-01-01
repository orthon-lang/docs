# EDR-115: Data Representation Map

**Status:** Proposed

> **Correction, 2027-01-01.** The agent recorded acceptance prematurely
> in `bb7296b`. The author selected the map as a design direction and
> challenged its acceptance. EDR-107 remains in force unchanged.
> The proposed document role and the disposition of the Data Model
> hypothesis require distinct author decisions.

**Date:** 2027-01-01

**Category:** Process

**Scope:** Project

**Proposed amendment to:** [EDR-107](EDR-107-type-system-reference.md#authority-and-hierarchy),
authority and hierarchy. The three existing responsibilities retain their order.

### Context

[EDR-013](../architecture/EDR-013-semantic-model.md) incorporated the value
default and drew on seven representations from the Data Model draft.
[EDR-090](../architecture/EDR-090-data-oriented-programming.md) used that
vocabulary to separate schema from representation. Readers still encounter
the draft's seven candidate primitive types alongside the four base types
under review. Neither count establishes a closed universe of types.

### Proposed decision

Publish [Data Representation](../../../what/DATA_REPRESENTATION.md) as a
derived conceptual map beside the Type System. It connects each representation
to its meaning, type construction, operations and sources. The map carries
no independent authority over program behavior or acceptance.

Keep [Data Model](../../concepts/research/essential/DATA_MODEL.md) as the
source of the original claims. Link each claim to its governing decision
or open research question. This proposal cannot close that review, settle
the completeness of the seven views or introduce a reference type.

For a disputed example, consult the [Semantic Model](../../../what/SEMANTIC_MODEL.md)
for observable behavior, the [Type System](../../../what/TYPE_SYSTEM.md#accepted-rules)
for general static rules, and the applicable concept and accepted amendments
for individual constructs. The [Type Checker](../../architecture/TYPE_CHECKER.md)
describes enforcement. Correct a stale map against those sources. Follow
[EDR-107 conflict resolution](EDR-107-type-system-reference.md#conflict-resolution)
for incompatible accepted sources. A proposed minimum or research agreement
cannot override an accepted rule.

### Without It

| Risk | Severity | Manifestation |
|---|---|---|
| Accidental language change | High | Listing Reference could be read as requiring a new fundamental constructor. |
| Lost rationale | Medium | Removing the old draft would obscure where the seven representations came from. |

### Consequences

- Readers can trace a representation to its governing contract and see which questions remain open.
- Changes affecting a mapped distinction require a link or status check in the same change.
- **New contradiction.** A convenient map can become a competing specification. Keep rules and exceptions in their owning documents and use the map for navigation.

### Evolution

Retire the map if the concept registry provides the same cross-references.
Changing its authority requires a separate process decision.

### Compliance

Trace Result to sum construction and error handling. Trace a value copy
to independent behavior and permitted storage sharing. Verify that the
Byte and Char entries preserve their research status.

### Alternatives Considered

| Alternative | Reason for rejection |
|---|---|
| Keep using the hypothesis as a reference | Historical proposals would continue to look binding. |
| Add another normative specification | A second definition of type formation would require conflict resolution for every change. |
| Disperse all references across concept pages | Readers lose the path from a representation to its distinct semantic and typing obligations. |

### Preliminary agent assessment

These checks supply evidence for author review only.

| Gate | Method | Verdict | Evidence |
|---|---|---|---|
| User value | Working Backwards | Pass | A reader can locate the rules for both constructing and handling Result. |
| Logical consistency | Socratic Method | Pass | The map cannot authorize a new type or override an accepted rule. |
| Conceptual simplicity | Scientific Method | Pass | A single index covers the seven representations without another acceptance stage. |
| Long-term maintainability | Einstein's Method | Pass | Changes follow the owning source, with the source draft retained for provenance. |

Architecture, implementation independence and LLM generability do not apply
to this documentation decision. See the [gate evidence](../../gates/DECISION_LOG.md#entry-data-representation-map-edr-115).
