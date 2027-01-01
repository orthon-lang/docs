# Syntax Hypothesis Inbox

> Home for **open syntax hypotheses** — the syntax-lens mirror of
> `how/concepts/research/` (semantic hypotheses). Files here are
> Phase 5 (Syntax) **input material**: language comparisons and
> candidate spellings deferred from accepted concepts. They are not
> accepted Orthon specification.
>
> **Established by:** [EDR-087](../../how/decision_records/process/EDR-087-syntax-acceptance-process.md)
> (2026-08-15).
> **See also:** [`how/SYNTAX_PIPELINE.md`](../SYNTAX_PIPELINE.md) (the acceptance pipeline),
> [`what/syntax/`](../../what/syntax/) (accepted syntax records),
> [`what/SYNTAX.md`](../../what/SYNTAX.md) (hub — canonical reference),
> [`how/concepts/research/`](../concepts/research/) (semantic hypothesis inbox).

---

## Purpose

When an accepted concept defers its concrete syntax to Phase 5 (for
example, `EDR-027` deferred `: Type`, `EDR-074` deferred the annotation
syntax), the deferred syntax decision is recorded here as a **hypothesis
document**: one file per open syntax question, capturing the candidates,
the comparison, and the coupling with other syntax decisions. Phase 5
consumes this inbox, resolves each question through
[`SYNTAX_PIPELINE.md`](../SYNTAX_PIPELINE.md), and folds the result into
`what/syntax/` + the `what/SYNTAX.md` hub.

This inbox exists so no deferred syntax decision is lost when Phase 5
iterates concept-by-concept — it is the single inventory of "what still
needs a syntax decision".

## Conventions

- **Directory:** `how/syntax/` (How layer — design input, lowercase plural).
- **File naming:** `UPPER_SNAKE_SYNTAX.md` (content docs, UPPER_CASE per AGENTS.md §4.4).
- **Status header:** every file starts with a blockquote declaring
  *"Phase 5 input — syntax hypothesis; not a concept under current review."*
- **One question per file.** If a hypothesis spawns a distinct question, split it.
- **Coupling is explicit.** Each file lists the other syntax questions it
  couples with (same symbol, same position, same construct). The collision
  sweep also consults [`how/SYNTAX_EXCEPTIONS.md`](../SYNTAX_EXCEPTIONS.md):
  the queue tracks decisions, while the registry tracks exceptions and
  collision history.
- **Indexed here.** Every hypothesis is registered in the Decision Queue
  below; do not add a file without a queue row.
- **Coupled-by-pointer.** Some open syntax questions live in concept
  research docs (for example `CLOSURE_CAPTURE.md`,
  `TRAIT_BLANKET_IMPLEMENTATION.md`, `notes/code-block-semantics.md`).
  They are **not** moved here — they are registered by pointer so the queue
  remains the single inventory.

## Lifecycle

```
how/syntax/{NAME}.md          ◄── SYNTAX HYPOTHESIS INBOX (this directory)
      │                            Open question, candidates, coupling.
      ▼
Decision Pipeline (10 Q)      ◄── PRE-FILTER (reuse how/process/DECISION_PIPELINE.md)
      │                            Language feature? Library? Sugar? Optimisation?
      ▼
Coupling & Overload Check     ◄── SYNTAX-SPECIFIC (SYNTAX_PIPELINE.md § Stage 3)
Registry Check                     Collision sweep across ALL concepts and the
      │                            Syntax Exceptions Registry (EDR-100).
      │                            (precedents: EDR-086 `:`, EDR-083 `:` in ranges).
      ▼
Syntax Principles (5)         ◄── ACCEPTANCE CRITERIA (what/SYNTAX.md § Syntax Principles)
      │                            One concept→one syntax; one symbol→one meaning;
      │                            no significant whitespace; named before symbolic;
      │                            derived from semantics.
      ▼
Syntax Acceptance Gates       ◄── VALIDATION (DECISION_VALIDATION.md § Gate Selection —
      │                            "Syntax change" row: LOGICAL_CONSISTENCY,
      │                            CONCEPTUAL_SIMPLICITY, ARCHITECTURAL_INTEGRITY,
      │                            LLM_GENERABILITY; + optional USER_VALUE /
      │                            IMPLEMENTATION_INDEPENDENCE / LONG_TERM_MAINTAINABILITY).
      ▼
EDR (Architecture category)   ◄── FORMAL RECORD (per syntax decision)
      │
      ▼
what/syntax/{NAME}.md         ◄── ACCEPTED SYNTAX RECORD (accepted hypothesis → What layer)
      │
      ▼
SYNTAX.md hub + "Resolved"    ◄── HUB UPDATE (what/SYNTAX.md gains a pointer;
      │                            hypothesis doc marked "Resolved — see SYNTAX.md § …",
      │                            per RANGE_STEP.md precedent).
      ▼
PARSER.md                     ◄── GRAMMAR (concrete grammar updated)
```

