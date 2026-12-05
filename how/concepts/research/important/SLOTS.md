# Slots

> **⚠️ DRAFT — This document is a preliminary draft.**
> It was created as exploratory research material for the Concept Design Review
> process (Milestone 2). A concept is registered only after
> acceptance via EDR (Architecture category).
>
> **Last updated:** 2026-07-22
>
> **⚠️ Syntax note:** Code examples use abstract syntax. Final syntax is subject
> to language-wide agreement and will be specified in Phase 5 (Syntax).

## Issue (Why)

How does a type declare a fixed, known set of attributes — restricting which fields can exist at runtime — and what benefits does that bring in terms of memory efficiency, safety, and programmer intent?

Languages with dynamic attribute models (Python, JavaScript) allow arbitrary attribute assignment on any object at any time:

```python
class User:
    pass

u = User()
u.name = "Alice"       # OK
u.hat_size = "large"   # OK — no restriction whatsoever
```

This has two costs:

1. **Memory overhead** — Each object carries a dictionary (or similar dynamic storage) to hold arbitrary attributes, even when the set of attributes is known at declaration time. Per-object dictionaries consume 50–200 bytes of overhead per instance.
2. **Accidental attribute surface** — A typo like `user.namme = "Bob"` silently creates a new attribute instead of signalling an error. There is no way for the type author to say "these are the only fields this type has."

Python's `__slots__` mechanism addresses this: a class declaring `__slots__ = ("name", "age")` restricts instances to exactly those attributes. The runtime replaces the per-object dictionary with a fixed-size array of slot descriptors, saving memory and catching accidental attribute creation at runtime.

| Language | Fixed-attribute mechanism | Restriction timing | Memory benefit |
|---|---|---|---|
| **Python** | `__slots__` as class attribute | Runtime — `AttributeError` on unknown attr | Per-object dict eliminated |
| **Rust** | Struct fields are always fixed by type system | Compile-time | Optimal — no indirection |
| **Java** | Fields are always fixed by class definition | Compile-time | Optimal — fixed object layout |
| **JavaScript** | No built-in mechanism; `Object.preventExtensions()` / TypeScript | Runtime / compile-time (TS) | No — still dynamic at runtime |
| **C#** | `struct` value types have fixed layout | Compile-time | Optimal (value type layout) |

The core problem: **should Orthon support a "closed" attribute mode where a type restricts its fields to a declared set, and should that be the default or an opt-in?**

## Principles

1. **Explicitness over implicitness** (from `DESIGN_PRINCIPLES.md`) — If a type's set of fields is known, that knowledge should be expressible in the type declaration. The programmer should not need to infer from usage which fields are legitimate.
2. **Safety first** — Accidental attribute creation (typos, refactoring drift) must be detectable, preferably at compile time.
3. **Memory model transparency** — The programmer should understand the memory cost of a type. A fixed-field type has a predictable, compact layout; a dynamic one has overhead.
4. **Progressive disclosure** — The language should allow starting with loose, dynamic attributes and tightening to fixed slots as the design matures, without rewriting code.

## Examples

### Python `__slots__`

```python
class User:
    __slots__ = ("name", "age")

    def __init__(self, name, age):
        self.name = name
        self.age = age

# u = User("Alice", 30)     # OK
# u.email = "a@b.com"       # AttributeError: 'User' object has no attribute 'email'
```

### Rust (fixed by default)

```rust
struct User {
    name: String,
    age: u32,
}
// Accessing user.nonexistent — compile error
```

### TypeScript `interface`

```typescript
interface User {
    name: string;
    age: number;
}
// const u: User = { name: "Alice", age: 30, extra: true };
// → Type '{ name: string; age: number; extra: boolean; }' is not assignable to type 'User'.
```

## Implications for Orthon

1. **Fixed fields as the default** — Orthon's type system should enforce a fixed set of attributes by default for all declared types. Every field is explicitly listed in the type declaration; accessing an undeclared field is a compile-time error.
2. **Dynamic attribute extension as an opt-in** — If a type genuinely needs runtime-expandable attributes, that should be an explicit opt-in (e.g., a `dynamic` modifier on the type or a dedicated "open record" construct). The presence of dynamic attributes should be visible in the type declaration.
3. **Memory layout predictability** — Fixed-field types enable ABI-stable layout (like C structs), which is essential for FFI, serialization, and embedded targets. Orthon can guarantee a compact representation for fixed types.
4. **Relationship with properties** — In a property-based type system (see [`PROPERTIES.md`](PROPERTIES.md)), every declared property is inherently a slot. The slot concept collapses into "a property with a backing field." No separate `__slots__`-like declaration is needed — declaring a property already reserves the slot.
5. **No inheritance complications** — Python's `__slots__` interacts poorly with multiple inheritance (each class must declare its own slots; slots from parent classes are not inherited). Orthon's slot model should compose cleanly with its trait/typeclass mechanism — traits can declare required fields, and implementing a trait adds those slots to the type.

## Open Questions

