# Derive Serialization

> **Research follow-up.** [EDR-070](../../../decision_records/architecture/EDR-070-derive-serialization.md#decision)
> establishes the standard library derive mechanism. The integer codec
> proposals below remain research decisions pending separate review.
>
> **Source:** `imperative-crutch-serialization.md`

## Issue (Why)

Manually converting objects to/from JSON requires recursive code that
misses fields, mishandles cyclic references, and breaks type safety.
Every `to_dict()` / `to_json()` written by hand is a potential source of
deserialization bugs and type errors.

Orthon should eliminate manual serialization code by providing automatic
serialization/deserialization for value types through trait derivation.

## Examples

| Language | Crutch | Modern |
|----------|--------|--------|
| Python | Manual recursive `to_dict()` | `dataclasses` + `dataclass_json` / `pydantic` |
| Java | Legacy `JSONObject` from third-party libs | Jackson / Gson + `record` with annotations |

## Hypothesis

Orthon can eliminate manual serialization code by providing automatic
serialization/deserialization for value types (records/structs) through
trait derivation — where the compiler generates `to_json`, `from_json`,
and equivalent binary-format functions based on declarative annotations,
with type validation at parse time rather than runtime.

## Implications for Orthon

- Serialization must be automatic for value types (records / data
  classes) — no manual `to_dict()` / `to_json()`.
- Explicit annotations for customization (field renaming, field
  skipping) — declaratively, without boilerplate.
- Deserialization with type validation produces errors at parse time.
- Support not only JSON but also binary formats through a common
  trait/protocol.
- Cyclic references are a solvable problem (reference tracking), not a
  dead end.
- Related concepts: `essential/TRAITS.md`, `essential/DATA_MODEL.md`

## Integer fields in JSON

The [integer review](../essential/INTEGER_SEMANTICS.md#json-integer-precision)
requires exact values or an explicit failure. The following library
decisions preserve that guarantee across a JSON boundary.

### JSON integer precision

**Option D — LOCKED in this hypothesis (8.3.1).** The
[standard library JSON codec](../../../../what/concepts/DERIVE_SERIALIZATION.md)
uses one encoding per integer field. The choice applies to `Int`,
`Int<n>` and `Uint<n>`. The codec never switches between a JSON number
and a string based on the value, and never silently rounds an integer.

| Encoding | JSON for 42 | JSON for 9007199254740993 | Contract |
|---|---|---|---|
| `SafeNumber` (default) | `42` | Encoding error | Emit a number only in the inclusive range `[-9007199254740991, 9007199254740991]`. |
| `DecimalString` (explicit) | `"42"` | `"9007199254740993"` | Emit the exact decimal integer as a string for every value. |
| `ExactNumber` (explicit) | `42` | `9007199254740993` | Emit the exact integer as a number when the receiver agrees to preserve the required precision. |

`SafeNumber` uses the interoperable interval from
[RFC 8259 §6](https://www.rfc-editor.org/rfc/rfc8259#section-6).
It rejects both `2^53` and `-2^53` even though binary64 represents
those individual values exactly. A static range proof can eliminate
the check. Otherwise the encoder checks the value before emitting it.
[RFC 7493 §2.2](https://www.rfc-editor.org/rfc/rfc7493.html#section-2.2)
recommends strings for exact interchange beyond the interoperable range.

### Decoding JSON integers

**Option B — LOCKED in this hypothesis (8.3.2).** The field's encoding
determines which JSON token the decoder accepts. The following cases
target `Int` and assume sufficient parsing resources.

| JSON input | `SafeNumber` | `ExactNumber` | `DecimalString` |
|---|---|---|---|
| `42`, `42.0`, `4.2e1`, `420e-1` | 42 | 42 | Reject |
| `"42"` | Reject | Reject | 42 |
| `"42.0"`, `"4.2e1"` | Reject | Reject | Reject |
| `42.0000000000000001` | Reject | Reject | Reject |
| `9007199254740993` | Reject | 9007199254740993 | Reject |
| `"9007199254740993"` | Reject | Reject | 9007199254740993 |

`SafeNumber` and `ExactNumber` accept JSON numbers whose exact decimal
value is integral after applying the exponent. Determine this from the
input digits and exponent without rounding through `Float`. `SafeNumber`
also enforces the [interoperable range](#json-integer-precision).

`DecimalString` accepts only JSON strings containing a decimal integer
written directly in digits, with a minus sign for negative values.
A decimal point or exponent lies outside this field format. For example,
`"4.2e1"` could be evaluated exactly, but accepting it would require
readers of an integer string to support scientific notation.

All modes enforce the destination range for `Int<n>` and `Uint<n>`
and the configured parsing limits. Keep the input token kind intact.
The decoder never falls back to another mode on rejection.

### Deserialization errors

**Option C — LOCKED in this hypothesis (8.3.3).** Keep the public
`Result<T, SerializeError>` contract from [EDR-070](../../../decision_records/architecture/EDR-070-derive-serialization.md#decision).
Compose general decoding failures and type-specific failures through
[Error Union](../../../../what/concepts/ERROR_UNION.md#principles).
For example, a malformed JSON document can fail before a field is read.
An integral value of 256 can instead fail at entry to `Uint<8>`.

**Compatibility.** EDR-023 restricts inferred error sets to tags without
payloads. The integer constructor's [OutOfRange](../essential/INTEGER_SEMANTICS.md#outofrange-payload)
carries the rejected value and both bounds. Keep payloads in the explicit
result unless the [error representation hypothesis](../essential/ERROR_REPRESENTATION_UNIFICATION.md#hypothesis)
is adopted. Review how to expose the combined failures before acceptance.

**Deferred to codec review.** Decide which variants and context to retain,
how to prioritize overlapping failures, and how to bound decoded size and
formatted output (8.3.4). Test a short input such as `1e1000000000` against
a small budget. Preserve a distinct failure for resource limits without
requiring the decoder to construct an oversized integer for a diagnostic.
Reopen integer semantics only if a codec requirement changes the integer
domain, exactness or the destination invariant.

## Open Questions

- How to handle serialization of types with private fields?
- Is JSON the default format, or is it format-agnostic?

## Decision History

The initial hypothesis came from `imperative-crutch-serialization.md`.
[Derive Serialization](../../../../what/concepts/DERIVE_SERIALIZATION.md)
records the accepted standard library mechanism. The integer review
supplied the JSON cases above.

## Affected Documents

- [ ] `what/CORE_CONCEPTS.md`
- [ ] `essential/TRAITS.md`
- [ ] `essential/DATA_MODEL.md`
- [ ] `what/GLOSSARY.md`
