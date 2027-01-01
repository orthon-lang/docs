# Integer Semantics

> **Status: RESEARCH HYPOTHESIS** · 2026-12-19 · Essential tier
>
> Candidate semantics for `Int` and related integer types in Orthon v0.1.
> **Review status:** Research complete. The author confirmed the
> [decision summary](#decision-summary) and completed the [teach-back](#teach-back).
> Formal acceptance and human sign-off remain pending.
> Use the [concept template](../../../templates/_concept.md) for formal design review.

## Problem

A counter adds a batch size, a collection exposes its length, and a binary
format carries a 32-bit unsigned field. All three use integers, but they
need different guarantees about range, failure, and representation. Define
what programmers can infer from the type and operation alone when a result
exceeds its range, crosses a type boundary, or runs on a different target.

The [proposed minimum](../../../../what/TYPE_SYSTEM.md#proposed-minimum-for-v01)
includes `Int`. The [Bytes hypothesis](BYTES.md) uses `Uint<8>` for `Byte`.
[Literal Types](../../../../what/concepts/LITERAL_TYPES.md) already uses `Int`
as a base type, and [Range](../../../../what/concepts/RANGE.md) uses `Range<Int>`.
Integer semantics is therefore foundational. This research covers the integer
value model, operations, literals, conversions, and their boundaries. Operator
spelling, general floating-point semantics, and full ABI design are separate
review topics.

## Decision summary

The v0.1 integer review covers the following contracts.

- **Values.** Signed `Int` has arbitrary precision. The implementation
  may use one or more words. `Int<n>` and `Uint<n>` are distinct static
  types for 8, 16, 32 and 64 bits. `Byte` aliases `Uint<8>`. Width
  determines a range and word operations. Codecs and ABIs define layout.
- **Operations.** Ordinary integer arithmetic returns exact `Int`.
  Division truncates toward zero with a matching remainder. Euclidean
  division, wrapping, saturation and finite-word operations are explicit.
  Ordinary right shift rounds down. Constants follow the same rules.
- **Admission.** Prove the operation's condition from the type, known
  value or stable local facts. Otherwise request Checked Application
  on that operation. Narrowing uses the destination constructor.
  Constrained types preserve their invariants in every build and define
  their own arithmetic.
- **Typing.** An unambiguous context can type a literal. Otherwise it
  defaults to `Int`. Track its known value separately. Resolve overloads
  across all arguments and diagnose ambiguity. Operand types determine
  arithmetic before result conversion.
- **Numeric boundaries.** Compare integer values exactly. Mixed arithmetic
  requires exact conversion of the integer to `Float`. Mixed equality is
  total. Mixed ordering requires a non-NaN operand or checked application.
  External input must establish the destination invariant.
- **Collections and resources.** Prove one-based access bounds or check
  the same operation. Preserve view lifetimes. Lazy ranges have exact
  lengths and add no allocation beyond the equivalent arithmetic.
  Under `Static`, a missing memory bound rejects ordinary computation.

### Teach-back

The author confirmed that the [Decision Summary Check](../../../process/ONE_QUESTION_AT_A_TIME.md#decision-summary-check)
matches the intended design. The [review dependencies](#decision-pipeline-and-review-dependencies)
remain open for formal design review.

**Teach-back completed.** The author distinguished the exact `Int` sum
from the proof needed to store it in `Uint<16>`. At most 100 `Uint<8>`
values sum to at most 25,500. A proof of this bound permits direct entry.
Without proof of fit, the caller explicitly requests Checked Application
of the destination constructor.

The author confirmed that an unproven memory budget under `Static` is a
compile-time error. For an unbounded stream, checking the final conversion
cannot bound the memory needed to accumulate the sum. Actual memory
exhaustion is a [separate resource failure](ALLOCATION_FAILURE_BOUNDARY.md)
distinct from `PROGRAM_ERROR`.

## Evidence from other languages

The comparison uses language specifications, official language references, and
standard library contracts. Examples describe the documented semantics.

| Language | Value model | Operation and typing choices | Design lesson |
|---|---|---|---|
| Python 3 | `int` has arbitrary precision. | Integer `/` produces a float, `//` floors, and `%` pairs with floor division. Mixed built-in arithmetic can promote integers to floating point. [Built-in types](https://docs.python.org/3.14/library/stdtypes.html#numeric-types-int-float-complex), [expressions](https://docs.python.org/3.14/reference/expressions.html#binary-arithmetic-operations) | Exact integer addition and multiplication leave division and mixed arithmetic as independent decisions. |
| ECMAScript | `Number` uses binary64. `BigInt` represents arbitrary-width integers. | `BigInt` arithmetic generally preserves exact integer results, division truncates toward zero, and division by zero throws. Mixed `Number` and `BigInt` addition throws. [Numeric types](https://tc39.es/ecma262/multipage/ecmascript-data-types-and-values.html#sec-numeric-types), [addition dispatch](https://tc39.es/ecma262/multipage/ecmascript-language-expressions.html#sec-applystringornumericbinaryoperator) | An explicit boundary protects exact values from accidental promotion. |
| Java SE 25 | Signed fixed-width types, with `int` as 32 bits and `long` as 64 bits. | Small operands promote to `int`. Ordinary arithmetic such as addition wraps. Division truncates, and `MIN / -1` returns `MIN`. `Math.addExact` reports overflow by throwing. [Integral types](https://docs.oracle.com/javase/specs/jls/se25/html/jls-4.html#jls-4.2.2), [division](https://docs.oracle.com/javase/specs/jls/se25/html/jls-15.html#jls-15.17.2), [Math](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/lang/Math.html) | A fixed width can be portable. Promotion and unchecked arithmetic still require separate rules. |
| Go | Fixed-width signed and unsigned types plus target-dependent `int` and `uint`. | Signed overflow is defined and unsigned operations wrap modulo the type width. Untyped integer constants are exact, subject to documented implementation limits, and must fit when assigned a concrete type. [Numeric types](https://go.dev/ref/spec#Numeric_types), [overflow](https://go.dev/ref/spec#Integer_overflow), [constants](https://go.dev/ref/spec#Constants) | Literal precision and runtime width can be decoupled. A target-dependent default can change whether a constant fits. |
| Rust | Fixed-width signed and unsigned types plus pointer-width `isize` and `usize`. | Ordinary overflow checks are configurable. Division truncates. The signed `MIN / -1` and `MIN % -1` checks apply even with overflow checks disabled. Named methods offer checked, wrapping, saturating, and value-plus-overflow variants. [Types](https://doc.rust-lang.org/reference/types/numeric.html), [operators](https://doc.rust-lang.org/reference/expressions/operator-expr.html#overflow), [i32 methods](https://doc.rust-lang.org/std/primitive.i32.html) | Explicit operation families can coexist with one default. Division and shifts need their own edge-case rules. |
| Swift | `Int` follows the platform word size. Fixed-width integer types are available. | Ordinary integer overflow traps. Explicit wrapping operators such as `&+` opt into wrapping. [The Basics](https://docs.swift.org/swift-book/documentation/the-swift-programming-language/thebasics/), [Advanced Operators source](https://raw.githubusercontent.com/swiftlang/swift-book/main/TSPL.docc/LanguageGuide/AdvancedOperators.md) | Trapping overflow protects the invariant of a plain integer result. Recoverable failure needs an explicit operation. |
| C# | Fixed-width signed and unsigned types plus native-sized integers. | `checked` and `unchecked` select the overflow context. The compiler setting supplies the default for nonconstant expressions. Constants default to checked evaluation. [Integral types](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/integral-numeric-types), [overflow contexts](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/statements/checked-and-unchecked) | A lexical mode reduces repetition but makes the meaning of an operation depend on its surrounding context. |
| Zig 0.15.2 | `comptime_int` for integer literals and explicit signed/unsigned runtime widths, including widths such as `i7`. | Overflow in ordinary arithmetic is illegal behavior, caught when runtime safety checks apply. Wrapping and saturation have explicit forms. `@divTrunc`, `@divFloor`, and `@divExact` expose distinct contracts. [Integers](https://ziglang.org/documentation/0.15.2/#Integers), [overflow](https://ziglang.org/documentation/0.15.2/#Integer-Overflow), [division](https://ziglang.org/documentation/0.15.2/#divTrunc) | Arbitrary fixed widths solve representation problems. They also enlarge the surface for casts, shifts, generic constraints, and layout. |

### OCaml and native-width integers

OCaml distinguishes tagged machine-word `int` (31 or 63 value bits),
portable `int32` and `int64`, and full-word `nativeint` (32 or 64 bits).
Its suffixes are respectively none, `l`, `L`, and `n`. Ordinary integer
operators use `int`. The other types provide named operations and
explicit conversions in their modules. Unsigned operations can interpret
fixed-width bit patterns without a separate unsigned type. Zarith is a
library precedent for one exact integer type with immediate small values
and a larger representation as needed.
[OCaml literals](https://ocaml.org/manual/5.4/lex.html),
[Int](https://ocaml.org/manual/5.4/api/Int.html),
[Nativeint](https://ocaml.org/manual/5.5/api/Nativeint.html),
[Int64](https://ocaml.org/manual/5.4/api/Int64.html),
[Zarith](https://github.com/ocaml/Zarith).

For this hypothesis, defer a general-purpose `Nint`. When an external ABI
requires a target-dependent integer width, express it at the ABI boundary
and define the conversion from `Int` there. The small-value representation
of ordinary `Int` remains an implementation choice.

## Competing models for Orthon

| Model | Benefit | Cost and likely failure mode |
|---|---|---|
| A. Portable fixed-width signed `Int`, with checked ordinary arithmetic | Stable range, bounded storage, and exactly one default across build profiles and targets. | Runtime failure on overflow. A 32-bit target may need several instructions for 64-bit operations. Large values need a different type. |
| B. Arbitrary-precision signed `Int`, plus fixed-width types | Addition, subtraction, and multiplication preserve mathematical results. Few range checks in application logic. | General arithmetic has input-dependent cost and can require storage growth. A small inline representation improves common cases while leaving allocation and embedded constraints to resolve. |
| C. Native word-sized signed `Int`, plus portable fixed-width types | Ordinary arithmetic and native indexing can align with the target word size. | Range and literal acceptance vary by target. Every portability-sensitive interface needs a fixed-width type or explicit boundary. |
| D. No default concrete integer type | Width is intentional at every boundary. Literal typing can remain contextual. | Typical counters, unconstrained expressions, and generic calls need annotations or a more complex inference rule. Existing `Range<Int>` and literal base-type decisions would need review. |

Binary floating point as the default representation was screened out because it
cannot preserve consecutive integer values across the proposed domain. An exact
value model with a small-value optimization remains model B, even when most
values fit in a machine word.

## Working hypothesis

Evaluate **B** first. Programmers want exact calculations without predicting
intermediate widths. Some programs also require a memory bound before execution.
The implementation owns representation growth. Portable fixed-width arithmetic
(model A) remains the comparison case for static allocation.

Review five dimensions independently: admissible values, signedness, semantic
bit width (if any), operation rules, and physical storage size.

1. The contract of ordinary `Int` arithmetic is arbitrary precision.
   The implementation may store a value in one machine word while it fits
   and expand its representation as the value grows.
   **LOCKED in this hypothesis.** Orthon v0.1 introduces no separate
   public `BigInt` type. Multiword arithmetic implements the same `Int`
   contract. Crossing a machine-word boundary preserves the static type
   and requires no explicit conversion. A second type would need a
   distinct guarantee beyond arbitrary precision.
2. In the candidate notation `Int<n>`, the compile-time width parameter
   constrains the admissible range. For two operands of that type, `a + b`
   returns their exact sum as `Int`. Apply the destination range at entry
   through construction, assignment, argument passing, or return. An
   ordinary entry requires static proof of fit. Otherwise, explicitly
   apply the destination constructor in checked mode. Ordinary assignment
   never inserts a trapping runtime check. An out-of-range value required as a
   constant of the destination type is a compile-time error. Optimization
   does not change these rules. Explicit wrapping and saturation have
   separate library contracts. The checked constructor reports
   `OutOfRange` with the rejected value and both inclusive bounds.
   Conversion spelling remains open.
   For assignment, arguments, and return, a direct transition between
   integer types is value-preserving and requires inclusion of the proven
   source value set in the destination range. The source set can come
   from the declared type or a valid flow refinement. This rule
   alone establishes neither general subtyping nor operator promotion.
   For v0.1 arithmetic on typed integer operands, use a common operand
   type. If one operand type's full range is contained in the other's,
   lossless widening may align both operands to the containing type. If
   neither range contains the other, require an explicit conversion to
   `Int` for both operands. Do not infer a third bounded operand type.
   The arithmetic result is exact `Int` regardless of operand alignment.
   [Integer equality](#integer-equality) (`===`, `==`) and ordering (`<`, `<=`, `>`, `>=`) compare
   exact integer values directly across integer types, including signed
   and unsigned operands whose ranges are incomparable. Comparison does
   not require arithmetic operand alignment or a narrowing conversion.
   The numeric comparison rule would also apply to a width-constrained
   `Nat<n>` spelling if selected.
3. Use the [contextual integer type](#integer-literals-in-generic-calls)
   when unambiguous. Unconstrained literals default to `Int`. Track the known
   value separately. An expected `Int<n>` or `Uint<n>` admits the literal
   when its exact value fits. Check the signed value at entry, so the
   magnitude of a signed minimum can exceed the positive maximum. For an
   exact arithmetic expression, check the resulting value at the destination
   boundary.
4. For nonzero divisors, integer `/` truncates the quotient toward zero
   and `%` returns the paired remainder. Both results are `Int`.
   [Operand types select the arithmetic](#operand-types-and-expected-results)
   even when the destination expects a `Float`.
   The explicit operation `div_rem_euclid` returns an `Int` pair whose
   remainder is nonnegative and strictly less than the absolute divisor.
   Both pairs satisfy `a = b * q + r`. A nonzero truncating remainder
   has the sign of the dividend. Consider `Nat` separately. Ordinary
   application of `/`, `%` and `div_rem_euclid` requires proof of a nonzero
   divisor. Checked application reports `DivisionByZero` for zero, even
   when the divisor is a known constant. The v0.1 hypothesis introduces
   no built-in `NonZero` type. Dividing a bounded signed minimum by minus one
   returns the exact `Int` quotient and a zero remainder. Lowering must
   preserve these results even when a machine-width quotient would overflow.
   Destination fit is checked separately on entry to a bounded type.
5. Specify value semantics before lowering. Fixed-width arithmetic can lower
   to native operations with overflow flags, wider temporaries with bounds
   checks, or software routines. Checks can be removed where proven redundant.
   Across all strategies, preserve the result and any observable failure.

### Nonzero evidence

**Option B — LOCKED in this hypothesis.** Ordinary division needs evidence
that the divisor differs from zero. A [stable local fact](#boundary-checking-and-inferred-widths)
such as `b != 0` suffices for both `a / b` and `a % b`. Without proof,
request checked application of the operation. These cases require no
built-in `NonZero` type in v0.1.

Keep two questions for separate review.

- **Standard library.** Would a public nonzero integer type help callers
  store a validated divisor in a configuration and reuse it across calls?
- **Type system.** Given [mandatory enforcement](#constrained-type-construction),
  which facts may a consumer derive from the predicate under the
  [minimum evidence rules](CHECKED_APPLICATION.md#minimum-static-evidence)?
  Compare a visible `value != 0` condition with a call to an opaque predicate.

### Checked application of integer operations

**LOCKED in this hypothesis.** Apply the
[Checked Application selection rule](CHECKED_APPLICATION.md#one-call-form-under-review) to each integer
operation with a recoverable input condition. Its named and symbolic
forms share one contract. The following independent cases are pseudocode.
`Int<8>(x)` denotes the destination constructor. Assume `x`, `a` and `b`
have type `Int`.

```text
const q = 12 / 0                                     // Reject
const r: Result<Int, DivisionByZero> = 12 / 0         // Error(DivisionByZero)
const s: Result<Int, DivisionByZero> = divide(12, 3)  // Ok(4)
let v: Int<8> = x                                    // Requires proof of fit
let w: Result<Int<8>, OutOfRange> = x                 // Reject, no constructor
let y: Result<Int<8>, OutOfRange> = Int<8>(x)         // Check fit
let z: Result<Int<8>, OutOfRange> = Int<8>(a / b)     // Still requires b != 0
```

Resolve the operation and its types before testing its condition.
Ordinary application requires proof and yields the success type `R`.
Reject a missing proof or a refuted condition at compile time. An explicit
checked request or an exact expected `Result<R, E>` checks only the
immediate operation and preserves that result type even with a proof.
Evaluate the arguments once in source order. On rejection, construct
`Error(e)` and skip the body. Nested operations keep their own obligations.
The outer request cannot catch a failure in an argument or in the body.

**Narrowing (option A).** Without proof of fit, name the destination
constructor and request checked application. This also applies to
`Uint<n>`. Inferring a constructor from a `Result` annotation alone would
leave the operation being checked implicit in a compound expression.
Total arithmetic such as `a + b` remains exact `Int`. A checked constructor
around that sum tests only the final value.

### OutOfRange payload

**Option B — LOCKED in this hypothesis.** The following pseudocode
shows both directions of rejection.

```text
const a: Result<Int<8>, OutOfRange> = Int<8>(127 + 1)
// Error(OutOfRange { value: 128, min: -128, max: 127 })

let b: Result<Uint<8>, OutOfRange> = Uint<8>(-1)
// Error(OutOfRange { value: -1, min: 0, max: 255 })
```

Checked constructors for `Int<n>` and `Uint<n>` share one error type.
Its three fields have type `Int`. The field `value` holds the exact input
to the constructor. The fields `min` and `max` hold the inclusive bounds
of the destination. Exactly one of `value < min` and `value > max` holds.

After propagation, a caller can recover the rejected value and the
permitted range from the error alone. Replacing `value` with a direction
tag would lose the exact input. Retaining it can extend the lifetime of multiword
storage. Under `Static`, the memory budget must cover that lifetime.

### Explicit wrapping and saturation

**Option B — LOCKED in this hypothesis.** The following v0.1 standard
library operations use provisional notation. Each line is independent
pseudocode.

```text
Uint<8>.wrapping(255 + 1)             // 0
Uint<8>.wrapping(-1)                  // 255
Int<8>.wrapping(130)                  // -126
Uint<8>.saturating(-1)                // 0
Int<8>.saturating(100 + 50 - 50)      // 100
Int<8>.saturating(100 + 50) - 50      // 77 as Int
```

For any supported destination `D` of type family `Int<n>` or `Uint<n>`,
both conversions take an exact `Int` and return a value of type `D`.
They preserve every value already in range. Both are total over integer
values and require no proof of fit or `Result` for a range error.

- `D.wrapping(x)` returns the unique value in the destination range
  congruent to `x` modulo `2^n`. Equivalently, keep the low `n` bits and
  interpret them with the destination's signedness. For negative inputs
  use the Euclidean residue when computing the low bits.
- `D.saturating(x)` returns `min(max(x, D.MIN), D.MAX)`.

The caller chooses the conversion point. Ordinary arithmetic remains
exact between conversions, including during constant evaluation. Applying
saturation earlier can change the result, as the last two examples show.
These two conversions cover arbitrary expressions without adding a family
of methods per arithmetic operator. Nested operations retain their own
preconditions and resource requirements. For example, ordinary division
inside `Uint<8>.wrapping(a / b)` still requires proof that `b != 0`.

### Integer to Float conversion

**Option C — LOCKED in this hypothesis.** A direct transition from an
integer to `Float` requires static proof that a finite destination value
represents the exact mathematical integer. Evidence may come from a
known value, the entire source type or a stable range bound. Without
proof, request [checked application](#checked-application-of-integer-operations)
of the explicit `Float(x)` constructor. It succeeds exactly when the
integer is representable. Rounding requires a separate explicit operation.

For the [proposed binary64 format](NON_INTEGER_NUMBERS.md#open-decisions-and-alternatives),
every `Int<32>` and `Uint<32>` fits exactly. The interval from `-2^53`
through `2^53` is sufficient evidence for an `Int`. Larger magnitudes can
also fit. The following independent cases use mathematical notation.

| Integer input | Ordinary conversion | Checked conversion |
|---|---|---|
| Known `2^53 + 1` | Reject at compile time. | Return `Error(Inexact)`, including in a required constant. |
| Known `2^53 + 2` | Produce the exact `Float`. | Return `Ok` with that value. |
| Unknown `Int` without further evidence | Reject for lack of proof. | Test the actual value and return `Ok` or `Error`. |

### Integer to Float errors and rounding

**Options B + C — LOCKED in this hypothesis.** Let `M` be the exact
mathematical value of the largest finite positive `Float`. Both operations
test the original integer against the inclusive bounds `-M` and `M`
before rounding. Checked exact conversion distinguishes two errors.

- `OutOfRange` means `abs(x) > M`. This takes precedence over precision loss.
- `Inexact` means `abs(x) <= M` but no `Float` represents `x` exactly.

Both variants carry no data. The `OutOfRange` variant here is distinct
from the [error with three fields](#outofrange-payload) for bounded
integer construction.

Explicit rounding (provisionally `Float.rounded(x)`) requires only proof
of the finite range. Without proof, request checked application. Its only
conversion error is `OutOfRange`. For admitted inputs choose the nearest
representable value. On an exact tie choose the neighbor whose significand
has a zero low bit. These rules apply equally to constants and runtime
values. Neither operation silently saturates or returns infinity.

For binary64, the following examples use exact integer inputs and
mathematical notation. In particular, `M + 1` is computed in `Int`.

| Input | Checked exact conversion | Checked explicit rounding |
|---|---|---|
| `2^53 + 1` | `Error(Inexact)` | `Ok(2^53)` |
| `2^53 + 3` | `Error(Inexact)` | `Ok(2^53 + 4)` |
| `M` or `-M` | `Ok(x)` | `Ok(x)` |
| `M + 1` or `-M - 1` | `Error(OutOfRange)` | `Error(OutOfRange)` |

Testing only the rounded result for finiteness would miss the last case.

### Float to Int conversion

**Option C — LOCKED in this hypothesis.** Convert the stored `Float`
value exactly. Ordinary conversion requires proof that the input is
finite and integral. Otherwise request [checked application](#checked-application-of-integer-operations)
of `Int(x)`. The two error variants carry no data.

| Stored input | Checked result |
|---|---|
| `42.0`, `-42.0` | `Ok(42)`, `Ok(-42)` respectively |
| `+0.0` or `-0.0` | `Ok(0)` |
| A finite fraction such as `-3.75` | `Error(Inexact)` |
| `NaN`, positive infinity or negative infinity | `Error(NonFinite)` |

Every finite integral `Float` fits the arbitrary-precision `Int` domain.
Resource limits apply separately. A later conversion to a bounded integer
requires its own range check or proof. For example, `128.0` converts
exactly to `Int`, but 128 lies outside `Int<8>`.

Converting a previously rounded binary64 value of `2^53` yields `2^53`
even if the original integer was `2^53 + 1`.

### Rounding a Float before integer conversion

**Option B — LOCKED in this hypothesis.** For a `Float` input, `trunc`,
`floor`, `ceil` and `round` each return `Float`. Compose the chosen
operation with [exact integer conversion](#float-to-int-conversion)
when an `Int` is required. The following examples are pseudocode.

```text
floor(-3.75)          // -4.0 as Float
Int(floor(-3.75))     // -4 as Int
Int(trunc(-3.75))     // -3 as Int

if x.is_finite() {
    let n = Int(ceil(x))   // Int, even if x has a fractional part
}
```

For each operation, a finite input guarantees a finite, integral result.
The compiler propagates this fact automatically from the operation's
contract under the [static evidence rules](CHECKED_APPLICATION.md#minimum-static-evidence).
It needs no proof that `x` itself is integral. For example, the guard
above alone would not justify `Int(x)`. If the rounded result lacks proof
of finiteness, request checked application of the outer `Int` constructor.
The expected result type never changes the rounding operation's return type.

### Mixed integer and Float arithmetic

**Option C — LOCKED in this hypothesis.** When one operand is a `Float`
and the other is an `Int`, `Int<n>` or `Uint<n>`, the compiler requires
[proof of exact integer conversion](#integer-to-float-conversion) in
either operand order. It then applies the corresponding `Float` operation
and returns a `Float`. The operation itself may round its result.

Assume binary64, `x: Float`, `i: Int<32>` and `n: Int` with no further
evidence. These cases use mathematical notation.

| Expression | Outcome |
|---|---|
| `x + i` or `i + x` | Both return `Float`. Every value of `Int<32>` fits exactly. |
| `x + n` | Reject the direct operation because the value of `n` may lose precision or exceed the finite range. |
| `x + (2^53 + 1)` | Reject the direct operation because the integer lies between two representable values. |

Without proof, request checked application of `Float(n)` or choose
[explicit rounding](#integer-to-float-errors-and-rounding). Handle any
conversion error before applying the arithmetic operation. An expected
`Result` on the outer operation cannot check a nested conversion.

### Operand types and expected results

```orthon
let b: Float = 5 / 2       // 2.0
let q = 5 / 2              // 2 as Int
let c: Float = q           // 2.0
let d: Float = 5.0 / 2     // 2.5
let e: Float = 5 / 2.0     // 2.5
```

**Option A — LOCKED in this hypothesis.** The operands select the
arithmetic operation. An expected result type applies to the result
of that operation. In `5 / 2`, both literals default to `Int`, so
integer division yields `2`. This known value proves that conversion
to `Float` is exact. Introducing the local binding `q` preserves the
answer. A quotient of unknown magnitude still needs the usual
[conversion evidence](#integer-to-float-conversion).

[Bidirectional inference](../../../../what/concepts/TYPE_INFERENCE.md#bidirectional-inference)
can type a standalone literal such as `let x: Float = 5`. Propagating
that expectation through `/` to both literals would change the answer
when extracting the quotient into a local binding. To select floating-point
division, supply a `Float` operand to `/` itself.

### Comparing integers with finite Float values

Assume binary64 in this example.

```orthon
let i: Int = 9007199254740993
let f: Float = 9007199254740992.0

i == f       // false
i > f        // true
f < i        // true
```

**Option C — LOCKED in this hypothesis.** For an `Int`, `Int<n>` or
`Uint<n>` and a finite `Float` in either order, `==`, `!=`, `<`, `<=`,
`>` and `>=` return `Bool`. Compare the exact integer with the exact
value stored in the `Float`, without intermediate rounding. Both signs
of floating-point zero compare equal to integer zero.

Unlike [mixed arithmetic](#mixed-integer-and-float-arithmetic), comparison
requires no proof that the integer fits exactly in `Float`. In the example,
rounding `i` to the nearest binary64 value with ties to even would make
the operands compare equal. Truncating a fractional `Float` would likewise
give the wrong answer for `3 < 3.5`.

### Structural equality with finite Float values

```orthon
let i: Int = 5
let f: Float = 5.0

i === f          // true
5 === 5.0        // true
5 === 5.5        // false
-0.0 === 0.0     // true
```

**Option A — LOCKED in this hypothesis.** Extend
[integer equality](#integer-equality) to finite `Float` values.
For these built-in numbers, `===` compares exact mathematical values
in either operand order. Type identity and bit patterns remain separate.
Both floating-point zeros are structurally equal to integer zero.
[Transitivity](../../../../what/concepts/EQUALITY.md#transitivity-invariant)
therefore requires them to be structurally equal to each other.

**Review dependency.** [EDR-017](../../../decision_records/architecture/EDR-017-equality.md#consequences)
describes floating-point equality broadly as unavailable through core
operators. Its [compliance rule 5](../../../decision_records/architecture/EDR-017-equality.md#compliance)
specifically excludes NaN equality. Reconcile these scopes before accepting
the finite rule.

### Equality between an integer and NaN

**Option B — LOCKED in this hypothesis.** For any `i` of type `Int`,
`Int<n>` or `Uint<n>`, the following comparisons return `Bool` directly.

| Expression | Reversed operands | Result |
|---|---|---|
| `i == NaN` | `NaN == i` | `false` |
| `i === NaN` | `NaN === i` | `false` |
| `i != NaN` | `NaN != i` | `true` |

NaN represents no integer. These comparisons require neither proof
that the `Float` operand excludes NaN nor a `Result`. In particular,
`i != x` can hold when `x` is NaN, so it cannot discharge the
[ordering precondition](#ordering-integers-and-float-values).

This proposal requires amending [EDR-017, compliance rule 5](../../../decision_records/architecture/EDR-017-equality.md#compliance)
before acceptance. The [Float hypothesis](NON_INTEGER_NUMBERS.md#equality-of-two-nans)
distinguishes structural and numerical equality for a NaN compared with itself.

### Equality between an integer and infinity

**Option A — LOCKED in this hypothesis.** For every `i` of type `Int`,
`Int<n>` or `Uint<n>` and either infinity `x`, `i == x` and `i === x`
return `false`. The expression `i != x` returns `true`. The same results
hold with the operands reversed. Every integer is finite, even when its
magnitude exceeds the largest finite `Float`. This agrees with
[mixed ordering](#ordering-integers-and-float-values).

Together with the finite and NaN cases, this makes mixed equality total.
It returns `Bool` without requiring conversion, proof of representability
or checked application. The [collection key contract](NON_INTEGER_NUMBERS.md#equality-and-hashing-for-collection-keys)
uses structural equality. Its `Eq` and `Hash` requirements belong to
collection review. Revisit integer equality if that review requires
a different equivalence for built-in numbers.

### Ordering integers and Float values

Assume `i: Int` and `x: Float` in this pseudocode.

```text
if !isNaN(x) {
    let below: Bool = i < x
}
let result: Result<Bool, Unordered> = i < x
```

**Option C — LOCKED in this hypothesis.** For `<`, `<=`, `>` and `>=`
between any built-in integer and a `Float` in either order, ordinary
application requires proof of `!isNaN(x)` for the floating-point operand.
Finiteness suffices. Both infinities also satisfy the condition.
Every integer lies strictly above negative infinity and strictly below
positive infinity, even outside the finite `Float` range.

Without proof, reject ordinary application and require
[Checked Application](#checked-application-of-integer-operations).
It returns `Error(Unordered)` for NaN and `Ok` with the exact Boolean
answer otherwise. Returning `false` for NaN would hide the difference
between an unordered pair and a false comparison.

### Word reinterpretation

**Option C — LOCKED in this hypothesis.** The standard library provides
two total, mutually inverse operations for each supported width
(`8`, `16`, `32`, `64`). The names below are provisional pseudocode.

| Operation | Result | Example |
|---|---|---|
| `as_unsigned(x: Int<n>)` | `Uint<n>` | `Int<8>(-1)` becomes `Uint<8>(255)`. |
| `as_signed(x: Uint<n>)` | `Int<n>` | `Uint<8>(128)` becomes `Int<8>(-128)`. |

The source word fixes `n`. Preserve all `n` bits and change only the
signedness. Neither implicit operand widening nor the expected result
type may change the width of the operation. An ordinary `Int` has no
word width. First construct a bounded integer to select one. Each valid
word has an interpretation in the other family, so no range check or
`Result` is needed. Physical layout and byte order remain independent.

At equal widths the result agrees with [wrapping](#explicit-wrapping-and-saturation)
to the opposite signedness. Wrapping also permits a different destination
width and can discard high bits. For example, given `x: Uint<16>` with
value 511, `as_signed(x)` yields `Int<16>(511)` while `Int<8>.wrapping(x)`
yields `Int<8>(-1)`. Any later narrowing follows the ordinary entry rules.

### Asserting conversion

**Option B — LOCKED in this hypothesis.** The operation defines its
preconditions and the type of expected failure. The caller decides how
to respond to that failure.

```text
let result: Result<Int<8>, OutOfRange> = Int<8>(x)
let value = result.unwrap()
```

In this pseudocode the exact expected `Result` requests checked
application of the constructor. The caller then asserts success with
[`Result.unwrap()`](../../../../what/concepts/ERROR_HANDLING.md#result-combinators).
For `x = 130`, the constructor returns `Error(OutOfRange(...))` and
`unwrap()` terminates with `PROGRAM_ERROR`. The assertion neither requests
checking by itself nor bypasses the range check. A dedicated asserting
conversion would duplicate this composition and is omitted in v0.1.

For an expected rejection the caller can handle `result` locally or use
`result?` to propagate the error from a function returning a compatible
`Result`, as specified by
[EDR-020](../../../decision_records/architecture/EDR-020-error-handling.md#decision).
The [canonical forms](../../../../what/concepts/ERROR_HANDLING.md#all-canonical-forms)
in Error Handling still group `unwrap()` with propagation. That example
needs correction to distinguish the two failure paths.

### Required constant evaluation

Required constants use the same integer semantics as runtime expressions.
Intermediate arithmetic remains exact. Check the range when the result
enters a bounded destination. For a signed eight-bit destination,
`(127 + 1) - 1` fits and `127 + 1` fails at ordinary entry. Checked
application of the `Int<8>` constructor to `127 + 1` produces a valid
constant error value. Exhaustion of the evaluation budget
for a required constant has its own compile-time diagnostic. Optional
constant folding may be skipped and does not change program validity.

### Integer literals in generic calls

**Option C — LOCKED in this hypothesis.** Apply [bidirectional inference](../../../../what/concepts/TYPE_INFERENCE.md#bidirectional-inference)
at the call site. For `identity<T>(T value) -> T`, the following
independent cases are pseudocode.

| Call | Inference |
|---|---|
| `identity(42)` | Infer `T = Int` without a more specific context. |
| `let x: Int<8> = identity(42)` | The expected result fixes `T = Int<8>`. The literal fits. |
| `let x: Int<8> = identity(200)` | Reject the argument because 200 exceeds 127. |
| `identity::<Uint<8>>(200)` | The explicit type argument fixes `T = Uint<8>`. The literal fits. |

Use `Int` for an unconstrained integer literal. Never infer the narrowest
width from its magnitude. Defaulting supplies no tie-breaker between
incompatible constraints. Resolve [overload candidates](#overload-resolution-for-integer-literals)
using the literal's exact value before committing to a parameter type.

An unannotated binding initialized with 42 has type `Int`. The known
value 42 can prove fit in `Int<8>` while the fact remains valid.
Reassignment can invalidate that fact without changing the binding's type.
This follows the [type system review direction](../../../../what/TYPE_SYSTEM.md).
Reconciling [EDR-043](../../../decision_records/architecture/EDR-043-literal-types.md)
with this rule remains open under [C-005](../../../../what/CONFLICT_REGISTRY.md#open-conflicts).

### Overload resolution for typed integer arguments

For overloads with typed integer arguments, a candidate is applicable when
each argument type's full range fits the corresponding parameter range.
Prefer a unique exact match on all argument types. Otherwise, candidate A
is more specific than candidate B if every parameter range of A is a
subset of the corresponding range of B and at least one inclusion is
strict. Select the unique applicable candidate that no other applicable
candidate is more specific than. Report ambiguity if several such
candidates remain, and report an incompatible call if none apply.
This ordering does not establish general subtyping.

For example, `Int<8>` selects `f(Int<16>)` over `f(Int)`. For two
`Int<8>` arguments, `f(Int<8>, Int<16>)` and `f(Int<16>, Int<8>)` are
incomparable. An explicit argument type can resolve the ambiguity.

### Overload resolution for integer literals

Eliminate candidates whose parameter range cannot represent the exact
literal value. Use the parameter type as the expected type when a single
candidate remains. With multiple applicable candidates, prefer the
default `Int` parameter for an unannotated integer literal when this
selects a unique candidate. If several bounded alternatives remain,
report ambiguity and request a type annotation. If no candidate remains,
report an incompatible call. For example, `f(5)` prefers `f(Int)` over
`f(Int<8>)`, but `f(Int<8>)` and `f(Int<16>)` alone are ambiguous.
Literal suffixes remain a syntax question.

### Overload resolution across multiple arguments

**Option C — LOCKED in this hypothesis.** First bind arguments to
parameters and discard any candidate that fails at any position. Check
the full type range for a typed integer argument and the exact value for
an unannotated integer literal. Report an incompatible call if none
remain. Select a sole applicable candidate directly.

Compare the remaining signatures at each supplied argument. A typed
argument prefers an exact match, then a narrower containing range by
inclusion. Incomparable parameter ranges at a typed position prevent
either candidate from dominating the other. A literal prefers `Int` and ranks all fitting
bounded alternatives equally.

Candidate A dominates B when A is at least as good at every position
and strictly better at one or more. Select the candidate that dominates
every other applicable candidate. Otherwise report ambiguity and ask for
an explicit argument type. Neither declaration order nor the number of
preferred positions breaks a conflict.

For example, consider `f(Int, Int)` and `f(Int<8>, Int<8>)` with
`x: Int<8>` in the following independent calls.

| Call (pseudocode) | Outcome |
|---|---|
| `f(5, 10)` | Both literals prefer `f(Int, Int)`. |
| `f(x, 10)` or `f(10, x)` | Ambiguous. The typed argument favors the bounded signature and the literal favors the other. |
| `f(x, Int<8>(10))` | Both arguments match `f(Int<8>, Int<8>)` exactly. |
| `f(x, 200)` | Only `f(Int, Int)` is applicable because 200 exceeds 127. |

For `f(Int, Int<8>)` and `f(Int<8>, Int)`, the call `f(5, 10)` is
ambiguous. Each literal prefers a different candidate.

### Public overload compatibility

**Option C — LOCKED in this hypothesis.** Recompile unchanged client
source against both versions of a public overload set under the same
language rules. Every previously valid, unambiguous call must still
select the same declaration. Selecting a different overload is a
breaking API change even if both calls compile and return the same type.
Losing the match or introducing ambiguity also breaks compatibility.
Admitting a previously invalid call alone breaks no existing call.

For example, adding `f(Int, Int)` alongside `f(Int<8>, Int<8>)` redirects
`f(5, 10)` to the new overload and makes `f(x, 10)` ambiguous for
`x: Int<8>`. Both outcomes break compatibility. The current overload
set alone determines call resolution. Compare revisions separately under
the [overload compatibility tooling requirement](../../../tooling/OVERLOAD_COMPATIBILITY.md).

### Width, signedness, and type identity

The author confirmed widths 8, 16, 32, and 64 as sufficient for v0.1
research scope. `Int<n>` has the signed range from `-2^(n-1)` through
`2^(n-1) - 1`. `Uint<n>` has the unsigned range from `0` through `2^n - 1`.
Each family and width identifies a distinct static type from ordinary
`Int` and other family or width combinations. A proof of fit permits a
direct transition from the source type into the destination type. The
source variable itself is unchanged. Value-set inclusion governs these
transitions and does not
establish general subtyping. The parameter gives the width for explicit
word operations. Structural equality and physical layout remain separate.
Keep the unsigned family in this hypothesis and require an explicit width
in v0.1. Use `Uint<n>` as the working spelling, with `Nat<n>` as the
primary spelling alternative. There is no widthless `Uint`. The separate
[Natural Numbers hypothesis](../important/NATURAL_NUMBERS.md) covers `Nat`
as a standard-library type whose nonnegativity contract specifies no width.
Other syntax alternatives include a sign argument, an explicit range
constraint, and a pair such as `Int<0, 8>`, whose parameter meanings would
need definition.

**Type identity criterion: LOCKED.** Use one nominal unsigned family.
Where `Nat<n>` and `Uint<n>` denote the same value domain and the same
public contracts for construction, conversion, arithmetic, and explicit
word operations, they are alternative spellings for the same type.
A second nominal family would require adapters without adding a
guarantee. Range equality alone does not
establish contract equivalence. For example, 16-bit word complement
maps zero to 65535, while a pure range constraint does not supply a
word operation. The naming choice remains in the
[Syntax Decision Queue](../../../syntax/README.md#decision-queue).

For example, `Uint<16>` guarantees the value range 0 through 65535.
The width selects the word size for operations with explicit word
semantics. It does not determine physical storage or alignment. A codec
defines the binary encoding, including byte count and byte order. At an
ABI boundary, the applicable ABI defines layout and alignment.

Use an explicit decoder or ABI adapter at an external boundary. Before
producing an integer value, establish the destination invariant through
the input format, the ABI contract, or validation by the adapter. Return
`Result` when the input can fail to satisfy the contract. Once established,
the same invariant needs no repeated check on the resulting value.

Parsing external text requires a finite input limit supplied by the
schema, decoder or reader configuration, or the individual read call.
Enforce the limit while reading. Report exceeding it separately from a
parsed value that does not fit the destination range. The limit belongs
to the input operation and does not bound the value domain of `Int`.

Keep separate construction paths for bounded integers. Static proof
permits construction from a constant or a flow-refined value, and full
source-range inclusion permits total construction from a narrower type.
Without either proof, request checked application of the constructor. A system-layer
unchecked FFI constructor is an explicit operation whose caller must
establish the same invariant from the external contract. The spelling
and exposure of that operation belong to FFI review.

### JSON integer precision

**Option D — LOCKED in this hypothesis (8.3.1).** Preserve the exact
integer or report failure. The [JSON codec](../important/DERIVE_SERIALIZATION.md#json-integer-precision)
defaults to `SafeNumber` within ±(2^53 − 1). A field may explicitly use
`DecimalString` or `ExactNumber`. Its representation stays fixed across values.

### Decoding JSON integers

**Option B — LOCKED in this hypothesis (8.3.2).** [Numeric fields](../important/DERIVE_SERIALIZATION.md#decoding-json-integers)
require an exactly integral value without intermediate rounding.
`DecimalString` requires decimal integer text. Enforce the codec and
destination ranges independently.

**Option C — LOCKED in this hypothesis (8.3.3).** Deserialization returns
`Result<T, SerializeError>`. Compose general and integer-specific failures
through Error Union. The [serialization review](../important/DERIVE_SERIALIZATION.md#deserialization-errors)
owns the error representation, payloads and resource limits. Preserve the
distinction between exceeding a resource limit and exceeding a type's range.

### Integer equality

**Option A — LOCKED in this hypothesis.** For any pair of built-in
integers (`Int`, `Int<n>`, `Uint<n>`), structural equality (`===`) and
semantic equality (`==`) both compare exact mathematical values.
The [named forms](../../../../what/concepts/EQUALITY.md#named-function-equivalents)
follow their respective operators. Signedness, width and storage strategy
cannot change the result for the same two numbers.

For example, 5 as `Int<8>` equals 5 as `Int<16>` under both operators.
Lossless widening preserves both comparisons. The two types remain
distinct for overload resolution and word operations. Compare
[type identity](../../../../what/TYPE_SYSTEM.md) separately.
Conversely, `Int<8>(-1)` and `Uint<8>(255)` compare unequal even though
their eight-bit patterns coincide. A nominal constrained type such as
`Age` remains outside this built-in integer rule.

### Byte identity

**Option A — LOCKED in this hypothesis.** In v0.1 the standard library
names an octet [`Byte`](BYTES.md). It is a transparent
[alias](../important/TYPE_ALIAS.md) for `Uint<8>`. Both names denote the
same static type with values 0 through 255 and the same conversions,
arithmetic and word operations. A `Span<Byte>` can be passed directly
where `Span<Uint<8>>` is expected with the same access and lifetime.
Overloads differing only in these names have identical signatures.

Adding bytes with values 255 and 1 yields the exact `Int` value 256.
Ordinary entry back into `Byte` fails for that constant. The alias adds
no allocation or conversion. The computation and its result retain
the usual resource rules for `Int`. Physical packing remains a separate
buffer, codec or ABI guarantee.

### Dialectical synthesis and its limit

Ordinary calculations need exact results without a programmer-selected
intermediate width. Resource-constrained programs and binary interfaces
need explicit bounds. The hypothesis reconciles these needs by keeping
arithmetic exact and letting a destination type constrain admission.
The compiler can infer representation widths from input bounds. Failed
admission through a checked constructor produces a typed error. Static
allocation still needs a rule for an intermediate whose storage bound
cannot be proven.

### Boundary checking and inferred widths

Use the existing flow-sensitive analysis of
[Smart Cast](../../../../what/concepts/SMART_CAST.md) as the starting point
for proving range membership. This hypothesis extends the evidence to
integer value bounds. In pseudocode, inside `if -128 <= x and x <= 127`,
the checked value of `x` can enter a signed eight-bit destination by
ordinary assignment. A runtime branch supplies static evidence for the
uses that it guards. Preserve that evidence only while it applies to the
same value. Reassignment or a possible mutation through an alias can
invalidate it. After branches join, use bounds valid on every incoming
path. The minimum candidate recognizes simple comparisons with constant
bounds. A proof can eliminate a redundant runtime check while preserving
the `Result` type of a checked constructor application.
Backward range inference from `bit_length` is optional for v0.1.
An explicit comparison against the destination bound can supply the
proof without that inference.

The same flow-sensitive analysis can prove a divisor nonzero, for example
inside a `b != 0` branch or after an early exit from the `b == 0` branch.
A nonzero literal or an established value bound excluding zero also
supplies evidence. The proof applies only to the value tested and follows
the same invalidation rules as range membership.

For unsigned 32-bit input values, the exact sum lies in 0 through
2^33 - 2. Integer division of that sum by two returns a value in
0 through 2^32 - 1. The compiler can prove that the average fits, choose a
wide register or a multiword operation, and avoid heap allocation. Storing
the sum itself in the same bounded domain requires additional static
evidence or checked application of the destination constructor.

Under `Static`, an ordinary exact integer computation requires a proven
memory budget before execution, including storage for intermediate values.
If the compiler cannot prove that budget, reject the computation at compile
time and identify the missing bound. For example, the sum of at most 100
`Uint<8>` values is at most 25500, but the same element type provides no
finite upper bound for a sum over an arbitrarily long stream. An explicit
operation using a fixed workspace and returning `Result` on exhaustion
remains a separate candidate.

For recoverable exhaustion during representation growth, investigate
[handling allocation failure at a computation or function boundary](ALLOCATION_FAILURE_BOUNDARY.md).
The candidate preserves ordinary arithmetic inside the boundary and
exposes a typed allocation error to its caller.

### Arithmetic on constrained types

**Option C — LOCKED in this hypothesis.** A [constrained type](../../../../what/concepts/CONSTRAINED_TYPES.md#type-identity)
does not inherit arithmetic from its base type. The type author defines
which operations exist, their operand types and their results.

For example, let `a = Age(80)` and `b = Age(90)` with no addition defined
for `Age`. Reject `a + b`. Using the [backing values](../../../../what/concepts/CONSTRAINED_TYPES.md#access),
`a.value + b.value` yields the exact `Int` value 170. Dividing that sum by
two yields 85. An operation returning an `Age` must establish the predicate
at construction. Applying the age limit to the intermediate sum would
reject this valid average.

### Constrained type construction

**C-008, option C — LOCKED in this hypothesis.** Every construction of a
constrained type `T` must establish its predicate in every build. Ordinary
construction requires proof. Without proof, apply the constructor in
[checked mode](CHECKED_APPLICATION.md#one-call-form-under-review) to obtain
`Result<T, E>`. A rejected input produces `Error(e)` before any instance
of `T` exists. The [constructor contract](#constrained-type-errors) fixes `E`.

| Input to `Age` (pseudocode) | Ordinary construction | Checked construction |
|---|---|---|
| `42` or a stable `x` proven to be in `0..150` | Produce an `Age`. | Produce `Ok` with that `Age`. |
| `200` | Reject at compile time. | Produce `Error`, including in a required constant context. |
| An unknown `x: Int` | Reject for lack of proof. | Check the value and return `Ok` or `Error`. |

Apply the same rule wherever a raw value enters `T`, including assignment,
argument passing, return, decoding and ABI adaptation. An unproven raw
assignment cannot implicitly select checked construction. Passing an
existing valid `Age` preserves its invariant without another check.
Violation of an established invariant by the program remains a
[`PROGRAM_ERROR`](../../../../what/concepts/SYSTEM_ERROR.md#the-system_error-family).

The [Contract Enforcement Policy](../../../../what/concepts/CONTRACTS.md#contract-enforcement-policy)
cannot disable this admission rule. Eliminate a check only with proof
that the same outcome is preserved, including the checked result type
and error payload. [C-008](../../../../what/CONFLICT_REGISTRY.md#open-conflicts)
remains open for amendment of [EDR-080](../../../decision_records/architecture/EDR-080-constrained-types.md#desugaring)
and reconciliation of the [literal diagnostic and build policies](../../../../what/concepts/CONSTRAINED_TYPES.md#construction).

### Constrained type errors

**Option C — LOCKED in this hypothesis.** The standard library supplies
`ConstraintViolation<T>` as the default error type for checked construction
of a constrained type `T`. The type author may explicitly select another
`E` and specify how to produce its value on rejection. The constructor
exposes one error type to all callers. Rewriting a predicate as a named
function preserves that type.

For example, the default checked result for `Age(x)` is
`Result<Age, ConstraintViolation<Age>>`. An author who wants callers to
receive the rejected integer and both bounds can instead declare
[`OutOfRange`](#outofrange-payload) and supply `x`, `0` and `150` on rejection.
Only that contract admits `Result<Age, OutOfRange>` as the
[exact expected result](CHECKED_APPLICATION.md#one-call-form-under-review).

The custom error follows the ordinary [`Result<T, E>` rules](../../../../what/concepts/ERROR_HANDLING.md#core-result-type).
Its name must [resolve in scope](../../../architecture/NAME_RESOLUTION.md#name-resolution-invariants).
An existing type can serve multiple constructors without a common error
supertype.

**Default payload, option A — LOCKED in this hypothesis.**
`ConstraintViolation<T>` carries no data. The type argument identifies
the rejected destination. For example, checked construction of `Age`
from 200 reports `ConstraintViolation<Age>` without storing 200 or the
bounds. The default error neither owns nor borrows the rejected input.

Apply the usual [ownership rules on rejection](CHECKED_APPLICATION.md#ownership-on-rejection).
The caller retains ownership of a borrowed input. A moved input undergoes
ordinary cleanup exactly once unless a custom error explicitly returns it.
Propagating the default error therefore never extends the lifetime of
a large input.

### Collection indices and lazy ranges

For direct access to a specific collection, the index is `Int`. The
equivalent forms `a[i]` and `a@get(i)` require the same static proof of
`1 <= i <= len(a)` for that collection at the point of access. Without
proof, request checked application of the same `@get` member.
Ordinary access does not insert a trapping bounds check. Use interval
analysis in v0.1 to establish index bounds from available types, branch
conditions, and loop ranges. An upper bound derived from a collection
length remains usable only while it applies to that collection at the
access. A public interval type such as `Int<min..max>` remains an open
question. The analysis does not depend on that syntax.

A standalone nonnegative position or offset may use library `Nat`.
That type alone proves neither positivity nor membership in a collection.
Review this candidate against the accepted
[Indexing](../../../../what/concepts/INDEXING.md) access contract.

Preserve `Range<Int>` as a descriptor of inclusive bounds. Its iterator
produces values on demand, keeping a current value, the bounds, and a
step when applicable. It does not materialize the elements. A constant
number of integer values does not imply a constant byte count for exact
`Int`.

**Range trait conformance — LOCKED in this hypothesis.** `Range<Int>`
unconditionally implements `IntoIterator<Int>`. Bounds, integer representation
and available memory proofs do not affect trait selection. Check resource
requirements separately at each use, including through a generic consumer.
Under `Static`, a missing budget proof rejects the traversal while the
range type still satisfies the trait bound.

Ordinary `.step(k)` requires proof of `k != 0`, including through flow
typing. A known zero is a compile-time error for this form. Checked
application of the same method yields `Result<Range<Int>, ZeroStep>`.
It checks the step when constructing the strided descriptor, even for
an empty range. A zero step returns `Error(ZeroStep)` before iteration.

Compute range length and the stopping condition using exact `Int`
arithmetic. A range with `end < start` is empty and has length zero.
Otherwise, for nonzero step `s`, the length is
`1 + floor((end - start) / abs(s))`. A positive step starts at `start`,
and a negative step starts at `end`. For example, `(1..6).step(-2)`
yields `6, 4, 2`. After yielding the current element, advance only if
the distance to the terminal bound in the traversal direction is at
least `abs(s)`. Each term stays within the inclusive bounds.

**Traversal without a length precondition — LOCKED in this hypothesis.**
For example, given `r = 1..upper` with `upper >= 3`, consuming `r.take(3)` yields
1, 2 and 3. Neither iterator creation nor advancement requires computing
the full cardinality first. A consumer can request the exact length
separately with `len(r)`. An implementation may precompute it only
when doing so preserves observable behavior and the allocation guarantee
for the requested prefix. Under `Static`, prove the storage budget for the
bounds, step and work needed by that traversal. An unused full length
introduces no additional proof obligation.

**Range allocation guarantee — LOCKED in this hypothesis.** The guarantee
belongs to `Range<Int>`. Creating and traversing its iterator requires
no dynamic allocations beyond those needed by equivalent `Int` arithmetic.
Compare with a direct loop
under the same strategy, starting from the same bounds and step, testing
the same stopping condition and producing the same requested prefix.
If that arithmetic needs no dynamic allocation, neither does iteration.
Count consumer work, including explicit retention of values, separately.
Reusing storage must preserve values already yielded.

**Protocol boundary — LOCKED in this hypothesis.** The `Iterator<T>`
trait alone places no bound on the time, work or memory needed to obtain
an element. For example, one call to `@next()` on a filtered range can
inspect many source values. Each advance of the underlying range still
carries its allocation guarantee. A generic consumer that needs a cost
bound must establish it from the visible contracts of the source and
operations it uses. Neither `Iterator<Int>` nor `IntoIterator<Int>` alone
provides that evidence.

**Standard streaming combinators (option C) — LOCKED in this hypothesis.**
For example, consuming `(1..100).filter(is_even).map(square).take(3)`
in pseudocode yields 4, 16 and 36. The equivalent direct loop tests the
first six inputs, squares only 2, 4 and 6, and stops after the third output.

In every implementation strategy, constructing and consuming a chain of
standard streaming combinators such as `map`, `filter`, `take`, `skip`,
`enumerate` and `zip` requires no additional dynamic allocations relative
to an equivalent direct loop under the same strategy. Compare the same
source requests, callback order, stopping point and retained results.
The chain stays lazy and creates no intermediate collections. The guarantee
covers the adapters' own state, including setup before the first request.

Count allocations required by the sources, equivalent counter arithmetic,
callbacks and explicit materialization such as `collect()` separately.
For example, a multiword square may require storage in both versions.
If the direct loop needs no dynamic allocation, neither may the chain.
This guarantee belongs to the standard streaming combinators and leaves
the cost of an arbitrary `Iterator<T>` implementation open.

**Lazy traversal failures — LOCKED in this hypothesis.** Handle recoverable
allocation failure at the declared boundary of the computation that
initiates the operation. This applies separately to preparation at
`@iter()` and advancement at each `@next()`. A deferred transformation
runs when a consumer requests an element. The consumer's computation
covers that work even if another function built the chain.
`Iterator<T>.next()` retains `Option<T>`. Only normal exhaustion yields
`None`. See [Allocation Failure Boundary](ALLOCATION_FAILURE_BOUNDARY.md#lazy-iteration).

**Counter storage.** A compiler can use a fixed counter when it proves
the arithmetic fits. Larger values may
require multiword arithmetic. Iterator creation automatically prepares
any initial workspace. The implementation may reuse that storage or grow
the integer representation as ordinary `Int` arithmetic permits. This
replaces the earlier prohibition on all allocations after preparation.
Under `Static`, the full memory budget still requires proof before execution.
Caller-provided storage remains a separate candidate extension.

### Bit masks and explicit width

Bit masks are available on ordinary `Int`. Interpret bitwise AND, OR,
and XOR using infinite sign extension, independently of physical storage.
For a known nonnegative mask `m`, the result of `x & m` is an `Int`
in the range from zero through `m`. A proof from this range can establish
fit at a bounded destination without a runtime check.

Logical right shift of a negative integer and bit rotation require an
explicit width. For nonnegative counts, ordinary left shift computes
the exact product `x * 2^k`. Ordinary right shift is arithmetic and
computes the floor of `x / 2^k`, including for negative `x`. Both return
`Int`, including when the input has a bounded integer type. For example,
arithmetic right shift of `-5` by one is `-3`, whereas integer division
of `-5` by two gives `-2`.

Ordinary shifts require static proof that `k >= 0`. A shift within an
explicit word of width `n` requires static proof that `0 <= k < n`.
Without proof, request checked application of the shift. A known
invalid count is a compile-time error in the ordinary form. Hardware
count masking does not change the admissible count range.

An explicit shift within a word discards bits that move beyond its
boundary and returns the original operand type. Left shifts fill low
positions with zeros. Logical right shifts fill high positions with
zeros. Arithmetic right shifts of signed words fill high positions with
the original sign bit. For example, shifting an unsigned eight-bit word
with value `128` left by one returns zero in that word type. The ordinary
exact left shift of the same value returns `256` as `Int`.

Bit rotation requires an explicit supported word width `n` and static
proof that the count `k` is nonnegative. Rotate by `k mod n`. If the
nonnegativity proof is unavailable, request checked application of the
rotation. For example, on an eight-bit word, rotating by eight
is the identity and rotating by ten is equivalent to rotating by two.

Bitwise complement on ordinary `Int` returns `-x - 1` as `Int`, using
infinite sign extension. For example, `flags & ~mask` clears the bits
selected by `mask`. To invert a finite word, specify its width or mask
the unbounded complement. Complement in an explicitly bounded word
inverts all `n` bits and preserves the word type. For example, the
eight-bit complement of zero is `255` in an unsigned word and `-1` in a
signed word. A nonnegative mask such as `0xFF` extracts the unsigned
interpretation from the unbounded result.

Leading-zero count requires an explicit word width `n`. The leading-
and trailing-zero counts of an all-zero word both return `n`. On
ordinary `Int`, trailing-zero count requires static proof that `x != 0`,
and one-bit count requires static proof that `x >= 0`. Without the
relevant proof, request checked application of the count operation.
On an explicit word, one-bit count counts only its `n` bits.

### Implementation alternatives

| Technique | Suitable when | Required evidence |
|---|---|---|
| Native operations with overflow reporting | The backend can implement the specified width directly. | Preserve the failure contract for each operation, including signed division and negation at the minimum. |
| Widen the intermediate and check the result | The backend has a wider type or can synthesize it at reasonable cost. | Prove the intermediate covers the operation. Preserve failure at each typed operation boundary. |
| Software operations over multiple machine words | A target has smaller native words than the portable integer width. | Compare latency and code size with native lowering. Verify identical boundaries and diagnostics. |
| Range analysis followed by check elimination | The compiler can prove a checked input condition. | Preserve the checked result type, failures and earlier effects. A missing proof still rejects ordinary application. |
| Inline small values with expandable storage | Small values fit in a machine word and larger values use multiple words under the same `Int` contract. | Measure the transition out of the inline representation. Specify storage growth, exhaustion, and use under a static Allocation Policy. |

## Decision questions and alternatives

The table records the working decisions and the checks for formal review.
Operation names are provisional.

| Order | Design question | Research decision and review evidence |
|---|---|---|
| 1 | What range and identity does default `Int` have? | One signed arbitrary-precision `Int` covers both single-word and multiword values in the v0.1 hypothesis. Compare implementation costs on 32-bit and 64-bit targets. |
| 2 | Which bounded integer types belong in v0.1? | Signed `Int<n>` and unsigned `Uint<n>` are distinct static types at widths 8, 16, 32, and 64. [Byte](#byte-identity) is a transparent standard-library alias for `Uint<8>`. |
| 3 | What does each operation do outside the destination range? | Ordinary entry requires proof of fit. Checked application of the explicit destination constructor returns `OutOfRange` with `value`, `min` and `max` on rejection, including in constants. Wrapping and saturation are total library conversions at a caller-selected boundary. Callers assert success with `Result.unwrap()` after checked construction. |
| 4 | How does integer division establish a nonzero divisor? | Ordinary division requires static proof, including flow-sensitive evidence. Checked application of the same operation reports `DivisionByZero` on rejection. v0.1 omits a built-in `NonZero` type. Review the [library type and predicate reuse](#nonzero-evidence) separately. |
| 5 | When are literals assigned a base type and checked for fit? | [Infer the contextual type](#integer-literals-in-generic-calls) when unambiguous, otherwise default an unconstrained integer literal to `Int`. Check representability and track the known value separately. [Compare all argument positions](#overload-resolution-across-multiple-arguments) for dominance. Lexical forms remain open. |
| 6 | How do required constants and optional folding differ? | Both preserve ordinary integer semantics and check fit at entry to a bounded type. A checked constructor application can produce a constant error value of type `Result`. Exhausting the budget for a required constant produces a separate compile-time diagnostic. Optional folding may be skipped. |
| 7 | Which conversions and comparisons are legal? | Assignment, arguments, and return allow direct integer conversion when the proven source value set fits the destination range. Otherwise require checked application of the explicit destination constructor. Integer arithmetic aligns typed operands only by containment or explicit conversion to `Int`. [Both equality operators](#integer-equality) and ordering compare exact integer values across integer types. [Comparison with a finite Float](#comparing-integers-with-finite-float-values) supports [structural equality](#structural-equality-with-finite-float-values), semantic equality and ordering without rounding. An integer compares unequal to [NaN](#equality-between-an-integer-and-nan) and [both infinities](#equality-between-an-integer-and-infinity) under both equality operators. [Mixed ordering](#ordering-integers-and-float-values) requires proof of `!isNaN(x)` or checked application. Typed integer overloads prefer exact matches and then a unique most specific applicable candidate. Literal overloads filter by fit and prefer `Int` when it selects a unique candidate. [Word reinterpretation](#word-reinterpretation) changes signedness at the source width. [Integer to Float](#integer-to-float-conversion) and [Float to Int](#float-to-int-conversion) conversions require proof of exactness or checked construction. Rounding is explicit. [Mixed arithmetic](#mixed-integer-and-float-arithmetic) requires proof of exact integer conversion and returns `Float`. |
| 8 | How do bit operations handle width and counts? | Ordinary masks and complement use infinite sign extension. Explicit word complement inverts all bits and preserves the word type. Ordinary shifts return `Int` and require `k >= 0`. Explicit word shifts require `0 <= k < n`, discard bits beyond the word boundary, and preserve the operand type. Logical right shift of negative values and rotation require explicit width. Rotation requires `k >= 0` and uses `k mod n`. Leading-zero count requires width. On `Int`, trailing-zero count requires a nonzero value and one-bit count requires a nonnegative value. Without the relevant proof, request checked application of that operation. |
| 9 | What do `len`, indexing, and range iteration guarantee? | Direct indexing uses `Int` and requires proof of one-based bounds for the specific collection. Otherwise request checked application of the same `@get` member. Length and termination use exact `Int` arithmetic, and negative steps start at the upper bound. Lazy iteration adds no dynamic allocations beyond equivalent `Int` arithmetic. Under `Static`, prove the memory budget before execution. Amend the accepted Range guarantee during concept review. |
| 10 | What crosses a binary, FFI, or serialization boundary? | Decoders and ABI adapters establish destination invariants. The codec or ABI determines the external layout. Preserve exact values or report failure. [Deserialization](#decoding-json-integers) distinguishes resource limits from range errors. Review unchecked FFI access and codec details separately. |
| 11 | Which guarantees apply to the embedded and high-performance strategies? | Under `Static`, ordinary exact computation requires a proven memory budget. A missing proof is a compile-time error. A fixed-workspace operation with `Result` remains a separate candidate. Keep cost promises separate from value semantics. |
| 12 | What belongs in the core, standard library, and syntax pipeline? | Put type and evaluation guarantees at the language boundary. Compare library operations and type wrappers before adding primitive operations. For each future symbol, supply the equivalent named function and its full behavior. Review any `*` or other glyph collision through the [syntax pipeline](../../../SYNTAX_PIPELINE.md). |

## Conformance probes for the design review

These are semantic discriminators. The expressions below are pseudocode.

| Probe | What the review must establish |
|---|---|
| `const b: Byte = 255` and `const b: Byte = 256` | Accept the first and reject the second at compile time. Substituting `Uint<8>` for `Byte` preserves both outcomes. |
| Compare `Int<8>(5)`, `Byte(5)` and `Int(5)` pairwise, then compare `Int<8>(-1)` with `Uint<8>(255)` | Both `===` and `==` return true for every pair of fives and false for the last pair in either operand order. |
| Compare `-0.0`, integer `0` and `0.0` pairwise, then compare integer `9007199254740993` with binary64 `9007199254740992.0` | Every pair of zeros is structurally equal. The last pair is structurally unequal in either order. |
| Check `i < x` and `x > i` for any integer `i` | Both checked forms return `Ok(true)` for positive infinity, `Ok(false)` for negative infinity and `Error(Unordered)` for NaN. Both ordinary forms accept known infinities and reject known NaN. |
| Compare the exact integers `10^10000` and `-10^10000` with each infinity in both operand orders | Both equality operators return `false` and `!=` returns `true` in every case. |
| Enter a branch guarded only by `i != x` for integer `i` and unknown `x: Float` | Accept the guard as `Bool`. Reject ordinary `i < x` inside the branch because `x` may still be NaN. |
| Reinterpret each signed minimum and unsigned maximum twice at each supported width | Recover both the original value and its static type. For `b: Byte = 255`, `as_signed(b)` yields `Int<8>(-1)` even when the result is then widened to `Int<16>`. |
| `x * x - (x - 1) * (x + 1)` for `x: Int` equal to `10^12` | Both products exceed 64 bits. Every intermediate has type `Int`, and the exact result is `1` without a cast. |
| `MAX + 1`, `MIN - 1`, `-MIN`, `abs(MIN)` | Default and explicit variants, diagnostics in required constant contexts, and invariant runtime behavior across strategies. |
| Typed `(MAX + 1) - 1` versus typed `MAX + (1 - 1)` | Whether reassociation removes a failure. Optional folding preserves the observable failure and its position relative to earlier effects. |
| `(-7, 3)`, `(7, -3)`, `(MIN, -1)`, `(1, 0)` as division operands | Quotient and remainder signs, exact reconstruction in mathematical integers when both exist, and the failure contract for each operation. |
| `-9223372036854775808`, `9223372036854775808`, and a decimal value one above a small destination type's maximum | Signed minimum, default-type representability, contextual typing, and explicit conversions. |
| Convert `-1` to unsigned, combine differently typed signed and unsigned variables, convert `2^53 + 1` to binary64 | Distinct expectations for failure, truncation and rounding, including generic and mixed-type code. |
| Shift with counts `-1`, `0`, `width - 1`, `width`, and `width + 1` | Count validation, sign extension, and handling of discarded bits. |
| Traverse a singleton, then take three values from the full signed 64-bit range in descending order | Stop at the singleton endpoint. The prefix requires no preliminary length computation. A separate length query on the full range yields the exact `Int` value `2^64`. |
| Pass `1..5` and a range with multiword bounds to the same generic consumer requiring `IntoIterator<Int>` | Both satisfy the trait bound. If a `Static` traversal lacks a proven budget, diagnose the missing resource proof separately from trait resolution. |
| Decode a fixed-width field | Verify width, sign and byte order against the codec contract. |
| Encode both signs of `2^53 - 1`, `2^53` and `2^53 + 1` in the same field | `SafeNumber` accepts only the first magnitude. `DecimalString` preserves all six values as strings. `ExactNumber` preserves all six as numbers for an exact receiver. |
| Decode `2.55e2` and `2.56e2` into `Uint<8>` with either number mode | Accept 255. Reject 256 at the destination boundary even though it is integral and inside the interoperable range. |

Compare these cases on 32-bit and 64-bit targets and under every supported
optimization profile. Benchmark a collection counter loop, a binary decode
path, and arithmetic that crosses the fixed-width boundary. Capture generated
checks, allocations, and runtime cost. These are review criteria for a future
prototype.

## Decision Pipeline and review dependencies

The [Decision Pipeline entry](../../../gates/DECISION_LOG.md#entry-integer-semantics-decision-pipeline)
records all ten answers. The [language design gate](../../../gates/_language-design.md)
remains open. Reconcile the accepted rules for [literal inference](#integer-literals-in-generic-calls)
(C-005), [constrained construction](#constrained-type-construction) (C-008),
[mixed equality](#structural-equality-with-finite-float-values) (EDR-017),
indexing, views and ranges before formal acceptance.

### Separate reviews

Keep the following work outside the integer decision queue. Reopen an
integer decision only when a dependent contract changes an observable
value, a proof obligation, a failure outcome or a resource guarantee.

- [Serialization](../important/DERIVE_SERIALIZATION.md#deserialization-errors)
  owns codec errors and parsing and formatting budgets. Review unchecked
  FFI construction against [C-010](../../../../what/CONFLICT_REGISTRY.md#open-conflicts)
  and [EDR-077](../../../decision_records/architecture/EDR-077-reject-dynamic-typing.md)
  before exposing it. The adapter must establish the destination invariant.
- [Natural numbers](../important/NATURAL_NUMBERS.md), [non-integer numbers](NON_INTEGER_NUMBERS.md)
  and [key equality and hashing](NON_INTEGER_NUMBERS.md#equality-and-hashing-for-collection-keys)
  own their wider type and library contracts.
- [Allocation failure](ALLOCATION_FAILURE_BOUNDARY.md) and [effects](EFFECT_FOOTPRINT.md)
  own resource failure handling and effect propagation. Keep concrete
  spellings in the [syntax queue](../../../syntax/README.md#decision-queue).

### Indexing compatibility

Preserve one-based positions and the equivalence `a[i] = a@get(i)` from
[EDR-082](../../../decision_records/architecture/EDR-082-1-based-indexing.md).
Use [one indexing contract](CHECKED_APPLICATION.md#one-indexing-contract)
for ordinary and checked access through either spelling. Ordinary scalar
access requires proof that `i` is in `1..len(a)` for the same collection
at access. Checked application of `@get` tests the same collection state
it accesses. Success preserves the access mode and lifetime of the result.
Both lower- and upper-bound failures return `IndexOutOfBounds` carrying
the requested index and the length used for the check. No public
`try_get` is needed.

For the same index and collection, an operation guaranteed to preserve
or increase the length preserves the bounds proof. If the collection
may shrink, including through an alias, the upper bound must be proved
again against the current length. The lower bound remains valid for an
unchanged index. A loop over an earlier `1..len(a)` alone cannot justify
access after a possible shrink. A valid position guarantees neither the
identity of its element nor the lifetime of an existing view.

**Admission and program invariants (option C) — LOCKED in this hypothesis.**
For an operation with a recoverable input condition, ordinary application
requires a static diagnostic if the condition is false or unproven.
Checked application returns a typed domain error if the condition fails.
Neither outcome triggers `PROGRAM_ERROR`. A program that violates an
invariant it has already established incurs `PROGRAM_ERROR`. Checked
application cannot turn this violation into a recoverable input error.

For example, a collection of length five rejects index six at admission.
If a user-defined collection promises five accessible elements but its
own implementation violates that guarantee at index three, the fault
is a `PROGRAM_ERROR`. A code generation defect remains an `EXECUTION_ERROR`
under [System Error](../../../../what/concepts/SYSTEM_ERROR.md#the-system_error-family).
Clarify the out-of-bounds example in
[EDR-089](../../../decision_records/architecture/EDR-089-system-error-taxonomy.md)
during compatibility review.

For [Slice](../../../../what/concepts/SLICE.md), only selected positions
must be in bounds. For a contiguous inclusive slice, both `items[a..b]`
and `items@get(a..b)` require proof of `b < a` or
`1 <= a <= b <= len(items)`. Every empty range yields an empty slice,
even when both endpoints lie outside the collection. No element address
is computed from an out-of-bounds endpoint. For five elements,
`items[100..99]` is empty and `items[100..100]` fails the bounds condition.

Checked application of the range form of `@get` returns a `Result` for
both spellings. Success preserves the access mode and view lifetime.
An empty range succeeds with an empty slice. If any selected position is
out of bounds, the operation returns `SliceOutOfBounds` with the original
`requested: Range<Int>` and the `length: Int` used for the check. It never
clips the requested range.

**Span bounds across strategies (option C) — LOCKED in this hypothesis.**
Given `items = [10, 20, 30, 40, 50]` and `view = items[2..4]` in
pseudocode, `view[1]` selects 20 and `view[3]` selects 40. Ordinary
`view[4]` is rejected. Checked access at position four reports
`IndexOutOfBounds` with index 4 and length 3, even though `items[4]` exists.

Every strategy and build mode must enforce the bounds of the specific
[Span](../../../../what/concepts/SPAN.md) being accessed. Apply the same
one-based indexing and slicing rules to the view and its subviews.
Ordinary access requires proof. Checked access must deliver the declared
`Result` in every build. The compiler may remove a provably redundant
check if it preserves the result type, value or error payload, evaluation
order and observable effects. A build setting alone cannot authorize
unchecked access.

**Span borrow duration (option C) — LOCKED in this hypothesis.**
In v0.1, a `Span` borrows the entire source collection. The following
independent pseudocode cases assume a mutable collection with at least
three elements, no other borrows and an `inspect` call that retains no view.

```text
let view = items[1..3]
inspect(view)
items.clear()             // Reject while the named view is in scope
```

```text
inspect(items[1..3])
items.clear()             // Accept after the temporary borrow ends
```

Follow the [ownership rules](OWNERSHIP_BORROW_SCOPES.md). A named view
restricts conflicting access through the end of its binding's lexical
scope, including cleanup. A shorter enclosing block can release the
borrow earlier. Release a temporary borrow when the operation using it
finishes only if the compiler proves that no dependency survives.
A returned subview, stored alias or capture carries the dependency forward.
Defer release at last use via non-lexical lifetimes (NLL) beyond v0.1.

A shared view permits shared reads. A mutable view requires exclusive
access. Neither permits mutation through the source while the borrow is
active, even if the length cannot decrease. Analysis of disjoint regions
remains a separate extension.

Apply the same rules to [checked borrowed results](CHECKED_APPLICATION.md#borrowed-results).
A stored `Result` retains the restrictions of a possible view. After a
consuming match, a named `Ok(view)` binding borrows through its arm's
scope. An independent `SliceOutOfBounds` payload carries no such borrow.

**Compatibility probes.** For a five-element integer array, compare the
following pseudocode pairs under both expectations.

| Equivalent expressions | Ordinary | Exact checked expectation |
|---|---|---|
| `a[0]`, `a@get(0)` | Reject | `Result<Int, IndexOutOfBounds>` carries index 0 and length 5 |
| `a[100..99]`, `a@get(100..99)` | Empty view | `Result<Span<Int>, SliceOutOfBounds>` carries an empty view |
| `a[100..100]`, `a@get(100..100)` | Reject | `Result<Span<Int>, SliceOutOfBounds>` carries the requested range and length 5 |

Check proof stability after replacement, append and possible shrinkage
when no view is live. At compatibility review, reconcile the debug and
release-safe requirements in
[EDR-064](../../../decision_records/architecture/EDR-064-span.md)
with the guarantee above. Revise the unchecked release-unsafe wording and
zero-based access examples in the Span concept as part of that review.
Verify that binding the view inside a smaller block permits clearing the
collection after the block if no dependency escapes. Binding only the
independent integer returned by `len(items[1..3])` also permits clearing it.

### Range compatibility

**Amendment plan (option C) — LOCKED in this hypothesis.** Plan one
architecture EDR titled *Range and Streaming Iteration Guarantees*,
separate from the Integer Semantics EDR. The two allocation guarantees
share the same comparison with a direct loop, so reviewers can evaluate
them together while keeping each guarantee on its owning contract.

- Amend [EDR-083](../../../decision_records/architecture/EDR-083-range.md)
  for step admission, traversal direction, exact length and stopping,
  traversal without a preliminary length query, and the allocation
  guarantee for `Range<Int>`.
- Amend [EDR-022](../../../decision_records/architecture/EDR-022-iterator-protocol.md#compliance)
  compliance item 4 for standard streaming combinators across strategies.
  Preserve `IntoIterator<T>` and `next() -> Option<T>`. The general
  iterator protocol imposes no per-element cost bound.

File the amendment only after review and
[human sign-off](../../../process/DECISION_PROCESS.md#guiding-rules).
The existing records remain authoritative until amended.

Preserve the lazy inclusive descriptor, the `range(a, b)` equivalent,
and unconditional conformance to `IntoIterator<Int>`.
Add exact cardinality and stopping rules to the accepted Range model.
Pin negative stepping to the upper endpoint when the step does not divide
the span. Verify that ordinary `(1..0).step(0)` is rejected and the same
expression with exact expected type `Result<Range<Int>, ZeroStep>`
returns `Error(ZeroStep)` even if the range is never consumed.

The [EDR-022 amendment](../../../decision_records/architecture/EDR-022-iterator-protocol.md#amendments)
delegates range semantics to EDR-083 and retains the iterator traits,
`for` expansion and combinators in the protocol. Reconcile the absolute
no-heap guarantees in [Range](../../../../what/concepts/RANGE.md)
and [Iterator Protocol](../../../../what/concepts/ITERATOR_PROTOCOL.md)
with the allocation guarantee relative to `Int` arithmetic. Keep the
guarantee in Range and refer to it from Iterator Protocol.

For [standard combinators](../../../../what/concepts/ITERATOR_PROTOCOL.md#standard-combinators-stdlib),
check the allocation guarantee against the
[execution model](../../../../what/EXECUTION_MODEL.md#language-guarantees).
Test both a chain with no intermediate buffers but a separately allocated
adapter and a chain whose callback allocates in the equivalent direct loop.
Only the former introduces an extra allocation.

**Separate effects review.** Test how a [generic consumer](ALLOCATION_FAILURE_BOUNDARY.md#open-questions-and-review-cases)
can use the visible contracts to determine the
[`alloc` effect](EFFECT_FOOTPRINT.md#dynamic-allocation) for each of
`@iter()` and `@next()`. Valid bounds and a nonzero step alone cannot
guarantee available storage when a consumer requests the next element.

Design probes: an empty range has length zero; `(1..6).step(-2)` yields
`6, 4, 2` with length three; bounds `-2^63` through `2^63 - 1` have exact
cardinality `2^64`. No next element is computed past the terminal bound.
For an already supplied upper bound, compare the first three values of
`1..upper` with and without a separate length query. Traversal alone
must incur no allocation or failure solely to compute the unused length.
Compare allocations with the direct loop for `1..100`, six consecutive
values starting at `10^100`, and a traversal that crosses the inline
integer limit. Check retained values and the `Static` budget separately.
