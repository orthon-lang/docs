# Default Strategy

> General-purpose balance of performance and resource usage.
> Suitable for most applications with no specialised requirements.

## Policy Profile

| Policy | Value | Status |
|--------|-------|--------|
| **Allocation Policy** | `Arena` | Active ([EDR-034](../decision_records/architecture/EDR-034-allocation.md)) |
| **Region-Based Memory (Allocation Sub-Policy)** | `ScopeRegion` | Active ([EDR-035](../decision_records/architecture/EDR-035-region-based-memory-management.md)) |
| **Execution Model Policy** | `AOT` | Active ([EDR-036](../decision_records/architecture/EDR-036-execution-program.md)) |
| **Algorithm Policy** | `Adaptive` | *Pending concept design* |
| **Evaluation Policy** | `Lazy Defaults` | *Pending concept design* |
| **Lifetime Policy** | `ReferenceCounting` | *Pending concept design* |
| **Concurrency Policy** | `ThreadPool` | *Pending concept design* |

## Description

The Default Strategy is the baseline for all Orthon implementations.
It targets general-purpose workloads where no single constraint
(memory, throughput, latency, determinism) dominates.

- **Allocation Policy = Arena** — region-based allocation with bulk
  deallocation provides good average-case performance without the
  overhead of a full garbage collector. Supports both short-lived
  and long-lived allocations through multiple arenas.
- **Region-Based Memory = ScopeRegion** — arena lifetimes inferred
  from lexical scope. The compiler automatically inserts arena
  creation at scope entry and bulk deallocation at scope exit.
  No programmer annotation required for the common case.
- **Execution Model Policy = AOT** — ahead-of-time compilation to
  native code. Programs are compiled once and deployed as native
  binaries. This is the default execution strategy for production
  deployments.
- **Algorithm Policy = Adaptive** — algorithm selection adapts to
  input characteristics (size, order, distribution) at runtime or
  compile time, choosing the best available implementation.
- **Evaluation Policy = Lazy Defaults** — function arguments and
  certain expressions are evaluated lazily by default, deferring
  computation until the result is actually needed.
- **Lifetime Policy = ReferenceCounting** — automatic memory
  management through reference counting, providing predictable
  deallocation without stop-the-world pauses.
- **Concurrency Policy = ThreadPool** — fixed pool of worker threads
  for parallel task execution, balancing throughput with predictable
  resource usage.

## Collection Value Storage

[EDR-106](../decision_records/architecture/EDR-106-copy-on-write-scope-and-reference-boundary.md)
retains copy-on-write for standard collections and accepts the
[CoW scope clarification](../../what/concepts/COPY_ON_WRITE.md): ordinary copies remain independent logical values;
backing storage may be shared until a permitted update needs separation.

Destroying one logical value must not invalidate another value using the
same backing storage. Internal retention is distinct from borrowed-reference
lifetime and does not authorize shared mutable identity. Allocation,
Algorithm, and Lifetime Policies must preserve the accepted value,
ownership, and borrowing contracts. This section does not accept the pending
Lifetime Policy profile or require reference counting as the mechanism.

Collection coverage, copying granularity, uniqueness analysis, nested-value
handling, FFI constraints, and storage bookkeeping remain implementation
design questions. None introduces a `shared CoW` facility.

## Contracts (proposed by EDR-098)

> Proposed by [EDR-098](../decision_records/architecture/EDR-098-trait-contract-unification.md); not accepted. It adds no new default: the rule of [`CONTRACTS.md`](../../what/concepts/CONTRACTS.md) applies unchanged.

Contracts are proved at compile time where possible; the rest are runtime assertions in debug builds; release builds elide contracts unless `--enforce-contracts` is passed. When a check runs, the diagnostic is the full structural report (contract, clause, values, guilty side).

## See Also

- [`IMPLEMENTATION_STRATEGIES.md`](./IMPLEMENTATION_STRATEGIES.md)
- [`IMPLEMENTATION_POLICIES.md`](../IMPLEMENTATION_POLICIES.md)
- [`EMBEDDED_STRATEGY.md`](./EMBEDDED_STRATEGY.md)
- [`HIGH_PERFORMANCE_STRATEGY.md`](./HIGH_PERFORMANCE_STRATEGY.md)
