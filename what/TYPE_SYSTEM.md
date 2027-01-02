# Orthon Type System

> **Authority** — [EDR-107](../how/decision_records/process/EDR-107-type-system-reference.md)
> adopts this specification for general static admissibility across concepts.
> The [Semantic Model](SEMANTIC_MODEL.md) constrains these rules. The
> [Type Checker](../how/architecture/TYPE_CHECKER.md) enforces them.
> Only [accepted rules](#accepted-rules) backed by accepted language decisions
> are normative. Examples, proposed release scope and open conflicts carry
> no independent authority.
> The draft [Data Representation map](DATA_REPRESENTATION.md) illustrates
> these distinctions in proposed [EDR-115](../how/decision_records/process/EDR-115-data-representation-map.md).
> It introduces no type, conversion or additional acceptance criterion.

Orthon checks user operations before execution. Local context can supply a
type. A public API declares its parameter and result types. The enclosing
type supplies the declared receiver type. When the available
information is insufficient, checking stops before the submission has effects.
This applies equally to modules, scripts, prototypes and the REPL
([EDR-027](../how/decision_records/architecture/EDR-027-type-inference.md),
[EDR-105](../how/decision_records/architecture/EDR-105-static-type-checking-in-scripts-and-the-repl.md)).
The precise export of inferred error tags remains open (C-011).

## Proposed minimum for v0.1

**Agreed review baseline.** The proposed mandatory base set consists of
`Bool`, `Int`, `Float` and `String`, the four scalar domains used by
[literal types](concepts/LITERAL_TYPES.md). This is the starting set for
the review. It leaves the detailed contracts and storage choices open.

The [Char research decision](../how/concepts/research/essential/UNICODE_TEXT.md#char-as-a-constrained-type)
places `Char` in the standard library as a derived nominal constrained
type. Its Unicode scalar invariant must hold in every build. [EDR-080](../how/decision_records/architecture/EDR-080-constrained-types.md#key-semantic-rules) supplies that construction guarantee.

### Type formation and data representation

| Term in this review | Question | Example |
|---|---|---|
| Base type | Which domain does the minimum assume as a starting point for forming types? | `String` remains a base type even if a library exposes its elements. |
| Type constructor | How are types combined to form another type? | Sum combines alternatives. Product combines components. |
| Derived type | Which type is defined using other types and formation rules? | `Result<T, E>` uses a sum. A transparent alias only supplies another name. |
| Data representation | What shape does a use of the data expose? | Option and Result expose different information and both use Sum. |

These distinctions classify different aspects of the same use. A representation
does not entail a fundamental constructor. A storage choice does not establish
nominal identity. See [types and operations](#types-and-operations) for
accepted obligations.

The agreed fundamental constructors for this review are Product (all
components), Sum (one distinguished variant) and Function (a callable
signature). Parameterization and recursive definitions are mechanisms
for defining types. Whether these suffice for every accepted form remains
open. In particular, [untagged unions](concepts/UNION_INTERSECTION_TYPES.md)
retain their existing semantics pending review.

For this review, a struct is a nominal Product with named fields.
The declaration determines type identity together with any type arguments.
Matching fields alone cannot substitute a `Vector` for a `Point`.
This uses the [independent products](concepts/ALGEBRAIC_DATA_TYPES.md#behaviour-traits-over-data-not-methods-on-data)
already illustrated by the ADT model. The [research decision](../how/concepts/research/essential/DATA_MODEL.md#nominal-product-boundary)
adds no fundamental constructor.

For this review, treat borrowing as an access dimension orthogonal to
the underlying data type. Keep a general `Reference` type constructor
outside the candidate fundamental set for now. The existing
[reference operation](PRIMITIVE_BLOCKS.md#326-reference) still requires
access and lifetime checks, including when a borrow escapes through a
result. Shared identity remains a separate question.

### Review directions

**Review direction pending amendments.** Retire general unions and literal
unions as type combinators. The latter change requires a mandatory static
membership check for known literals entering a finite constrained type.
The [syntax queue](../how/syntax/README.md#decision-queue) tracks the proposed
shorthand.

The author also agreed to retire singleton literal types. A literal has
a context-appropriate base type. Track its known value independently as
a static analysis fact. Losing that fact leaves the type unchanged.
Define the required scope of value tracking, resolve C-005,
and review generic variance and [compile-time keys](concepts/TYPE_LEVEL_COMPUTATION.md)
before replacing the accepted rules.

The agreed review direction excludes the eight specialized intrinsics
of [EDR-046](../how/decision_records/architecture/EDR-046-type-level-computation.md)
from the mandatory core. Assess [compile-time reflection](concepts/COMPILE_TIME_EXECUTION.md),
ordinary data transformations, [typed AST macros](concepts/AST_MACROS.md)
and [associated types](concepts/TRAITS.md) as replacements.
The existing decision remains in force pending amendment.

**Agreed terminology for the review.** A [Type](GLOSSARY.md#type) defines
the semantic contract. [Representation](GLOSSARY.md#representation) gives
the structural form of data. [Schema](GLOSSARY.md#schema) supplies nominal
identity or constraints at a boundary. [TypeInfo](GLOSSARY.md#typeinfo)
describes a type at compile time. [TypeDef](GLOSSARY.md#typedef) represents
a declaration in the AST.

**TypeInfo review baseline.** [Type](GLOSSARY.md#type) belongs to static
semantics. [TypeInfo](GLOSSARY.md#typeinfo) is a first-class immutable
compile-time value. Compile-time functions can accept, return and collect
descriptions. Each description carries an opaque designation of the original
type, Kind, Components and optional [Schema](GLOSSARY.md#schema). The
designation supports identity comparison. It cannot be used as a type
argument or converted directly into a type. Generated declarations undergo
ordinary static checking. The [EDR-031 amendment](CONFLICT_REGISTRY.md#open-conflicts)
remains open under C-004.

Identity follows the rules for the declaration, structure and type
arguments. It is independent of which components an observer can inspect.
Implementations choose how to represent identity.

**Equality review direction pending amendment.** Use `a === b` or
`equal(a, b)` for value equality, including type identity when comparing
designations of the original types. Use `a == b` or `eq(a, b)` for semantic
equality through `Eq`. Keep `a is b` and `same(a, b)` for reference identity.
No separate `sameType` operation is needed. A user-defined comparison of
instances cannot change the identity of their types. The proposed names
reverse the [current named equivalents](concepts/EQUALITY.md#named-function-equivalents)
for the first two operators. Apply the change consistently across all
operands when amending [EDR-017](../how/decision_records/architecture/EDR-017-equality.md).
The [Phase 04.4 task](../when/ROADMAP.md#complete-the-minimum-type-system-review)
tracks when the compiler can supply these designations during expansion.

Schema exposes value constraints and applicable [type invariants](concepts/CONTRACTS.md#type-invariants)
within [visibility rules](SEMANTIC_MODEL.md#visibility). The contract model
governs when invariants must hold. A component retains the constraints of
its declared type. TypeInfo carries no separate list of constraints.

**Agreed phase order for review.** After parsing, collect source declarations.
Resolve names and validate the declarations needed for introspection before
running compile-time code. Each macro may inspect only visible facts that
are available independently of the current expansion. Reject a request
that requires another macro's output, even if that macro ran earlier.
Multiple transformations of metadata inside one macro are permitted.

Generate and insert AST nodes in [one expansion pass](concepts/AST_MACROS.md#expansion-order).
Then resolve names in the expanded program, including references to generated
declarations, and check the whole program before IR construction. A source
function may thus use a generated record even though a second macro cannot
inspect that record during expansion.

**Agreed termination guarantee for review.** A finite, deterministic work
budget bounds [compile-time evaluation](concepts/COMPILE_TIME_EXECUTION.md).
The evaluator must return a result or stop with a diagnostic. Exhaustion
alone establishes neither divergence nor a type error. Ordinary loops and
recursive calls remain available within the budget. Count logical steps
at three kinds of events.

| Event | When to charge |
|---|---|
| Iteration | Charge one step at the start of each iteration, before the body can skip to the next iteration. |
| Invocation | Charge one step on each entry into or resumption of user code, including implicit calls. |
| Built-in Work | Charge for variable work performed by built-in operations, including work that yields no output. |

**Coverage criterion.** Every infinite evaluation path must incur
unbounded total cost. In particular, a lazy filter that rejects every
element of an infinite input must consume steps even though it never
produces a value.

**Agreed cost model for review.** A derived operation inherits the cost
of its canonical decomposition. Charge each logical event once. For
example, a built-in implementation of a loop over elements with a user
callback preserves the iteration and invocation charges and the cost of
the callback body. The wrapper adds no surcharge. Each variable-cost
primitive without such a decomposition needs a deterministic cost rule
defined by its semantics. Data layout, optimization and cache hits must
preserve the logical cost.

**Agreed budget scope for review.** Three invariants govern each
[root evaluation](GLOSSARY.md#root-evaluation).

1. **Finite roots.** The source program determines a finite set of
   independent required evaluations before any compile-time code runs.
   Examples include a source macro invocation, an independent compile-time
   block and a required source constant initializer. Each root receives
   its budget once. Evaluated code cannot add roots or replenish budgets.
2. **Inherited budget.** All derived evaluation shares the originating
   root's budget. This includes recursive calls, nested blocks, AST
   generation and evaluation of generated initializers, even in a later
   phase. Specializing a generic declaration grants no fresh budget.
3. **Acyclic dependencies.** Reject cycles among roots that require
   one another's results. If two initializers read the same independent
   source constant, its own root pays for initialization once. Reading
   the value does not repeat that charge. Mutual recursion within a
   root remains subject to its budget.

Optional constant folding consumes none of a root's budget. Aggregate
build resource limits belong to tooling. Termination of static type
resolution and specialization requires a separate argument.

**Agreed budget limit for review.** Each version of the language
specification sets one fixed logical step limit for all root evaluations.
Source code, build options and implementation strategies cannot change
or disable it. Review changes to the limit and primitive costs together
for compatibility. The numeric limit remains open until the cost rules
are calibrated against representative workloads.

**Agreed exhaustion diagnostic for review.** A required evaluation fails
with a distinct, uncatchable compile-time error before the first logical
charge that exceeds the remaining budget. Spending exactly the budget
is valid if no further positive charge is needed. Discard partial results,
including generated AST fragments. Skipping optional constant folding
does not produce this error.

Use the [structured diagnostic format](concepts/COMPILER_AS_STATIC_ANALYZER.md#llm-friendly-diagnostics)
with a stable code, error severity, message, source location of the
unaffordable operation and a repair hint. Also identify the root and its
source location, the step limit, the steps already consumed and the
category of the attempted charge. Evaluation traces, cost breakdowns
and reports of expensive operations are optional.

**Agreed static termination criteria for review.** Apply four criteria
to the [checker obligations](../how/architecture/TYPE_CHECKER.md#checker-obligations).

1. Static checking must be decidable. For every finite input, the rules
   must support a terminating procedure that accepts or reports a diagnostic.
2. Static specialization, inference and type resolution have no separate
   semantic step budget.
3. Recursive resolution must make progress through a finite set of states
   without repeatedly expanding the same work, or strictly decrease a
   well-founded structural measure on each recursive cycle. Check mutually
   dependent rules together. Each local step must finish and produce only
   finitely many immediate obligations.
4. Keep a rule outside the mandatory core until its termination argument
   is established. Detecting a repeated request alone cannot rule out
   an infinite sequence of distinct requests with growing type arguments.

These criteria leave the specific restrictions on recursive definitions,
generic specialization, trait resolution and associated types open.

A fallible lookup has three ordinary outcomes. This type sketch uses
pseudocode and assumes an independently owned record.

```text
Result<Option<Record>, ReadError>
    Ok(Some(record))    the key was found
    Ok(None)            the search completed without a match
    Error(reason)       the search could not complete
```

Only the first path supplies a record. Collapsing the last two paths into
absence would let a storage failure appear to be a successful search.

A generic lookup also needs a key type with a declared equality operation.
The result must remain usable after the call.

The author agreed to use these five obligations as the starting scope
for the mandatory core review. The mechanisms needed to satisfy them and
their v0.1 scope remain open. Each row identifies what breaks if the
obligation disappears. An accepted construct may realize several rows.
The rows do not each require a new
[primitive](PRIMITIVE_BLOCKS.md).

| Obligation | What the lookup requires | Failure without it |
|---|---|---|
| Type formation and identity | Scalar keys, products with typed fields, and distinct declared domain types | An account identifier can stand in for a customer identifier solely because the storage matches. |
| Binding, application and compatibility | Check arguments, results and assignments against a known type. Infer locally where possible. | A caller can pass a record where a key is required, or a library change can silently change an inferred public contract. |
| Closed sums and exhaustive matching | Represent presence, absence and declared failure. Check each reachable variant of a closed sum. | A client can use the payload on the absent path. |
| Generics and trait bounds | Substitute a type consistently and check the required trait bounds. | A generic lookup can call equality on a key that supplies no such operation. |
| Access and lifetime | Distinguish an independent copy from a move or a borrowed view. Check every continuing path. | A correctly shaped record can still refer to expired storage. |

A lookup that returns an owned value needs no exposed lifetime relationship.
A lookup returning a view needs a valid relationship to its source. A generic
caller can use a bound directly. Choosing implementations at runtime needs a
checked trait handle. These extra requirements arise independently.

**Checked Application — proposed scope under review.** The
[revised hypothesis](../how/concepts/research/essential/CHECKED_APPLICATION.md#single-declared-result)
gives a call one declared type `Result<T, E>`. An unannotated binding
keeps that type. Where the context independently requires exactly `T`,
proof of `Ok` allows automatic extraction of one layer. An expected
type alone supplies no proof. Proof of every `requires` clause guarantees
the outer `Ok` on normal return. Any failure inside `T` remains possible.
Recheck which guarantees survive abstraction through traits and plain callbacks.

The motivating case is one public `@get` supporting proven and checked
access on user-defined collections. The [Phase 04.5 removal test](../how/concepts/research/essential/CHECKED_APPLICATION.md#phase-045-minimality-check)
and [compatibility review](../how/concepts/research/essential/CHECKED_APPLICATION.md#open-questions)
remain open. The accepted rules below are unchanged.

Start the [closure audit and grading](../when/ROADMAP.md#type-system-review)
with those five obligations. Try to remove each mechanism while retaining the
examples below. Include any necessary dependencies. Require a separate use
case for each additional mechanism. Acceptance and release scope are separate
decisions.

## Accepted rules

### Types and operations

[Representation and schema](../how/DESIGN_PRINCIPLES.md#schema-separate-from-representation)
answer different questions. Representation gives the visible shape of Data
as Value, Tuple, Reference, Sequence, Set, Option or Result. A schema can
add a nominal identity or constraint at a boundary. A Data Modifier can
change the representation. A change of physical layout alone grants no
additional operation ([EDR-038](../how/decision_records/architecture/EDR-038-representation-modifiers.md)).

- A [product](concepts/ALGEBRAIC_DATA_TYPES.md) carries all its components.
  A closed sum carries one declared variant and its payload. A constructor
  belongs to its enclosing sum. [Pattern matching](concepts/PATTERN_MATCHING.md)
  checks coverage of closed variants and binds the corresponding payloads.
  Arms must produce a common result type through permitted conversions.
  Whether a relaxed prototype can skip coverage is open (C-007).
- [Option](concepts/NULL_SAFETY.md) expresses absence. Orthon has no null
  sentinel. [Result](concepts/ERROR_HANDLING.md) separates a
  successful value from a payload-bearing domain error. Both reuse sum
  elimination. [Error unions](concepts/ERROR_UNION.md) separately support
  inferred tag sets and widening from a subset. [System errors](concepts/SYSTEM_ERROR.md)
  have defined terminal behavior outside the domain result.
- A [constrained type](concepts/CONSTRAINED_TYPES.md) has a distinct nominal
  identity. An integer accepted by a predicate still needs the construction
  boundary to become an instance. [EDR-080](../how/decision_records/architecture/EDR-080-constrained-types.md)
  requires the predicate to hold on every entry in every build. The constructor
  returns `Result<T, E>`. Implicit entry into bare `T` requires proof.
- [Functions and calls](PRIMITIVE_BLOCKS.md) bind arguments to parameters
  and return a result. A call must satisfy the visible signature and its
  bounds. [Module visibility](SEMANTIC_MODEL.md#visibility) controls which
  declarations a caller can use. [Module effects](concepts/CONTEXT_LIMITED_MODULES.md)
  constrain operations independently of the result type.

### Compatibility

Use the relation required by the operation. [Equality of values](concepts/EQUALITY.md)
does not decide whether one type can stand in for another.

| Question | Accepted rule |
|---|---|
| Can a literal be used at its base type? | [Scalar literal types](concepts/LITERAL_TYPES.md) are assignable to the base type. Immutable bindings preserve literal precision and mutable bindings widen. Some inference examples disagree about the exact type (C-005). |
| Can a value enter a union? | A named or literal member can enter its [untagged union](concepts/UNION_INTERSECTION_TYPES.md). A member-specific use requires narrowing. The ADT coverage guarantee does not extend to this union. |
| Does a type satisfy a bound? | [Traits](concepts/TRAITS.md) require explicit implementation by default. A [structural trait](concepts/STRUCTURAL_TYPING.md) permits signature matching. An explicit implementation takes priority. Conformance alone creates no class hierarchy or general record conversion. |
| Can a generic argument vary? | [Generics](concepts/GENERICS.md#variance-rules) are invariant by default. Output-only occurrences permit covariance and input-only occurrences permit contravariance under the trait rules. Reading and writing the same parameter requires invariance. |
| Can an earlier test justify this use? | [Option narrowing](concepts/TYPE_LEVEL_NULL_SAFETY.md) and [smart casts](concepts/SMART_CAST.md) use path facts. Smart casts require effective immutability. Reassignment invalidates a fact. Uncertainty retains the wider type. |

The explicit unchecked assertion in [EDR-060](../how/decision_records/architecture/EDR-060-smart-cast.md)
is separate from narrowing after a successful test. Its relationship to
[EDR-077](../how/decision_records/architecture/EDR-077-reject-dynamic-typing.md)
is unresolved (C-010). Any soundness argument must account for a false
assertion or explicitly exclude it from the fragment under review.

### Parameter access compatibility

[EDR-113](../how/decision_records/architecture/EDR-113-explicit-receiver-and-parameter-access-modes.md)
applies the same access relation to the receiver and all other parameters.
For each corresponding pair check the following table, independently of
type compatibility, bounds, result guarantees and lifetime requirements.

| Contract requires | Implementation may require |
|---|---|
| Shared borrow | Shared borrow |
| Exclusive borrow | Exclusive borrow or shared borrow |
| Ownership | Ownership |

A call must satisfy the **visible signature**. An implementation that only
reads a parameter can accept an exclusive borrow. A caller through that
contract must still supply exclusive access. A direct call through a
visible shared signature requires only shared access. Neither generic
specialization nor dynamic dispatch can relax the contract at a call site.
Weaker borrowing cannot supply a promised exclusive view or extend a
borrow's lifetime. Ownership never adapts implicitly to borrowing.

Check the [selected source](SEMANTIC_MODEL.md#parameter-access-modes)
against the corresponding parameter. Reject an unmarked transfer from
a named owner even at last use, a transfer through a borrow, or a
conflicting live borrow. Reject a later read of a moved binding unless
a valid binding is established on every path reaching that read.
A fresh owned temporary needs no existing binding to relinquish access.

### Checking a program

1. Use visible declarations and the expected type at the use site.
   [Local bidirectional inference](concepts/TYPE_INFERENCE.md#inference-boundaries)
   combines information from subexpressions and context. Clients need no
   inference across module boundaries.
2. At a generic call, infer or read the type arguments, substitute them
   throughout the signature, and check bounds and associated types.
   Static dispatch is the default. A dynamic trait call still has a
   statically checked interface.
3. Distinguish insufficient information from incompatible constraints.
   The first can require a type argument or annotation. The second requires
   changing the program. Inferred types remain inspectable.
4. Check [ownership](SEMANTIC_MODEL.md#ownership), mutation and lifetime
   alongside type compatibility. A moved resource cannot be reused. Shared
   reads exclude concurrent exclusive access. [Copy-on-write](concepts/COPY_ON_WRITE.md)
   cannot extend a borrow or grant write permission.
5. Check coverage and the result of each continuing branch. Discharge the
   applicable [verification layers](concepts/COMPILER_AS_STATIC_ANALYZER.md).
   A checked decoder may still reject external data at runtime.

These are semantic dependencies. The [checker architecture](../how/architecture/TYPE_CHECKER.md)
owns the implementation interface. The eight [type intrinsics](concepts/TYPE_LEVEL_COMPUTATION.md)
form a closed, non-recursive set. [Macros](concepts/AST_MACROS.md) and
[compile-time execution](concepts/COMPILE_TIME_EXECUTION.md) have separate
staging obligations. Their relationship to generic parameters is open
(C-004).

## Scope of the proposed minimum

The following distinctions guide grading. Existing decisions remain in
force until reviewed.

| Common need | First mechanism to test | Additional need that would justify more |
|---|---|---|
| Represent alternatives | Closed variants and coverage | Combine existing independent types without new constructors. Test untagged unions and their narrowing evidence. |
| Recover from failure | A declared result with one error type | Propagate tag-only failures across many calls. Measure the cost of maintaining explicit error sets. |
| Reuse an operation | A nominal bound and local argument inference | Accept foreign shapes without an implementation declaration, or select heterogeneous implementations at runtime. Test each separately. |
| Hide a representation | Module visibility and a checked interface | Package different concrete implementations together. Establish which operations remain available before adding a new existential form. |
| Restrict input values | A nominal constructor and a checked predicate | Prove the predicate for arbitrary callers. Static refinement research carries a separate proof cost. |

[EDR-098](../how/decision_records/architecture/EDR-098-trait-contract-unification.md)
is proposed. Unification of traits and function contracts cannot supply
missing evidence for the current minimum.

## Review cases

These are semantic scenarios, independent of final syntax. Each row varies
one condition. They specify expected outcomes for review, without claiming
that an implementation has run them.

| Case | Valid use | Change and expected outcome |
|---|---|---|
| Lookup | Distinguish all three paths in the type sketch above. | Handle only successful searches. Report missing failure coverage on the outer result. |
| Checked Application (proposed) | Read through a generic collection's sole `@get` after proving bounds. | Allow the collection to shrink. Stale evidence cannot justify extracting the element. Check the current bounds and preserve the borrow on success. |
| Inference | Pass an empty list to a parameter expecting a list of integers. | Remove all element context in a REPL submission. Report the missing element type before any effect. |
| Domain | Pass a constructed age to a function requiring that nominal type. | Pass the age directly where an ordinary integer is required. Reject implicit conversion back to the base type. |
| Absence | Read a payload in the present arm and supply a fallback in the absent arm. | Omit the absent arm and any catch-all. Report missing coverage in a checked match. |
| Reuse | Instantiate lookup with a key satisfying its nominal equality bound. | Keep only a same-shaped method. Report the missing implementation. |
| Variance | Pass a read/write collection of text to a parameter of that same type. | Let the parameter also write integers through a widened element type. Reject that substitution. |
| Flow | Use an effectively immutable optional within the branch that established presence. | Move the use past a join where absence is possible. Reject access to the unproven payload. |
| Lifetime | Consume a borrowed slice while its source is alive. | Return the slice past the local source's lifetime. Reject the escape. |
| Forced access | Force a present optional and obtain its payload. | Force an absent optional instead. Expect the defined `PROGRAM_ERROR` outcome under [EDR-089](../how/decision_records/architecture/EDR-089-system-error-taxonomy.md). |
| Dispatch | Call a declared operation through a valid trait handle. | Call an implementation-only member through the handle. Report that the contract lacks the member. |

## Gaps before freeze

| Work | What remains to be decided or demonstrated | Phase |
|---|---|---|
| Representations and ground types | Map the seven Representations to their type and access rules. Specify ranges, conversion, overflow, rounding, decoding and indexing units for the selected [numeric, byte and text types](../how/concepts/research/README.md#types-and-semantics-review-priorities-for-v01). Examples using a name do not settle its domain. | 04.4–04.5 |
| Static rules | Give formation, identity, assignability, substitution and branch-result rules for each retained form. Include callable signatures, associated type resolution, ambiguity and termination. Separate an impossible constraint from a missing annotation. | 04.4 |
| Inference | List annotation positions for private functions, lambdas, empty collections and generic calls. Decide whether a local binding may be generalized when it captures mutable or owned state. Test two uses of the same cell at different element types. | 04.4–04.5 |
| Ownership | Specify how [capabilities](../how/concepts/research/essential/OWNERSHIP_TYPE_CATEGORIES.md) propagate through products, sums and closures. Trace a branch-only move, failed partial construction and [cleanup](../how/concepts/research/essential/OWNERSHIP_RESOURCE_LIFECYCLE.md). | 04.4–6 |
| Recursion | Separate [admissible recursive definitions](concepts/ALGEBRAIC_DATA_TYPES.md#v01-review-three-questions-about-recursion), finite representation and termination of a traversal. Test a direct cycle and an indirect tree. | 04.4–7 |
| Abstraction | Specify which operations can be called through a hidden implementation. Separate [interface hiding](../how/concepts/research/important/EXISTENTIAL_TYPES.md), compiler knowledge and runtime identity. Test two unrelated hidden implementations. | 04.4–6 |
| Interactions | Resolve the [registered conflicts](CONFLICT_REGISTRY.md#open-conflicts). Also check narrowing after alias writes and allocation failure across strategies. | 04.4–7 |
| Safety | For the selected fragment, state the assumptions and justify each claim in the [checker contract](../how/architecture/TYPE_CHECKER.md). Replay the cases against the schema and specification. | 6–8 |

For the safety review, track the type and access state after each step
(**preservation**). For a closed, well-typed configuration, identify a
permitted step or a specified outcome (**progress**). Include defined
failures and state assumptions about waiting and external input. A move
changes which bindings remain usable. A proof about the original environment
alone would miss that change. These [review questions](../how/concepts/research/essential/PRESERVATION_AND_PROGRESS.md)
do not establish a theorem, termination of user programs or deadlock freedom.

## Trade-off check

The [trade-off ledger](DIALECTICAL_TRADEOFFS.md) records the costs behind
the rules. The following checks distinguish alignment from unresolved work.

| Axes | Consistent commitment | Remaining tension |
|---|---|---|
| 1–2. Data and lifetime | Independent values and checked access survive storage sharing. | A view needs a validity argument across mutation. |
| 3–4. Types and composition | Explicit public signatures, nominal bounds, local inference and exhaustive ADTs compose. | Literal precision, unchecked assertions, union discrimination and hidden types need resolution (C-005, C-006, C-009, C-010). |
| 5–6. Control and concurrency | A stream has an element type. A deferred call must preserve captured access. | Check moves, early exit and cancellation before assuming a captured resource is still usable. |
| 7–8. Effects and failure | Module effects, declared errors and terminal outcomes have different roles. | General effects remain open. Coverage and exported tags need review (C-007, C-011). |
| 9–10. Modules and staging | Consumers depend on visible signatures. Type intrinsics form a closed set. | Resolve the generic parameter model across stages (C-004). |
| 11–14. Syntax, deployment, evolution and tools | Checking precedes execution. Inferred types are inspectable. | Preserve the observable contract through syntax choices, strategies and API changes. |

The comparison with [other languages](../how/concepts/research/TYPE_SYSTEM_TRADEOFFS.md)
motivates the cases. The [excluded directions](../why/EXCLUDED_DIRECTIONS.md)
identify which alternatives would reopen an existing decision.
