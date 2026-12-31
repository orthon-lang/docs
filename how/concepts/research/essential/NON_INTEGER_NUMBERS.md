# Non-Integer Numeric Semantics

> **Status: RESEARCH HYPOTHESIS** · Essential tier · Candidate contracts for review

## Problem and working hypothesis

A sensor average needs bounded storage and predictable rounding. An invoice needs the decimal amount entered by the user and an explicit rule for rounding tax. A recipe scaled by one third needs an exact ratio until the final measurement. These are different promises even when the input digits look identical.

| Representative use | Candidate default or explicit choice | Observable result (mathematical notation) |
|---|---|---|
| Average measurements | Infer binary64 Float for unconstrained fractional literals. Round each basic operation to nearest, ties to even. | The nearest binary64 values to 0.1 and 0.2 add to the binary64 value just above the nearest one to 0.3. |
| Calculate an invoice | Construct Decimal directly from decimal digits. Add and multiply finite decimals exactly within resource limits. Supply scale and rounding at settlement. | Quantizing 2.675 to hundredths gives 2.68 with ties to even. Rounding each line can differ from rounding the total. |
| Scale or apportion a quantity | Construct a finite Rational from integer components and reduce it. Choose the output domain when rounding becomes necessary. | Three exact thirds sum to one. Two equal shares of one cent still require a settlement rule. |

Start with one default fractional scalar, Float. Evaluate Decimal and Rational as standard library value types with named constructors and operations. This preserves the existing Float base type and keeps everyday measurement code short. Each explicit constructor buys a distinct guarantee. Reconsider this boundary if exact decimal input requires repeated parsing in ordinary application code, or exact fractional results regularly cross generic APIs. The examples establish design coverage. Their relative frequency needs workload evidence.

## Standards and scope

