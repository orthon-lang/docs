# Natural Numbers

> **Status: RESEARCH HYPOTHESIS** · 2026-12-19 · Important tier
> **Working hypothesis review: CLOSED.** The author confirmed the conclusions below.
>
> Use the [concept template](../../../templates/_concept.md) for formal review.

## Problem

**Concept Design Review, step 1: LOCKED.** Programmers need to check
nonnegativity once and preserve that guarantee while storing or passing
the validated value.

For example, a retry budget read from configuration accepts zero and
rejects negative values. If the validated budget is stored as an `Int`,
its type does not carry that guarantee to the scheduler and the retry
executor. Each consumer must rely on an agreement or establish the
condition again.

## Working hypothesis

Separate computational efficiency from logical guarantees. Choose the
representation and arithmetic for the computation. Express nonnegativity
at a function boundary when it describes that function's result, or in the
type when the guarantee must travel with the value.

Provide `Nat` as a standard-library type over `Int`. Its values include zero
and are nonnegative in every build. Construction from an `Int` must preserve
this guarantee, including when contract checks are elided. If `Int` has
arbitrary precision, `Nat` has no fixed upper bound. The `Int` value model
remains open.

Use `Int` for the return type of `len`, with the postcondition
`ensures result >= 0` on its named result. Keep the nonnegativity guarantee
on the function boundary and use the ordinary `Int` representation and
arithmetic for the returned value. For example, `len(a) - len(b)` can be
negative, and `len(empty_list) - 1` evaluates to `-1`. If `len` returned
`Nat`, subtraction would need a contract for results outside its domain,
such as returning `Int` or reporting failure. A fixed-width unsigned type
with wrapping arithmetic would instead wrap at zero.

The [contract](../../../../what/concepts/CONTRACTS.md) gives an analyzer a
fact to use after a call where it can track the value. Static proof can
eliminate a check when available. The hypothesis requires neither a solver
nor general propagation of predicates through fields, containers, and
higher-order signatures. An ordinary `Int` type does not carry that fact
by itself.

Use library `Nat` where the guarantee should travel with the value. An
account balance field of type `Nat`, where overdrafts are forbidden,
expresses nonnegativity for every reader. `List<Nat>` expresses the same
guarantee for each element. A public API that accepts a `Nat` limit can
rely on validation when that value was constructed. Construction from an
arbitrary `Int` must enforce the invariant even in builds that elide
ordinary contract checks. This does not require static refinement types
or a particular storage layout.

### API selection

Use `Nat` for a reusable quantity when zero is valid, negative values
have no meaning, and consumers need the nonnegativity guarantee. Buffer
capacities, retry budgets, and increments of a monotonic counter are
candidate examples. Validate raw `Int` input at construction so that
downstream consumers can rely on the type. Use `Int` for signed offsets,
coordinates, and differences when negative values carry meaning. An
absolute offset may use `Nat` when zero is valid and consumers need the
nonnegativity guarantee.

Use a more specific contract when the domain also requires a unit, a
positive minimum, a finite maximum, or a bound tied to another value.
For example, a timeout needs a duration unit, a port needs a finite
maximum, and a one-based index must be positive and within the bounds of
its collection. A nonnegative buffer capacity also does not guarantee
that allocation will succeed.

### Call-site comparison

| Expression | `len` returns `Int` with a postcondition | `len` returns `Nat` |
|---|---|---|
| `take(len(items))` | The documented `take` parameter is `Int`. No conversion is needed. If `take` requires nonnegativity and the analyzer proves it from `len`'s postcondition, the check can be elided. | The documented `take(Int)` needs a lossless conversion. A hypothetical `take(Nat)` accepts the result directly and can rely on the type invariant for nonnegativity. |
| `1..len(items)` | Both bounds are `Int`. An empty collection gives `1..0`, an empty range. General bounds may be negative, so this call needs no sign check. | The upper bound needs a lossless conversion to `Int`. A general conversion rule could make it implicit. There is no sign check to remove. |

