# Ownership Transfer Operator `$`

> **⚠️ DRAFT — This document is a preliminary hypothesis.**
>
> This hypothesis explores concrete syntax for the ownership transfer concept.
> The concept itself (move semantics — transferring ownership from one binding
> to another, invalidating the source) is defined in `OWNERSHIP.md`. This
> document proposes `$` as the canonical syntax for that concept.
>
> The `move` keyword appearing in other hypotheses (`DELEGATE.md`,
> `IDENTITY_BASED_SAFETY.md`, `REGION_BASED_MEMORY_MANAGEMENT.md`) refers to
> the same underlying concept. `$` is one candidate syntax; the keyword form
> `move` is an alternative. Both express the same semantics.
>
> **Related:** `OWNERSHIP.md` (semantic model), `DELEGATE.md` (primary consumer
> of the move concept), `IDENTITY_BASED_SAFETY.md` (implicit move),
> `REGION_BASED_MEMORY_MANAGEMENT.md` (move as default).
> **Competing hypothesis:** [`@ownership` metaproperty](OWNERSHIP_METAPROPERTY.md).

---

## Issue (Why)

Ownership transfer from one variable to another (or into a container such as
a delegate) must be **explicit** in Orthon. Implicit transfer would cause
unexpected loss of access and undermine the memory-safety guarantees of a
GC-free language.

The original comparison used the `move` keyword as its baseline.

```
let b = move a
delegate(move lst)
release(move lst)
```

`move` is unambiguous and self-documenting, but it is verbose for an
operation that appears frequently in idiomatic code. In nested expressions
it becomes visually heavy:

```
delegate(move lst)
```

A lighter but equally explicit syntax is desirable — one that serves as a
unified marker of ownership transfer throughout the language.

---

## Hypothesis

The working notation prefixes the selected source name. Earlier examples
below illustrate the marker independently of binding syntax.

```
let a = List()
let b = $a                // b takes ownership, a is invalidated
let c = consume($b)       // transfer into a function
let shared = delegate($c) // transfer into a delegate
```

For **temporary / freshly-constructed values**, the operator is not required
because they have no long-term owner:

```
let nums = delegate([1, 2, 3])   // fresh — $ not needed
```

### Symbol Choice

`$source` is the working form for further review. The dollar sign evokes a
purchase or sale, where a resource changes owners. It marks the source of
the transfer and works wherever a value is consumed:

```orthon
destination = $source
consume($source)
return $source
```

These are independent examples. Each transfer makes the source binding
unusable. A separate `$=` operator would duplicate the assignment form.