**Unified Phase 5 input flow:**

```
research semantic concepts → EDR + concepts → deferred syntax decisions → EDR + resolved syntax
        (how/concepts/research/)   (EDR + what/concepts/)      (how/syntax/)      (EDR + what/syntax/ + SYNTAX.md hub)
```

## Decision Queue

All syntax questions (open and resolved). Status legend: **Open** — awaiting
Phase 5 resolution; **Resolved** — accepted (record in `what/syntax/` or an
EDR); **Rejected** — a binding negative decision.

**Human review** column: the solo author's explicit sign-off required by
[`SYNTAX_PIPELINE.md`](../SYNTAX_PIPELINE.md) Stage 6b —
`Reviewed-by · Date · Verdict [LOCKED / changes]`. Open items are
`Pending`; no EDR may be filed before the sign-off is populated and
agents/GSD flows must not self-certify it.

### Open (in this inbox)

| Question | Hypothesis doc | Deferral source | Coupled with | Status | Human review |
|----------|----------------|-----------------|--------------|--------|--------------|
| First receiver and parameter modes: `self`, `~self`, `$self` and the same prefixes on ordinary parameters | [Argument syntax](FUNCTION_ARGUMENT_SYNTAX.md) | [Method Kinds](../concepts/research/essential/EXCLUSIVE_DECLARATIONS.md#method-kinds-review) | [Contract members](CONFORMANCE_SYNTAX.md), named arguments, destructuring and function types | Accepted access rules under [EDR-113](../decision_records/architecture/EDR-113-explicit-receiver-and-parameter-access-modes.md). Both borrows are unmarked at calls. | Direction agreed, syntax pending |
| Prefix the selected source name in `$a.send()` and `a.$b.send()` | [Prefix on the selected name](../concepts/research/essential/OWNERSHIP_TRANSFER_OPERATOR.md#prefix-on-the-selected-name) and [alternatives](../concepts/research/essential/OWNERSHIP_TRANSFER_OPERATOR.md#precedence) | [Method Kinds M4](../concepts/research/essential/EXCLUSIVE_DECLARATIONS.md#review-decisions) | [Indexed element transfer](../concepts/research/essential/OWNERSHIP_TRANSFER.md#indexed-element-transfer), callable fields, [dollar sign roles](../SYNTAX_EXCEPTIONS.md#active-entries) | A2 selected for named sources under [EDR-113](../decision_records/architecture/EDR-113-explicit-receiver-and-parameter-access-modes.md). Final syntax pending. | Author confirmed direction on 2026-12-26 |
| Spelling and placement of the effect clause on `fn` | [Effect Footprint E1](../concepts/research/essential/EFFECT_FOOTPRINT.md#declaring-external-effects) | [Method Kinds D8](../concepts/research/essential/EXCLUSIVE_DECLARATIONS.md#related-reviews) | [Closure capture](../concepts/research/essential/CLOSURE_CAPTURE.md), `deps`, `using`, invocation and contract clauses | Single declaration kind selected in research. Syntax pending. | Author confirmed option A on 2026-12-27 |
| How should an explicit totality guarantee be written? | [Effect Footprint E7.2.3.1](../concepts/research/essential/EFFECT_FOOTPRINT.md#minimum-evidence-for-termination) | [Contract checks](../concepts/research/essential/EFFECT_FOOTPRINT.md#failure-and-termination-of-contract-checks) | Function types, trait operations and [execution contracts](../concepts/research/important/EXECUTION_CONTRACTS.md) | Explicit requirements are optional and checked. `total` is provisional. | Author confirmed option C for semantics on 2026-12-31 |
| How do functions and modules express a restriction covering dependent effects? | [Effect Footprint E7.1](../concepts/research/essential/EFFECT_FOOTPRINT.md#module-limits) | [Module isolation](../decision_records/architecture/EDR-072-context-limited-modules.md) | Module headers and function effect clauses | Strict limits cover the whole computation. `forbids` is provisional. | Author confirmed option C for semantics on 2026-12-30 |
| How does `dyn Trait` spell an explicit effect bound for an operation? | [Effect Footprint E6.3.2](../concepts/research/essential/EFFECT_FOOTPRINT.md#bounds-on-dynamic-trait-handles) | [Dispatch guarantees](../concepts/research/essential/EFFECT_FOOTPRINT.md#dispatch-guarantees) | [Trait handles](../../what/concepts/TRAITS.md#static-vs-dynamic-dispatch) and effect clauses | Omission preserves inferred or dependent bounds. Syntax pending. | Author confirmed option C for semantics on 2026-12-30 |
| How does a signature expose a recoverable condition and typed rejection? | [Checked Application declaration](CHECKED_APPLICATION_SYNTAX.md#declaration) | [Single declared result](../concepts/research/essential/CHECKED_APPLICATION.md#single-declared-result) | Default rejection, body failures and `if/else` | The author prefers `-> T if`. Test visibility of the outer result and the open rejection keyword. | Pending |
| How can a caller explicitly request checked application without an expected type? | [Checked Application syntax](CHECKED_APPLICATION_SYNTAX.md) | [Call model review](../concepts/research/essential/CHECKED_APPLICATION.md#one-call-form-under-review) | Postfix propagation, direct match and local inference | Compound operator withdrawn. Single `?` role contested. | Pending |
| Can a return use a trailing condition? | [Conditional return](CONDITIONAL_RETURN_SYNTAX.md) | [Early exit evidence](../concepts/research/essential/CHECKED_APPLICATION.md#minimum-static-evidence) | Conditional expressions, return targets, propagation and flow facts | Test `return 0 if b == 0` as sugar for a guarded return | Pending |
| Named equality forms for all operands | [Type system review](../../what/TYPE_SYSTEM.md#proposed-minimum-for-v01) | [EDR-017 mapping](../../what/concepts/EQUALITY.md#named-function-equivalents) | `===` with `equal`, `==` with `eq` via `Eq` | Review direction agreed, amendment pending | Pending |
| Width-constrained integers and unsigned range notation | [Integer Semantics](../concepts/research/essential/INTEGER_SEMANTICS.md#width-signedness-and-type-identity) | Integer semantics research | Generic argument syntax, constrained types | Open | Pending |
| Public integer interval notation such as `Int<min..max>` | [Integer Semantics](../concepts/research/essential/INTEGER_SEMANTICS.md#collection-indices-and-lazy-ranges) | Index proof research | Range syntax, refinement types, generic argument syntax | Open if a public interval type is selected | Pending |
| Collection call `items(20, 40)` versus named endpoint search | [Finding a contiguous slice by endpoint values](../concepts/research/deferrable/COLLECTIONS_FUNCTIONAL_API.md#finding-a-contiguous-slice-by-endpoint-values) | [Span bounds review](../concepts/research/essential/INTEGER_SEMANTICS.md#indexing-compatibility) | Callable values, positional slices, filtering | Deferred pending a library use case | Pending |
| Integer literal width suffixes versus existing type annotations | [Integer Semantics](../concepts/research/essential/INTEGER_SEMANTICS.md#overload-resolution-for-integer-literals) | Integer semantics research | Literal types, width-constrained integer notation, overload resolution | Open | Pending |
| Return type of a call through a type name | [Type call result](CONFORMANCE_SYNTAX.md#type-call-result) | Natural numbers research | `Callable`, constrained types, error type notation | Direction locked; final syntax acceptance pending | Author confirmed that the selected `call` determines the result type |
| Type annotation: `x: Type` vs `Type x` | [TYPE_ANNOTATION_SYNTAX.md](TYPE_ANNOTATION_SYNTAX.md) | EDR-027, EDR-074 | SHADOWING, FUNCTION_ARGUMENT, FUNCTION_RETURN, FUNCTION_RETURNING_FUNCTION | Open (Decision Pipeline run 2026-08-15) | Pending |
| Rebinding / capture: `var` vs `let`; explicit capture (not `using`) | [REBINDING_SYNTAX.md](REBINDING_SYNTAX.md) | EDR-074 (Principle 5) | SHADOWING (folded), TYPE_ANNOTATION, CLOSURE_CAPTURE | Open (2026-08-19) | Pending |
| Argument syntax: `(a: Int)` vs `(Int a)` | [FUNCTION_ARGUMENT_SYNTAX.md](FUNCTION_ARGUMENT_SYNTAX.md) | ITERATOR_PROTOCOL review (2026-08-05) | FUNCTION_RETURN, FUNCTION_RETURNING_FUNCTION, TYPE_ANNOTATION | Open | Pending |
| Return-type placement: suffix `->` vs prefix | [FUNCTION_RETURN_SYNTAX.md](FUNCTION_RETURN_SYNTAX.md) | ITERATOR_PROTOCOL review (2026-08-05) | FUNCTION_ARGUMENT, BOUNDS_IN_ANGLE_BRACKETS, lambda syntax | Open | Pending |
| Function-type notation / `->` overload | [FUNCTION_RETURNING_FUNCTION.md](FUNCTION_RETURNING_FUNCTION.md) | FUNCTIONS review (2026-08-07) | FUNCTION_RETURN, FUNCTION_ARGUMENT, CLOSURE_CAPTURE, lambda syntax | Open | Pending |
| Eliminate `where`: all bounds in `<>` | [BOUNDS_IN_ANGLE_BRACKETS.md](BOUNDS_IN_ANGLE_BRACKETS.md) | FUNCTIONS review (2026-08-07); revises EDR-086 | FUNCTION_RETURN, FUNCTION_ARGUMENT, FUNCTION_RETURNING_FUNCTION, CLOSURE_CAPTURE, TRAIT_BLANKET_IMPLEMENTATION | Open | Pending |
| Conformance word and position: `impl ... for` vs `obeys` (candidate: `obeys`, replaces `impl`) | [CONFORMANCE_SYNTAX.md](CONFORMANCE_SYNTAX.md) | CONTRACTS review (2026-10-19); TRAIT_CONTRACT_UNIFICATION | BOUNDS_IN_ANGLE_BRACKETS (signature tail), FUNCTION_RETURN, FUNCTION_RETURNING_FUNCTION (`->` overload), TRAIT_BLANKET_IMPLEMENTATION | Open (candidate `obeys`; blocked on the semantic hypothesis, opened 2026-10-19; the position P1/P2/P3 and the receiver spelling block the grammar of EDR-098, R14) | Pending |
| Finite literal choices in a named constrained type | [Constrained type shorthand](CONSTRAINED_TYPE_SYNTAX.md#finite-literal-choices) | EDR-043, EDR-045, EDR-080, C-008 | [Existing separator roles](../SYNTAX_EXCEPTIONS.md), ADT variants | Open pending semantic amendments and Phase 5 review | Pending |
| Constrained type input binding: `requires name where predicate` | [CONSTRAINED_TYPE_SYNTAX.md](CONSTRAINED_TYPE_SYNTAX.md) | EDR-080; UAT G-04.1-1a | BOUNDS_IN_ANGLE_BRACKETS (`where`), block/lambda syntax, dependency `require` | Open; explicit naming and preferred candidate confirmed 2026-12-06 | Author confirmed direction 2026-12-06; final syntax review pending |
| ADT variant separator: retain `\|` or use `\|\|` or another form | [ADT_VARIANT_SEPARATOR_SYNTAX.md](ADT_VARIANT_SEPARATOR_SYNTAX.md) | EDR-039 (ADT), EDR-045 (union types); 2026-11-03 review of the `\|` exception | Logical OR `\|\|` (EDR-060), structural unions `\|` (EDR-045), syntax exceptions registry | Open (collision registered 2026-11-03; no new separator accepted) | Pending |

### Open — coupled by pointer (not relocated)

| Question | Home document | Status | Human review |
|----------|---------------|--------|--------------|
| Qualified call syntax for named operator equivalents | [Subtraction in Natural Numbers](../concepts/research/important/NATURAL_NUMBERS.md#subtraction) | Open; `operators.difference(a, b)` is illustrative | Pending |
| Named function and lambda body syntax | [Code Block Semantics](../../notes/code-block-semantics.md#selected-function-body-syntax) | `:=` selected as the body separator | Author selected 2026-11-29; Phase 5 review pending |
| Block initializer syntax and return target | [Code Block Semantics](../../notes/code-block-semantics.md#block-initializer) | `=` selected for block initialization; `return` supplies the initializer value | Author confirmed 2026-11-29; Phase 5 review pending |
| Standalone scope block | [Code Block Semantics](../../notes/code-block-semantics.md#standalone-scope-block) | Bare braces introduce a lexical scope and preserve the enclosing return target | Author confirmed 2026-11-29; Phase 5 review pending |
| Ownership transfer spelling | [OWNERSHIP_TRANSFER_OPERATOR.md](../concepts/research/essential/OWNERSHIP_TRANSFER_OPERATOR.md) | Open; v0.1 requires an essential transfer form | Pending |
| Dynamic field extension notation (`dynamic` is provisional) | [DYNAMIC_FIELD_EXTENSION.md](../concepts/research/deferrable/DYNAMIC_FIELD_EXTENSION.md#syntax-status) | Deferred (2026-12-05); blocked on semantic review of the capability; no syntax acceptance scheduled | Pending |
| Returned-borrow relationship and result notation | [OWNERSHIP_BORROW_SCOPES.md](../concepts/research/essential/OWNERSHIP_BORROW_SCOPES.md) | Open; full interface form for v0.1, `-> buffer` shorthand deferred beyond v0.1 | Pending |
| Call/construction-site `using`: standalone provision form | [Dependency Slots: `using` Position Rule](../../what/concepts/REQUIRE_USING_DEPENDENCY_SLOTS.md#using-position-rule) | External `using`; construct into a local binding before consumption; nested alternatives not selected; exact grammar routed to Phase 5 | Reviewed-by: mniedre · Date: 2026-12-06 · Verdict: LOCKED (direction); final syntax acceptance pending |
| Creation-time `using` in function literals and access modes such as `$param` | [Closure capture](../concepts/research/essential/CLOSURE_CAPTURE.md#capture-and-ownership-transfer), [function bodies](../../notes/code-block-semantics.md#selected-function-body-syntax) | EDR-081 fixes the binding time. Reuse of parameter modes and spelling remain open. | Pending |
| Blanket-impl syntax | `../concepts/research/important/TRAIT_BLANKET_IMPLEMENTATION.md` | Open (coupled) | Pending |
| Behavioral specification declaration name (`contract`, `trait`, `spec`, or virtual type) and name of multi-instance contracts (conformance spelling tracked in [CONFORMANCE_SYNTAX.md](CONFORMANCE_SYNTAX.md)) | [TRAIT_CONTRACT_UNIFICATION.md](../concepts/research/essential/TRAIT_CONTRACT_UNIFICATION.md), Open Question 2 | Open (opened 2026-10-18, candidates added 2026-11-10). Virtual type may require a semantic review if it denotes a value type. | Pending |
| Error type notation: `!T` vs `Result<T>` with an inferred `E`, tags as types, the top error type, and the other meanings of `!` (forced unwrap, negative bounds) | `../concepts/research/essential/ERROR_REPRESENTATION_UNIFICATION.md` (semantics hypothesis; notation open — spellings provisional) | Open (coupled — syntax only; opened 2026-10-21) | Pending |

| Tail-call/resource contract spelling: `@tailrec` vs `guarantees stack: constant`; `ensures` vs a separate `guarantees` category and its relationship to `effects` | [H4 — Execution Contracts](../concepts/research/important/EXECUTION_CONTRACTS.md), [H1 — TRE](../concepts/research/important/TAIL_RECURSION_ELIMINATION.md) | Open (research/unverified, 2026-11-17; blocked on scope and enforcement; no equivalence accepted) | Pending |

### Resolved (accepted — record in `what/syntax/`)

| Question | Record | Decision | Status | Human review |
|----------|--------|----------|--------|--------------|
| Invocation context operators `<-` / `|>` | [INVOCATION_SYNTAX.md](../../what/syntax/INVOCATION_SYNTAX.md) | EDR-085 | Resolved | EDR-085 (accepted) |
| Range literal `1..N`, `range(a,b)`, `.step(n)` | [RANGE_SYNTAX.md](../../what/syntax/RANGE_SYNTAX.md) | EDR-083 | Resolved | EDR-083 (accepted) |
| Generics: `<>` parameters, `as` bounds, `+` conjunction | [GENERICS_SYNTAX.md](../../what/syntax/GENERICS_SYNTAX.md) | EDR-086 | Resolved | EDR-086 (accepted) |
| Generator expression `gen(...)` | [GENERATOR_EXPRESSION_SYNTAX.md](../../what/syntax/GENERATOR_EXPRESSION_SYNTAX.md) | EDR-092 | Resolved | EDR-092 (accepted) |
| Collection literals `[1,2,3]`, `{"a":1}`, `{1,2,3}` | EDR-041 (concept) | EDR-041 | Resolved (record in `what/syntax/` pending Phase 5) | EDR-041 (accepted) |
| No significant whitespace | — | EDR-076 (rejected) | Rejected (binding negative) | EDR-076 (rejected) |