| Reference | Consequence for Orthon |
|---|---|
| IEEE 754-2019, internationally published as ISO/IEC 60559:2020 | Distinguish a format from a language binding. The five basic formats are binary32/64/128 and decimal64/128. Binary16 and decimal32 are interchange formats. Binary256 follows the wider binary interchange formula. Selecting binary64 leaves choices about exception reporting, expression evaluation, and library functions. IEEE 754-2008 superseded the older radix-independent IEEE 854. [ISO publication](https://www.iso.org/standard/80985.html), [IEEE 754, clauses 3–4 and Tables 3.5–3.6](https://rtrb.org/FileTransfer/IEEE%20754-2019.pdf) |
| IEEE 1788-2015 | Interval operations enclose a set of possible results. Outward rounding can preserve containment when endpoints are floating point. Consider an interval library for uncertainty or verified bounds. [IEEE 1788](https://standards.ieee.org/ieee/1788/4431/) |
| IEEE P3109 | The draft covers compact ML formats, including configurable domains, conversions, and saturation. A future tensor or interchange API can specify a concrete format and accumulator independently. [IEEE project](https://standards.ieee.org/ieee/3109/11165/) |
| bfloat16 | One sign bit, eight exponent bits and seven stored fraction bits trade precision for a range similar to binary32. Binary16 uses five exponent and ten fraction bits. The wider exponent reduces overflow risk but cannot guarantee finite gradients. Google's TPU documents bfloat16 multiplication with binary32 accumulation and target-specific subnormal handling. [Cloud TPU](https://cloud.google.com/tpu/docs/bfloat16) |
| Posits | Tapered precision favors values near unit magnitude. NaR represents an exceptional result. The encoding, rounding, and exceptional values require their own contract. Evaluate as an explicit alternative for a workload with a measured accuracy benefit. [Posit Standard 2022](https://posithub.org/docs/posit_standard-2.pdf) |

Decimal radix makes finite decimal fractions such as one tenth exactly representable when the coefficient and exponent fit. One third has no finite decimal expansion. Arbitrary precision, fixed scale, and IEEE decimal floating point therefore answer separate questions.

## Evidence from modern languages

| Language | Documented choice and implication |
|---|---|
| Python | Decimal constructed from text preserves the decimal input. Construction from a float preserves that binary value exactly. A decimal context controls arithmetic precision, rounding, flags and traps. Fraction also distinguishes text from float and rejects a zero denominator. The input path matters even with exact types. [Decimal](https://docs.python.org/3/library/decimal.html), [Fraction](https://docs.python.org/3/library/fractions.html) |
| OCaml | Built-in float uses double precision. Float arithmetic has separate operators such as +. and /. and the Float module supplies a total comparison including NaN. The external decimal package supplies contexts. Zarith Q uses arbitrary-size reduced components and additionally admits positive infinity, negative infinity, and undefined. This is a concrete alternative to a finite-only Rational. [Float](https://ocaml.org/manual/5.4/api/Float.html), [Decimal package](https://ocaml.org/p/decimal/latest/doc/decimal/Decimal/index.html), [Zarith Q](https://ocaml.org/p/zarith/latest/zarith/Q/index.html) |
| Java | BigDecimal stores an arbitrary-precision coefficient and a scale. Exact division rejects a nonterminating decimal expansion. Callers can request rounded division. Numerical comparison equates 1.0 and 1.00 while equals distinguishes their scales. A map key therefore needs an explicit equality contract. [BigDecimal](https://docs.oracle.com/en/java/javase/25/docs/api/java.base/java/math/BigDecimal.html) |
| C# | float and double coexist with a bounded decimal type of about 28–29 significant digits. The m suffix selects decimal at the literal. Mixing decimal with float or double requires conversion. This offers predictable storage at the cost of range and precision limits. [C# numeric types](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/floating-point-numeric-types) |
| Go | Untyped numeric constants use exact values subject to implementation limits. A typed float introduces a rounding boundary. The library supplies both rounded arbitrary-precision binary Float and exact Rat. Increasing binary precision alone cannot exactly represent one third. [Specification](https://go.dev/ref/spec#Constants), [math/big](https://pkg.go.dev/math/big) |
| Rust | f64 exposes partial comparison, total_cmp, bit conversion, and explicit fused mul_add. These give callers separate tools for numerical comparison, sorting, transport, and single-rounding evaluation. [f64](https://doc.rust-lang.org/std/primitive.f64.html) |
| Swift | An unconstrained floating literal defaults to Double. Float offers binary32, and Foundation supplies a separate Decimal type. A single inference default can coexist with explicit storage and decimal choices. [Swift language guide](https://docs.swift.org/swift-book/LanguageGuide/TheBasics.html), [Foundation Decimal](https://developer.apple.com/documentation/foundation/decimal) |
| ECMAScript | Number uses binary64. Numeric equality, SameValue and SameValueZero make different choices for NaN and signed zero. A storage encoding alone cannot specify collection-key behavior. [ECMAScript numeric types](https://tc39.es/ecma262/multipage/ecmascript-data-types-and-values.html#sec-ecmascript-language-types-number-type) |
| Zig | Runtime formats include f16 through f128 and literals use comptime_float. Destination precision and intermediate precision need separate rules for constant expressions. [Zig 0.15.2](https://ziglang.org/documentation/0.15.2/#Floats) |
| Julia | The // constructor produces normalized rational values parameterized by the integer component type. A zero denominator can express infinity, while 0//0 is invalid. Convenient ratio notation and the choice of integer representation are independent decisions. [Julia rational numbers](https://docs.julialang.org/en/v1/manual/complex-and-rational-numbers/) |

## Open decisions and alternatives

The notation below illustrates values and operations in pseudocode. All surface spellings remain open.

| Question for review | Candidate, alternatives, and discriminator |
|---|---|
| 1. What does unqualified Float promise? | Start with portable binary64. Compare binary32 for bounded devices, native precision, and mandatory explicit widths. Test whether identical source rounds identically on a small target and desktop. Require an actual ABI, memory, or throughput need for each additional width. |
| 2. How do literals acquire their type? | Retain exact source digits until conversion to the expected type, otherwise infer Float. Compare explicit named constructors from text, destination-typed literals, and suffixes. Preserve immutable singleton inference and var widening. Decide whether different spellings rounding to one Float yield one singleton. Decimal and Rational singleton types would extend the accepted scalar set. [Literal Types](../../../../what/concepts/LITERAL_TYPES.md) |
| 3. What do mixed arithmetic and division return? | [Mixed integer and Float arithmetic](INTEGER_SEMANTICS.md#mixed-integer-and-float-arithmetic) returns `Float` when the integer is provably representable exactly. Otherwise convert explicitly before the operation. [Operand types select the arithmetic](INTEGER_SEMANTICS.md#operand-types-and-expected-results). `let b: Float = 5 / 2` yields `2.0` and `5 / 2.0` yields `2.5`. Distinguish the [integer quotient](INTEGER_SEMANTICS.md#working-hypothesis), binary division, decimal division with rounding, and exact ratio construction. Test conversion of 2^53 + 1 to binary64. The [Float to Int contract](INTEGER_SEMANTICS.md#float-to-int-conversion) accepts finite integral values and maps both zeros to 0. Checked conversion reports `Inexact` for fractions and `NonFinite` for NaN or infinity. [Rounding a Float](INTEGER_SEMANTICS.md#rounding-a-float-before-integer-conversion) with `trunc`, `floor`, `ceil` or `round` returns a Float. A finite input proves that the rounded result can enter Int exactly. |
| 4. Which IEEE outcomes are observable? | Start with signed zeros, infinities, quiet NaN and gradual underflow. Compare nontrapping basic operations, a checked finite-only wrapper, and typed errors. Decide flags, signaling NaNs, payload preservation, and overflow on literal input. With nontrapping operations, 1 divided by negative zero gives negative infinity and zero divided by zero gives NaN. |
| 5. What can the compiler change? | Start with one rounding per typed basic operation, including during constant folding. Explicit fused multiply-add permits one rounding for the combined operation. Compare an explicit relaxed API for reassociation or flush-to-zero. Specify separately which transcendental functions promise bitwise reproducibility or an error bound. [Optimization Model](../../../../what/OPTIMIZATION_MODEL.md) |
| 6. Which comparisons can back keys and sorting? | [Mixed comparisons with finite Float values](INTEGER_SEMANTICS.md#comparing-integers-with-finite-float-values) use exact values. [Structural equality](INTEGER_SEMANTICS.md#structural-equality-with-finite-float-values) equates both zeros. [Mixed ordering](INTEGER_SEMANTICS.md#ordering-integers-and-float-values) admits infinities and requires proof of `!isNaN(x)` or checked application with `Error(Unordered)` for NaN. [An integer and NaN](INTEGER_SEMANTICS.md#equality-between-an-integer-and-nan) compare unequal under both equality operators without proof or checked application. Review [equality of two NaNs](#equality-of-two-nans), matching hashes and a compatible total order. Tolerance-based comparison needs a separate named predicate. |
| 7. Which Decimal representation serves the common case? | Start with a signed arbitrary-size coefficient and decimal scale for finite values. Compare bounded scaled integers, IEEE decimal64/128, or a scale parameter in the type. Specify coefficient and scale limits and allocation failure. A fixed two-place amount is compact, but a tax rate may require more places than its settlement currency. |
| 8. When and how does Decimal round? | Prefer exact finite add, subtract and multiply. For division offer an exact fallible operation and an operation taking precision or scale and rounding mode. Compare a fixed default context and a caller-supplied context. Specify whether context crosses concurrent tasks. At scale two, ties-to-even maps 2.665 to 2.66 while ties-away gives 2.67. Decide whether inexactness is observable. |
| 9. Is decimal scale part of identity? | Compare canonical numeric values plus explicit display scale, preserved input scale, and scale-sensitive structural equality with numeric comparison. Require coherent equality and hashing, and decide whether a serialize/parse round trip must preserve the trailing zeros in 1.00. |
| 10. What is a Rational? | Start with coprime arbitrary-size signed numerator and positive denominator, zero normalized to 0/1. Reject zero denominators through a fallible constructor and division by zero through a defined failure. Compare bounded components with checked overflow and Zarith-style extended values. Test 2/-4, 0/-3, 1/0 and 0/0. |
| 11. How much work can exact arithmetic require? | Compare eager reduction, lazy reduction with canonical observation, and cross-cancellation before multiplication. A bounded implementation can overflow an intermediate even when the reduced answer fits. Define size limits, allocation errors and diagnostics for enormous exponents or denominators under each strategy. |
| 12. What does conversion preserve? | The [integer hypothesis](INTEGER_SEMANTICS.md#integer-to-float-errors-and-rounding) checks the finite range before rounding. Exact conversion distinguishes `OutOfRange` from `Inexact`. Explicit rounding selects the nearest value with ties to even. Distinguish exact conversion of the stored value, rounding to a destination, and approximation with a denominator bound. Decimal text 0.1 gives 1/10 exactly. Exact conversion of binary64 0.1 gives 3602879701896397/36028797018963968. For Rational to finite Decimal, the reduced denominator must have only 2 and 5 as prime factors and the destination must fit. |
| 13. What crosses a process or hardware boundary? | Compare a shortest round-trip Float string with a specified binary interchange encoding. Specify endianness and treatment of NaN bits. For Decimal compare a string with coefficient/scale records. For Rational compare a reduced numerator/denominator record with text. At a JSON boundary define how to carry nonfinite values and integers too large for the receiver. |
| 14. Which guarantees earn special types? | Evaluate binary16, bfloat16 and compact ML formats as explicit storage types with separate computation and accumulation types. Test intervals where a proof of enclosure matters, and posits only against a stated workload and error budget. A hardware feature alone does not establish a portable default. |

### Equality of two NaNs

Given a single stored `Float` value `x` that is NaN, consider these
comparisons in pseudocode.

```text
x === x              // true
x == x               // false
(42, x) === (42, x)  // true
```

**Option C — LOCKED in this hypothesis.** `NaN === NaN` returns `true`
for the same NaN value. Structural equality remains reflexive, including
when a compound value contains NaN. Numerical equality for `Float` returns
`false` whenever either operand is NaN, so `NaN == NaN` returns `false`.
Using one answer for both operators would sacrifice either structural
reflexivity or numerical self-inequality. The [mixed integer rule](INTEGER_SEMANTICS.md#equality-between-an-integer-and-nan)
still gives `false` for both equality operators.

**Option A — LOCKED in this hypothesis.** All NaN encodings form one
structural equivalence class. For any two NaNs `a` and `b`, `a === b`
returns `true` regardless of sign, diagnostic payload or quiet versus
signaling status. The rule applies recursively to fields, so
`(42, a) === (42, b)` also returns `true`.

Structural equality requires no physical normalization. An implementation
may retain distinct encodings and compare by classification. Bitwise
comparison would make record equality depend on diagnostic bits.
Whether an operation preserves those bits is a separate contract.

**Review dependency.** Amend the [exclusion of NaN equality](../../../decision_records/architecture/EDR-017-equality.md#compliance)
before acceptance. Numerical self-inequality breaks reflexivity. It does not by itself violate
transitivity. Reconcile the rationale in [Equality](../../../../what/concepts/EQUALITY.md#nan)
before acceptance. Also reconcile the [operator fallback](../../../../what/concepts/EQUALITY.md#model-what)
with the [glossary entry](../../../../what/GLOSSARY.md#value-equality),
which describes the reverse direction. The `Float` definition of `==`
must preserve the independent structural rule for `===`.

### Equality and hashing for collection keys

**Option C — LOCKED in this hypothesis.** Hash collections use structural
equality (`===`) on keys by default. A custom `==` on the stored type
does not change lookup. For domain-specific equivalence, the caller
explicitly selects the key used for insertion, lookup and removal.
For example, two people with the same identifier and different names
are distinct structural keys. Choosing the identifier as the key makes
both refer to the same entry.

Hash the selected key consistently with its structural equality. Equal
keys must have equal hashes under the same hashing policy. Resolve hash
collisions by comparing the keys. Using numerical `==` for lookup would
prevent retrieving even the original NaN key.

| Insert a key | Look up with | Expected result |
|---|---|---|
| A NaN | The original NaN or a different encoding | Same entry |
| `-0.0` | `0.0` | Same entry |
| A [point](../../../../what/concepts/DATACLASSES.md) containing NaN | A point differing only in NaN payload | Same entry |
| An integer | A structurally unequal integer with the same hash | No match for the inserted key |

**Open for collection review.** [Generic bounds](../../../../what/concepts/GENERICS.md)
make `==` and hashing available through `Eq` and `Hash`. How should the
library express and enforce a hash compatible with the selected key's
`===`, including for derived and user-defined implementations?

## Implementation alternatives and review evidence

| Domain | Candidate implementations | Acceptance probe |
|---|---|---|
| Float | Native binary64 instructions, or a software implementation on a target without compliant hardware. Use wider temporaries only when rounding at each required boundary is preserved. | With binary64 inputs a = 1 + 2^-27, b = 1 - 2^-27, separate multiply then subtract one gives zero, while fused evaluation gives -2^-54. Also test half the smallest normal value and reciprocals of both zeros. |
| Decimal | Scaled machine integer for bounded workloads, small inline coefficients with growth, or IEEE decimal hardware/software for a bounded decimal contract. | Compare exact 1/8 with nonterminating 1/3. Quantize two separate amounts of 0.005 to cents and compare with rounding their sum. Record peak allocation and behavior at coefficient and scale limits. |
| Rational | Two bounded integers with checked arithmetic, arbitrary-size components, or small components with transparent growth. Canonical reduction can occur eagerly or before equality, hashing, and export. | Multiply (M/2) by (2/M) for a large odd M. The exact result is one. Detect spurious intermediate overflow and measure normalization cost on repeated additions with coprime denominators. |

## Decision pipeline and gate

Questions 1–3 of the [Decision Pipeline](../../../process/DECISION_PIPELINE.md) identify one existing scalar needing a value contract and two composable library candidates. Typed literals and evaluation need language rules. Decimal and Rational can use existing data composition, functions and fallible results. Questions 4–7 favor explicit changes of number domain, named operations and a shared generic call mechanism. No new operator is required to test the hypothesis.

For questions 8–10, representation and check elimination belong to strategies when values, failure and rounding are preserved. Compatibility depends on literal inference, equality and integer division. Review Float first, then Decimal and Rational against the cases above. The [language design gate](../../../gates/_language-design.md) remains open. Compare constant and runtime results across targets, exercise map keys and FFI round trips, and measure exact arithmetic under static and allocating strategies before accepting placement or cost guarantees.