**Open syntax conflict.** The
[Semantic Model's Evaluation section](../../../../what/SEMANTIC_MODEL.md#evaluation)
uses `"$prefix, $name!"` for string interpolation. This hypothesis reserves
`$` for ownership transfer. Interpolation needs a separate spelling, which
remains open.

### Precedence

**Receiver alternatives.** [Method Kinds M1 C](EXCLUSIVE_DECLARATIONS.md#review-decisions)
requires a visible transfer when a named owner supplies `$self`. Compare
the following alternatives for `fn freeze($self) -> Bytes`. Each row must
transfer the same value as `freeze($buffer)` would in function notation.

| Candidate | Receiver | Field as receiver, if moving the field is legal | Trade-off |
|---|---|---|---|
| [Prefix on the selected name](#prefix-on-the-selected-name) | `$buffer.freeze()` | `packet.$buffer.freeze()` | The same marker precedes a local name or a field. The member grammar must admit a marked field after a dot. |
| Tight prefix | `$buffer.freeze()` | `$(packet.buffer).freeze()` | A prefix binds more tightly than the dot. `$packet.buffer` would mark the whole packet. |
| Grouped prefix with tighter member access | `($buffer).freeze()` | `($packet.buffer).freeze()` | Explicit grouping preserves the operand boundary at the cost of parentheses. |
| Postfix | `buffer$.freeze()` | `packet.buffer$.freeze()` | The boundary is visible immediately before the call. Compare the different position in `freeze($buffer)`. |
| Mark the method | `buffer.$freeze()` | `packet.buffer.$freeze()` | The marker can look like part of the method name. |

If member access and invocation bind more tightly than a prefix, then
`$buffer.freeze()` groups as `$(buffer.freeze())`. That parse leaves the
receiver unmarked. Conversely, a tight prefix groups as `($buffer).freeze()`.
In that reading the call operates on the transferred value. A later use
of the original binding is invalid. A parser must determine the operand
before checking a signature.

Test `Buffer.create().freeze()` (fresh receiver), `buffer.sorted().freeze()`
(fresh owned result with the original still usable), and a marked transfer
followed by another call on the result. A borrowed view never qualifies as
an owned temporary. These tests do not settle partial moves.

#### Prefix on the selected name

**M4 A2 selected under [EDR-113](../../../decision_records/architecture/EDR-113-explicit-receiver-and-parameter-access-modes.md), syntax acceptance pending.** The marker
selects a name before any following member access or call. Read each
line independently. Assume `send`
consumes its argument or receiver and `b` is an owned field of `a`.

```orthon
other = $a
send($a)
return $a
$a.send()
other = a.$b
send(a.$b)
a.$b.send()
for x in $a { inspect(x) }
```

The marker precedes the name that selects the source. In `a.$b` the
source is the field at path `a.b`, even though only its last name is
marked. In `$a.b` the source is `a` itself. Whether subsequent access to
`b` is legal is a separate check. The rule must never choose between the
two sources by looking up the signature of `send`.

| Test | Prefix on the selected name | Postfix on the source |
|---|---|---|
| Consume the receiver | `$a.send()` | `a$.send()` |
| Consume the field | `a.$b.send()` | `a.b$.send()` |
| Pass the field to a function | `send(a.$b)` | `send(a.b$)` |
| Select a field below an index | `items[i].$b.send()` | `items[i].b$.send()` |

Two checks distinguish this proposal from nearby alternatives.

- `a.$send()` cannot transfer `a`. If `send` is a method, its name is
  not an owned field. If a callable field can move, the marker would
  select that field. Check this case when reviewing callable fields.
- An indexed element in `items[i]` has no final name. `$items[i]` marks
  the collection and `items[$i]` marks the index. The
  [Ownership review](OWNERSHIP_TRANSFER.md#indexed-element-transfer)
  will determine whether a direct element move is legal.

Moving a field requires an independent [partial move rule](OWNERSHIP_TRANSFER.md).
For example, check whether `a` may be used as a whole after `send(a.$b)`.
The choice of spelling grants no additional access.

### Fresh-Value Exemption

Temporary values — literals, constructor calls, and expressions whose result
has not been bound to a variable — do not require `$`:

```
let x = delegate(List())        // List() is fresh — no $ needed
let y = delegate([1, 2, 3])    // [1, 2, 3] is fresh — no $ needed
let z = delegate($existing)     // existing is a variable — $ required
```

The compiler infers that a temporary has no other owner and implicitly
transfers it. This keeps the common case concise while preserving
explicitness for named bindings.

---

## Design Principle

> **Ownership transfer is syntactically explicit. `$` is the single marker
> for "this binding gives up ownership here."**

The operator applies uniformly to all ownership-transfer contexts:

- Variable-to-variable assignment
- Function arguments (including delegate construction)
- Return from `release` (ownership return from a delegate)
- Any future construct that consumes ownership

No contextual rules. `$` means move. Always.

---

## Comparison with `move` Keyword

| Aspect | `$` (prefix operator) | `move` (keyword) |
|--------|----------------------|-------------------|
| Visual weight | 1 character | 4 characters + space |
| Nested expression density | `delegate($lst)` | `delegate(move lst)` |
| Discoverability | Must be learned | Self-documenting English |
| Conflict with other languages | `$` used in string interpolation (JS, PHP, C#) | `move` is a keyword in Rust, C++11 |
| Mnemonic | "value, resource" — abstract | "transfer" — direct |
| Orthon string interpolation | Not via `$` (planned: `"Hello {name}"`) | — |

---

## Examples

### Basic transfer

```
let a = List()
a.add(1)
let b = $a
// a.add(2)          // COMPILE ERROR: a was moved
b.add(2)              // OK
```

### Delegate construction

```
let lst = List()
lst.add(1)
let lst = delegate($lst)    // move into delegate, shadow with DelegatedContext
lst <- append(2)            // delegated call via <-
```

### Release from delegate

```
let lst = release($lst)     // ownership returned, delegate destroyed
lst.add(3)                  // direct call via . restored
```

### Function argument

```orthon
fn consume($data: Buffer)

source = Buffer.create()
consume($source)
# source is invalid here
```

### Fresh temporaries (no `$`)

```
let d1 = delegate(List())         // OK — fresh
let d2 = delegate([1, 2, 3])     // OK — fresh
let items = List()
let d3 = delegate($items)         // $ required — items is a named binding
```

---

## Policy Footprint

| Policy Type | Role in the concept |
|---|---|
| Ownership Policy | Core — `$` is the syntax for ownership transfer; the semantics are defined by `OWNERSHIP.md` |
| Lifetime Policy | Move invalidates the source binding; lifetime ends at the point of transfer |
| Allocation Policy | Move may require bytewise copy between arenas (see `REGION_BASED_MEMORY_MANAGEMENT.md`) |

---

## Trade-offs

### Advantages

- **Maximum conciseness** — one character, no keyword.
- **Visually conspicuous** — stands out in code, hard to miss.
- **Orthogonal** — a single operator for all ownership-transfer contexts
  (assignment, function arguments, delegate construction, release).
- **No keyword namespace conflict** — leaves `move` available if needed for
  other purposes, or keeps it as a secondary long-form.
- **Fresh-value exemption** keeps the common case clean.

### Disadvantages

- **`$` is widely used in other languages** for string interpolation, variable
  prefix, or shell expansion. Newcomers may initially misread it. Acceptable
  if Orthon uses `{name}` for interpolation and reserves `$` exclusively
  for ownership transfer.
- **No direct English mnemonic** — the meaning must be memorized rather than
  inferred from the word.
- **Source selection must be learned** — `a.$b` selects the field,
  while `$a.b` selects the whole receiver.
- **Requires the fresh-value exemption rule** — otherwise `delegate(List())`
  would need `$`, defeating the conciseness goal.

---

## Related Concepts and Alternatives

- **`move` keyword** — the baseline alternative from which this hypothesis
  departs. May remain as a secondary/documentation form.
- **Postfix `a$`** — considered for [receiver access](#precedence).
  A2 keeps the prefix position in signatures, arguments and receivers.
- **`@ownership` metaproperty** — a separate, competing hypothesis (see
  [`OWNERSHIP_METAPROPERTY.md`](OWNERSHIP_METAPROPERTY.md)). More verbose but
  more self-documenting. Uses the `@` operator as a universal metaproperty
  accessor.
- **Implicit move** (no syntax at all) — `y = x` transfers ownership silently.
  Rejected: violates Orthon's principle of explicitness. The loss of access
  to `x` must be syntactically visible.

---

## Open Questions

1. Should `$` be the **only** syntax for ownership transfer, or should
   `move` remain as an equivalent long-form (like `and`/`or` vs `&&`/`||`)?
2. Can the fresh-value exemption be formalized precisely? What exactly
   qualifies as "temporary" — only literals and constructors, or any
   expression whose result is not bound?
3. Does `$` interact correctly with the identity-based safety model
   (`IDENTITY_BASED_SAFETY.md`), where `.` methods may mutate `self`
   only if the compiler proves unique ownership?
4. Should `$` be overloadable for user-defined types (like Rust's `Deref`
   or C++ move constructors), or is it purely a compiler primitive?
5. How does `$` compose with pattern matching and destructuring? Does
   `let (a, b) = $(tuple)` move the entire tuple and then destructure?

---

## Decision History

| Date | Decision |
|------|----------|
| 2026-07-26 | Hypothesis created. `$` proposed as candidate syntax for the ownership transfer concept. `move` remains the concept name; `$` is one possible concrete syntax. `DELEGATE.md`, `OWNERSHIP.md`, and other files continue to use `move` as the concept term. |
| 2026-11-29 | The author selected `$source` as the working transfer form for further review and flagged the conflict with dollar-prefixed interpolation. |
| 2026-12-26 | M1 C retains explicit moves at calls. Receiver spelling remains open. The earlier tight-prefix claim contradicted its `$(a.b)` example. Both parses are now distinguished. |
| 2026-12-26 | M4 A2 selected for named sources, including fields. Indexed element transfer moved to the Ownership review. Final spelling remains subject to the syntax pipeline. |
