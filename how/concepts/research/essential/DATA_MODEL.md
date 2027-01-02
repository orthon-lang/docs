# Orthon Data Model

> **Status: OPEN · Manual review pending.**
> The original Milestone 0 hypothesis dates from 2026-07-20.
> The agent closed this source prematurely in `8da06db`. The author chose
> to explore a [draft map](../../../../what/DATA_REPRESENTATION.md).
> [Proposed EDR-115](../../../decision_records/process/EDR-115-data-representation-map.md)
> concerns the role of that document. It cannot decide any claim below.

## Issue (Why)

The draft asked whether a small set of data forms could explain what
programmers observe, which types they can construct and how those values
are stored. These questions have different owners. This record preserves
the original proposals, the evidence for retaining them and the questions
that still need independent decisions.

## Model (What)

### Findings traced to existing sources

| Original contribution | Destination and scope |
|---|---|
| Data first, with transformations expressed through Data Modifiers | [Data First](../../../DESIGN_PRINCIPLES.md#data-first) and [EDR-090](../../../decision_records/architecture/EDR-090-data-oriented-programming.md) capture the principle. The [map](../../../../what/DATA_REPRESENTATION.md#transformations-and-boundaries) illustrates a change of view. |
| Transparent representation | [Schema Separate from Representation](../../../DESIGN_PRINCIPLES.md#schema-separate-from-representation) distinguishes a visible shape from nominal identity and constraints. |
| Value, Tuple, Reference, Sequence, Set, Option and Result | [EDR-013](../../../decision_records/architecture/EDR-013-semantic-model.md) records their use in the synthesis. [Seven representations](../../../../what/DATA_REPRESENTATION.md#seven-representations) points to the contracts. Their use as vocabulary leaves completeness open. |
| Value semantics by default | [Semantic Model, Identity](../../../../what/SEMANTIC_MODEL.md#identity) governs the observable independence of copies. [EDR-106](../../../decision_records/architecture/EDR-106-copy-on-write-scope-and-reference-boundary.md) permits storage sharing under that guarantee. |
| Composition | [EDR-039](../../../decision_records/architecture/EDR-039-algebraic-data-types.md) covers products and sums. [Accepted typing rules](../../../../what/TYPE_SYSTEM.md#accepted-rules) constrain combinations, including access and lifetime. |

### Original type candidates

The draft grouped seven names under “primitive types”. The list mixes
base domains, research candidates and a possible library alias. The [minimum type system review](../../../../what/TYPE_SYSTEM.md#proposed-minimum-for-v01)
owns the proposed base set. Each row below reports research status.

| Original names | Disposition |
|---|---|
| `Bool`, `Int`, `Float`, `String` | Base domains in the review. Detailed contracts belong to [Boolean Semantics](BOOLEAN_SEMANTICS.md), [Integer Semantics](INTEGER_SEMANTICS.md), [Non-Integer Numbers](NON_INTEGER_NUMBERS.md) and [Unicode Text](UNICODE_TEXT.md). |
| `Char` | [Unicode Text](UNICODE_TEXT.md#char-as-a-constrained-type) defines a derived nominal constrained type in the standard library. Grapheme segmentation remains a separate library view. |
| `Byte` | [Bytes](BYTES.md) selects a transparent library alias for `Uint<8>` in its hypothesis. |
| `Symbol` | Excluded from the proposed v0.1 base set. [Explicit string interning](../deferrable/STRING_INTERNING.md#research-decision) is a deferred library hypothesis. |

## Decision History

### Ten discrepancies under review

The numbers preserve the original review order. A source can answer an
individual claim while the author review of this hypothesis remains open.
A research proposal cannot change an accepted rule.

| ID | Original claim or question | Evidence and remaining decision |
|---|---|---|
| 1 | All seven names are primitive types. | **Proposed minimum.** [Type formation](../../../../what/TYPE_SYSTEM.md#type-formation-and-data-representation) distinguishes base domains, constructors, derived types and representations. The four candidate domains above remain subject to the minimum review. |
| 2 | Byte is primitive. | **Research.** [Bytes](BYTES.md) proposes an alias for `Uint<8>`. This depends on the unsigned integer contract. |
| 3 | Char is primitive. | **LOCKED for this review, 2027-01-02.** A standard-library constrained type suffices. Every `Char` represents one Unicode scalar in every build. See [scalar construction](#scalar-construction). |
| 4 | Symbol is primitive, yet its existence is open. | **LOCKED for this review, 2027-01-01.** The author rejected a fundamental `Symbol` type. Two parameters can share a spelling and still resolve to distinct declarations. See the [case and reconsideration criterion](../deferrable/STRING_INTERNING.md#research-decision). |
| 5 | Could Option and Result replace general sums? | **Existing rule.** [Algebraic Data Types](../../../../what/concepts/ALGEBRAIC_DATA_TYPES.md) admits other closed sums. The two common cases do not exhaust them. |
| 6 | Is a struct simply a tuple? | **LOCKED for this review, 2027-01-02.** A struct is a nominal Product with named fields. A tuple with matching components lacks the declaration's identity. See the [nominal product boundary](#nominal-product-boundary). |
| 7 | Reference is a physical pointer. | **LOCKED for this review, 2027-01-02.** Existing borrowing and explicit identity guarantees suffice. The [reference operation](../../../../what/PRIMITIVE_BLOCKS.md#326-reference) requires no particular pointer layout or stable address. See the [reference boundary](#reference-boundary). |
| 8 | Value semantics mandates eager copies and contiguous layout. | **Existing rule.** [Ownership](../../../../what/SEMANTIC_MODEL.md#ownership) distinguishes copying from moving. [Copy-on-Write](../../../../what/concepts/COPY_ON_WRITE.md) permits shared storage when logical copies remain independent. Neither requires contiguous layout. |
| 9 | Equality Policy can choose structural or identity comparison. | **Existing rule.** [Equality](../../../../what/concepts/EQUALITY.md) defines the observable comparison at the use site. A policy can vary its implementation while preserving that result. |
| 10 | A strategy may switch freely between eager and lazy evaluation. | **Existing rule.** Preserve [evaluation](../../../../what/SEMANTIC_MODEL.md#evaluation), including whether and when effects occur. [Lazy generation](../../../../what/concepts/LAZY_SEQUENCE_GENERATORS.md) has a specific demand contract. |

### Reference boundary

A function can inspect a caller's buffer through a shared borrow. An
exclusive borrow permits updating that same buffer. Neither operation
transfers ownership. Returning a view into a destroyed local buffer would
violate [lifetime](../../../../what/SEMANTIC_MODEL.md#lifetime). These
[access obligations](../../../../what/TYPE_SYSTEM.md#parameter-access-compatibility)
also restrict the original claim that any representation may contain any
other without restriction.

[Identity](../../../../what/SEMANTIC_MODEL.md#identity) requires explicit
opt-in for shared identity. A borrow alone gives no independent right to
keep an entity alive. Copy-on-write cannot introduce observable aliasing.
The proposed minimum leaves a general Reference constructor outside its
candidate set. The specific shared-state mechanism remains open.

**Author decision on item 7.** Reference as a data representation adds
no further guarantee. Revisit this conclusion only if a concrete use
requires behavior beyond the access, lifetime and identity rules above.

### Nominal product boundary

**Author decision on item 6.** A function requiring a `Point` accepts a
constructed `Point` and rejects a `Vector` or a tuple solely matching its
components. Product supplies the named fields and the declaration supplies
type identity. The [proposed minimum](../../../../what/TYPE_SYSTEM.md#type-formation-and-data-representation)
needs no additional fundamental constructor. See the
[comparison case](../important/STRUCT_AS_NOMINAL_PRODUCT_TYPE.md#formation-and-identity)
for the cost of explicit construction and the scope of this decision.

### Scalar construction

**Author decision on item 3.** The [scalar predicate](UNICODE_TEXT.md#char-as-a-constrained-type)
excludes 0xD800 whether it comes from a literal or external input.
The standard library can express this domain without a fifth base type.
Formal adoption depends on [C-008](INTEGER_SEMANTICS.md#constrained-type-construction)
because optional release checks would break the guarantee.

### Coverage of the seven representations

**Current question.** Do the [seven views](../../../../what/DATA_REPRESENTATION.md#seven-representations)
describe every observable data shape? Compare a set of pairs with a
map that associates at most one value with each key. Distinguish a
library invariant from a new primitive. See [Foundational Abstractions,
question 4](FOUNDATIONAL_ABSTRACTIONS.md#open-questions).

## Open Questions

The following sources retain related work. A link records a destination
without starting that review. Before closing this source, confirm the
disposition of its claims with the author and complete the applicable
[summary and teach-back](../../../process/ONE_QUESTION_AT_A_TIME.md#decision-summary-check).

- **Interned names.** [String Interning](../deferrable/STRING_INTERNING.md#open-questions)
  retains the deferred question of when an application needs a scoped
  library table with explicit lifetime control.
- **FFI.** [Representation Modifiers](REPRESENTATION_MODIFIERS.md#open-questions)
  owns the layout question. [EDR-038](../../../decision_records/architecture/EDR-038-representation-modifiers.md)
  classifies storage annotations and leaves their full contract deferred.
- **Shared state.** [Synchronized Reference](../important/SYNCHRONIZED_REFERENCE.md)
  explores explicitly shared identity independently of a borrow or copy.
- **Completeness.** [Foundational Abstractions](FOUNDATIONAL_ABSTRACTIONS.md#open-questions)
  retains the question of whether another data view is needed. A new data
  type alone does not establish one.
