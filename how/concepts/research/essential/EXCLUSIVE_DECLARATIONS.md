# Terminology Analysis and Transition to Exclusive Declarations

## Method Kinds review

**Status (2026-12-26).** M1 C, M2 B, M3 B and M4 A2 are locked for the
research review. The [Q4 recheck](../../../gates/DECISION_LOG.md#method-kinds-q4-recheck)
clears the transfer visibility objection. The author confirmed summary
decisions D1–D7 and completed teach-back. D8 remains open in
[Effect Footprint](EFFECT_FOOTPRINT.md#declaring-external-effects).
Formal acceptance and syntax review remain pending.
[EDR-013](../../../decision_records/architecture/EDR-013-semantic-model.md)
and [EDR-016](../../../decision_records/architecture/EDR-016-primitive-blocks.md)
still govern the language. Sections 1–9 below preserve the earlier alternative.

**Goal.** Let a caller determine required access and what remains usable
after a call from the visible signature, including a contract in a different
module. Use one parameter rule for receivers and other arguments.

Illustrative signatures for the review follow.

```orthon
type Buffer {
    fn create() -> Buffer
    fn size(self) -> Int
    fn sorted(self) -> Buffer
    fn append(~self, value: Byte)
    fn freeze($self) -> Bytes
}
```

An instance method declares the receiver first. The enclosing type supplies
its type. A function declared inside a type without a receiver is associated
with that type. A free function has no receiver. Read-only access covers
both observation and transformation. Exclusive access permits mutation
without requiring a write. Taking ownership permits mutation within the
type's rules, even if the former binding was immutable.

The new owner may forward the value, change and return it, decompose it,
release it or enqueue it for another owner. A move invalidates the former
binding. It need not destroy the entity. A by-value result uses `-> T`.
Partial moves and the lifetimes of borrowed results remain with
[Ownership Transfer](OWNERSHIP_TRANSFER.md) and [Borrow Scopes](OWNERSHIP_BORROW_SCOPES.md).

### Review decisions

| Question | Alternatives | Author selection and cost |
|---|---|---|
| M1. Where are access modes visible? | Use the signature alone (A1), repeat both markers or mark only transfers at calls. | **C.** The signature declares the mode. Calls leave both borrows unmarked and explicitly mark transfer from a named owner, including a receiver. A1 was withdrawn because it hid loss of ownership at the last use. |
| M2. What replaces `new`? | Keep a transforming kind, require a fresh result type, or use value semantics and postconditions. | **B.** A sorted value may equal the original and share storage under [copy-on-write](../../../../what/concepts/COPY_ON_WRITE.md). For reference types, `ensures not (result is self)` rules out the same entity. It guarantees neither recent creation nor disjoint nested state. |
| M3. Which implementations satisfy a contract? | Require exact modes, permit weaker borrowing, or adapt ownership to borrowing. | **B.** Compare modes per parameter, including the receiver. The public signature governs a call through the contract even when the compiler knows the concrete implementation. |
| M4. Where is the consuming receiver marked? | Group a prefix expression, use a postfix, mark the method or prefix the selected source name. | **A2.** Write `$b.freeze()` for a binding and `packet.$buffer.freeze()` for a field when moving it is legal. The name determines the source before signature checking. [Indexed elements](OWNERSHIP_TRANSFER.md#indexed-element-transfer) remain with Ownership. |

| Contract parameter | Permitted implementation modes |
|---|---|
| `x` | `x` |
| `~x` | `~x`, `x` |
| `$x` | `$x` |

The table is a necessary access check. The result, lifetime, bounds and
behavioral obligations still apply. For example, a read-only implementation
cannot promise an exclusive view of its receiver merely by matching the
`~self` row. Reconsider C in a later version only with an account of who
owns and releases the value on every exit and which returned views remain valid.

### Amendment boundary and checks

**M1 C preserves [Semantic Invariant 6](../../../../what/SEMANTIC_MODEL.md#semantic-invariants).**
Given a free function `fn freeze($buffer: Buffer) -> Bytes`, write
`freeze($b)` for a named owner and `freeze(Buffer.create())` for a fresh
owned value. Both `b.size()` and `b.append(42)` leave the borrow implicit
at the call. The signature still determines which access the caller needs.
The selected [receiver spelling](OWNERSHIP_TRANSFER_OPERATOR.md#prefix-on-the-selected-name)
identifies the owner relinquishing access. Last use alone never authorizes a move.

Illustrative calls in the selected notation follow. Each line starts from
an independent state with the required access.

```orthon
b.size()
b.append(42)
bytes = $b.freeze()
bytes = freeze($b)
bytes = Buffer.create().freeze()
bytes = packet.$buffer.freeze()
```

In the final example the source is `packet.buffer`. Moving the whole
packet would mark `packet` instead. This example is conditional on the
field being movable. It does not establish a partial move rule.

| Discriminating case | Expected outcome under the proposal |
|---|---|
| Read `b.size()` twice. Replace the first read with `freeze($b)`. | Accept the first program. Reject the second read after transfer. The marked consuming method must have the same consequence. |
| Call `freeze(b)` or `b.freeze()` on a named owner. Compare with a fresh `Buffer.create().freeze()`. | Reject both missing markers even at last use. Accept the fresh receiver. |
| Pass an exclusively accessible mutable buffer to `append`. Retain a shared view used after the call. | Accept the first call. Reject the conflicting borrow in the second program. |
| Pass an immutable owned buffer to `freeze` with the transfer marker, then try the same with a shared borrow. | Allow transfer from the owner. Reject transfer through the borrow. |
| Change an imported parameter from read to take. | Recheck clients. An unmarked call with a named owner now fails even if no later read occurs. |
| Implement a contract's `~self` with `self`. Reverse the modes. | Allow the first direction if all other obligations hold. Reject the reverse. Check the public exclusive requirement through both generic and dynamic dispatch. |
| Implement `$self` with `self` or `~self`, or the reverse. | Reject all four mismatches. No implicit ownership adapter exists. |

These are specification tests. See the [review evidence](../../../gates/DECISION_LOG.md#method-kinds-review-evidence)
for the interaction checks and limits of validation.

### Decision scope and return point

The semantic amendment would replace the receiver classification in
EDR-013 decision 3 and the function tags in EDR-016 with parameter modes.
Invariant 6 remains in force. Coordinate the matching rule with decision 19
of the proposed [EDR-098](../../../decision_records/architecture/EDR-098-trait-contract-unification.md).
The [syntax queue](../../../syntax/README.md#decision-queue) retains A2 as
the preferred spelling. Neither a new effect system nor a general right
to move out of a collection follows from this review.

**Decision summary confirmed by the author (2026-12-26).** D1 unifies
functions and methods through an explicit first receiver. D2 applies
the three access modes to all parameters. D3 transfers responsibility
without requiring destruction of identity. D4 uses independent values
and postconditions for result guarantees. D5 marks transfers from named
owners at calls and leaves both borrows unmarked. D6 places the marker
before the selected source name. D7 permits weaker borrowing in an
implementation while requiring exact ownership matching.

**Teach-back completed (2026-12-26).** The author distinguished the three
parameter modes and the explicit transfer of a named source. For a contract
declaring `lookup(~self, key: String)`, the author identified `self` and
`~self` as compatible receiver modes. The caller grants exclusive access
and retains ownership. An implementation taking `$self` would consume the
receiver and requires a contract that explicitly grants ownership.

**Next step.** Obtain human sign-off on the semantic amendment. Keep A2
as the working notation pending [syntax review](../../../SYNTAX_EXCEPTIONS.md#active-entries)
of the dollar sign and interpolation. Reopen M4 if a named receiver cannot be
identified before type checking. Reopen M3 if mode weakening would relax
a caller obligation or grant an unsupported result lifetime. Otherwise
keep the remaining Ownership and syntax work in the linked reviews.
Complete validation and explicit human sign-off before filing an EDR.

### Related reviews

- [Effect Footprint](EFFECT_FOOTPRINT.md#declaring-external-effects) compares
  a single `fn` with declared effects against a separate effectful kind.
  Receiver access stays independent of this choice.
- [Mutability](MUTABILITY.md) covers immutable bindings by default, `var`
  for mutation, removal of `val` and possible `let` shadowing.
  [Closure Capture](CLOSURE_CAPTURE.md) owns the `deps` replacement for
  `require` with `using` retained.
- [Contract unification](TRAIT_CONTRACT_UNIFICATION.md) covers inline and
  named contracts, conformance spelling and any stronger freshness predicate.
  [Checked Application](CHECKED_APPLICATION.md) owns typed rejection for
  `requires` and whether a rejected call consumes an argument.
- The [syntax queue](../../../syntax/README.md#decision-queue) tracks parameter
  notation. Named arguments, defaults and unpacking need the same mode check
  after argument binding.

## 1. How Well Does `mut` Fit Its Meaning?

`mut` (from *mutable*, *mutation*) is a short and widely accepted marker for mutability. In Rust it marks mutable bindings and references; in our project it marks the effect of a method.

**Pros:** recognizability, conciseness, direct association with mutation.

**Cons:** in Rust, `mut` is not a method effect but a property of bindings/references, which can be confusing. Moreover, `mut` is a modifier that must be combined with `fun` (`mut fun`), creating two orthogonal dimensions: "this is a function" and "it mutates." This overloads the syntax.

## 2. The `proc` Idea Instead of `mut` and Exclusive Declarations

`proc` (procedure) in many languages (Pascal, Nim, early Rust) denotes a block of code that performs actions, usually with side effects, and often does not return a value. In our model, a mutating method is precisely a procedure that changes an object's state.

If we introduce `proc` as a **standalone keyword for method declaration** rather than as a modifier, we get four mutually exclusive forms:

- **`proc`** — mutating operation (identity preserved). May return a value (like `pop`) or nothing.
- **`fun`** — pure read-only operation. Does not mutate `self`, always returns a value (void is permitted but meaningless).
- **`trans`** — transforming operation (identity changed). Does not mutate `self`, always returns a new value.
- **`into`** — consuming operation (identity destroyed). Takes `self` by value and returns a value derived from its parts; the receiver is invalid after the call. The **phoenix method**: the receiver dies, but its contents are reborn in the returned value.

These four keywords simultaneously declare the method and specify its effect. No combinations like `mut fun` or `new fun` are needed. The syntax becomes cleaner and more declarative.

## 3. What It Looks Like in Code

```
class List<T> {
    items: Array<T>

    // Read-only (fun) — always return a value, self unchanged
    fun len() -> Int { self.items.len() }
    fun get(idx: Int) -> T { self.items[idx] }

    // Mutating (proc) — may return a value or nothing
    proc append(item: T) { self.items.push(item) }
    proc sort() { self.items.sort() }
    proc pop() -> T {
        let val = self.items.last()
        self.items.removeLast()
        return val
    }

    // Transforming (trans) — always return a new value
    trans sorted() -> List<T> { List(self.items.sorted()) }
    trans pop_child() -> (List<T>, T) {
        let new_items = self.items.withoutLast()
        return (List(new_items), self.items.last())
    }

    // Consuming (into) — takes self by value, returns a value from its parts
    into iter() -> Iterator<T> { self.items.into_iter() }
}

fun demo() {
    let nums = List([1, 2, 3])

    // fun-calls (no restrictions)
    let size = nums.len()
    let first = nums.get(0)

    // proc-calls (require uniqueness)
    nums.append(4)
    nums.sort()
    let last = nums.pop()

    // trans-calls (always allowed)
    let sorted = nums.sorted()
    let (new_list, elem) = nums.pop_child()

    // into-calls (consume the receiver)
    let it = nums.iter()
}
```

## 4. Advantages of Exclusive Declarations

- **No effect matrix**: no need to think about whether `mut` combines with `new` or `fun` with `mut`. Four orthogonal categories, each with its own keyword.
- **Less noise**: instead of `mut fun append(...)`, simply write `proc append(...)`. Lines are shorter and more expressive.
- **Semantic precision**:
  - `proc` clearly says: "this is an action, it mutates the object."
  - `fun` — "this is a pure computation over the object."
  - `trans` — "this is a factory for a new value derived from the current one."
  - `into` — "this consumes the object and returns its contents reborn."
- **Simplified ABI**: each method has exactly one effect tag, no ambiguity.
- **Familiarity**: developers are familiar with `proc` (Pascal, Nim), `fun` (ML, Kotlin), and `into` (Rust `into_*`). The transform kind is spelled `trans`, avoiding `new`'s construction connotation.

## 5. Relationship to Rust's read/mutate/consume and the Two Axes

The four kinds map onto the Rust closure trichotomy (`Fn`/`FnMut`/`FnOnce`)
as receiver modes: `fun` ↔ `Fn` (read), `proc` ↔ `FnMut` (mutate),
`trans` ↔ `&self -> T` (read, returns a fresh value), `into` ↔ `FnOnce`
(consume). The ACID analogy was considered and rejected: only Isolation
(and loosely Consistency) map, while Atomicity and Durability have no
analog — `proc` makes no atomicity promise.

The kinds form the **ownership axis**: what a method does to `self`. They
are orthogonal to the **effect axis** — whether a callable affects
captures or globals — which is expressed by `using` (captures) and
`@modifies` (globals/I/O). Lambdas, anonymous functions, and free
functions have no `self`, so they are not classified by the four kinds;
their external link is declared via `using`. See
[`EFFECT_FOOTPRINT.md`](EFFECT_FOOTPRINT.md) for the unified model.

## 6. Possible Trade-offs

- **`proc` and return values**: in some languages, `proc` implies no return value. But we can clearly state that `proc` may return a value (like a function, but with mutation). This breaks tradition, but is pragmatic. The alternative — forbidding returns from `proc` and requiring a `trans`-version for `pop` returning a tuple — would force the programmer to create a new variable for simple element extraction, which can be inconvenient and wasteful. Better to allow `proc pop() -> T`.
- **`trans` and void**: `trans` must always return a value; otherwise it is meaningless. The compiler may require a non-void return type.
- **Strictness of separation**: a method that both mutates and returns a new value (like `pop` in its `proc` version) is no longer "only mutating" — it is mixed. But this is acceptable: `proc` covers any operation involving mutation, including returning partial data. If strict purity is needed, a `proc`-less `extract` category could be added, but that is overkill initially. `extract` is distinct from `into`: `extract` addresses the mutate-and-return mix (a `proc` purity concern), while `into` is ownership transfer (consumes `self`).

## 7. Comparison with the Previous Model (`mut`, `new`, `fun`)

| Criterion | Previous (modifiers) | New (exclusive `proc`/`fun`/`trans`/`into`) |
|-----------|----------------------|---------------------------------------------|
| Keywords in declaration | 2 (`mut fun`) | 1 (`proc`) |
| Effect explicitness | Effect is an extra annotation | Effect is built into the declaration kind |
| Call uniformity | `.` always | `.` always |
| Learning curve | Must remember combinations | Four non-overlapping variants |

## 8. Recommendation

Use the exclusive declaration model: `proc` for mutating, `fun` for pure, `trans` for transforming operations, `into` for consuming operations. This makes the language more declarative, removes "effect modifiers," and aligns the syntax with the tradition where procedures and functions differ at the declaration level.

## 9. Conclusion

`mut` as a term is adequate, but the combination `mut fun` is redundant. `proc` better conveys the meaning of a mutating action, and the four kinds (`proc`/`fun`/`trans`/`into`) form a clean system of non-overlapping method declaration forms — including the phoenix method `into`, where the receiver dies and its contents are reborn in the returned value. This improves readability, simplifies the compiler, and eliminates the "effect matrix" while retaining all memory safety guarantees without GC and without a borrow checker.
