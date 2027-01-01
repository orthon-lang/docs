# Follow Main Topic

Under [EDR-110](../decision_records/process/EDR-110-follow-main-topic.md),
the author chooses the subject and alone initiates a switch. The agent
maintains focus, captures discoveries and keeps the review resumable.
Apply this procedure alongside [One Question at a Time](ONE_QUESTION_AT_A_TIME.md).

## Start or resume

Before the first substantive question, prepare and show the author a short
review plan. For an existing review, recover prior decisions and open work
from the relevant document and roadmap before proposing the next question.

| Field | What to show |
|---|---|
| Subject | The single concept or decision under review. |
| Goal | The outcome sought at this stage and the target version, if relevant. |
| Scope | The behaviors to settle here and the boundaries with other reviews. |
| Question queue | An ordered list with resolved, current, pending and blocked items distinguished. |
| Exit criteria | Observable conditions for completing this stage, including required compatibility checks. |

Proceed directly to the first actionable question. The author can correct
the plan at any time. Showing the plan requires no confirmation and grants
no approval of a proposed answer.

## One Review — One Subject in GSD

The author requested the following scope for the v0.1 work on 2027-01-01.
[EDR-116](../decision_records/process/EDR-116-phase-bounded-reviews.md)
proposes making it permanent. The current assignment uses the existing
scope and dependency rules of EDR-110.

1. Recover the active phase and resume point from GSD state. Read the
   phase goal, exit criteria and linked queue. Show **phase, lens, subject,
   question and stopping point**. If automatic routing disagrees with the
   author's active review, report the mismatch and use the explicit phase.
2. Keep one subject active. Separate what a program means, how it is
   spelled, how it is derived and whether a release needs it. For example,
   04.1 checks the author's review of existing semantics. Phase 5 chooses
   spelling. An answer about spelling cannot close a semantic dispute.
3. Keep the phase inventory fixed. Capture discoveries under their existing
   owners first. Only the author can add another subject to this inventory.
   Order work by the following priorities, respecting prerequisites within
   each priority. Preserve the existing order for equally ready items.

| Priority | Admission test | Action |
|---|---|---|
| P0 | A concrete case prevents deciding an existing item or meeting a named exit criterion in this phase. | Record the blocked item, example, missing guarantee, owner and return point. Establish only the minimum needed, then resume the interrupted item. |
| P1 | The question directly answers the current subject under this phase's lens. | Keep it in the agreed queue. |
| P2 | A different subject or later phase needs the answer, or there is no blocking case. | Capture it with a trigger for reconsideration. It adds no work to this phase. |

For P0, show which two outcomes remain possible and why they would change
the answer here. Use the accepted rule if one exists. If the guarantee
requires a new decision, leave the item blocked and route it to its owner.
Resume independent work within the agreed scope. A recorded assumption
cannot discharge a dependency.

Keep the source finding, the author's scoped disposition and any formal
change separate. Link the evidence and date for each disposition. A
research agreement or phase sign-off cannot amend the language. Use the
[decision tiers](DECISION_PROCESS.md#decision-tiers) and the
[post-acceptance routes](../CONCEPT_PIPELINE.md#10-post-acceptance-gaps)
for changes. An [inline note](../../AGENTS.md#71-inline-for-small-decisions)
can record a small local decision within its authority.

## Route every question

Before pursuing a question raised by either participant, ask what answer
would change the primary decision, whether the current stage can finish
without it and whether it has value outside this subject.

| Category | Action |
|---|---|
| Core question | Add it to the primary queue in dependency order. Explain any change to the exit criteria. |
| Blocking dependency | Identify the exact guarantee needed, the affected item and the stage it blocks. Resolve only the necessary part. |
| Independent hypothesis | Capture it separately, tell the author where it lives and return to the primary queue. |
| Deferred detail | Record the question and when to revisit it in the owning document's open questions. |

A question can expose both a local blocker and a wider hypothesis. Split
them. Continue with independent items while the blocker remains open.
If none can proceed, report the blocker and the decision needed to resume.
Never infer a switch from a tangent, a request to continue or an empty queue.

## Capture discoveries

1. Look for an existing concept, hypothesis, decision or queued question.
   Update or link that record first. For a new independent mechanism, create
   a [research hypothesis](../concepts/research/README.md#research-format)
   in the appropriate tier. Capture requires no separate permission.
2. Include the originating example, the independent question, the local
   guarantee needed and the condition that would reopen the source decision.
   Link back from the source. Keep proposals visibly open.
3. Use the [syntax queue](../syntax/README.md#decision-queue) for spelling
   and the [existing routes for accepted concepts](../CONCEPT_PIPELINE.md#10-post-acceptance-gaps)
   for gaps or conflicts. Keep semantic questions with their owning concept.
4. Briefly report the discovery. Resume the interrupted question, or identify
   the next primary question if the previous one is resolved. Capture alone
   never starts the new review.

## Preserve continuity and finish

After each decision, update the queue and return to the primary subject.
Before a switch requested by the author, a session break or context
compaction, preserve the subject, settled decisions, next question, blockers
and links in the existing review document or roadmap. Reuse that point on
return. No separate review file or registry is required.

When the queue runs out, check each exit criterion. Restore missing work
to the queue or identify the blocking dependency. Once the criteria hold,
summarize decisions, extracted hypotheses, deferred details, dependencies
and conditions for reopening. Follow the [Decision Summary Check](ONE_QUESTION_AT_A_TIME.md#decision-summary-check)
and applicable [teach-back](../../AGENTS.md#115-teach-back-gate-for-hypothesis-and-concept-reviews).
Research completion leaves the [Concept Pipeline](../CONCEPT_PIPELINE.md)
gates and human sign-off requirements intact.

## Example

In [Integer Semantics](../concepts/research/essential/INTEGER_SEMANTICS.md),
specify what happens when a divisor is zero or its value is unknown.
The general question of avoiding duplicate checked APIs belongs to
[Checked Application](../concepts/research/essential/CHECKED_APPLICATION.md).
Resume the integer queue. Recheck division before convergence if the call
rule changes the inferred type or rejection behavior of the ordinary operator.
