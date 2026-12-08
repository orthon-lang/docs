---
title: Weigh selection cost at two narrow points, keep the three stages
date: 2026-12-08
priority: medium
status: pending
---

## What

Orthon has three working stages of narrowing a candidate set: rank candidates
before design (tier placement), weigh a finished design (validation gates plus
the mandatory `New contradiction` field), and remove redundancy across the
whole set (Phase 8.2, which removes "approximately half of interesting
features"). The computed-cost instrument, CBAM-lite
(`benefit × probability / design cost`), was meant to serve the first stage and
was never executed: it is pinned to Phase 4 in [TODO.md](../../../TODO.md)
while Phase 4 is closed, it has no artifact home in
[the ATAM/CBAM note](../../../notes/atam-cbam-architecture-evaluation.md)
§ Mapping to existing artifacts, and no gate, exit criterion or fitness
function fails when it is skipped.

The decision to record here is **hybrid, not replacement**: keep the three
stages, and introduce a computed ranking at exactly two narrow points. The
goal is a comparison anchor against re-litigation, not a selector that overrides
judgment, and not a number that pretends to be an economic model.

## Scope

Two points, both defined narrowly:

1. **Before design, inside the substitutable bucket only.** A three-grade
   ordinal rubric (value, confidence, cost) applied to candidates that can
   occupy the same slot — the analogue of the `deferrable/` research tier.
   Cost is derived from countable structural facts (primitives touched,
   interacting existing concepts, open questions remaining, whether a
   Level 0/1 EDR is required), not from estimates in uncalibrated units.
   Essential-tier bedrock is excluded: it is not a portfolio, so ranking it
   by a ratio is a category error.
2. **On a finished design, as an anchor and tiebreaker only.** The same two
   quantities are recorded beside the decision; the number never overrides a
   gate verdict and never substitutes for the `New contradiction` field. It
   answers "why was this deferred" and "why was this tie broken" months later.

## Non-goals

- Replacing any of the three stages. In particular, stage 3 stays untouched:
  redundancy is a property of a set, and no per-candidate score can detect it.
- Introducing a product of judgment inputs presented as a precise score.
- Setting numeric thresholds before a pilot shows the ranking diverges from
  the existing tier judgment.
- Treating a documented scenario as a passed executable test.

## Action

1. Fix the operational location of each point. Amend
   [DECISION_PIPELINE.md](../../../how/process/DECISION_PIPELINE.md) Q10
   (`Is it worth adding at all?`) so it carries the rubric currently absent
   from it, and define where the pre-design ranking is recorded for the
   substitutable bucket.
2. Write the rubric as a table: ordinal grades anchored on the existing
   `USER_VALUE_GATE` scale in
   [DECISION_VALIDATION.md](../../../how/gates/DECISION_VALIDATION.md)
   (`Obvious net gain` / `Marginal trade-off` / `Cognitive cost exceeds
   benefit`), plus the list of countable cost inputs and how each is counted.
   Forbid multiplying the inputs into a single number.
3. Define the boundary of the substitutable bucket explicitly, and state in
   the same place that essential-tier concepts are out of its scope.
4. Reconcile the unexecuted Phase 4 item. Either supersede the CBAM-lite
   entry in [TODO.md](../../../TODO.md) with a link to this mechanism, or
   close it with a written reason; update the CBAM-lite section of the
   ATAM/CBAM note so the formula points at where it is actually invoked.
5. Add the retirement rule: if two consecutive rounds produce the same order as
   the tier judgment, the number is decorative and is removed. Mirror the
   pattern already accepted for `New contradiction` in
   [EDR-102](../../../how/decision_records/process/EDR-102-new-contradiction-field.md).
6. Record the decision per [DECISION_PROCESS.md](../../../how/process/DECISION_PROCESS.md):
   a Tier 3 Process EDR, since this changes an accepted process rule, with
   alternatives considered and a new-contradiction field.

## Expected output

- An amended Q10 with a rubric and a named recording location.
- A scoring table with ordinal grades and countable cost inputs.
- A Process EDR recording the hybrid decision, the non-goals, and the
  retirement rule.
- One pilot run on a real substitutable set, recorded with its result: either
  the ranking differs from tier judgment and the mechanism ships, or it does
  not and the number is retired before it becomes process debt.

## Notes

- Horizon: before the Phase 8 freeze, where the remaining scope decisions are
  actually taken.
- Prior art inside the project for the failure mode being avoided:
  `notes/pipeline-throughput-gaps.md` diagnoses machinery that "consumes effort
  and produces process, not concepts". A ranking instrument that changes no
  decision belongs to that class.
- The gate that measures whether this instrument is used at all does not exist
  today. If a check is added, model it on `Human Sign-off Coverage` in
  [FITNESS_FUNCTIONS.md](../../../how/architecture/FITNESS_FUNCTIONS.md),
  which verifies presence of a field rather than an intention.
