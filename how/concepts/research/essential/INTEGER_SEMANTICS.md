# Integer Semantics

> **Status: RESEARCH HYPOTHESIS** · 2026-12-19 · Essential tier
>
> Candidate semantics for `Int` and related integer types in Orthon v0.1.
> Use the [concept template](../../../templates/_concept.md) for formal design review.

## Problem

A counter adds a batch size, a collection exposes its length, and a binary
format carries a 32-bit unsigned field. All three use integers, but they
need different guarantees about range, failure, and representation. Define
what programmers can infer from the type and operation alone when a result
exceeds its range, crosses a type boundary, or runs on a different target.

[Data Model](DATA_MODEL.md) lists `Int` and `Byte` as candidates.
[Literal Types](../../../../what/concepts/LITERAL_TYPES.md) already uses `Int`
as a base type, and [Range](../../../../what/concepts/RANGE.md) uses `Range<Int>`.
Integer semantics is therefore foundational. This research covers the integer
value model, operations, literals, conversions, and their boundaries. Operator
spelling, general floating-point semantics, and full ABI design are separate
review topics.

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
2. In the candidate notation `Int<n>`, the compile-time width parameter
   constrains the admissible range. For two operands of that type, `a + b`
   returns their exact sum as `Int`. Apply the destination range at entry
   through construction, assignment, argument passing, or return. An
   ordinary entry requires static proof of fit. Otherwise, use an explicit
   fallible conversion returning `Result`; an ordinary assignment never
   inserts a trapping runtime check. An out-of-range value required as a
   constant of the destination type is a compile-time error. Optimization
   does not change these rules. Wrapping and saturation require explicit
   contracts. The conversion spelling and error payload remain open.
   For assignment, arguments, and return, a direct transition between
   integer types is value-preserving and requires inclusion of the proven
   source value set in the destination range. The source set can come
   from the declared type or a valid flow refinement. Without that proof,
   use an explicit fallible conversion returning `Result`. This rule
   alone establishes neither general subtyping nor operator promotion.
3. Preserve singleton literal types and the accepted `var` widening rule.
   Without a specific expected type, an integer literal has `Int` as its
   base type. An unambiguous expected `Int<n>` admits the literal directly
   when its exact value fits. Check the signed value at entry, so the
   magnitude of a signed minimum can exceed the positive maximum. For an
   exact arithmetic expression, check the resulting value at the destination
   boundary. Overload resolution, generic defaulting, and mixed-type
   conversions remain separate questions.
4. For nonzero divisors, integer `/` truncates the quotient toward zero
   and `%` returns the paired remainder. Both results are `Int`.
   The explicit operation `div_rem_euclid` returns an `Int` pair whose
   remainder is nonnegative and strictly less than the absolute divisor.
   Both pairs satisfy `a = b * q + r`. A nonzero truncating remainder
   has the sign of the dividend. Consider `Nat` separately. Both `/` and
   `%` require static proof of a nonzero divisor. Without proof, use an
   explicit fallible operation returning `Result`. A known zero divisor
   in either ordinary operator is a compile-time error. A public `NonZero`
   type remains open. Dividing a bounded signed minimum by minus one
   returns the exact `Int` quotient and a zero remainder. Lowering must
   preserve these results even when a machine-width quotient would overflow.
   Destination fit is checked separately on entry to a bounded type.
5. Specify value semantics before lowering. Fixed-width arithmetic can lower
   to native operations with overflow flags, wider temporaries with bounds
   checks, or software routines. Checks can be removed where proven redundant.
   Across all strategies, preserve the result and any observable failure.

### Open questions on width and signedness

The author confirmed widths 8, 16, 32, and 64 as sufficient for v0.1
research scope. Signedness and physical layout remain open.
For an unsigned domain of width n, the candidate range is 0 through 2^n - 1.
Use `Uint<n>` as the working spelling, with `Nat<n>` as the primary
alternative. Whether a bare `Nat` belongs in the language is a separate
[research hypothesis](../important/NATURAL_NUMBERS.md). Other alternatives
include a sign argument, an explicit range constraint, and a pair such as
`Int<0, 8>`, whose parameter meanings would need definition.
Determine whether a width implies any storage guarantee
and whether a binary field needs a separate layout declaration.

### Dialectical synthesis and its limit

Ordinary calculations need exact results without a programmer-selected
intermediate width. Resource-constrained programs and binary interfaces
need explicit bounds. The hypothesis reconciles these needs by keeping
arithmetic exact and letting a destination type constrain admission.
The compiler can infer representation widths from input bounds. Failed
admission through a fallible conversion is handled in the program. Static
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
bounds. When the compiler cannot prove fit, an explicit fallible
conversion returning `Result` is still required. A proof of fit does not
change the declared return type of an explicit fallible conversion.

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
evidence or an explicit fallible conversion.

