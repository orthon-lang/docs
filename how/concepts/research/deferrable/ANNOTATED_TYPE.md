# Annotated Type

> **Status:** Research hypothesis, unverified.
> **Last updated:** 2026-12-02.

## Issue (Why)

A request parameter can carry a domain constraint, a binding rule, and a
human-readable description. The domain constraint can use an existing type
or contract. The binding rule and description need a place where a request
binder and a schema generator can find them. Would a dedicated annotation
form serve those consumers better than declaration attributes or an explicit
schema?

## Precedent

Python's `typing.Annotated[T, metadata]` attaches metadata to a use of `T`.
`T` remains the type for ordinary checking, and Python permits arbitrary
objects as metadata. The same form can carry instructions for different
consumers. For example, a Python web framework could use this signature:

```python
def search(
    q: Annotated[str, Query(min_length=1)],
    db: Annotated[Session, Depends(get_db)],
    timeout: Annotated[float, "seconds"] = 5.0,
) -> list[Item]: ...
```

The framework interprets `Query` as request validation and `Depends` as
dependency injection. A consumer can read `"seconds"` as a unit label. The
same form can carry parameter descriptions and policy markers. Each consumer
defines which objects it recognizes and what actions they trigger. Consumers
can retrieve the metadata through `get_type_hints(..., include_extras=True)`.
See [PEP 593](https://peps.python.org/pep-0593/) and the
[Python typing documentation](https://docs.python.org/3/library/typing.html#typing.Annotated).
See also FastAPI's [query validation](https://fastapi.tiangolo.com/tutorial/query-params-str-validations/)
and [dependency injection](https://fastapi.tiangolo.com/tutorial/dependencies/).

### A. Runtime metadata for frameworks

Python belongs in this group through annotation introspection and in group B
through static type checking. In Python, `Annotated` can decorate an inner type
expression and its metadata can contain arbitrary objects. Other languages
vary in attachment sites, allowed arguments, and retention.

| Language | Mechanism and comparison with Python |
|---|---|
| Java | `@Annotation` with `RetentionPolicy.RUNTIME` is available through reflection. Annotation elements use restricted forms such as constant expressions, class literals, enum constants, and nested annotations. Annotation processors also consume annotations during compilation. [Retention](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/annotation/RetentionPolicy.html) · [Annotation elements](https://docs.oracle.com/javase/specs/jls/se21/html/jls-9.html#jls-9.7.1) · [Processors](https://docs.oracle.com/en/java/javase/21/docs/api/java.compiler/javax/annotation/processing/Processor.html) |
| C# | Attributes are classes with restricted argument types and compile-time-resolvable arguments. Reflection can retrieve attributes from program elements. Source generators provide a separate build-time consumer. [Attributes and reflection](https://learn.microsoft.com/en-us/dotnet/csharp/advanced-topics/reflection-and-attributes/) · [Attribute specification](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/language-specification/attributes) |
| PHP 8 | `#[Attribute(...)]` associates metadata with declarations and parameters. `ReflectionAttribute` exposes arguments and can instantiate the attribute class on demand. The association is with the declaration or parameter, and the arguments use literals or constant expressions. [Syntax](https://www.php.net/manual/en/language.attributes.syntax.php) · [Reflection](https://www.php.net/manual/en/language.attributes.reflection.php) |
| TypeScript | Legacy decorators plus `emitDecoratorMetadata` emit selected design-type information for decorated declarations. `reflect-metadata` makes it available to libraries. These emitted descriptors cover only part of the static type system. The newer decorator model has a different contract. [Metadata emission](https://www.typescriptlang.org/tsconfig/emitDecoratorMetadata.html) · [Decorator models](https://www.typescriptlang.org/docs/handbook/release-notes/typescript-5-0.html) |
| Kotlin | Annotation retention can make annotations available to reflection. KSP and kapt offer build-time processing paths. The serialization compiler plugin uses `@Serializable` to generate serializers. [Annotations](https://kotlinlang.org/docs/annotations.html) · [KSP](https://kotlinlang.org/docs/ksp-overview.html) · [kapt](https://kotlinlang.org/docs/kapt.html) · [Serialization](https://kotlinlang.org/docs/serialization.html) |

NestJS dependency injection and TypeORM entity mapping illustrate how
frameworks use decorator metadata for different purposes.
[NestJS providers](https://docs.nestjs.com/providers) · [TypeORM entities](https://typeorm.io/docs/getting-started/)

### B. Static type information and external checking

| Language | Mechanism and comparison with Python |
|---|---|
| TypeScript | The compiler checks types before emitting JavaScript and erases type syntax from the output. `.d.ts` declaration files play a role similar to Python `.pyi` stubs. [Type declarations](https://www.typescriptlang.org/docs/handbook/2/type-declarations.html) · [Python stubs](https://mypy.readthedocs.io/en/stable/stubs.html) |
| Elixir | `@spec` supplies specifications for documentation and Dialyzer's success typing analysis. The VM does not enforce the specifications on calls. [Typespecs](https://hexdocs.pm/elixir/typespecs.html) |
| Ruby | RBS `.rbs` files and Sorbet `.rbi` files describe APIs for their respective tooling. Both resemble stub files. [RBS](https://github.com/ruby/rbs) · [Sorbet RBI](https://sorbet.org/docs/rbi) |
| Clojure | `clojure.spec` is a related runtime approach. Specs describe data and function interfaces, support explicit validation and instrumentation, and can generate test data. [Spec guide](https://clojure.org/guides/spec) |

### C. Code generation and compiler transformations

| Language | Mechanism and comparison with Python |
|---|---|
| Python | `@dataclass` generates methods from annotated fields when the decorator runs during class definition at runtime. It provides similar convenience to compile-time derivation through a different phase. [Dataclasses](https://docs.python.org/3/library/dataclasses.html) |
| Rust | `#[derive(Serialize)]` invokes a procedural derive macro during compilation and emits a trait implementation. The mechanism needs no runtime field reflection. Rust separately offers limited dynamic type identification through `Any`. [Procedural macros](https://doc.rust-lang.org/reference/procedural-macros.html) · [Serde derive](https://serde.rs/derive.html) · [`Any`](https://doc.rust-lang.org/std/any/) |
| C# | Source generators add C# source to the compilation. A generator can use attributes as inputs. [Roslyn incremental generators](https://learn.microsoft.com/en-us/dotnet/api/microsoft.codeanalysis.iincrementalgenerator) |
| Go | `//go:generate` directs an explicit `go generate` invocation to run a tool before build. [Go generate](https://go.dev/blog/generate) |
| Swift | A property wrapper such as `@Published` supplies reusable property behavior. The compiler lowers the declaration to wrapper-backed storage and accessors. `@Published` then publishes changes at runtime. [Property wrappers](https://docs.swift.org/swift-book/documentation/the-swift-programming-language/properties/#Property-Wrappers) · [`Published`](https://developer.apple.com/documentation/combine/published) |

### D. Types that determine program behavior

- **Julia.** `f(x::Int)` defines a method whose signature participates in
  multiple dispatch on runtime argument types. Python's `singledispatch`
  provides library dispatch on the first argument. `typing.overload`
  describes alternatives to a static checker and leaves runtime behavior to
  the concrete implementation. [Julia methods](https://docs.julialang.org/en/v1/manual/methods/) · [Python singledispatch](https://docs.python.org/3/library/functools.html#functools.singledispatch) · [Python overload](https://docs.python.org/3/library/typing.html#typing.overload)
- **Haskell.** Type class constraints determine which operations an
  expression can use and which instance supplies their implementations.
  This needs no general-purpose annotation descriptor. `Typeable` separately
  makes selected type representations available at runtime. [Type classes](https://www.haskell.org/onlinereport/haskell2010/haskellch4.html) · [`Typeable`](https://hackage.haskell.org/package/base/docs/Data-Typeable.html)

### Go struct tags

In `` Name string `json:"name"` ``, the tag is a string literal on a struct
field. Reflection exposes it, and the JSON package interprets its contents.
Like `Annotated[int, Field(...)]` read by a schema library, it lets a consumer
configure its behavior at the declaration. Go's carrier is a string, its
placement is on a field, and tags participate in struct type identity.
[Go specification](https://go.dev/ref/spec#Struct_types) · [Go JSON encoder](https://pkg.go.dev/encoding/json#Marshal)

## Principles

The hypothesis follows [Orthogonality](../../../DESIGN_PRINCIPLES.md#orthogonality)
and [Minimal Core](../../../DESIGN_PRINCIPLES.md#minimal-core). Metadata has
one job: describe the type at a particular point in a type expression. Each
consumer defines what it does with the metadata it recognizes. In Orthon,
any consumer that performs validation, obtains a dependency, or checks access
would do so at an explicit integration boundary under the existing rules for
effects and failure.

## Model (What)

`Option` and `Result` are precedents for named type forms with a dedicated
purpose. The hypothesis asks whether annotation deserves a named form of its
own. `Annotated<T, M>` is a working name for one candidate, with `T` used by
ordinary type checking and `M` available to a consumer. A declaration-level
form and an external schema remain candidates. Nested type positions are an
interaction to check if a use case calls for them.

The non-empty part of `Query(min_length=1)` already has a direct model in
[Runtime-Constrained Types](../../../../what/concepts/CONSTRAINED_TYPES.md).
The following pseudocode uses the constrained-type concept's abstract form:

```text
type NonEmptyString = String requires v.length >= 1
fun search(q: NonEmptyString) -> SearchResults
```

`NonEmptyString` has its own nominal identity and carries the condition at
every construction boundary under the Contract Enforcement Policy. If the
condition belongs to `search` alone, a function [precondition](../../../../what/concepts/CONTRACTS.md)
can express it on an ordinary `String` argument. A request adapter defines
where to read the parameter and how to report invalid input as a recoverable
request error. The HTTP binding rule remains separate from the predicate.

### Uses and existing mechanisms

| Use | Orthon mechanism or open question |
|---|---|
| Static checking and dispatch | Declared types and traits govern ordinary checking. A distinct nominal type can affect a type-based match or dispatch. Arbitrary metadata influencing dispatch would be an additional design. |
| Contract schemas and validation | Contracts and constrained types express predicates. The constrained-type concept provides for machine-readable schema exposure. An adapter handles untrusted input and chooses its error response. |
| Semantic markers, documentation, and parameter descriptions | Documentation can express intent in prose. A structured marker vocabulary and its schema export remain research questions. |
| Dependency injection | An explicit typed parameter and a caller-side provider express the dependency. Automatic context resolution is a [separate hypothesis](../essential/CONTEXT_PARAMETERS.md). |
| Units | A unit label can be documentation or schema data. Represent meaningful distinctions with nominal types and explicit conversions. A general dimensional type system is a separate design. |
| Access rights | A library or adapter checks the caller's authority, or a typed API receives an explicitly supplied capability. An annotation can declare a policy for a consumer to enforce. |
| Compile-time generation | [AST macros](../../../../what/concepts/AST_MACROS.md) and `@derive` provide a precedent for consuming declarations and emitting code. Generic access to custom annotation metadata remains open. |
| Runtime metadata | A generated descriptor can be ordinary runtime data. General reflection or automatic retention of arbitrary metadata would require a design decision. |
| String tags | [Go-style field tags](https://go.dev/ref/spec#Struct_types) are a candidate representation for library metadata. They give consumers a common string carrier and leave interpretation to library code. |

## Policy Footprint

Schema exposure is the first candidate for evaluation. The existing
[Metadata Protocol](../../../../what/PRIMITIVE_BLOCKS.md#6-metadata-protocol)
describes access to metadata. This hypothesis asks how metadata is attached
to a node that a consumer can inspect. Runtime retention and reflection are
open and would need separate justification.

## Alternatives Considered

- [Metadata annotations](METADATA_ANNOTATIONS.md) explore declaration-level
  string tags. [Semantic annotations](SEMANTIC_ANNOTATIONS.md) explore
  structured `@` annotations on declarations and other code points. Either
  approach could cover this use case if it can address an inner type node and
  preserve that position for consumers.
- [Derive Serialization](../../../../what/concepts/DERIVE_SERIALIZATION.md)
  already provides an explicit consumer for format customization. A
  serializer-specific schema can describe nested types and serves as the
  baseline for deciding whether shared metadata is worth standardizing.
- A generic value wrapper can store metadata alongside the payload. Its
  distinct value type and construction rules are appropriate when metadata
  varies by instance.

## Decision Pipeline (Preliminary)

| Question | Finding |
|---|---|
| 1. What problem? | Associate consumer-defined metadata with a typed declaration or type use. |
| 2. Which layer? | Start with schema tooling or a library. Revisit language support if the necessary association cannot be expressed there. |
| 3. Existing primitives? | Contracts, nominal types, and macros cover several use cases. A shared way to publish custom metadata still needs to be demonstrated. |
| 4. Principle compliance? | A single attachment rule composes with types. Metadata-driven changes to ordinary typing would break the proposed transparency. |
| 5. New semantics? | Consumers gain an observable metadata association. Ordinary type and value semantics are unchanged under this hypothesis. |
| 6. Composition? | Try a type description plus structured metadata keyed by node, inspected through an existing schema or comptime path. Verify that aliases and generic substitution preserve the association. |
| 7. Sugar? | The type-expression form could be sugar if that composition preserves the same node and metadata. |
| 8. Optimisation? | The goal is to express information for consumers. |
| 9. Compatibility? | Adding metadata preserves ordinary assignability. Consumers may change their output when they begin interpreting it. |
| 10. Worth adding? | Defer pending evidence that existing mechanisms cannot serve a concrete use case with comparable clarity. |

## Open Questions and Review Criteria

- Can a declaration attribute or an explicit schema serve both a request
  binder and a schema generator? What use case requires a dedicated type form?
- Can structured compile-time values express the needs of several independent
  consumers, and when would broader metadata values be necessary? How should
  repeated metadata and nested `Annotated` forms be presented to consumers?
- Can a request binder and a schema generator read different metadata on the
  same parameter while preserving ordinary typing and dispatch?
- Does any consumer require runtime retention? If so, what does it need to
  observe and under which implementation policies?

Review these questions against the [Language Design Gate](../../../gates/_language-design.md)
before proposing a classification or a canonical syntax form.
