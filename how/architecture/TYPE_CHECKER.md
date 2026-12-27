# Type Checker

> **Last updated:** 2026-12-22

## Overview

The checker enforces the [Type System](../../what/TYPE_SYSTEM.md) and the
applicable concept specifications under [EDR-107](../decision_records/process/EDR-107-type-system-reference.md).
It consumes resolved declarations, validates the program
and supplies types to IR construction and the Schema Provider.

## Role in Architecture

- **Input** — resolved AST with visible declarations and explicit contracts.
- **Output** — typed expressions and resolved calls, or diagnostics identifying
  the missing evidence or conflicting types.
- **Constraint** — an Implementation Strategy cannot relax a typing rule.
  Coordinate with ownership, effects and coverage analysis before execution.

## Checker Obligations

These are engineering obligations. Their scope depends on accepted language
rules and the justification below. They cannot establish a new language guarantee.

1. **Soundness** — Every well-typed program is free of runtime type errors. This is the fundamental contract: if the type checker accepts a program, no type error can occur at runtime.
2. **Completeness** — All valid programs are typeable. The type system must not reject programs that are semantically valid. (Practical exceptions, e.g., undecidable cases, must be explicitly documented.)
3. **Principal types** — Every expression has a unique most-general type (its principal type). This ensures that type inference produces predictable results and that there is no ambiguity about what type the system assigns.
4. **Determinism** — The same program always produces the same type assignment. Type checking is deterministic and reproducible.
5. **Termination** — Type checking and type inference always terminate. No infinite loops or unbounded recursion in the type checker.

### v0.1 Justification Obligation

The completeness and principal-type statements above require justification for
Orthon's actually selected features; they are not established merely by choosing
an HM-based starting point. Before the v0.1 freeze, define the supported fragment
of generics, trait constraints, associated types, ownership, mutation, and local
bidirectional inference, then state where each guarantee applies. Distinguish
completeness of inference relative to the declared typing rules from accepting
every program whose execution happens to be safe.

Record required annotations, deliberately rejected cases, and any fragment where
principal types are unavailable or not claimed. Reconcile the HM-based description
here with the accepted [Type Inference](../../what/concepts/TYPE_INFERENCE.md)
contract. Counterexamples must lead to a scoped claim or a reviewed design
amendment; they must not be hidden as implementation exceptions. This is an open
justification requirement, not a claim of a completed proof. Full mechanized
verification remains outside v0.1 under [Goals](../../why/GOALS.md).

## Interface Contracts

| Consumer | Guarantee | Violation |
|----------|-----------|-----------|
| IR construction | Typed IR nodes for all program expressions | Type error → compilation aborted with diagnostic |
| Code generator | Type information available for code generation | Missing type → code generator cannot select representation |
| Strategy selector | Type information guides strategy decisions (e.g., allocation size) | Insufficient type information → conservative default |
| Error reporter | Specific, accurate type error messages with source locations | Vague error → poor developer experience |

## Key Design Decisions

1. Follow [local bidirectional inference](../../what/concepts/TYPE_INFERENCE.md)
   and [EDR-105](../decision_records/architecture/EDR-105-static-type-checking-in-scripts-and-the-repl.md).
   Require explicit public signatures. Diagnose unresolved types before
   execution. HM techniques may be evaluated within this contract.
2. Keep type identity, assignability and trait satisfaction separate.
   [Structural matching](../../what/concepts/STRUCTURAL_TYPING.md) is an
   explicit trait choice. Comparing type structure during unification does
   not make distinct nominal types interchangeable.
3. Preserve the evidence for [generic bounds and variance](../../what/concepts/GENERICS.md)
   through call resolution. A dynamically selected implementation must
   satisfy the statically checked trait contract.
4. Apply [parameter access compatibility](../../what/TYPE_SYSTEM.md#parameter-access-compatibility)
   to each parameter, including the first receiver. Keep the source path
   selected by the caller. Check the visible signature before dispatch.
   Diagnose missing transfer markers, conflicting borrows and later uses
   of an invalid binding at the corresponding source locations.

## Relationships

| Document | Relationship |
|----------|-------------|
| [NAME_RESOLUTION.md](NAME_RESOLUTION.md) | Type checker consumes resolved identifiers from the name resolver |
| [IR.md](IR.md) | Type checker produces typed IR nodes for code generation |
| [PARSER.md](PARSER.md) | Type checker operates on the resolved AST produced by the parser + name resolver pipeline |
| [ARCHITECTURE.md](ARCHITECTURE.md) | Type system is part of the Core Language layer |
| [Data model research](../concepts/research/essential/DATA_MODEL.md) | Maps data representations to type questions |

## Open Questions

1. Which evidence should diagnostics expose for a failed generic bound,
   ambiguous call or missing expected type?
2. How is each Representation checked, including borrowed views and
   composites containing resources?
3. Would row polymorphism address an unmet use case beyond opt-in structural
   traits? Higher-kinded parameters are already outside v0.1.

See [gaps before freeze](../../what/TYPE_SYSTEM.md#gaps-before-freeze) for
the shared review schedule.
