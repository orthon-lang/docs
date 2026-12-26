# Checked Application Syntax

> **Status:** Phase 5 input — syntax hypothesis; not a concept under current review.
> **Human review:** Pending. No operator or grammar change is accepted.

## Question

How should a caller request [checked application](../concepts/research/essential/CHECKED_APPLICATION.md)
without suggesting that the operation declares a second method?
The author ruled out the compound operator `?(`. If a marker is
necessary it must be one symbol. The [call review](../concepts/research/essential/CHECKED_APPLICATION.md#one-call-form-under-review)
now assumes a checked result without an expected type. Test that rule
against named and operator forms before settling the grammar.

## Candidates

| Form | Reading | Issue |
|---|---|---|
| `divide(a, b)` | Use the same spelling for both rules. | The review defaults to a checked result. Verify operator equivalence. |
| `divide?(a, b)` | Check admission and produce a result using a single `?`. | Conflicts with propagating an existing failure. Postfix propagation followed by a call can have the same token sequence. |
| `divide!(a, b)` | Demand a check. | Forced unwrap suggests a terminal failure. The registry already blocks another use of `!`. |
| `divide:(a, b)` | Choose an alternative outcome. | Competes with type annotations, including a parenthesized type. |

For a separate marker the proposed named equivalent is `checked_apply(divide, a, b)` in
pseudocode. It applies the supplied operation to the remaining arguments.
Passing the result of `divide(a, b)` to an eager helper would perform
the ordinary call before checking admission.

## Parsing and composition

This pseudocode tests the single spelling. Assume the caller can propagate
the indicated error and `f` holds a result containing a callable value.

```text
let q: Int = divide(12, 3)  // proof required
let r = divide(12, 0)       // Error(DivisionByZero), body skipped
match divide(a, b) {
    case Ok(value) => print(value)
    case Error(DivisionByZero) => print("Invalid divisor")
}
divide(a, b)?       // propagate(divide(a, b))
read(path)?         // propagate the result of an ordinary fallible call
(f?)(x)             // propagate f first, then call the resulting function
```

Direct matching is required under either spelling. With a separate
marker, the comparison case is `match divide?(a, b)` with the same
arms. Matching handles the failure locally. In `match divide(a, b)?`,
propagation would already have removed the outer result on success
and exited the caller on error. Those expressions are not equivalents.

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
| 5–7 | The concept review selected a checked default for immediate calls. The grammar remains open. |
| 8–9 | Optimization cannot select the spelling or result type. Existing propagation followed by invocation is the compatibility test. |
| 10 | Test one spelling first. If necessary, review a single-symbol marker with a distinct responsibility. |

## Coupling and registry check

**Open conflict.** See the [registry](../SYNTAX_EXCEPTIONS.md#active-entries)
and [decision queue](README.md#decision-queue). Distinguish producing
`Result` from [propagating](../../what/concepts/ERROR_HANDLING.md#named-function-equivalents)
an existing result. Check [optional access and forced unwrap](../../what/concepts/NULL_SAFETY.md),
[error unions](../../what/concepts/ERROR_UNION.md), [type annotations](TYPE_ANNOTATION_SYNTAX.md)
and [calls through a type name](CONFORMANCE_SYNTAX.md#type-call-result).
Grouping clarifies the operand but cannot give production and propagation
the same meaning. No exception is assumed.
