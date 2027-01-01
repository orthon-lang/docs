# Boolean Semantics

> **Status: RESEARCH HYPOTHESIS** · Essential tier · v0.1 · Q1 open

## Problem

```text
# Pseudocode. Assume stable integers and division defined for nonzero y.
let positive = y != 0 and x / y > 0
```

At zero the caller expects false and no division. For other inputs the
checker needs to know why division is admissible on the right. A truth
table alone specifies neither evaluation order nor the evidence available
to the checker. Conversely, knowing that a value has type Bool tells us
nothing about which predicate produced it.

The [type system baseline](../../../../what/TYPE_SYSTEM.md#proposed-minimum-for-v01)
already includes Bool. This review asks how much special language support
that choice requires. The goal is one predictable contract for predicates,
branches, loops and guards.

## Evidence from other languages

| Language and primary source | Distinguishing case | Consequence for Orthon |
|---|---|---|
| [Rust boolean type](https://doc.rust-lang.org/reference/types/boolean.html) and [conditions](https://doc.rust-lang.org/reference/expressions/if-expr.html) | Primitive bool has two values. An ordinary expression condition requires bool. Conditional pattern matching has a separate rule. | Strict conditions can coexist with convenient destructuring. Decide separately whether Orthon needs a primitive representation. |
| [Lean Booleans](https://lean-lang.org/doc/reference/latest/Basic-Types/Booleans/) | Bool is an inductive type with two constructors. Its compiled representation is compact. Short-circuit functions use special inlining. | A sum can model the values. Ordinary eager calls still cannot implement conditional evaluation of argument expressions. |
| [Python truth testing and Boolean operations](https://docs.python.org/3/library/stdtypes.html#truth-value-testing) | Empty containers are false in conditions. The expression `0 or 5` returns the integer 5. | Convenient fallback can silently replace a valid zero. Operand selection and Boolean disjunction need separate contracts. |
| [TypeScript narrowing](https://www.typescriptlang.org/docs/handbook/2/narrowing.html#truthiness-narrowing) | A truthiness guard on a possibly absent string can skip the empty string too. Flow analysis follows the actual guard. | A presence check must preserve a present empty value. Specify exactly what a successful guard establishes. |
| [Kotlin Booleans](https://kotlinlang.org/docs/booleans.html) | Boolean has two values. Boolean? adds null. Conditional conjunction and disjunction skip unnecessary work. | Model missing information separately from the predicate domain. |
| [C# logical operators](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/boolean-logical-operators) | Conditional operators skip work. Eager nullable conjunction and disjunction support three-valued logic, where false AND unknown yields false. | Importing this behavior would require both a policy for unknown and a decision about observable effects. Require a concrete use case first. |

## Working hypothesis for Orthon

```text
# Candidate semantics in pseudocode. Each row is independent.
match flag { true => 1, false => 0 }    # exhaustive for Bool
if count { consume() }                  # reject an Int condition
if count > 0 { consume() }              # explicit predicate
if optionalFlag { consume() }           # reject Option<Bool>
false and probe()                       # false, zero calls to probe
true or probe()                         # true, zero calls to probe
false or probe()                        # one call, return its Bool
false and 42                            # reject even though the right side is skipped
```

1. **Values.** Give Bool one predefined nominal identity with exactly
   two values, false and true. Model its inhabitants as a closed sum of
   two payload-free cases. A user-defined two-case sum keeps its own
   identity. Equality compares cases. Exhaustiveness follows from the
   two cases. Leave storage and ABI open.
2. **Conditions.** Require a value admissible as Bool in expression
   conditions, guards and preconditions. Keep pattern matching separate.
   No implicit numeric conversion, user-defined truth testing or selection
   of an operand of arbitrary type. A caller must name the intended test.
3. **Evaluation.** Use ordinary conditional expressions to define the
   following operations. Each operand must type-check as Bool in its
   path context. Evaluate the left operand exactly once. Evaluate the
   right operand exactly once only on the selected path. A skipped
   expression has no runtime effects. Spellings below are provisional.

   | Operation | Equivalent conditional (pseudocode) | Fact on entry to the right operand |
   |---|---|---|
   | `not p` | `if p then false else true` | No right operand |
   | `p and q` | `if p then q else false` | p held |
   | `p or q` | `if p then true else q` | p failed |

4. **Evidence.** Reuse facts recognized by ordinary branch checking.
   A true conjunction establishes both stable predicates. A true
   disjunction alone establishes neither individually. In the opening
   example, changing `and` to `or` reaches division precisely at zero.
   Reject that ordinary division under the assumed contract. Invalidate a
   fact if an intervening write can change its subject. An arbitrary
   Boolean-returning call supplies no hidden proof about its arguments.
5. **Library boundary.** A missing answer can use Option<Bool>. A failed
   test that must explain its failure can use Result<Bool, E>. Preserve
   present false, absence and failure until the caller chooses a policy.
   Domain-specific three-valued logic can define its own sum and operations.
   Exclusive disjunction of two Boolean values is expressible by inequality.

## Compatibility and cost

- **Language boundary.** The [proposed minimum](../../../../what/TYPE_SYSTEM.md#proposed-minimum-for-v01)
  includes Bool. Test whether a predefined scalar with ordinary sum behavior
  suffices. Defining both branching and sum elimination solely through
  each other would be circular. Identify the existing elimination rule
  in [Primitive Blocks](../../../../what/PRIMITIVE_BLOCKS.md) before closure.
- **Existing decisions.** Preserve the Boolean loop condition in
  [EDR-053](../../../decision_records/architecture/EDR-053-iteration-loop.md)
  and right-hand narrowing in [Smart Cast](../../../../what/concepts/SMART_CAST.md).
  [EDR-043](../../../decision_records/architecture/EDR-043-literal-types.md)
  currently assigns singleton types to literals. Test literal admission
  under that rule and under the pending base-literal proposal. This
  hypothesis changes neither rule.
- **Proof boundary.** Compare [Checked Application](CHECKED_APPLICATION.md)
  and [Effect Footprint](EFFECT_FOOTPRINT.md). They own proof recognition
  and invalidation. This review owns which paths reach an operand. Check
  the same examples with optimization enabled and disabled.
- **v0.1 cost.** Strict tests require explicit comparisons and handling
  of absence. They keep predicate results uniform and respect the
  [exclusion of implicit null](../../../../why/EXCLUDED_DIRECTIONS.md).
  Reopen the library boundary if a common predicate cannot be expressed
  without duplicating evaluation or losing information. Operator spelling,
  general proof inference and foreign encodings remain outside this review.

## Open questions in review order

| ID | State | Question and deciding observation |
|---|---|---|
| Q1 | Current | Does a predefined nominal two-case sum suffice for Bool? Identify any observable difference from a dedicated primitive in matching, identity or introspection. |
| Q2 | Pending | Which positions require Bool? Test integer zero, empty text, an explicitly matched optional and a user-defined two-case sum. |
| Q3 | Pending | Which logical operations belong in v0.1? Can conditional expansion preserve result types, evaluation counts and effects for every operand pair? |
| Q4 | Pending | Which branch facts reach the right operand and the continuation? Compare a stable guard, its negation, a saved flag and a guard invalidated by mutation. |
| Q5 | Pending | Can explicit handling distinguish absent, false and failed answers without a third truth value or implicit fallback? |
| Q6 | Pending | Do the rules preserve existing loop, smart cast and literal behavior? Which conflicts require a separate amendment before acceptance? |

## Exit criteria

- Account for both values, distinct nominal identities, exhaustive matching
  and the non-circular basis for conditional evaluation.
- Classify the examples above. Check all four input pairs for each binary
  operation, including right-hand call counts and a skipped ill-typed operand.
- Demonstrate a valid guarded call and reject the reversed guard and stale
  proof. Record the minimal dependencies on other reviews.
- Resolve or explicitly defer each question with its rationale and reopening
  condition. Record compatibility gaps before the decision summary and
  author teach-back. Research closure leaves language acceptance open.
