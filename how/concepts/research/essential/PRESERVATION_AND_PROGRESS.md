# Preservation and Progress as Construct Review Questions

> **Status:** Open research hypothesis; no accepted semantics or proof is added.
> **Layer:** How — semantic review method. **Target:** v0.1 design review.

## Problem

A construct may look consistent in isolation yet leave an undefined execution
state when combined with ownership, errors, closures, or deferred evaluation.
The hypothesis is that preservation and progress questions can expose these gaps
before the specification freezes.

## Examples and Definitions

Consider a resource moved in only one branch and then used after the branch.
A review must specify whether that use is rejected and how the ownership state
is reconciled. Likewise, a closure must not retain an invalid borrow after the
referent's lifetime ends. These are scenarios, not proposed syntax.

- **Preservation:** after an allowed execution step, the resulting expression
  and runtime state remain well typed under the appropriate updated environment.
  Moves, stores, and lifetimes require tracking state; retaining the original
  source-level environment unchanged is not sufficient.
- **Progress:** a well-typed closed configuration is a result or can take a
  specified step, with the theorem's assumptions and terminal outcomes stated.
  Defined errors, external interactions, and concurrent waiting need explicit
  treatment. Sequential progress does not by itself establish deadlock freedom.

These are familiar type-safety obligations for typed calculi. They do not imply
termination, functional correctness, or a resource bound.

## Hypothesis and Implications for Orthon

For each accepted construct and significant interaction, ask what preserves its
type and ownership invariants after a step, and whether any accepted input can
reach a state with no specified behavior. Start with a small semantic fragment;
record examples and counterexamples in prose rather than claiming a theorem for
the entire language.

Priority scenarios are branch-dependent moves, failure during partial
construction, captured borrows, deferred execution after scope exit, and
resource release on error paths. The baseline is the accepted
[Semantic Model](../../../../what/SEMANTIC_MODEL.md) and
[Execution Model](../../../../what/EXECUTION_MODEL.md).

## Alternatives and Pipeline Screening

Under the [Decision Pipeline](../../../process/DECISION_PIPELINE.md), this is a
review-method problem, not a new language primitive or library feature. It uses
existing constructs, adds no syntax or execution semantics, and is not an
optimization. Composition supplies the scenarios being checked. The method
supports explicitness and minimality; any discovered semantic change still
requires its own compatibility assessment and review. The proposed outcome is
to investigate the method, not accept a new language feature.

Alternatives are informal examples alone, this structured review, or a fully
mechanized metatheory. Structured review is the v0.1 candidate; full mechanized
verification remains deferred under [Goals](../../../../why/GOALS.md).

## Open Questions

1. What is the smallest fragment that includes values, calls, scopes, moves,
   and errors with sufficiently precise execution rules?
2. Which terminal failures and external-state assumptions belong in each claim?
3. How should concurrent blocking and cancellation be reviewed without claiming
   global progress or deadlock freedom?
4. Where should per-construct evidence and unresolved counterexamples be kept?

## Validation Criteria

- [ ] State the fragment, configuration model, and assumptions being reviewed.
- [ ] Give accepted and rejected scenarios for each priority interaction.
- [ ] Identify every undefined outcome found and route its resolution separately.
- [ ] Distinguish documented scenarios, executable checks, and mathematical proofs.
- [ ] Review consistency and interaction evidence against the
      [Language Design Gate](../../../gates/_language-design.md).

## Sources

- [CMU 15-814: Types and Programming Languages](https://www.cs.cmu.edu/~janh/courses/814/26/):
  preservation and progress are explicit learning objectives.
- Robert Harper, [Practical Foundations for Programming Languages, second edition](https://www.cs.cmu.edu/~rwh/pfpl/index.html):
  the framework for defining statics, dynamics, and type safety.