[Constrained Types](../../../../what/concepts/CONSTRAINED_TYPES.md) already
places the predicate at entry to a nominal type such as Age (0 through 150).
Open question: which arithmetic operations, if any, does Age expose and
what type does each return? Adding two underlying integer values yields a
range of 0 through 300. Constructing an Age from that result creates a
boundary. Decide whether any operation should itself construct an Age and
how failed construction is reported under the Contract Enforcement Policy.

With static allocation, an unknown bound requires a separate decision:
require a programmer-supplied bound, reject the operation for this target,
or specify a bounded workspace and an explicit exhaustion outcome. Silently
truncating an intermediate would change the exact arithmetic contract.

### Implementation alternatives

| Technique | Suitable when | Required evidence |
|---|---|---|
| Native operations with overflow reporting | The backend can implement the specified width directly. | Preserve the failure contract for each operation, including signed division and negation at the minimum. |
| Widen the intermediate and check the result | The backend has a wider type or can synthesize it at reasonable cost. | Prove the intermediate covers the operation. Preserve failure at each typed operation boundary. |
| Software operations over multiple machine words | A target has smaller native words than the portable integer width. | Compare latency and code size with native lowering. Verify identical boundaries and diagnostics. |
| Range analysis followed by check elimination | The compiler can prove all reached intermediates fit. | A missing proof leaves the check in place. Verify that rearrangement preserves failures and earlier effects. |
| Inline small values with expandable storage | Model B supplies an arbitrary-precision `Int`, or the library supplies an explicit big integer type. | Measure the transition out of the inline representation. Specify storage growth, exhaustion, and use under a static Allocation Policy. |

## Decision questions and alternatives

Resolve the value model and failure contract first. The remaining choices use
those two decisions as inputs. The operation names below describe candidate
contracts and do not establish surface syntax.

