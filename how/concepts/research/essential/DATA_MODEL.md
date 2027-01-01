# Orthon Data Model

> **Status: REVIEWED · Research source closed on 2027-01-01.**
> The original Milestone 0 hypothesis dates from 2026-07-20. Its findings
> have separate destinations. There is no standalone Data Model proposal
> awaiting acceptance. See the [Data Representation map](../../../../what/DATA_REPRESENTATION.md)
> and [EDR-115](../../../decision_records/process/EDR-115-data-representation-map.md).

## Issue (Why)

The draft asked whether a small set of data forms could explain what
programmers observe, which types they can construct and how those values
are stored. These questions have different owners. This record preserves
the original proposals, the evidence for retaining them and the questions
that still need independent decisions.

## Model (What)

### Retained findings

| Original contribution | Destination and scope |
|---|---|
| Data first, with transformations expressed through Data Modifiers | [Data First](../../../DESIGN_PRINCIPLES.md#data-first) and [EDR-090](../../../decision_records/architecture/EDR-090-data-oriented-programming.md) capture the principle. The [map](../../../../what/DATA_REPRESENTATION.md#transformations-and-boundaries) illustrates a change of view. |
| Transparent representation | [Schema Separate from Representation](../../../DESIGN_PRINCIPLES.md#schema-separate-from-representation) distinguishes a visible shape from nominal identity and constraints. |
| Value, Tuple, Reference, Sequence, Set, Option and Result | [EDR-013](../../../decision_records/architecture/EDR-013-semantic-model.md) records their use in the synthesis. [Seven representations](../../../../what/DATA_REPRESENTATION.md#seven-representations) points to the contracts. Their use as vocabulary leaves completeness open. |
| Value semantics by default | [Semantic Model, Identity](../../../../what/SEMANTIC_MODEL.md#identity) governs the observable independence of copies. [EDR-106](../../../decision_records/architecture/EDR-106-copy-on-write-scope-and-reference-boundary.md) permits storage sharing under that guarantee. |
| Composition | [EDR-039](../../../decision_records/architecture/EDR-039-algebraic-data-types.md) covers products and sums. [Accepted typing rules](../../../../what/TYPE_SYSTEM.md#accepted-rules) constrain combinations, including access and lifetime. |

### Original type candidates

The draft grouped seven names under “primitive types”. That classification
is withdrawn. The [minimum type system review](../../../../what/TYPE_SYSTEM.md#proposed-minimum-for-v01)
owns the proposed base set. Each row below reports research status.

| Original names | Disposition |
|---|---|
| `Bool`, `Int`, `Float`, `String` | Base domains in the review. Detailed contracts belong to [Boolean Semantics](BOOLEAN_SEMANTICS.md), [Integer Semantics](INTEGER_SEMANTICS.md), [Non-Integer Numbers](NON_INTEGER_NUMBERS.md) and [Unicode Text](UNICODE_TEXT.md). |
| `Char` | [Unicode Text](UNICODE_TEXT.md#candidate-value-contracts) investigates checked scalar construction. The grapheme view stays in the library. |
| `Byte` | [Bytes](BYTES.md) selects a transparent library alias for `Uint<8>` in its hypothesis. |
| `Symbol` | The draft listed this type while asking whether it should exist. [String Interning](../deferrable/STRING_INTERNING.md) retains that question without assuming a primitive. |

## Decision History

### Withdrawn assumptions

| Earlier assumption | Correction and authority |
|---|---|
| Every representation can contain every other without restrictions | Check each use under [compatibility](../../../../what/TYPE_SYSTEM.md#compatibility) and [lifetime](../../../../what/SEMANTIC_MODEL.md#lifetime). A borrowed component can prevent a value from escaping. |
| A reference requires a physical pointer or supplies shared ownership | The [reference operation](../../../../what/PRIMITIVE_BLOCKS.md#326-reference) gives access without ownership transfer. [Parameter access](../../../../what/TYPE_SYSTEM.md#parameter-access-compatibility) is independent of type construction. |
| A policy may choose structural or identity equality | [Equality](../../../../what/concepts/EQUALITY.md) determines the observable comparisons. Implementations must preserve the selected operation. |
| Assignment requires eager copying and contiguous storage | [Ownership](../../../../what/SEMANTIC_MODEL.md#ownership) distinguishes copies from moves. [Copy-on-Write](../../../../what/concepts/COPY_ON_WRITE.md) illustrates physical sharing of independent logical values. Neither operation prescribes a universal layout. |
| A strategy can freely substitute lazy or reference semantics | [Evaluation](../../../../what/SEMANTIC_MODEL.md#evaluation) and [identity](../../../../what/SEMANTIC_MODEL.md#identity) constrain strategies. A different evaluation order or observable alias requires language authority. |
| Option and Result might replace general sums | [Algebraic Data Types](../../../../what/concepts/ALGEBRAIC_DATA_TYPES.md) already admits closed sums. Option and Result are two uses. Error handling names the failure variant [Error](../../../../what/concepts/ERROR_HANDLING.md#core-result-type). |

## Open Questions

These questions continue in their owning reviews. Reopen this source only
if a contribution has no destination or its historical attribution is wrong.

- **Records and nominal identity.** A product describes the fields.
  [Struct as Nominal Product Type](../important/STRUCT_AS_NOMINAL_PRODUCT_TYPE.md)
  explores the additional identity and construction contract. A tuple with
  matching fields alone cannot settle that question.
- **Interned names.** [String Interning](../deferrable/STRING_INTERNING.md)
  compares transparent reuse with a scoped library table. Revisit a separate
  type only if a required guarantee remains unmet.
- **FFI.** [Representation Modifiers](REPRESENTATION_MODIFIERS.md#open-questions)
  owns the layout question. [EDR-038](../../../decision_records/architecture/EDR-038-representation-modifiers.md)
  classifies storage annotations and leaves their full contract deferred.
- **Shared state.** [Synchronized Reference](../important/SYNCHRONIZED_REFERENCE.md)
  explores explicitly shared identity independently of a borrow or copy.
- **Completeness.** [Foundational Abstractions](FOUNDATIONAL_ABSTRACTIONS.md#open-questions)
  retains the question of whether another data view is needed. A new data
  type alone does not establish one.
