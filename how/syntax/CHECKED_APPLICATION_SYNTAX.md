# Checked Application Syntax

> **Status:** Phase 5 input — syntax hypothesis; not a concept under current review.
> **Human review:** Pending. No operator or grammar change is accepted.

## Question

The [single declared result](../concepts/research/essential/CHECKED_APPLICATION.md#single-declared-result)
reopens the need for a separate checked call marker. Keep the earlier
call candidates below for comparison.

**Earlier two-rule proposal.** How should a caller request [checked application](../concepts/research/essential/CHECKED_APPLICATION.md)
without suggesting that the operation declares a second method?
The author ruled out the compound operator `?(`. If a marker is
necessary it must be one symbol. The [earlier call review](../concepts/research/essential/CHECKED_APPLICATION.md#one-call-form-under-review)
selected ordinary application by default. With one declared result,
callers can match directly without a marker.

## Declaration

**Preferred Phase 5 hypothesis — `-> T if`.** The author selected the
trailing `if` for review. The full result type and `-> Result<T>` remain
comparison cases. The grammar and the rejection keyword remain open.

```text
fn divide(a: Int, b: Int) -> Int if
    requires b != 0 else DivisionByZero

fn divide(a: Int, b: Int) -> Result<Int>
    requires b != 0 else DivisionByZero
```

**Reading the trailing `if`.** In the first example the full call type
is `Result<Int, DivisionByZero>`. In general `T` names the declared body
result. One `if` introduces the entire ordered group of
`requires` clauses. The full return annotation denotes `Result<T, E>`
for every call. The first failed clause supplies a value of the common
`E`. A proof permits extraction without changing the declared type.

```text
fn readFile(path: String) -> Result<Bytes, IOError> if
    requires path != "" else EmptyPath
```

Here the full type is `Result<Result<Bytes, IOError>, EmptyPath>`.
The spelling keeps the body result readable when it already contains
an error. Test whether readers recognize the outer layer and whether
`if` followed by `requires` reads as two introductions to one condition.
Compare with `Result<T>`, which names the outer constructor directly.
Both candidates must determine `E` from the public signature alone.

How should the signature expose a recoverable condition, its error type
and the error payload? The [contract review](../concepts/research/essential/CHECKED_APPLICATION.md#recoverable-preconditions-amendment-review)
proposes two equivalent forms for the default rejection.

```text
requires P
requires P else PreconditionViolation
```

In the general form `requires P else e`, the expression `e` supplies
the error value. Test whether readers recognize the short form as
recoverable and distinguish rejection from a failure inside the body.
The contract review owns compatibility with EDR-056 and EDR-020.

**Open keyword choice.** [Review the overlap](../SYNTAX_EXCEPTIONS.md#active-entries)
with `if/else`. Test whether both uses consistently introduce the branch
selected when a predicate is false. Check nested conditionals in the
predicate and payload for unambiguous attachment without type information.
Compare a distinct rejection marker if one rule cannot explain both uses.
The approved research semantics do not select a keyword.

## Candidates

| Form | Reading | Issue |
|---|---|---|
| `divide(a, b)` | Ordinary by default. An exact expected `Result<Int, DivisionByZero>` requests checking. | A direct match supplies no such expectation. |
| `divide?(a, b)` | Check admission and produce a result using a single `?`. | Conflicts with propagating an existing failure. Postfix propagation followed by a call can have the same token sequence. |
| `divide!(a, b)` | Demand a check. | Forced unwrap suggests a terminal failure. The registry already blocks another use of `!`. |
| `divide:(a, b)` | Choose an alternative outcome. | Competes with type annotations, including a parenthesized type. |

For a separate marker the proposed named equivalent is `checked_apply(divide, a, b)` in
pseudocode. It applies the supplied operation to the remaining arguments.
Passing the result of `divide(a, b)` to an eager helper would perform
the ordinary call before checking admission.

## Parsing and composition

The following pseudocode uses `checked_apply` for the unresolved spelling.
Treat the lines as independent examples. Assume the caller can propagate
the indicated error and `f` holds a result containing a callable value.

```text
let q = divide(12, 3)                              // Int
let bad = divide(12, 0)                            // static rejection
let r: Result<Int, DivisionByZero> = divide(a, b)   // checked
match checked_apply(divide, a, b) {
    case Ok(value) => print(value)
    case Error(DivisionByZero) => print("Invalid divisor")
}
let x = checked_apply(divide, a, b)?  // propagate the admission error
let y = divide(12, 3)?                // reject propagation on Int
read(path)?                            // propagate an ordinary body failure
(f?)(x)                                // propagate f first, then call it
```

The explicit request must work for direct matching, propagation and
ordinary storage. Neither `match` nor `?` selects checked application.
Test [indexing](../concepts/research/essential/CHECKED_APPLICATION.md#one-indexing-contract)
with both `items[i]` and `items@get(i)`. Preserve the same admission
contract and a single evaluation of the receiver and index.

Keep postfix `?` attached to its operand. If chaining is admitted,
`f?(x)` can only mean `(f?)(x)` under this reading. It cannot be an
alias of `f(x)?`. Test `lookup()?(x)` and whitespace variants
without type-directed reparsing.

Test a named function, a method (`buffer.reserve(n)`), a qualified
function and a callable expression with a visible admission contract.
For an effectful argument check that both ordinary and checked forms
evaluate it once. Distinguish the guard on the call from optional
receiver access (`?.`) and fallback (`??`).

## Decision Pipeline Run

| Questions | Preliminary finding |
|---|---|
| 1–3 | Mark the selected application rule at the call site. A branch, ordinary call and existing result constructors express the checked path. |
| 4 | The [syntax principles](../../what/SYNTAX.md#syntax-principles) require one meaning per symbol and whitespace-independent parsing. The compact candidate has an open conflict. |
| 5–7 | The concept review selected ordinary application by default in question 7.1. The grammar remains open. |
| 8–9 | Optimization cannot select the spelling or result type. Existing propagation followed by invocation is the compatibility test. |
| 10 | Test an explicit checked request against direct matching, operator equivalence and the existing propagation syntax. |

## Coupling and registry check

**Open conflict.** See the [registry](../SYNTAX_EXCEPTIONS.md#active-entries)
and [decision queue](README.md#decision-queue). Distinguish producing
`Result` from [propagating](../../what/concepts/ERROR_HANDLING.md#named-function-equivalents)
an existing result. Check [optional access and forced unwrap](../../what/concepts/NULL_SAFETY.md),
[error unions](../../what/concepts/ERROR_UNION.md), [type annotations](TYPE_ANNOTATION_SYNTAX.md)
and [calls through a type name](CONFORMANCE_SYNTAX.md#type-call-result).
Grouping clarifies the operand but cannot give production and propagation
the same meaning. No exception is assumed.