| Order | Question to close | Alternatives and evidence to collect |
|---|---|---|
| 1 | What range and identity does default `Int` have? | Portable signed 32 or 64, arbitrary precision, native width, or no default. Compare literal acceptance, collection length, 32-bit target cost, static allocation, and type inference. If fixed, compare alias versus nominal type. |
| 2 | Which bounded integer types belong in v0.1? | Widths 8, 16, 32, and 64 are sufficient for this scope. Decide the sign contract, whether bounded types are refinements or distinct types, and whether [Byte](BYTES.md) is an alias, a distinct scalar, or a binary library type. |
| 3 | What does each operation do outside the destination range? | Ordinary entry requires proof of fit. An out-of-range required constant is a compile-time error; a fallible conversion reports failure as `Result`. Decide the error payload and the scope of explicit wrapping, saturation, and any asserting conversion. |
| 4 | How does integer division establish a nonzero divisor? | Both ordinary operators require static proof, including flow-sensitive evidence. Use an explicit `Result` operation when no proof is available. The public `NonZero` type and fallible operation API remain open. |
| 5 | When are literals assigned a base type and checked for fit? | Preserve singleton typing and `var` widening. Default to the `Int` base type and admit an exact value into an unambiguous expected `Int<n>` when it fits. Keep overload resolution, generic fallback, and lexical forms open. |
| 6 | When can compile-time evaluation use different precision or report errors? | Exact untyped evaluation before contextual conversion, typed stepwise semantics, or a dedicated exact constant domain. Distinguish required constant evaluation from optional folding. Decide limits and diagnostics, and compare a typed `(MAX + 1) - 1` with an exact untyped expression before conversion. |
| 7 | Which conversions and comparisons are legal? | Assignment, arguments, and return allow direct integer conversion when the proven source value set fits the destination range. Otherwise require an explicit fallible conversion. Decide mixed-type arithmetic, numeric equality and ordering, overload ranking, bit reinterpretation, and integer-to-float and float-to-integer conversions separately. |
| 8 | How do bit operations handle width and counts? | Fixed-width two's complement operations only, or also an infinite two's complement view of arbitrary-precision integers. Decide signed right shift, logical right shift, lost high bits, negative counts, counts at or above width, and rotation as a library operation. Compare checked, masked, and defined large-count semantics. |
| 9 | What do `len`, indexing, and range iteration guarantee? | `Int` throughout, a distinct length or index type, a wider exact cardinality, a defined fallible operation, or a bound on observable collection lengths. Keep accepted one-based indexing. Check inclusive endpoint termination, descending steps, and `Range(MIN, MAX)` cardinality of `2^64` under model A. |
| 10 | What crosses a binary, FFI, or serialization boundary? | Explicit fixed-width types and checked adapters, target-native ABI aliases, or schema-specific wrappers. Decide byte order, signedness, layout and alignment guarantees, invalid input, parsing and formatting limits, and JSON numeric interoperability. RFC 8259 identifies a widely interoperable integer range of `[-(2^53)+1, (2^53)-1]`. [RFC 8259 §6](https://www.rfc-editor.org/rfc/rfc8259#section-6) |
| 11 | Which guarantees apply to the embedded and high-performance strategies? | Native instructions with checks, wider temporaries, software routines, or an explicit big-integer library. For model B compare heap growth, arena bounds, and compatibility with static allocation. Define cost promises separately from value semantics. |
| 12 | What belongs in the core, standard library, and syntax pipeline? | Put type and evaluation guarantees at the language boundary. Compare library operations and type wrappers before adding primitive operations. For each future symbol, supply the equivalent named function and its full behavior. Review any `*` or other glyph collision through the [syntax pipeline](../../../SYNTAX_PIPELINE.md). |

## Conformance probes for the design review

These are semantic discriminators. The expressions below are pseudocode.

| Probe | What the review must establish |
|---|---|
| `MAX + 1`, `MIN - 1`, `-MIN`, `abs(MIN)` | Default and explicit variants, diagnostics in required constant contexts, and invariant runtime behavior across strategies. |
| Typed `(MAX + 1) - 1` versus typed `MAX + (1 - 1)` | Whether reassociation removes a failure. Optional folding preserves the observable failure and its position relative to earlier effects. |
| `(-7, 3)`, `(7, -3)`, `(MIN, -1)`, `(1, 0)` as division operands | Quotient and remainder signs, exact reconstruction in mathematical integers when both exist, and the failure contract for each operation. |
| `-9223372036854775808`, `9223372036854775808`, and a decimal value one above a small destination type's maximum | Signed minimum, default-type representability, contextual typing, and explicit conversions. |
| Convert `-1` to unsigned, combine differently typed signed and unsigned variables, convert `2^53 + 1` to binary64 | Distinct expectations for failure, truncation and rounding, including generic and mixed-type code. |
| Shift with counts `-1`, `0`, `width - 1`, `width`, and `width + 1` | Count validation, sign extension, and handling of discarded bits. |
| Iterate `MAX..MAX` and a descending range ending at `MIN`, then ask for full-width range cardinality | Stop before performing an invalid successor or predecessor and define how an unrepresentable length is surfaced. |
| Decode a fixed-width field and round-trip `2^53 + 1` through a JSON boundary | Width, sign, byte order, and a documented exactness policy at external boundaries. |

Compare these cases on 32-bit and 64-bit targets and under every supported
optimization profile. Benchmark a collection counter loop, a binary decode
path, and arithmetic that crosses the fixed-width boundary. Capture generated
checks, allocations, and runtime cost. These are review criteria for a future
prototype.

## Decision Pipeline and review dependencies

| Pipeline step | Preliminary result |
|---|---|
| 1. Problem | Specify how integer values and operations behave at range and type boundaries. |
| 2. Layer | The value domain is Level 0. Typed evaluation is a language contract. Numeric utilities and codecs are candidates for the standard library. |
| 3. Existing primitives | `literal`, `function`, and `call` express creation and invocation. Their current definitions leave the integer domain and result contracts open. |
| 4. Design principles | Profile-invariant semantics and explicit conversions align with [Explicit Semantics and Named Before Symbolic](../../../DESIGN_PRINCIPLES.md#explicit-semantics). |
| 5. New semantics | Range, conversion, quotient, and overflow outcomes are observable. |
| 6. Composition | Use functions, calls, and the existing error model for named and fallible operations. Review which typed operations need compiler support at the language boundary. |
| 7. Sugar | Future operator forms, if adopted, are equivalent to named calls. |
| 8. Optimization | Native instructions, check elimination, and representation choices belong to strategies when observable behavior is preserved. See [Optimization Model](../../../../what/OPTIMIZATION_MODEL.md). |
| 9. Compatibility | Test against accepted literal typing, inclusive ranges, and one-based [Indexing](../../../../what/concepts/INDEXING.md). Changing the chosen default later can affect inference, validity, layout contracts, and serialized values. |
| 10. Scope | Carry the base type, literal fit, conversions, and arithmetic failure into v0.1 review. Defer arbitrary widths, specialized operations, and surface spellings until justified by use cases. |

The [language design gate](../../../gates/_language-design.md) remains open.
Review the failure classification, constant/runtime agreement, inclusive range
cardinality, and allocation guarantees before proposing acceptance. Compare
model A and model B using the same conformance probes and workload evidence.
