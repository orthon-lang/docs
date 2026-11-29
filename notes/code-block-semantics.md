# Code Block Semantics

> **Status:** Author review complete (2026-11-29). Phase 5 specification pending.
> **Source:** Post-Phase 4 gap analysis
> **Affects:** Primitive Blocks (`scope`), Functions (`function` concept)
> **See also:** [`CONCEPT_PIPELINE.md`](../how/CONCEPT_PIPELINE.md) § Post-Acceptance Gaps (Type B),
> [`PRIMITIVE_BLOCKS.md`](../what/PRIMITIVE_BLOCKS.md),
> [`SEMANTIC_MODEL.md`](../what/SEMANTIC_MODEL.md) § Evaluation,
> [`ANONYMOUS_FUNCTION.md`](../how/concepts/research/essential/ANONYMOUS_FUNCTION.md) — anonymous function / lambda hypothesis

---

## Problem

After Phase 4, the following question remains open: is a `block` a
separate language construct (analogous to an HOF-block — a callable
unit with parameter bindings) or simply an expression block (a
`scope` primitive used for expression grouping)?

A related question: should the language distinguish between
**expression lambda** and **statement block**?

---

## Context

- The Semantic Model defines `scope` as a primitive block for
  grouping expressions — it evaluates them in sequence and yields
  the last expression's value.
- `function` is a callable unit with explicit `return`.
- It is unclear whether a block that represents a callable entity
  (delegate/closure/function) is the *same* construct as an expression
  block, or a distinct syntactic concept.

**Key principle:** *Show All Canonical Forms* (`DESIGN_PRINCIPLES.md`) —
all equivalent forms must be documented. If expression lambda and
statement block are semantically equivalent, they must be shown as
variants of one construct.

**Existing rule:** Any block that represents a callable entity
(delegate/closure/function) uses explicit `return`. This is already
established in function semantics.

---

## Options