See [Composable Collection Operations](../../../../what/concepts/COMPOSABLE_COLLECTION_OPS.md)
for the current `take` signature and [Range](../../../../what/concepts/RANGE.md)
for range bounds. If `Int` has fixed width, the handling of range
cardinalities that exceed its maximum remains open. `Nat` over the same
`Int` has the same upper bound.

### Explicit conversions

`Nat` has no literal form in this hypothesis. An ordinary decimal integer
literal such as `3` has `Int` as its base type. An expected type of `Nat`
does not introduce an implicit conversion. The candidate call `Nat(3)`
uses the same explicit conversion and result type as `Nat(i)` for an
`Int` variable.

Both conversions are explicit. Conversion from `Int` to `Nat` returns
`Result<Nat, NegativeInput>`. It preserves zero and positive inputs and
returns `NegativeInput` for negative inputs in every build. Conversion
from `Nat` to `Int` always succeeds and preserves the value exactly.

The following call forms are candidates for syntax review. Here `i` has
type `Int` and `n` has type `Nat`. Each form in a row has the same
proposed contract.

| Direction | Preferred form | Alternative form | Result type |
|---|---|---|---|
| `Int` to `Nat` | `Nat(i)` | `Int.toNat(i)` | `Result<Nat, NegativeInput>` |
| `Nat` to `Int` | `Int(n)` | `n.toInt()` | `Int` |

