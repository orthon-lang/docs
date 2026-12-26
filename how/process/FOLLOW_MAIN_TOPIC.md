# Follow Main Topic

Under [EDR-110](../decision_records/process/EDR-110-follow-main-topic.md),
the author chooses the subject and alone initiates a switch. The agent
maintains focus, captures discoveries and keeps the review resumable.
Apply this procedure alongside [One Question at a Time](../../AGENTS.md#113-one-question-at-a-time).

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
and conditions for reopening. Follow the [Decision Summary Check](../../AGENTS.md#113-one-question-at-a-time)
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
