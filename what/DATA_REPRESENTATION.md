# Data Representation

> **Draft conceptual map · [EDR-115](../how/decision_records/process/EDR-115-data-representation-map.md).**
> Follow the linked sources for rules. The [open Data Model review](../how/concepts/research/essential/DATA_MODEL.md)
> records the original claims and their proposed disposition.

## Reading a signature

Consider `Result<Int, ParseError>`. The representation tells the caller
to expect success or a domain error. The type uses a sum, with a payload
for each alternative. [Error Handling](concepts/ERROR_HANDLING.md) explains
how to consume the result. Its layout is an implementation choice.

| Question | Where to look |
|---|---|
| What can a program observe when it copies, borrows or evaluates data? | [Semantic Model](SEMANTIC_MODEL.md) |
| What types can be formed and what evidence permits a use? | [Accepted typing rules](TYPE_SYSTEM.md#accepted-rules) and the individual concept specifications |
| Which forms are being considered for the minimum core? | [Proposed minimum](TYPE_SYSTEM.md#proposed-minimum-for-v01) |
| How is a static rule enforced? | [Type Checker](../how/architecture/TYPE_CHECKER.md) |
| Which physical choices may vary? | [Optimization Model](OPTIMIZATION_MODEL.md) and [implementation strategies](../how/strategies/IMPLEMENTATION_STRATEGIES.md) |

If sources disagree, apply [EDR-107](../how/decision_records/process/EDR-107-type-system-reference.md#conflict-resolution).
An example or a research link here cannot decide an open question.

## Seven representations

[Data First](../how/DESIGN_PRINCIPLES.md#data-first) and
[EDR-090](../how/decision_records/architecture/EDR-090-data-oriented-programming.md)
use these seven views to describe data. Several views can use the same
type constructor. The list makes no claim that the core needs seven
primitives or that all combinations are legal.

| Representation | What the caller sees | Governing sources |
|---|---|---|
| Value | A single value. Ordinary logical copies are independent. | [Identity](SEMANTIC_MODEL.md#identity), [Copy-on-Write](concepts/COPY_ON_WRITE.md) |
| Tuple | Components in fixed positions, an example of product construction. | [Products](concepts/ALGEBRAIC_DATA_TYPES.md), [tuple patterns](concepts/UNPACKING.md#the-1-tuple-and-the-empty-tuple) |
| Reference | Access to an existing value. A borrow has access and lifetime obligations. | [Reference operation](PRIMITIVE_BLOCKS.md#326-reference), [parameter access](TYPE_SYSTEM.md#parameter-access-compatibility), [lifetime](SEMANTIC_MODEL.md#lifetime) |
| Sequence | Values produced over time. The consumer observes iteration and evaluation order. | [Iterator protocol](concepts/ITERATOR_PROTOCOL.md), [lazy generators](concepts/LAZY_SEQUENCE_GENERATORS.md) |
| Set | Membership with uniqueness. The representation alone gives no physical layout. | [Collection construction](concepts/COLLECTION_LITERAL_SYNTAX.md), [equality](concepts/EQUALITY.md) |
| Option | Presence or absence, expressed as alternatives of a sum. | [Null safety](concepts/NULL_SAFETY.md), [sum elimination](concepts/PATTERN_MATCHING.md) |
| Result | Success or a domain failure with an error payload, also a sum. | [Error handling](concepts/ERROR_HANDLING.md), [system error boundary](concepts/SYSTEM_ERROR.md) |

## Transformations and boundaries

- A [Data Modifier](GLOSSARY.md#data-modifier) expresses a change of view.
  Grouping values into a tuple exposes positions. Collecting them into a
  set can discard duplicates. Recovering the original order or multiplicity
  would require additional information.
- A [schema](../how/DESIGN_PRINCIPLES.md#schema-separate-from-representation)
  can add nominal identity or constraints. A checked age and an integer
  can share storage while requiring different construction rules.
  See [Constrained Types](concepts/CONSTRAINED_TYPES.md).
- A [storage annotation](PRIMITIVE_BLOCKS.md#7b-representation-modifiers-orthogonal-annotations)
  concerns layout. Sharing backing storage grants no shared mutable identity
  under [EDR-106](../how/decision_records/architecture/EDR-106-copy-on-write-scope-and-reference-boundary.md).
  An implementation must preserve the applicable [equality](concepts/EQUALITY.md)
  and [evaluation](SEMANTIC_MODEL.md#evaluation) rules.

## Research boundaries

The [minimum type system review](TYPE_SYSTEM.md#proposed-minimum-for-v01)
owns the candidate base set and constructors. The following examples
illustrate why listing a name in research cannot establish a primitive.

| Example | Current research status |
|---|---|
| `Byte` | [Bytes](../how/concepts/research/essential/BYTES.md) selects a library alias for `Uint<8>` in the hypothesis. |
| `Char` and graphemes | [Unicode Text](../how/concepts/research/essential/UNICODE_TEXT.md#char-as-a-constrained-type) selects a nominal constrained type for one Unicode scalar in every build. The standard library provides both `Char` and a separate grapheme view of String. |
| `Symbol` | The [research decision](../how/concepts/research/deferrable/STRING_INTERNING.md#research-decision) excludes a fundamental `Symbol` type from v0.1 and defers explicit string interning to library research. |
| Shared identity | [Synchronized Reference](../how/concepts/research/important/SYNCHRONIZED_REFERENCE.md) explores additional guarantees independently of borrowing and storage sharing. |
