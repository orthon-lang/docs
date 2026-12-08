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

One constraint on the shape of the answer, discovered after this todo was
first drafted: an ordinal ranking scale already exists in design form and must
not be duplicated. [Graded Specification Growth](../../notes/2026-10-18-graded-spec-growth.md)
defines grades 1-3 (v0.1 / v0.2 / v0.3) with a better-anchored criterion than
any value-times-confidence score: **a grade is the cost of deferral, not
importance** — "what would have to be rewritten or would break if this concept
arrived one grade later?". That mechanism has not been executed either: Phase
04.5 (`concept-grading-and-mvp-slice`) contains only a `.gitkeep`, the Process
EDR required by its Decision 6 does not exist, `what/CORE_CONCEPTS.md` still
carries six `Accepted (deferred to v0.x)` statuses instead of `Accepted (grade
N, target vX)`, and grading depends on Phase 04.4 (primitive closure), which is
also an empty directory. Adding a second, competing scale on top of an
unexecuted first one would repeat the CBAM-lite failure at a higher level.
Therefore the number this todo introduces is **an input to grade assignment**,
not a scale beside it.

## Scope

Two points, both defined narrowly:

1. **Before design, as an input to grade assignment, inside the substitutable
   bucket only.** The question is the one already defined for grades — what
   would break or need rewriting if this candidate arrived one grade later —
   and the computed part is only its evidence. Cost is derived from countable
   structural facts (primitives touched, interacting existing concepts, open
   questions remaining, whether a Level 0/1 EDR is required, whether a grade 1
   construct would have to be designed around it), not from estimates in
   uncalibrated units. There is no `value × confidence` product: value is
   already the grade's ordering, and multiplying judgments was rejected when
   CBAM-lite was written. Essential-tier bedrock is excluded from the
   substitutable bucket: it is not a portfolio, so ranking it is a category
   error, and the grade mechanism already handles it through its monotonicity
   rule (promotion rather than reopening).
2. **On a finished design, as an anchor and tiebreaker only.** The same
   countable inputs are recorded beside the decision and beside the assigned
   grade; they never override a gate verdict and never substitute for the
   `New contradiction` field. They answer "why is this grade 2 and not 1" and
   "why was this tie broken" months later, without reopening the design.

## Non-goals

- Replacing any of the three stages. In particular, stage 3 stays untouched:
  redundancy is a property of a set, and no per-candidate score can detect it.
- Introducing a product of judgment inputs presented as a precise score.
- Introducing a second ranking scale alongside grades 1-3. If the grade
  mechanism is executed first, this todo amends its evidence, not its
  vocabulary.
- Setting numeric thresholds before a pilot shows the ranking diverges from
  the existing tier and grade judgment.
- Treating a documented scenario as a passed executable test.

## Action

1. Settle the sequence against the grade mechanism before writing anything.
   Check the actual state of Phase 04.5 (empty), of its Process EDR (absent)
   and of Phase 04.4 (empty); decide explicitly whether this todo executes the
   grade mechanism's evidence field, or waits for 04.5 to run first. Record
   the choice, because running two rankers in parallel is the failure this
   todo exists to prevent.
2. Fix the operational location of each point. Amend
   [DECISION_PIPELINE.md](../../../how/process/DECISION_PIPELINE.md) Q10
   (`Is it worth adding at all?`) so it carries the criterion currently absent
   from it, and define where the pre-design evidence is recorded for the
   substitutable bucket — the same field the grade mechanism reads.
3. Write the evidence table: the cost-of-deferral question, the countable cost
   inputs and how each is counted, and the mapping from those inputs to grade
   1 / 2 / 3. Anchor the value side on the existing `USER_VALUE_GATE` scale in
   [DECISION_VALIDATION.md](../../../how/gates/DECISION_VALIDATION.md)
   (`Obvious net gain` / `Marginal trade-off` / `Cognitive cost exceeds
   benefit`) rather than inventing a second scale. Forbid multiplying the
   inputs into a single number.
4. Define the boundary of the substitutable bucket explicitly, and state in
   the same place that essential-tier concepts are out of its scope.
5. Reconcile the unexecuted Phase 4 item. Either supersede the CBAM-lite
   entry in [TODO.md](../../../TODO.md) with a link to this mechanism, or
   close it with a written reason; update the CBAM-lite section of the
   ATAM/CBAM note so the formula points at where it is actually invoked, and
   note there that the cost-of-deferral question supersedes its `design cost`
   denominator.
6. Add the retirement rule: if two consecutive rounds produce the same order as
   the existing tier and grade judgment, the machinery is decorative and is
   removed. Mirror the pattern already accepted for `New contradiction` in
   [EDR-102](../../../how/decision_records/process/EDR-102-new-contradiction-field.md).
7. Record the decision per [DECISION_PROCESS.md](../../../how/process/DECISION_PROCESS.md):
   a Tier 3 Process EDR, since this changes an accepted process rule, with
   alternatives considered and a new-contradiction field. If step 1 concludes
   that this merges into the 04.5 grading EDR, file one EDR, not two.

## Expected output

- An amended Q10 with the cost-of-deferral criterion and a named recording
  location shared with the grade mechanism.
- An evidence table mapping countable cost inputs to grades 1-3, with no
  second scale and no product of judgments.
- A Process EDR recording the hybrid decision, the sequencing against 04.5, the
  non-goals, and the retirement rule.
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
- Two ranking instruments are already unexecuted (CBAM-lite from Phase 4,
  grades from Phase 04.5). The instruction that follows is sequencing, not
  optionality: do not start a third. Either execute one of the existing two
  with this todo as its evidence layer, or record why neither is worth
  executing and close this todo with that answer.
