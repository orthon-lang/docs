# Concurrency and Memory Guarantees

> **Status:** Research note — open questions, not an accepted specification.
> **Date:** 2026-12-06
> **Source:** Discussion of language-level data-race prevention on processors
> with weak memory models.

## Purpose and Existing Foundation

Separate the guarantees Orthon must define from the mechanisms a compiler and
runtime use to implement them. A memory guarantee visible to a program belongs
in the language design even when its enforcement requires compiler analysis or
hardware synchronization.

The [Execution Model](../what/EXECUTION_MODEL.md) records the accepted Invocation
model from [EDR-085](../how/decision_records/architecture/EDR-085-execution-context-invocation.md):
execution contexts, an owned state object for `delegate`, and compile-time
`Send` checks for `spawn` captures. This note identifies additional questions;
it does not introduce another concurrency model or reintroduce `Send`.

## Ownership and Memory Visibility Are Separate Obligations

Ownership controls who may access data. Memory ordering controls which writes
a receiving execution context must observe. A complete transfer needs both:

- The sender loses access to transferred data, including conflicting aliases.
- The receiver observes initialization and other writes covered by the transfer.

Compile-time exclusion of conflicting access does not itself publish writes
to another processor core. Conversely, publication does not revoke aliases.
The language contract and its implementation must cover both obligations.

The candidate language-level requirement is that writes before a successful
ownership handoff happen-before the receiver's subsequent accesses to the
transferred object. Here, *happens-before* means a semantic ordering relation
established by local execution order and synchronization, including their
transitive consequences; elapsed wall-clock time alone does not establish it.

## Access Rules to Clarify

The [Semantic Model](../what/SEMANTIC_MODEL.md) and
[borrowing exclusivity research](../how/concepts/research/essential/OWNERSHIP_BORROWING_EXCLUSIVITY.md)
provide the foundation for checking access rights. Concurrency design must
explain how those rights cross context boundaries:

| Access mode | Obligation to establish |
|-------------|-------------------------|
| Owned transfer | No conflicting sender access remains; the type permits transfer |
| Shared borrow | Sharing is safe, including reachable data; the referent outlives every use |
| Exclusive borrow | Other conflicting reads and writes are excluded for the borrow's duration |
| Synchronized shared access | The abstraction enforces its access, lifetime, and ordering contract |

An immutable binding is not sufficient evidence that an entire reachable
object graph is safe to share. Capture checking must account for nested
references, interior mutation, and type-specific transfer restrictions.

## Context Boundaries Requiring Defined Ordering

The language design needs to state the ordering guarantees associated with:

- Publishing captured inputs to a worker and beginning their use.
- Sending data to a delegate and processing the corresponding message.
- Completing work and making its result available to a consumer.
- Moving execution of one state-owning context between worker threads.

These are candidate contract boundaries, not a claim that every operation
synchronizes all memory. The exact operations, covered writes, failure cases,
and completion points remain to be specified.

For `delegate`, isolation also requires an explicit suspension and reentrancy
rule. Can another message run while a handler is suspended? Which borrows may
survive suspension, and when is an object's invariant required to hold?
Serialized access alone does not answer these questions.

## Implementation Responsibilities

The compiler and runtime implement the language contract through ownership,
borrow, lifetime, and capture analysis; safe publication; scheduler handoffs;
and target-specific code generation. Optimizations must preserve the required
ordering, as required by the [Optimization Model](../what/OPTIMIZATION_MODEL.md).

A release/acquire protocol is one possible publication mechanism:

```text
Sender                              Receiver
initialize(buffer)
publish(buffer, release)  -------->  receive(buffer, acquire)
                                    read(buffer)
```

This is implementation pseudocode, not proposed Orthon syntax. The acquire
must observe the corresponding release publication for the illustrated
synchronization argument to apply. See the
[atomic ordering documentation](https://doc.rust-lang.org/std/sync/atomic/enum.Ordering.html).
The language need not prescribe this mechanism or expose memory-order
arguments to application code.

Compiler-specific follow-up belongs in `orthon-compiler`: analysis algorithms,
LLVM lowering, mailbox and scheduler protocols, target mappings, and checks
for weak-memory executions. That work should cite the adopted language
contract and pin its design revision. Neither a lock-free mailbox nor a
particular processor instruction is selected by this note.

## Scope of the Safety Claim

Data-race freedom excludes conflicting unsynchronized memory accesses. It
does not by itself guarantee deadlock freedom, deterministic message order,
or correctness of operations spanning multiple messages. For example,
separate balance-check and withdrawal messages can violate an account
invariant even when each message has exclusive access to the account.
The [Rustonomicon distinction between data races and race conditions](https://doc.rust-lang.org/nomicon/races.html)
illustrates this boundary.

An eventual guarantee must also define the responsibilities of unsafe code,
FFI, and trusted runtime components. Data-race freedom alone does not establish
all aspects of memory safety, such as valid lifetimes and bounds safety.

## Follow-up and Acceptance Evidence

Route observable ordering and context-isolation rules to the Execution Model,
access rules to the Semantic Model and ownership design, and restrictions on
reordering to the Optimization Model. Use the existing decision pipeline and
review gates before accepting new semantics; this note records no sign-off.

Acceptance evidence should combine a soundness argument for the access rules
with behavioral checks for rejected conflicting accesses, successful ownership
handoffs, result publication, and context migration. Implementation protocols
also need weak-memory litmus tests or model checking; stress tests alone do
not establish correctness across permitted reorderings.
