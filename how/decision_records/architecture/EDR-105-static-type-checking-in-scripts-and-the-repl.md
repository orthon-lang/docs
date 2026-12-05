# EDR-105: Static Type Checking in Scripts and the REPL

**Status:** Accepted

**Date:** 2026-12-05

**Category:** Architecture

**Scope:** Platform

**Human Sign-off:** Reviewed-by: mniedre · Date: 2026-12-05 · Verdict: LOCKED

**Supersedes:** [EDR-059](EDR-059-gradual-typing.md)

### Context

Scripts and interactive sessions benefit from concise code. EDR-059 combined
inferred types with a mode that allowed unchecked code to run. That mode
conflicts with [EDR-077](EDR-077-reject-dynamic-typing.md). The
[concept review](../../concepts/research/important/GRADUAL_TYPING.md#review-outcome-2026-12-05)
confirmed that scripts and REPL submissions should retain the same static
guarantees as other user code.

### Decision

- Statically check user code before execution, including scripts, prototypes,
  and REPL submissions.
- Apply [EDR-027](EDR-027-type-inference.md) wherever inference is permitted.
  Public API signatures remain explicitly annotated. Annotations live
  alongside the code, and the Schema Provider exposes inferred types under
  EDR-027.
- Report unresolved types before execution. An expected list type can supply
  the element type of an empty list literal. If inference cannot determine
  that type, report a diagnostic before executing the submission.
- Apply EDR-077 to every execution entry point. Trait dispatch may select
  an implementation at runtime after the compiler verifies the call against
  its trait contract. A statically checked operation may validate external
  input at runtime according to its declared result type.

Selective type checking, typed-to-untyped boundary checks, and the optional
global consistency pass from EDR-059 are withdrawn. The Schema Provider
exposes types for checked code, and the module typing-level requirement is
withdrawn.

### Consequences

- **Positive:** Short scripts and prototypes can rely on inference while
  receiving static diagnostics before execution.
- **Negative:** A submission with insufficient type context needs clarification
  before it can run.
- **New contradiction:** Small REPL submissions shorten the feedback loop,
  while some expressions need expected type information before evaluation.
  A diagnostic can ask for the missing type in the current submission.

### Compliance

When the execution entry points exist, verify that an unambiguous expression
can run without an annotation, an empty list with a known expected type can
run, and an unresolved element type produces a diagnostic before any effects
from that submission. Verify that member access without a static contract is
rejected and that calls through a valid trait contract can select their
implementation at runtime.

### Alternatives Considered

| Alternative | Rationale for Rejection |
|-------------|-------------------------|
| Dynamic REPL and script mode from EDR-059 | Allows user operations to execute without static verification, contrary to EDR-077. |
| Require explicit annotations throughout scripts and REPL submissions | Adds annotation work where EDR-027 can already determine a unique type. |

### Gate Validation

| Gate | Method | Verdict | Notes |
|------|--------|---------|-------|
| `USER_VALUE_GATE` | Working Backwards | Pass | Scripts and prototypes can use inference to keep common tasks concise. |
| `LOGICAL_CONSISTENCY_GATE` | Socratic Method | Pass | A list literal with a known expected type can be checked. An unresolved element type stops evaluation. |
| `CONCEPTUAL_SIMPLICITY_GATE` | Scientific Method | Pass | The decision uses the existing rules for checking and inference. |
| `ARCHITECTURAL_INTEGRITY_GATE` | Logical Analysis | Pass | Each entry point applies EDR-027 and EDR-077 before evaluation. |
| `IMPLEMENTATION_INDEPENDENCE_GATE` | TRIZ | Pass | The rule is independent of how a host evaluates a checked submission. |
| `LONG_TERM_MAINTAINABILITY_GATE` | Einstein's Method | Pass | One checking requirement applies across entry points. |
| `LLM_GENERABILITY_GATE` | Design review | Pass | Inferred types stay inspectable and diagnostics identify unresolved types before execution. |

The gate review evaluates the design. Executable compliance checks depend on
an implementation of the corresponding entry points.
