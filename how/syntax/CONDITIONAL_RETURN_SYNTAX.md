# Conditional Return Syntax

> **Status:** Phase 5 input — syntax hypothesis; not a concept under current review.
> **Human review:** Pending. No grammar change has been accepted.

## Question

Should a single early return allow a trailing condition? The author
proposed this shorthand while reviewing [static evidence for calls](../concepts/research/essential/CHECKED_APPLICATION.md#minimum-static-evidence).

## Candidate and expansion

Compare the two forms in pseudocode.

```text
return 0 if b == 0

if b == 0 {
    return 0
}
```

Expand `return value if condition` to the ordinary conditional before
checking control flow. Evaluate the condition once. Only on the true path
evaluate the value and return to the same enclosing target. On the false
path continue with exactly the facts that the expanded form establishes.
In the example, an unchanged `b` is nonzero on the continuing path.

## Review cases and coupling

- In `return fallback() if failed()`, call `failed()` first. A false result
  must skip `fallback()`, including its effects and any ownership transfer.
- Compare a return inside a [block initializer](../../notes/code-block-semantics.md#block-initializer)
  with one in a [standalone scope](../../notes/code-block-semantics.md#standalone-scope-block).
  The shorthand must preserve the target in both contexts.
- Check grouping with conditional expressions, postfix propagation and
  line breaks under the [syntax principles](../../what/SYNTAX.md#syntax-principles).
  Compare the shorter guard with the cost of reading the condition after
  the value. Keep general statement modifiers outside this question.
- The [registry](../SYNTAX_EXCEPTIONS.md#active-entries) has no recorded
  collision for this form. Recheck parsing before acceptance. Any change
  to evaluation, return targets or proof rules requires semantic review.
