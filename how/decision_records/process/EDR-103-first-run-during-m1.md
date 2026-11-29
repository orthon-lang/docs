# EDR-103: First Compile and Run During M1

**Status:** Accepted

**Date:** 2026-11-29

**Category:** Process

**Scope:** Project

### Context

The previous milestone sequence delayed compiler work until after the
specification freeze and the standard library and tooling milestones.
This delayed feedback on whether specified behavior was precise enough to
implement.

### Decision

Compile and run the first reference program during M1, after specifying
the behavior of its language slice. Build the implementation in the
separate implementation repository with the infrastructure the slice
requires. M2 and M3 are dependencies of the M4 implementation release.
The first run follows the checkpoint in the
[roadmap](../../../when/ROADMAP.md#first-compile-and-run-v001).

### Without It

Ambiguities that surface during implementation can remain undetected
until after Freeze, when fixing them can require reopening accepted
decisions.

### Consequences

- **Positive:** The first run provides feedback about the specification
  while the language design is still open to revision.
- **Negative:** Implementation starts with a partial specification and
  may need rework as later decisions are made.
- **New contradiction:** A working example creates pressure to preserve
  early behavior while M1 is still evaluating the design.

### Evolution

Use the findings from the first run to evaluate whether to add further
implementation checkpoints during M1.

### Compliance

Record the slice's expected behavior, the commands used to build and
run it, the result of the reference program, and the rejection of an
invalid program. Record findings against the affected design documents.

### Alternatives Considered

| Alternative | Rationale |
|-------------|-----------|
| Start all implementation in M4 | Delays feedback until after Freeze. |
| Adopt an iterative release process for all of M1 | Requires a broader process decision than removing the dependencies for the first run. |

### Gate Validation

| Gate | Verdict | Reason |
|------|---------|--------|
| User value | Pass | The checkpoint produces a reproducible first run and feedback on the slice. |
| Logical consistency | Pass | Slice design precedes slice implementation, and release dependencies apply at M4. |
| Conceptual simplicity | Pass | One checkpoint captures the build, run, and rejection results. |
| Long-term maintainability | Pass | The implementation stays in its own repository, with findings tracked in the design documents. |
