# EDR-058: Extension Functions — Method-Call Syntax on External Types

**Status:** Accepted

**Date:** 2026-07-27

**Category:** Architecture

**Scope:** Module

**Implementation:** Deferred. Ordinary functions cover operations on external types through their public APIs. Receiver-call syntax for extensions can wait until ordinary call resolution is established. Revisit extension lookup, member precedence, and ambiguity diagnostics when scheduling the work.

---

### Context

How does a programmer add behaviour to an existing type without modifying its source, extending it via inheritance, or wrapping it in an adapter? Extension functions allow a function defined outside a type to be called with method-call syntax on values of that type.

The compiler must recognize receiver-call syntax on types from other modules and resolve dispatch based on the static type. This requires name resolution rules, precedence handling (member wins), and import control — all compiler-level services.

---

### Decision

Extension functions are a **Language** construct:
- Defined outside the receiver type but called with receiver syntax.
- No access to private members of the receiver type.
- Static dispatch based on the static type of the receiver.
- Explicit import required for extension functions from other packages.
- Member function takes precedence over extension function of the same signature.
- Extension properties supported (computed only, no backing fields).

---

### Consequences

- **Positive:**
  - Enables adding methods to any type without modifying source.
  - Preserves encapsulation (no access to private members).
  - Static dispatch avoids runtime overhead.
  - Import control prevents namespace pollution.
- **Negative:**
  - Adds name resolution complexity (extension functions vs members, cross-package resolution).
  - Ambiguity possible when two imports define the same extension function.
  - Does not participate in trait/interface satisfaction.

---

### Compliance

- Compiler must resolve extension function calls to the correct definition based on receiver static type.
- Extension function import must be explicit.
- Member function must shadow extension function of the same signature.

---

### Alternatives Considered

| Alternative | Rationale for Rejection |
|---|---|
| Trait-based (Rust) | Requires trait declaration per extension group — more ceremony than needed for one-off extensions. |
| Monkey-patching (Python) | No access control, fragile, unpredictable — unacceptable for a language with static guarantees. |
| No extension functions | Utility function syntax is less natural for call chains. |

### Examples in Other Languages

**Kotlin** resolves top-level extensions using the receiver's static type. An applicable member with the same signature takes precedence. Kotlin also supports computed extension properties without backing fields. [Kotlin documentation](https://kotlinlang.org/docs/extensions.html)

```kotlin
fun String.hasAtSign(): Boolean = contains('@')

val result = "a@example.org".hasAtSign()
```

**C#** supports receiver syntax and an explicit static call for classic extension methods. The explicit call names the declaring class and selects its method even if the receiver type later adds a matching member. [C# language specification](https://learn.microsoft.com/dotnet/csharp/language-reference/language-specification/expressions)

```csharp
public static class StringExtensions
{
    public static bool HasAtSign(this string value) => value.Contains('@');
}

public class Example
{
    public static void Check(string address)
    {
        bool viaReceiver = address.HasAtSign();
        bool viaClass = StringExtensions.HasAtSign(address);
    }
}
```

**Rust** can provide receiver syntax through a trait defined in the current crate and implemented for an external type. The same trait can serve as a bound in generic code. [Rust Reference](https://doc.rust-lang.org/reference/items/implementations.html)

```rust
trait HasAtSign {
    fn has_at_sign(&self) -> bool;
}

impl HasAtSign for str {
    fn has_at_sign(&self) -> bool {
        self.contains('@')
    }
}

fn main() {
    let result = "a@example.org".has_at_sign();
}
```

### Gate Validation

| Gate | Method | Verdict | Notes |
|------|--------|---------|-------|
| `USER_VALUE_GATE` | Working Backwards | Pass | Natural call syntax on any type — direct programmer value. |
| `LOGICAL_CONSISTENCY_GATE` | Socratic Method | Pass | Static dispatch, member precedence, explicit import — consistent rules. |
| `CONCEPTUAL_SIMPLICITY_GATE` | Scientific Method | Pass | One concept: function defined outside type, called with receiver syntax. |
| `ARCHITECTURAL_INTEGRITY_GATE` | Logical Analysis | Pass | Composes with name resolution and import system. |
| `IMPLEMENTATION_INDEPENDENCE_GATE` | TRIZ | Pass | Semantics independent of dispatch implementation (static or vtable). |
| `LONG_TERM_MAINTAINABILITY_GATE` | Einstein's Method | Pass | Well-understood from Kotlin/C#/Swift — proven pattern. |
| `LLM_GENERABILITY_GATE` | Empirical Analysis | Pass | Obvious syntax — `fun Type.method()` — LLMs generate correctly from natural language descriptions. |
