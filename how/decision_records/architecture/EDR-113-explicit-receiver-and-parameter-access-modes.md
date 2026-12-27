# EDR-113: Explicit Receiver and Parameter Access Modes

**Status:** Accepted

**Date:** 2026-12-26

**Category:** Architecture

**Scope:** Language semantics and static compatibility

**Human Sign-off:** Reviewed-by: mniedre · Date: 2026-12-26 · Verdict: LOCKED

**Amends:** [EDR-013](EDR-013-semantic-model.md), decision 3 on function-level
mutation, and [EDR-016](EDR-016-primitive-blocks.md), the declaration tags
on the function primitive. Both records remain in force elsewhere.
[Semantic Invariant 6](../../../what/SEMANTIC_MODEL.md#semantic-invariants)
is unchanged.

### Context

A list can answer a size query or return a sorted value with exactly the
same access to its receiver. The former `fun` and `new` tags divided those
operations by their result. The `proc` tag covered in-place mutation, while
the three tags lacked a way to take ownership. Other parameters can require
the same access as the receiver. A caller needs to know both what access to
provide and which bindings remain usable.

### Decision

The author approved D1–D7 in the [Method Kinds review](../../concepts/research/essential/EXCLUSIVE_DECLARATIONS.md#decision-scope-and-return-point).
Examples use working notation. This record accepts the access rules and
source selection. Final tokens and grammar follow the [syntax pipeline](../../SYNTAX_PIPELINE.md).

```orthon
type Buffer {
    fn create() -> Buffer
    fn size(self) -> Int
    fn sorted(self) -> Buffer
    fn append(~self, value: Byte)
    fn freeze($self) -> Bytes
}

fn freeze_buffer($buffer: Buffer) -> Bytes
```

1. **D1. Receiver.** An instance method declares `self` first. Its type
   follows from the enclosing type. A function declared in the type
   without a receiver is associated with the type. A free function has
   no receiver. Retire `fun`, `proc` and `new` as receiver classifications.
2. **D2. Access.** Every parameter has a mode. Unmarked parameters borrow
   for reading. An exclusive borrow (`~x`) permits writing without requiring it.
   An owning parameter (`$x`) takes responsibility for the value. These modes
   apply independently to each parameter, including `self`.
3. **D3. Transfer.** A completed move invalidates the source binding.
   The new owner may mutate the value within its type's rules even when
   the previous binding was immutable. The owner can return it, forward
   it, decompose it where permitted, release it or enqueue it. Moving
   does not imply destruction of identity.
4. **D4. Result.** The return contract is independent of receiver access.
   An ordinary by-value result needs no ownership modifier on its type.
   [Value independence](../../../what/concepts/COPY_ON_WRITE.md) permits
   a sorted copy to compare equal and share storage. For a reference result,
   `ensures not (result is self)` excludes receiver identity. It does not
   prove fresh allocation or independence of nested references.

The following calls are independent examples with the required access.

```orthon
b.size()
b.append(42)
bytes = $b.freeze()
bytes = freeze_buffer($b)
bytes = Buffer.create().freeze()
bytes = packet.$buffer.freeze()
```

5. **D5. Visibility.** Both borrows are unmarked at calls. The visible
   signature determines which one the caller must supply. A move from a
   named owner requires an explicit marker at the transfer site, even at
   last use. A fresh owned temporary needs none. A borrowed expression
   cannot supply ownership merely because it has no name.
6. **D6. Source.** Mark the selected source name, including a field when
   its extraction is legal. In the preferred A2 notation, `$b.freeze()`
   transfers `b`, and `packet.$buffer.freeze()` transfers `packet.buffer`.
   Marking `packet` selects the whole packet. Signature lookup cannot
   reinterpret the selected path. This grants no new permission for
   partial moves or [indexed extraction](../../concepts/research/essential/OWNERSHIP_TRANSFER.md#indexed-element-transfer).
7. **D7. Compatibility.** Compare corresponding parameters independently
   using the [access relation](../../../what/TYPE_SYSTEM.md#parameter-access-compatibility).
   An exclusive contract permits a shared implementation. All other
   modes must match exactly. Check calls against the visible signature,
   even when a concrete implementation is known. Result, lifetime, type,
   bound and behavioral obligations still apply.

| Contract | Admissible implementation |
|---|---|
| Shared | Shared |
| Exclusive | Exclusive or shared |
| Owned | Owned |

**Scope boundary.** [D8 on external effects](../../concepts/research/essential/EFFECT_FOOTPRINT.md#declaring-external-effects)
remains open. This record neither chooses an effect keyword nor makes
`fn` proof of purity. [EDR-098](EDR-098-trait-contract-unification.md)
remains proposed. Its member comparison must respect D7.

### Consequences

- **Positive.** A method uses the existing function, call and reference
  primitives with ownership checking. No new primitive or dispatch form
  is needed. A consuming API change becomes visible even on a final call.
- **Cost.** Callers consult the signature to distinguish the two borrows.
  Migrating a declaration requires reviewing every parameter. A former
  transforming method can use shared access if its body only reads the receiver.
- **New contradiction.** The prefix identifies an owned field precisely,
  but an indexed element has no final name. Ownership must decide whether
  direct extraction is legal before syntax can express it.
- **Evolution.** Reconsider an owning-to-borrowing adapter only after
  specifying cleanup on all exits and validity of any returned view.

### Compliance

- Allow `sorted(self)` to return an independent value of the same type.
  Reject mutation of its receiver through the shared parameter.
- Reject `b.freeze()` on a named owner and a later read after `$b.freeze()`.
  Reject transfer through a shared borrow even with a marker.
- A contract requiring `lookup(~self, key: String)` accepts `self` or
  `~self` subject to all other obligations. Reject `$self`. Require
  exclusive access through the contract even for the reading implementation.
- Run the [paired cases](../../concepts/research/essential/EXCLUSIVE_DECLARATIONS.md#amendment-boundary-and-checks)
  for receivers, ordinary arguments and dispatch through an interface.

### Alternatives Considered

| Question | Alternatives | Author selection and cost |
|---|---|---|
| M1. Where are access modes visible? | Use the signature alone (A1), repeat both markers or mark only transfers at calls. | **C.** The signature declares the mode. Calls leave both borrows unmarked and explicitly mark transfer from a named owner, including a receiver. A1 was withdrawn because it hid loss of ownership at the last use. |
| M2. What replaces `new`? | Keep a transforming kind, require a fresh result type, or use value semantics and postconditions. | **B.** A sorted value may equal the original and share storage under [copy-on-write](../../../what/concepts/COPY_ON_WRITE.md). For reference types, `ensures not (result is self)` rules out the same entity. It guarantees neither recent creation nor disjoint nested state. |
| M3. Which implementations satisfy a contract? | Require exact modes, permit weaker borrowing, or adapt ownership to borrowing. | **B.** Compare modes per parameter, including the receiver. The public signature governs a call through the contract even when the compiler knows the concrete implementation. |
| M4. Where is the consuming receiver marked? | Group a prefix expression, use a postfix, mark the method or prefix the selected source name. | **A2.** Write `$b.freeze()` for a binding and `packet.$buffer.freeze()` for a field when moving it is legal. The name determines the source before signature checking. [Indexed elements](../../concepts/research/essential/OWNERSHIP_TRANSFER.md#indexed-element-transfer) remain with Ownership. |

**Selection.** M1 C, M2 B, M3 B and M4 A2. M4 selects the source
name and records the preferred notation for syntax review.

### Gate Validation

| Gate | Method | Verdict | Notes |
|---|---|---|---|
| `USER_VALUE_GATE` | Working Backwards | Pass | Named sources visibly lose ownership. |
| `LOGICAL_CONSISTENCY_GATE` | Socratic Method | Pass | Weakening a borrow preserves caller rights. |
| `CONCEPTUAL_SIMPLICITY_GATE` | Scientific Method | Pass | Three modes cover queries, transformations, writes and transfers. |
| `ARCHITECTURAL_INTEGRITY_GATE` | Logical Analysis | Pass | Receiver binding composes with existing primitives. |
| `IMPLEMENTATION_INDEPENDENCE_GATE` | TRIZ | Pass | Storage and dispatch choices cannot alter access. |
| `LONG_TERM_MAINTAINABILITY_GATE` | Einstein's Method | Pass | Public modes survive implementation changes. |
| `LLM_GENERABILITY_GATE` | Empirical Analysis | Flag for syntax | The source paths round-trip. The dollar sign also appears in interpolation examples. |

**Gates not applied:** None.

**Detailed reasoning:** [Pipeline](../../gates/DECISION_LOG.md#entry-method-kinds-decision-pipeline)
and [validation evidence](../../gates/DECISION_LOG.md#method-kinds-review-evidence).
The flag is explicitly deferred to [Phase 5](../../syntax/README.md#decision-queue).
The [open collision](../../SYNTAX_EXCEPTIONS.md#active-entries) must be
addressed before accepting the token. This EDR approves no additional
role for it.
