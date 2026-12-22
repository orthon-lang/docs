# Type System Trade-offs Across Languages

> **Research comparison.** The donor set comes from [Design Influences](../../../why/DESIGN_INFLUENCES.md).
> The last column gives a question or consequence for the [Orthon type system](../../../what/TYPE_SYSTEM.md).
> Only the linked Orthon decisions can establish a language rule.

## Recurring problems

A design moves work between the author, the checker, the runtime and the
caller. Compare the same operation across designs. For example, widening a
writable collection makes a call convenient but obliges someone to prevent
an incompatible write. A specified runtime rejection can preserve the
invariant. Its existence alone does not disprove type soundness.

The tables cover the generational examples and the languages used as
witnesses on the design axes. Each row isolates one trade-off. Named tools
and dialects identify where a guarantee applies. The cost column describes
a consequence of the design, without attributing intent to its authors.

### Data, absence and calls

| Language and source | Choice and benefit | Recurring problem or cost | Orthon response or review case |
|---|---|---|---|
| [Java](https://docs.oracle.com/javase/specs/jls/se24/html/jls-4.html) | Reference types admit null. Erasure permits shared representations for generic instantiations. | A reference declaration alone cannot establish presence. Runtime tests cannot recover every type argument. | Use explicit absence. Separate hidden types from runtime metadata. |
| [Java arrays](https://docs.oracle.com/javase/specs/jls/se24/html/jls-10.html#jls-10.5) | Covariance lets one API receive arrays of several reference types. | A write through the wider view can raise `ArrayStoreException`. | Reject widening a read/write container. Test a read-only producer separately. |
| [C#](https://learn.microsoft.com/en-us/dotnet/csharp/nullable-references) | Nullable annotations and flow warnings allow incremental adoption. | A warning or its suppression leaves the underlying runtime reference unchanged. | Require a valid path to the optional payload. |
| [Kotlin](https://kotlinlang.org/docs/java-interop.html) | Platform types ease calls to unannotated Java APIs. | A foreign null can defeat a caller's assumption. | Require a declared result at the foreign boundary. |
| [Swift](https://docs.swift.org/swift-book/documentation/the-swift-programming-language/thebasics/) | Optionals expose absence. Forced extraction keeps a trusted path short. | Forcing an absent value traps. | Include explicit unwrap failure in the terminal-outcome review. |
| [Go](https://go.dev/doc/effective_go) | Multiple returns support partial results and an error together. | The pair permits combinations a mutually exclusive outcome would rule out. | Use a sum for exclusive outcomes. Specify partial success explicitly when needed. |
| [Python](https://typing.python.org/en/latest/spec/concepts.html) | Gradual annotations and `Any` permit partial migration. | An unknown value can pass a static boundary without evidence for the operation. | Infer locally. Diagnose a missing contract before execution. |
| [JavaScript](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Operators/Addition) | Addition also handles string concatenation through coercion. | Changing one operand can change the selected operation. | Demand an explicit compatibility rule for mixed operands. |
| [Shell, Bash](https://www.gnu.org/software/bash/manual/bash.pdf) | Expansion can supply several arguments from one string. | Unquoted expansion can silently change call arity. | Check that unpacking preserves the intended argument list. |
| [Perl](https://perldoc.perl.org/perlop) | Distinct numeric and string operators choose interpretation concisely. | The same inputs may compare differently under a different operator. | Specify the relation and its operand types for every equality operation. |
| [Ruby](https://docs.ruby-lang.org/en/master/NoMethodError.html) and [Objective-C](https://developer.apple.com/library/archive/documentation/Cocoa/Conceptual/ObjectiveC/Chapters/ocObjectsClasses.html) | Dynamic message lookup supports unrelated receivers. | An unsupported message can surface only when sent. | Check the trait before selecting a runtime implementation. |
| [Scheme](https://standards.scheme.org/corrected-r7rs/r7rs-Z-H-3.html) | Values carry types and bindings can hold heterogeneous data. | Callers cannot rely on a fixed binding type alone. | Identify the admissible alternatives and the operation that narrows them. |
| [Common Lisp](https://www.lispworks.com/documentation/HyperSpec/Body/d_type.htm) | Type declarations communicate assumptions to the implementation. | Violating a declaration can have undefined consequences. | Distinguish validated evidence from an assertion supplied by the author. |
| [Dart](https://dart.dev/language/type-system) | Implicit downcasts from `dynamic` ease interoperation. | The runtime can reject an assignment. | Model external validation as an operation with a declared outcome. |

### Reuse, inference and abstraction

| Language and source | Choice and benefit | Recurring problem or cost | Orthon response or review case |
|---|---|---|---|
| [Go interfaces](https://go.dev/ref/spec#Implementing_an_interface) | Implicit satisfaction decouples implementations from consumers. | Matching methods can express a different intent. | Nominal by default. The trait author can opt into structural matching. |
| [Go methods](https://go.dev/doc/go1.27) | Go 1.27 allows methods with their own type parameters. | Earlier versions required a workaround such as a package function. Interface methods still cannot declare their own type parameters. | Test generic functions and trait dispatch separately. |
| [TypeScript](https://www.typescriptlang.org/docs/handbook/type-compatibility.html) | Structural compatibility accommodates common JavaScript patterns. | Selected function parameter comparisons permit unsafe substitutions. | Check input and output positions separately, including nested callables. |
| [OCaml](https://ocaml.org/manual/5.3/polymorphism.html) | The relaxed value restriction protects polymorphism in the presence of state. | Some bindings retain weak type variables. Generalizing a shared cell freely would allow incompatible uses. | Try reading one captured cell at two instantiations before choosing a generalization rule. |
| [Haskell](https://www.haskell.org/onlinereport/decls.html) | Inference and type classes support concise overloaded definitions. | The monomorphism restriction limits generalization of some bindings. | Enumerate where expected types or explicit annotations are required. |
| [Clojure on the JVM](https://clojure.org/reference/java_interop) | Java calls can use reflection when the target type is unknown. | Avoiding reflection may require type hints. | Determine which information clients of a hidden type actually need. |
| [D](https://dlang.org/spec/template.html) | Template constraints select implementations at compile time. | Selection requires checking candidate predicates. | Test overlap and ensure bound resolution terminates. |
| [Nim](https://nim-lang.org/docs/manual.html) | Macros can consume typed or untyped syntax. | Expansion order affects the type information available. | State when generated operations undergo checking. |
| [Erlang with Dialyzer](https://www.erlang.org/docs/17/man/dialyzer.html) | Success typings expose discrepancies in existing dynamic code. | Silence from the analyzer cannot certify every call. | Separate required checks from advisory diagnostics. |
| [Elixir](https://hexdocs.pm/elixir/gradual-set-theoretic-types.html) | Gradual set-theoretic types describe unions and partially known values. | Dynamic portions limit what the checker can exclude. | Require evidence for each member-specific operation. |
| [Bend 1](https://github.com/HigherOrderCO/Bend1/blob/main/docs/syntax.md) | Per-function checking controls allow incremental typing. | Callers must account for unchecked bodies. | Apply the same static requirement to every user entry point. |

### Representation, lifetime and targets

| Language and source | Choice and benefit | Recurring problem or cost | Orthon response or review case |
|---|---|---|---|
| [Assembly, GNU x86 syntax](https://sourceware.org/binutils/docs/as/i386_002dMnemonics.html) | Instruction suffixes make operand width controllable. | Width alone does not distinguish counts from addresses. | Keep domain identity distinct from storage layout. |
| [C, §6.2.4](https://www.open-std.org/jtc1/sc22/wg14/www/docs/n1570.pdf) | Pointers offer direct access with explicit storage management. | Access after the object's lifetime has undefined behavior. | Reject a view that escapes its source. |
| [C++](https://isocpp.github.io/CppCoreGuidelines/CppCoreGuidelines) | Resource-owning objects automate cleanup while raw pointers provide cheap access. | A non-owning pointer may outlive its owner. | Track the view even when cleanup is deterministic. |
| [Rust borrowing](https://doc.rust-lang.org/book/ch08-01-vectors.html#reading-elements-of-vectors) | A shared slice excludes conflicting writes. | Even an append with spare capacity needs exclusive access to the vector. | [Check a borrowed view across mutation](#borrowed-views-across-mutation). |
| [Rust lifetimes](https://doc.rust-lang.org/reference/subtyping.html) | A longer-lived reference can serve a shorter-lived use. | Substitution depends on variance, including whether the referent can be overwritten. | Test lifetime and element substitution separately. |
| [Zig](https://ziglang.org/documentation/master/#Lifetime-and-Ownership) | Pointers and slices give direct control over memory. | Users must know which operation invalidates storage. | Test slice validity across mutation and reallocation. |
| [Mojo](https://mojolang.org/docs/manual/tour/ownership/) | Argument conventions express access and transfer. | Callers must understand which values remain available. | Check a use immediately after a consuming call. |
| [Flint](https://flint-lang.github.io/) | Built-in vectors express SIMD work directly. | Vector width and supported operations expand the type surface. | Require a portable semantic case for each new shape. |
| [CUDA C++](https://docs.nvidia.com/cuda/archive/12.9.1/cuda-c-programming-guide/index.html) | Execution-space qualifiers distinguish host and device functions. | A matching argument list alone cannot authorize a cross-space call. | Identify any target restriction separately from type compatibility. |

### Predicates, effects and proofs

| Language and source | Choice and benefit | Recurring problem or cost | Orthon response or review case |
|---|---|---|---|
| [Ada](https://ada-lang.io/docs/arm/AA-3/AA-3.2/) | Constrained subtypes describe valid ranges. | A value may need a runtime range check. | Separate nominal identity from predicate validation. |
| [Eiffel](https://www.eiffel.org/doc/eiffelstudio/Assertion_Options) | Configurable assertion monitoring controls checking cost. | A disabled assertion cannot establish an invariant at runtime. | Test raw input under every permitted enforcement policy. |
| [SPARK](https://docs.adacore.com/sparkdocs-docs/Proof_Manual.htm) and [Dafny](https://dafny.org/dafny/OnlineTutorial/Termination) | Verification can establish properties beyond ordinary typing. | Proofs can require loop invariants or decreasing measures. | Keep proof obligations distinct from basic call checking. |
| [Liquid Haskell](https://ucsd-progsys.github.io/liquidhaskell-tutorial/Tutorial_03_Basic.html) | Refinements encode predicates in types. | The checker needs predicates expressible in its logic and sufficient facts to prove them. | Ask which predicates must be established statically. |
| [Idris 2](https://idris2.readthedocs.io/en/stable/tutorial/theorems.html) and [Lean 4](https://lean-lang.org/doc/reference/latest/Definitions/Recursive-Definitions/) | Dependent types connect values and proofs. | Recursive definitions used in proofs may require explicit termination evidence. | Keep finite data representation separate from totality. |
| [Coq](https://rocq-prover.org/doc/V8.20.0/refman/addendum/program.html) and [Agda](https://agda.readthedocs.io/en/v2.6.1.2/language/termination-checking.html) | Restrictions on recursion support logical reasoning. | Some terminating definitions require reformulation or proof. | Justify termination of checking separately from user recursion. |
| [Koka](https://koka-lang.github.io/koka/doc/book.html) and [Unison](https://www.unison-lang.org/docs/fundamentals/abilities/using-abilities-pt1/) | Effects or abilities expose operations a computation may require. | Higher-order uses must account for the operations of callbacks. | Test a callback against a module's declared effects. |
| [Vera](https://veralang.dev/) | Mandatory contracts and explicit effects expose obligations to tools. | Each function needs a specification and a clear account of what was verified. | Distinguish a declared predicate, a runtime check and a proof. |

## Borrowed views across mutation

Consider a mutable buffer containing two integers and a shared
[slice](../../../what/concepts/SLICE.md) over `items[1..2]`. The owner
stays alive in all four cases. Each row starts with a fresh buffer.

| Review case | Operations in order | Proposed Orthon outcome |
|---|---|---|
| Overlapping write | Overwrite the first integer through the owner, then read it through the view. | Reject the write. The address and bounds can stay valid while the write violates shared access. |
| Structural change | Append through an operation requiring exclusive access to the whole buffer, then read the view. | Reject the call even with spare capacity. Growth can also invalidate storage when the buffer is full. |
| Last read | Read the view, then append in the same scope with no later use of the view. | Reject the call under the v0.1 working decision. The shared borrow remains active. |
| Scope exit | Read the view, leave its borrow scope, then perform the same append. | Accept the call if no other borrow conflicts. The buffer remains usable. |

**Rust evidence.** [The Rust Book, Listing 8-6](https://doc.rust-lang.org/book/ch08-01-vectors.html#reading-elements-of-vectors)
illustrates the risk of relocation. The [`Vec` guarantees](https://doc.rust-lang.org/std/vec/struct.Vec.html#guarantees)
rule out reallocation for `push` with spare capacity. A local check with
rustc 1.94.1 (edition 2024) used a two-element `Vec<i32>` with capacity
four and a shared `&v[..2]`. Both `v[0] = 9` and `v.push(3)` produced E0502 before a
later slice read. Moving the push after the [last read](https://doc.rust-lang.org/book/ch04-02-references-and-borrowing.html#mutable-references)
compiled within the same block. [Rust RFC 2094](https://rust-lang.github.io/rfcs/2094-nll.html)
explains how non-lexical lifetimes (NLL) use control flow to shorten a
borrow, including when only one branch needs the view.

**Recommendation for Orthon.** Keep the same range of elements valid
and readable for the duration of a shared `Span<Int>` borrow. Apply the
[exclusive access rule](../../../what/SEMANTIC_MODEL.md#ownership) at
each write or mutating call on every continuing path. Have the compiler's
[ownership analysis](../../decision_records/architecture/EDR-030-compiler-as-static-analyzer.md)
require proof of both exclusive access to the affected region and
continued validity of every outstanding view. Reject the operation
when either proof is missing.
[Span bounds checks](../../decision_records/architecture/EDR-064-span.md)
can check an index against the length but cannot establish either fact.

The cost is rejecting some harmless updates. Rust's
[`RefCell::try_borrow_mut`](https://doc.rust-lang.org/std/cell/struct.RefCell.html#method.try_borrow_mut)
illustrates the alternative cost of an explicit runtime check. The caller
must handle a possible borrow conflict. For ordinary spans, keep the
check static.

**Borrow duration.** The [v0.1 working decision](essential/OWNERSHIP_BORROW_SCOPES.md#lexical-borrow-boundaries-for-v01)
keeps the restriction until lexical scope exit. The last two cases
isolate the cost of that choice. Rust accepts both, while Orthon requires
a narrower scope before the append. Track how often this forces extra
blocks, duplicated work or copies using the [NLL review criteria](essential/OWNERSHIP_BORROW_SCOPES.md#when-to-revisit-nll).

## Implications for the minimum

Use the [paired cases](../../../what/TYPE_SYSTEM.md#review-cases) to compare
the simplest adequate contract with the cost of omitting it. The 80/20 split
is a prioritization heuristic. It supplies no measured coverage or defect rate.

- A closed result covers either success or failure. Returning a partial
  result and an error together needs an explicit product or another variant.
- A trait bound covers generic reuse. Hiding an implementation at runtime
  raises separate questions about permissible operations and type identity.
  Neither use case alone requires a general existential module calculus.
- Mutation and borrowed data make unrestricted generalization a safety
  question. Local inference avoids requiring global principal types.
- A typed domain boundary can check external input. A proof that every
  producer satisfies an arbitrary predicate would impose additional costs.
  Record these costs in the [trade-off ledger](../../../what/DIALECTICAL_TRADEOFFS.md)
  if a future decision adopts them.