- Should Orthon allow anonymous/structural types with dynamic fields (like TypeScript's `Record<string, T>` or `{ [key: string]: any }`)?
- How do slots interact with the library boundary? Can a library type expose additional slots in a controlled way for subclassing?
- Should serialization frameworks be able to bypass the slot restriction via an explicit opt-in mechanism?
- Is there a case where a closed type should still allow a controlled escape hatch (e.g., a `rest` slot like Python's `**kwargs` analogues)?

## Review 2026-12-05 — Proposed EDR Amendment

**Status:** Author discussion outcomes captured; formal Human Sign-off
pending. This section is a review draft, not an EDR or accepted specification.

### Problem and Layer

[EDR-063](../../../decision_records/architecture/EDR-063-slots.md) and
[the concept document](../../../../what/concepts/SLOTS.md) classify SLOTS
as StdLib. The [core registry](../../../../what/CORE_CONCEPTS.md#slots),
[library boundary](../../../../what/LIBRARY_BOUNDARY.md),
[decision log](../../../gates/DECISION_LOG.md#entry-slots-edr-063), and
[EDR-079](../../../decision_records/architecture/EDR-079-aggregating-p4.md)
classify it as Language. The documents combine field validity, dynamic
extension, and physical storage under one name.

### Proposed Decision

1. Retain declared-field checking as a Language responsibility: access to
   an undeclared field is an error. Assignment must not silently create a
   field. This is a type-system rule, not a new primitive or annotation.
2. Defer adding fields to instances at runtime, independently of that rule.
   Preserve the idea in
   [DYNAMIC_FIELD_EXTENSION.md](../deferrable/DYNAMIC_FIELD_EXTENSION.md).
   The earlier discussion outcome retaining an explicit extension facility
   is replaced by this deferral. No target version is selected.
3. Defer the StdLib `Slot` annotation until a concrete storage-control use
   case defines its purpose. It is not required for declared-field checks.
4. Do not infer compact storage, fixed offsets, or ABI stability from
   closed fields. Physical layout remains an implementation concern unless
   a separate contract defines guarantees.
5. Do not infer a ban on reflection. Access control and mutation rules
   remain separate concerns; reflective field creation is not an escape
   from the deferred status of dynamic extension.
6. Do not require backing storage for every property. Computed properties
   can have no backing field, as already distinguished by
   [EDR-062](../../../decision_records/architecture/EDR-062-properties.md).

### Examples and Canonical Forms

Pseudocode only; no new syntax is proposed:

```text
Point declares x and y.
point.x: declared-field access; apply existing access rules.
point.z: undeclared-field access; error.
Assign point.z: error, not implicit field creation.
Enumerate Point fields: a reflection question, not field extension.
```

No alternative syntax is accepted. The deferred `dynamic` spelling is
tracked through the [syntax queue](../../../syntax/README.md#decision-queue).

### Alternatives Considered

| Alternative | Review outcome |
|-------------|----------------|
| Classify the whole of SLOTS as StdLib | Does not account for declared-field validity as a language rule. |
| Retain dynamic extension as an accepted language facility | Deferred: no concrete need justifies specifying its interactions now. |
| Retain `Slot` as an accepted annotation | Deferred: its purpose beyond ordinary field checking is undefined. |
| Retain a compact-layout or ABI promise | A closed field set alone does not establish those guarantees. |
| Correct only LIBRARY_BOUNDARY | Leaves the EDR, registry, and decision log inconsistent. |

### Impact on Existing Documents

After formal Human Sign-off, file one amendment EDR explicitly partially
superseding EDR-063 and correcting the SLOTS scope in EDR-079. Apply the
same split to the accepted concept, CORE_CONCEPTS, LIBRARY_BOUNDARY, and
the SLOTS decision-log entry. Preserve historical decisions and link the
amendment rather than silently rewriting their rationale.

The retained SLOTS registry entry describes only the Language rule.
The storage annotation and dynamic extension must not be counted as
accepted Language or StdLib facilities. Reconcile any affected totals
with actual rows rather than adding the deferred hypothesis to historical
Phase 4 counts. COMMAND_PATTERN_VIA_DELEGATE remains a separate review.

### Decision Pipeline Check

| Question | Draft assessment |
|----------|------------------|
| Q1: Problem | Catch mistaken field access and separate it from storage and extensibility. |
| Q2: Layer | Declared-field checking: Language; annotation and extension: deferred. |
| Q3: Existing primitives | Check the declared field set at attribute access and assignment; no new primitive. |
| Q4: Principles | Minimality, explicitness, and semantics before optimization support the split. |
| Q5: New semantics | No new operation; withdraw the previously assumed extension capability. |
| Q6: Composition | Existing type declarations, attribute access, and assignment carry the retained rule. |
| Q7: Sugar | No new syntactic form is needed for the retained rule. |
| Q8: Optimization | Layout is separate from field validity. |
| Q9: Compatibility | Pre-v1.0 design revision; accepted documents need an explicit amendment. |
| Q10: Priority | Retain field safety; defer extra facilities without a concrete use case. |

### Gate Review for the Amendment

These are draft review findings, not acceptance or Human Sign-off.

| Gate | Draft finding |
|------|---------------|
| USER_VALUE | Detect mistaken field names without a new annotation. |
| LOGICAL_CONSISTENCY | Separate field validity, field extension, reflection, and storage; reconcile all classification records together. |
| CONCEPTUAL_SIMPLICITY | Retain one type-system rule; defer two additional facilities. |
| ARCHITECTURAL_INTEGRITY | Keep type checking in Language and physical layout out of that semantic guarantee. |
| IMPLEMENTATION_INDEPENDENCE | Require the same field-validity result without dictating offsets or ABI. |
| LONG_TERM_MAINTAINABILITY | Preserve the deferred hypothesis and explicit reopening criteria. |
| LLM_GENERABILITY | An undeclared-field write remains an error; no hidden creation or provisional keyword is accepted. |

**New contradiction:** Deferring open instances keeps ordinary field checks
simple, but any future open-record capability must preserve those checks
while explaining runtime-dependent field access. That design work moves
to the deferred hypothesis; it is not resolved by this amendment.

### Human Sign-off

Pending. The author must supply `Reviewed-by: <author> · Date: YYYY-MM-DD ·
Verdict: LOCKED` (or changes) before the amendment EDR is filed, per
[AGENTS.md](../../../../AGENTS.md#74-human-sign-off-mandatory-before-edr).
