---
title: Research OCaml for candidate Orthon hypotheses
date: 2026-12-05
priority: medium
status: pending
---

## What

Investigate OCaml's substantial language concepts and design trade-offs to
identify ideas that could become research hypotheses for Orthon. Start with
the [official OCaml website](https://ocaml.org/) and follow primary sources.

## Action

1. Identify OCaml's significant mechanisms and the problems they address.
   Investigate candidate areas such as type inference, algebraic data types,
   pattern matching, modules and functors, polymorphism, and effects.
2. Compare each relevant mechanism with Orthon's accepted design and existing
   research. Distinguish existing equivalents, gaps, and incompatible choices.
3. Record a sourced gap analysis in `notes/`, including applicability to
   Orthon, trade-offs, and reasons to adopt, adapt, defer, or reject each idea.
4. For promising candidates, run the
   [Decision Pipeline](../../../how/process/DECISION_PIPELINE.md) before
   developing separate hypotheses in the appropriate tier of
   [concept research](../../../how/concepts/research/README.md).

## Expected output

A comparative research note and a shortlist of candidate hypotheses, each
linked to its primary sources and related Orthon documents. Keep proposals
explicitly provisional; this research does not accept language decisions.