[Constrained Types](../../../../what/concepts/CONSTRAINED_TYPES.md)
provides a precedent for calling a type through `Callable`. The
[agreed syntax review direction](../../../syntax/CONFORMANCE_SYNTAX.md#type-call-result)
takes the type of `Nat(i)` from the selected `call` signature, which may
declare `Result<Nat, NegativeInput>`.

### Addition and multiplication

For two `Nat` operands, `a + b` and `a * b` return `Nat` on success.
Their exact mathematical results are nonnegative. With arbitrary-precision
`Int`, neither operation has a fixed-width overflow boundary. With
fixed-width `Int`, both operations inherit the overflow rules of `Int`.
The fixed-width overflow contract remains part of the
[Integer Semantics](../essential/INTEGER_SEMANTICS.md) review.

### Integer division and remainder

Integer division and remainder of two `Nat` operands return `Nat` on
success. With a nonzero divisor, both results are nonnegative and fit in
the same domain as the dividend. With a zero divisor, both operations
inherit the corresponding `Int` rules, including when the dividend is
zero. The failure contract remains part of the integer semantics review.

### Subtraction

For two `Nat` operands, `a - b` returns the exact difference as `Int`.
For example, subtracting `5` from `3` yields the `Int` value `-2`.

The checked operation `sub(a, b)` returns
`Result<Nat, NegativeResult>`. It returns the exact difference as a `Nat`
when `a >= b`, including zero when the operands are equal. It returns
`NegativeResult` when `a < b`. This behavior holds in every build.

Static proof of `a >= b` may remove the runtime check. The declared result
type remains `Result<Nat, NegativeResult>`, including when both operands
are known at compile time.

The named equivalent of `a - b` is `difference(a, b)`. It returns the
same exact `Int` result. `difference` and `sub` are distinct functions.
Neither the expected result type nor a surrounding context selects between
them. The `operators` namespace contains named equivalents of operators,
including arithmetic operators used with literal operands.
`operators.difference(a, b)` illustrates a qualified call. The spelling
of qualified calls remains open for syntax review.

### Value bounds and storage

Keep `Nat` in the standard library. Nonnegativity alone gives no finite
upper bound when the underlying `Int` has arbitrary precision. Fixed-width
integer domains and provable finite ranges can bound values and arithmetic
intermediates. Physical layout, packing, and allocation are separate
implementation concerns. An arbitrary-precision value may fit inline, and
larger values may require additional storage. The value model does not
mandate heap allocation for each value.

Nonnegativity can help prove bounds, but Orthon's one-based indexing still
requires both `index >= 1` and `index <= len(items)`. A `Nat` alone does
not discharge either condition.

## Alternatives

**Concept Design Review, step 2: LOCKED.** The author selected candidate C.

Ada provides a predefined `Natural` subtype of its bounded `Integer`.
OCaml module signatures can hide the representation of an abstract
type, allowing a module to expose checked construction separately from
the underlying representation. See the [Ada Reference Manual](https://www.adaic.org/resources/add_content/standards/12rm/html/RM-A-1.html)
and the [OCaml manual](https://ocaml.org/manual/5.2/modtypes.html).

| Candidate | Design principles | Minimality | Orthogonality | LLM generability (design assessment) |
|---|---|---|---|---|
| A. Core `Nat` | The invariant is explicit. Core specialization needs justification. | Adds a core numeric type and its rules. | Requires core integration with arithmetic and conversions. | The type is visible in signatures. Numeric rules must also be known. |
| B. Shorthand for a nonnegative nominal type | Composes if it expands to an encapsulated type and checked construction. | Adds a declaration form; each declaration still creates its own type. | Reuses general mechanisms; separate nominal types need adapters. | Each declaration can expose the guarantee. Generated code must use the correct domain type. |
| C. Shared standard-library `Nat` | Explicit conversions and an invariant enforced in every build. | Adds one reusable library type. | Composes with fields, containers, and signatures through ordinary typing. | Shared signatures expose `Nat` and the fallible conversion. |
| D. Keep `Int` with local contracts or checks | Simple for local arithmetic; the type carries no nonnegativity guarantee. | Adds no API or type. | Uses existing arithmetic and contracts. | Consumers must find or reconstruct the guarantee outside the signature. |
| E. Define domain-specific types with existing mechanisms | Expresses richer domain invariants. | Each domain maintains its own type and validation. | Independent types deliberately distinguish domains; reuse requires adapters. | Domain names and typed construction expose specific requirements. |
| **Selection: C** | **One shared guarantee for independent consumers.** | **Library scope.** | **Existing type and conversion mechanisms.** | **Explicit invariant and failure boundary.** |

`Nat<n>` is outside this hypothesis. Fixed-width unsigned integers are
reviewed separately in [Integer Semantics](../essential/INTEGER_SEMANTICS.md).

## Minimal solution

**Concept Design Review, step 3: LOCKED.** Combine local `Int` contracts
(D) and constrained declarations (B) to realize [selection C](#alternatives).
Provide one explicitly imported nominal library type with an encapsulated
immutable `Int`. Its domain is the nonnegative values representable by
`Int`, including zero. Explicit conversion from any `Int` returns
`Result<Nat, NegativeInput>` and validates the input in every build.
Explicit conversion back returns the exact original value as `Int`.
Every path that produces a `Nat` preserves the invariant.

These operations suffice to carry the guarantee through fields,
containers, and API signatures. The arithmetic contracts in the working
hypothesis compose with the same representation and invariant. Their
overflow and zero-divisor rules depend on Integer Semantics. Existing
`Int` signatures and literal typing are preserved. Call spellings remain
in syntax review.

### Combining local contracts and constrained declarations

Use ordinary `Int` and local contracts for intermediate arithmetic, as
with `len()`. A general constrained-type declaration could define the
shared library `Nat` and independent domain types such as `Port`.
The existing [Constrained Types model](../../../../what/concepts/CONSTRAINED_TYPES.md)
defines nominal types and permits its checks to be elided by the
Contract Enforcement Policy. Its default construction returns the
constrained type directly.

A shorthand for `Nat` is equivalent to the explicit library definition
only if it preserves encapsulation, immutable storage, and validation
on every construction path in every build. The declared conversion
types remain `Int -> Result<Nat, NegativeInput>` and `Nat -> Int`.
These are requirements for the shorthand. The existing declaration model
needs to demonstrate that it can meet them through ordinary composition.
The [constrained-type spelling](../../../syntax/CONSTRAINED_TYPE_SYNTAX.md)
remains in syntax review.

## Principle check

**Concept Design Review, step 4: LOCKED.** A constrained declaration is
suitable if it preserves the entire `Nat` contract through ordinary
composition without a `Nat`-specific rule. See the
[Design Principles](../../../DESIGN_PRINCIPLES.md).

| Principle | Assessment | Rationale |
|---|---|---|
| Minimal Core and Orthogonality | Pass for the library contract; declaration mechanism open | The invariant composes from ordinary types, visibility, branching, and `Result`. A general constrained declaration must expand to that behavior without a `Nat`-specific rule. Local `Int` contracts and nominal types compose at different boundaries. |
| Data Is Immutable by Default | Pass | The encapsulated immutable `Int` preserves the verified value after construction. |
| Explicitness | Pass | Both conversions are explicit. The conversion from `Int` exposes negative-input failure in `Result`. |
| Semantics Before Optimization | Pass for the library contract | All builds preserve the invariant and result contracts. Proof may remove a redundant runtime check. Contract policy elision cannot remove observable validation. |
| Named Before Symbolic and Principle of Least Astonishment | Pass for subtraction | `a - b` and `difference(a, b)` return the same exact `Int` difference. The separate `sub(a, b)` call selects checked subtraction. |

Surface forms remain in syntax review. Integer Semantics must establish
overflow and zero-divisor behavior compatible with the invariant. In
particular, a negative result of signed wrapping cannot become a `Nat`.

## Examples

**Concept Design Review, step 5: LOCKED.** These are semantic pseudocode
examples. The conversion and qualification spellings are candidates for
syntax review.

### Minimal and invalid use

```text
Nat(3)                 -> Ok(n) where n: Nat represents 3
Int(n)                 -> 3: Int
Nat(0)                 -> Ok(zero)
Nat(-1)                -> Error(NegativeInput)
assign 3 to a Nat      -> type error
assign Nat(3) to a Nat -> type error until the Result is handled
```

The explicit conversion alternatives `Int.toNat(i)` and `n.toInt()`
have the same contracts as `Nat(i)` and `Int(n)`, respectively.
Negative input produces the same error with contract checks disabled.

### Typical use

```text
Read the raw retry budget as Int.
Convert it to Nat and handle NegativeInput at the configuration boundary.
Store the validated value in Settings.retry_budget: Nat.
Pass that value to a retry executor that accepts a Nat budget.
```

The executor can rely on the stored value's nonnegativity. For a local
quantity such as `len(items)`, the result stays `Int` with its
postcondition and can be used directly in `take(len(items))` and
`1..len(items)`.

### Arithmetic and boundaries

```text
a, b: Nat represent 3 and 5
a - b                       -> -2: Int
operators.difference(a, b)  -> -2: Int
sub(a, b)                   -> Error(NegativeResult)
sub(b, a)                   -> Ok(Nat value 2)
sub(a, a)                   -> Ok(Nat value 0)
a + b                       -> Nat value 8
a * b                       -> Nat value 15
integer division of b by a  -> Nat value 1
remainder of b by a         -> Nat value 2
```

The type of `sub` remains `Result<Nat, NegativeResult>` when success is
provable. If `Int` has fixed width, addition of one to the largest
representable `Nat` and multiplication beyond that bound exercise the
`Int` overflow contract. Integer division and remainder with a zero
divisor exercise the corresponding `Int` failure rules. Those outcomes
are pending in [Integer Semantics](../essential/INTEGER_SEMANTICS.md).

## Tooling implications

**Concept Design Review, step 6: LOCKED.** The library contract adds no
standalone tooling requirement. It provides cases for existing tooling:

- The [language server](../../../tooling/LANGUAGE_SERVER.md) and
  [`orthon describe`](../../../tooling/ORTHON-DESCRIBE.md) expose the
  library type and the selected call's declared signature. The type name
  at the call site does not stand in for the signature's result type.
- Ordinary type diagnostics distinguish an `Int` supplied where `Nat`
  is expected from a `Result<Nat, NegativeInput>` supplied where its
  success value is expected. Static proof of a successful conversion
  preserves the declared `Result` type.
- The cases in [Examples](#examples) exercise the invariant with
  contract checks enabled and disabled. Existing testing is sufficient
  for explicit inputs. [`orthon test`](../../../tooling/ORTHON-TEST.md)
  treats automatic generation of valid constrained values as a general
  open question.

## Validation

Apply the [Decision Validation gates](../../../gates/DECISION_VALIDATION.md#gate-selection)
for a Standard Library addition. The initial assessment covers the library
contract. Syntax remains in its separate review queue.

### User Value Gate

**Verdict: Pass for the Standard Library addition.** Confirmed by the author.

**User story.** As a developer building a job runner, I want to validate a
retry budget when reading configuration so the scheduler and executor can
both use the stored value without rechecking its sign.

**User-facing change.** A shared `Nat` type makes nonnegativity visible in
settings and API signatures. A configuration loader converts the incoming
`Int` once and reports a negative value at the input boundary. See the
[typical use example](#typical-use). Retry limits occur in deployed APIs.
For example, [Kubernetes Jobs](https://kubernetes.io/docs/concepts/workloads/controllers/job/#pod-backoff-failure-policy)
expose a retry limit in their configuration.

**Trade-offs.** An ordinary `Int` is still useful within a calculation, as
with `len()`. A domain with further restrictions needs a more specific
contract. Each library could define its own nominal nonnegative type, but
independently defined types then need adapters. A shared type gives
interoperability while retaining explicit validation at entry. Existing
APIs can retain their signatures and adopt `Nat` at new boundaries.

**Derived requirements.** Provide a common opt-in type, one fallible
conversion at raw input, and lossless conversion back to `Int`. This
directly serves [Orthon's vision](../../../../why/VISION.md) of explicit
semantics and composition. The evidence supports a reusable library
contract. The example does not establish adoption or performance.

### Conceptual Simplicity Gate

**Verdict: Pass for the shared library type.** Confirmed by the author. The
[Scientific Method](../../../gates/methods/SCIENTIFIC_METHOD.md) tests
whether the invariant needs any mechanism beyond ordinary composition.

**Hypothesis.** One nominal type, an encapsulated immutable `Int`, and
two explicit conversions suffice to share nonnegativity across boundaries.
Functions, branching, `pack`, visibility, and `Result` express the
necessary behavior. A new core type or keyword would duplicate it.

**Design experiment.** Use the [retry budget example](#typical-use) and
the inputs `-1`, `0`, and `3`. Load once, store the valid budget, and
pass it to separate scheduler and executor APIs. A bare `Int` field
does not carry the invariant in its type. Separate nominal wrappers
preserve it but require an adapter. A shared `Nat` preserves it through
both APIs with one checked conversion. Removing operator notation and
declaration shorthand from this experiment preserves that result.

**Limits.** This is a document-level experiment. Equivalence of the
constrained declaration remains to be demonstrated. The agreed arithmetic
contracts have separate review dependencies in Integer Semantics.

### Long-Term Maintainability Gate

**Verdict: Pass for the library contract.** Confirmed by the author. Apply
[Einstein's Method](../../../gates/methods/EINSTEIN_METHOD.md). In one
sentence, `Nat` is a shared integer type whose values are always
nonnegative.

**Evolution.** Domain types can add bounds or units independently.
Library operations can be added when they preserve existing signatures
and call resolution. An equivalent constrained declaration can replace
the explicit definition only if it preserves the public type identity,
construction behavior, and conversion signatures.

**Compatibility and deprecation.** Explicit import confines the initial
addition to consumers that choose it. After adoption, public APIs using
`Nat` depend on its type identity and error contracts. A successor can
coexist with it during migration, with the original type and signatures
kept available and explicit adapters where the domains permit them.
Changing a parameter from `Int` to `Nat` or removing an exported `Nat`
type would require the applicable
[compatibility process](../../../EVOLUTION_MODEL.md#compatibility-guarantee).

**Cost and precedent.** Maintaining this type includes preserving its
invariant, conversion results, and published arithmetic behavior. Its
maximum value and overflow behavior depend on the `Int` contract, so a
change to observable integer semantics also needs a `Nat` compatibility
check. The [Ada and OCaml precedents](#alternatives) support the bounded
subtype and encapsulated construction patterns respectively. This
assessment leaves the pending syntax and integer semantics decisions
open.

### Fitness functions and design checklist

**Review result:** The author confirmed the design-level assessment and
its open items.

This is a design-level assessment against the
[fitness catalogue](../../../architecture/FITNESS_FUNCTIONS.md) and the
[Language Design Gate](../../../gates/_language-design.md).

| Check | Result | Evidence or remaining dependency |
|---|---|---|
| Layered Isolation, Orthogonality, Emergence / Decomposability, Minimal Core | Pass for the explicit library definition | Level 3. Ordinary nominal typing, visibility, immutable storage, branching, and `Result` suffice. Equivalence of the constrained declaration remains open. |
| Data First and Explicitness | Pass for the semantic contract | Both conversions have typed data inputs and outputs. Callers choose the conversion explicitly and handle its typed error. |
| Policy Independence and Deterministic Behavior | Design contract specified; execution pending | Validation remains observable with contract checks disabled. Optimization must preserve typed outcomes. The cross-strategy run belongs to implementation validation. |
| Named Before Symbolic and Composition Surface | Partial | Subtraction has its exact named equivalent. The remaining arithmetic operator equivalents and canonical call forms need review before the inventory is complete. |
| LLM Generability | Design evidence only | The examples distinguish `Int`, `Nat`, and `Result`. Final forms and empirical generation evidence are pending. |
| Invariant Violation Detectability | See coverage below | The scenarios distinguish several boundary violations. Deferred scenarios retain explicit dependencies. |
| Cross-Reference Validity and Traceability | Checked for this review section | The proposal links the problem, alternatives, selection, and pipeline record. Final acceptance records follow convergence. |

The problem, scope, rationale, and evolution path are documented in the
review above. The recurring cost is explicit conversion at boundaries
where the guarantee is requested. The main interactions concern type
visibility, container insertion, decoding, contract policy, and integer
arithmetic. The checklist remains open for the pending items above and
for formal acceptance.

### Nyquist coverage

**Invariant.** The [working hypothesis](#working-hypothesis) states
that the values of `Nat` "include zero and are nonnegative in every
build." Validation must preserve that invariant even when ordinary
contract checks are elided. Use the
[Nyquist Validation method](../../../gates/methods/NYQUIST_VALIDATION_METHOD.md).

| Violation scenario | Discriminating observation | Design coverage |
|---|---|---|
| A negative runtime `Int` enters through the public conversion in a build with contract checks disabled. | Load `-1` from configuration and compare both policy settings. Both return `NegativeInput`. Inputs `0` and `3` succeed and convert back exactly. | Covered |
| External code bypasses construction through direct packing, or overwrites the backing field after successful construction. | Attempt to pack `-1` from a consuming module and assign `-1` through a valid value. Visibility or immutability rejects the attempts. | Covered |
| A raw negative value enters a typed field or collection, or a decoder populates the private field directly. | Inserting raw `-1: Int` into `List<Nat>` or a `Nat` field is a type error. A decoder for `Nat` must reject negative input before returning a valid field or element. | Covered at the semantic boundary; no codec behavior is assumed |
| Subtraction yields a negative value tagged as `Nat`, or proof silently changes a public result type. | For `3 - 5`, the operator and named equivalent yield `-2: Int`. Checked subtraction returns `NegativeResult`. With provably nonnegative input or difference, inspect that the declared conversion or checked-subtraction type is still `Result`. | Covered |
| Fixed-width addition or multiplication crosses the signed limit, or division or remainder receives a zero divisor. | Exercise the upper boundary and zero divisor. Check the outcome against the eventual `Int` contract and reject any outcome that exposes a negative `Nat`. | Deferred to Integer Semantics for exact outcomes |
| The constrained declaration produces a path that bypasses validation or returns a different type. | Compare expansion with the explicit definition for negative and valid runtime inputs under both contract settings. Inspect the selected conversion signature. | Deferred until the declaration mechanism has a defined expansion |

Coverage is documentary. No executable, cross-strategy test has run.
Formal convergence remains pending while those dependencies are open.

### Convergence check

**Concept Design Review, step 7: open.** Reviewed against the
[convergence criteria](../../../concept-design-review.md#7-convergence-check).

| Criterion | Status | Evidence or remaining work |
|---|---|---|
| Alternatives documented | Complete | Five candidates evaluated. The author selected the shared Level 3 library type, with local `Int` contracts and a general constrained declaration as the intended composition. |
| Library design agreed | Complete for the current scope | Nonnegativity in all builds, encapsulated immutable `Int`, explicit conversions, exact signed difference, and checked `sub`. Existing `len()` and `Range` types are preserved. |
| Validation and edge cases | Partial | The author confirmed all three required Standard Library gates and the recorded design-level fitness and Nyquist assessment. The arithmetic outcomes and constrained declaration coverage remain open. |
| Desugaring | Conditional | The Level 3 type composes directly. The chosen declaration shorthand must demonstrate equivalent validation, encapsulation, and conversion signatures independently of the Contract Enforcement Policy. |
| Semantic ambiguities resolved | Pending | [Integer Semantics](../essential/INTEGER_SEMANTICS.md#decision-questions-and-alternatives) must settle the `Int` value range, applicable overflow, and division and remainder with a zero divisor. |
| Syntax reviewed | Pending | The [Syntax Decision Queue](../../../syntax/README.md#decision-queue) covers the constrained declaration, type calls, and qualified operator calls. The named operator inventory and canonical examples also need completion. |
| Human sign-off | Pending | Seek formal author sign-off after resolving the remaining design and validation items. |

The Decision Pipeline and the confirmed Concept Design Review results
provide the record for the next review. The research hypothesis remains
the current status.

## Decision Pipeline

Follow the [Decision Pipeline](../../../process/DECISION_PIPELINE.md).

**Q1. What problem are we solving?** Confirmed. `Nat` preserves the
nonnegativity guarantee when a value is stored or passed between consumers.

**Q2. Is this a language problem or a library problem?** Confirmed.
`Nat` belongs to the standard library (Level 3). The library defines the
nonnegativity invariant on top of general language mechanisms.

**Q3. Can it be solved with existing primitives?** Confirmed. Encapsulate
the immutable `Int` representation and check nonnegativity in ordinary
control flow when constructing a `Nat`. Use `Result` to report a negative
input. This preserves the invariant in every build, including builds that
elide contract checks.

**Q4. Does it violate any Design Principle?** Confirmed. The library
semantics align with Minimal Core, Orthogonality, Explicitness, and
Semantics Before Optimization. The subtraction operator and its named
equivalent share the same contract. Surface forms remain under syntax
review.

**Q5. Does it add new semantics?** Confirmed. `Nat` adds a library
contract expressed through existing language semantics.

**Q6. Can it be expressed through composition?** Confirmed. Compose an
encapsulated immutable `Int` with functions, conditional branching,
`pack`, and `Result`.

**Q7. Can it be syntactic sugar over existing primitives?** Confirmed.
Operator forms and calls through a type name can abbreviate existing
calls while preserving their contracts. Surface forms remain under
syntax review.

**Q8. Is this an optimization rather than semantics?** Confirmed. The
invariant, result types, and errors are semantic guarantees. Removing
checks and choosing a physical representation are optimizations when
they preserve observable behavior.

**Q9. Does it affect backward compatibility?** Confirmed. `Nat` can be
introduced as an explicitly imported addition that preserves existing
signatures and call resolution.

**Q10. Is it worth adding at all?** Confirmed. Continue designing `Nat`
as an explicitly imported standard-library type. A shared type lets
independent consumers rely on nonnegativity after validation at the point
of construction.

**Outcome.** The Decision Pipeline is complete. Proceed with Level 3
library design. See the [Decision Log](../../../gates/DECISION_LOG.md#entry-natural-numbers-decision-pipeline)
for the recorded outcome.

## Follow-up work

- Complete syntax review for type calls and qualified calls to named
  operator equivalents in the [Syntax Decision Queue](../../../syntax/README.md#decision-queue).

Neither the type nor its spelling is accepted by this hypothesis.