The examples in this section record the original alternatives. The
[selected function body syntax](#selected-function-body-syntax) supersedes
their body spellings.

### Option 1: Block = Expression Block (scope), Lambda = Syntactic Sugar

Block is simply `scope` (the primitive). Any block representing a
callable entity uses explicit `return`. Lambda is syntactic sugar
for a function definition.

```orthon
do { expr; expr; }        // expression block — evaluates to last expression
|x| expr                   // expression lambda — sugar for fn(x) { return expr }
|x| -> Type { stmt; ret } // typed statement block with explicit return
```

**Pros:**
- Minimal — no new construct added to the core
- Orthogonal — block ≠ function; the distinction is clear
- Consistent with existing rule (explicit `return` in callable blocks)

**Cons:**
- Requires explicit `return` in lambda bodies, which can be verbose
  for single-expression lambdas

---

### Option 2: Block = HOF-Block (Separate Language Construct)

Block is a distinct language construct representing a callable
entity. It differs from `scope` by having parameter bindings and
can be passed as an argument.

```orthon
{ |x| expr }               // HOF-block: block with parameters
{ stmt; return expr }     // statement block
{ expr; expr }            // expression block (implicit last-expr return)
```

**Pros:**
- Explicit distinction between scope and callable block
- Familiar to developers from Kotlin/Swift/Groovy

**Cons:**
- Adds a new language construct — violates minimal core principle
- Overlaps with `function` semantics (both are callable)
- Blurred boundary with `scope`

---

### Option 3: Three Distinct Constructs

Explicitly distinguish three separate constructs:

1. **Expression block** — `do { expr; expr }` — grouping, evaluated
   to last expression
2. **Lambda expression** — `|x| expr` — anonymous function, is an
   expression
3. **Statement block** — `{ stmt; return expr }` — block with
   statements

**Pros:**
- Each construct has a clear, single purpose
- No ambiguity for the programmer

**Cons:**
- Three constructs instead of one — significant core language burden
- Increased learnability tax
- Violates *Show All Canonical Forms* if these turn out to be
  semantically equivalent

---

## Decision Pipeline Check

| Question | Answer |
|----------|--------|
| **Q1 (Problem)** | Yes — ambiguity: developers cannot tell which construct to use when |
| **Q2 (Language vs Library)** | Language — block semantics affect the evaluation model |
| **Q5 (New semantics vs sugar)** | Options 1 and 3 add semantics; Option 2 also adds semantics |
| **Q10 (Worth adding?)** | Open — requires further analysis; preliminary recommendation below |

---

## Original Recommendation

**Option 1** is the most orthogonal choice:

- `scope` remains the sole primitive construct for grouping
- An expression lambda is shorthand for an anonymous function that returns
  the value of its body expression.
- `do { ... }` is a named expression block (Tier 4 inline decision)
- Explicit `return` is mandatory in any callable entity — this is
  already established in function semantics

**Questions raised in the original analysis:**

1. Does the language need a `do { ... }` syntax, or is bare
   `{ ... }` in expression position automatically an expression block?
2. How do `for`, `if`, `while` interact with block syntax — do they
   introduce an implicit scope, or require explicit braces?
3. LLM Generability: can an LLM consistently distinguish expression
   position from statement position to generate correct block syntax?

---

## Selected Function Body Syntax

On 2026-11-29 the author selected `:=` to introduce the body of a named
function or a lambda. An expression body supplies the result directly.
A brace-delimited function body uses explicit `return` to produce a value.

```orthon
fun double = x := x * 2
x := x * 2

fun double(x: Int) := x * 2

fun double(x: Int): Int := {
    return x * 2
}
```

The examples are independent. In `fun double = x := x * 2`, `=` binds
the lambda to the name `double`, and `:=` introduces the lambda body.
The result annotation is omitted in the short named form shown here.

Inline lambda parameter forms:

```orthon
numbers.map(x := x * 2)
numbers.map((x) := x * 2)
numbers.map((x: Int) := x * 2)
numbers.reduce((acc, x) := acc + x)
numbers.map((x) := { return x * 2 })
```

Parentheses are optional for a single untyped parameter. Both `x := y` and
`(x) := y` introduce a lambda wherever an expression is allowed, including
outside a call argument. Local declarations and unpacking use `=`.
The author also selected explicit `return` for brace-delimited lambda
bodies. It returns from the lambda.

The author chose `:=` over the pipe forms `|x| expr` and `|x| = expr`
and the arrow form `(x) -> expr`. It provides one explicit separator and
leaves `->` available for a distinct role. The proposed ownership-transfer
use of `:=` in [EDR-074](../how/decision_records/architecture/EDR-074-declaration-by-assignment.md)
would conflict with the lambda form. The working transfer spelling is
[`$source`](../how/concepts/research/essential/OWNERSHIP_TRANSFER_OPERATOR.md#symbol-choice).

The selected forms are recorded for Phase 5 syntax review.

### Block Initializer

The author confirmed that a block initializer runs when its declaration is
evaluated. An explicit `return` from that block supplies the initializer's
value. If the declaration is inside a function, the function continues after
initialization. In a function or lambda body, `return` completes the call.
Ordinary conditional and loop blocks do not change the return target.

```orthon
fun double(x: Int): Int := {
    var result = {
        doubled = x * 2
        return doubled
    }
    return result
}
```

The author confirmed `var result = { ... }` for block initialization.
`=` binds the name to the value computed by the initializer. `:=`
introduces a function or lambda body, whether that body is an expression
or a brace-delimited block.

### Standalone Scope Block

The author confirmed that a standalone brace-delimited block executes at
its position and introduces a lexical [scope](../what/PRIMITIVE_BLOCKS.md).
It groups related operations, limits the visibility of names declared
inside, and bounds the lifetimes of resources owned by the scope. It
produces no value and does not change the target of `return`.

```orthon
{
    report = prepare_report()
    publish(report)
}
```

Creation-time `using` syntax remains open.

---

## Related Concepts

- `scope` primitive — [`PRIMITIVE_BLOCKS.md`](../what/PRIMITIVE_BLOCKS.md)
- `function` concept — [`what/concepts/FUNCTIONS.md`](../what/concepts/FUNCTIONS.md)
- `return` semantics — [`SEMANTIC_MODEL.md`](../what/SEMANTIC_MODEL.md) § Evaluation
- Expression position vs statement position — [`SYNTAX.md`](../what/SYNTAX.md) (Phase 5)

---

## Resolution

| Field | Value |
|-------|-------|
| **Decision date** | 2026-11-29 |
| **Chosen form** | `:=` introduces a named function or lambda body. Expression bodies supply a result directly. Brace-delimited function and lambda bodies use explicit `return` to produce a result. |
| **Initializer and standalone blocks** | `name = { ... }` evaluates a block immediately and binds its explicit return value. A standalone `{ ... }` introduces lexical scope, produces no value, and preserves the enclosing return target. |
| **Rationale** | A single callable body marker works for named and anonymous functions. Braces delimit scope, and explicit `return` identifies the result of a callable body or block initializer. |
| **Follow-up** | [Phase 5 syntax review](../how/syntax/README.md#decision-queue) must reconcile these decisions with the Semantic Model and Primitive Blocks. Creation-time `using` remains a separate syntax question. |
