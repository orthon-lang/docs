# One Question at a Time

[EDR-111](../decision_records/process/EDR-111-one-question-at-a-time.md)
governs the dialogue within a review. [Follow Main Topic](FOLLOW_MAIN_TOPIC.md)
determines which questions belong to the review and when it can finish.

## Resolve one question

1. Restate the author's questions as a numbered list. Mark the current
   question and leave the others in the queue. A plan requires no approval.
2. Address only the current question. State the recommendation, show a
   concrete example and its trade-off, then ask the one question that
   would settle the choice. Wait for the author's reply.
3. Work through objections and counterexamples until the author resolves
   the question. The possible outcomes are a clarification, a partial or
   full revision with the required EDR, or an explicit decision to skip
   a non-issue. Record the outcome and state **LOCKED** explicitly.
   A research agreement retains its research status.
4. Identify the next question in the primary queue and ask whether to
   proceed. An author who has already selected the next question can
   proceed immediately. Route new questions through
   [Follow Main Topic](FOLLOW_MAIN_TOPIC.md#route-every-question).
5. In long sessions, preserve the return point before compacting context
   between questions. A review may continue in a later session. If the
   queue is empty, check the exit criteria and restore any missing work.
   Report blockers and keep the affected stage open.

## Before the summary

Check for a new spelling, an unresolved choice between forms or a collision.
Link the existing syntax hypothesis or register the question in the
[Decision Queue](../syntax/README.md#decision-queue) under the
[Syntax Pipeline](../SYNTAX_PIPELINE.md#stage-1--syntax-hypothesis-inbox).
Record actual collisions in the [Syntax Exceptions Registry](../SYNTAX_EXCEPTIONS.md).
Keep questions that can change meaning in concept review. Include the
relevant links in the summary. If no syntax question remains, create no
syntax artifact.

## Decision Summary Check

Once the review meets its exit criteria, the agent summarizes each resolved
question in plain language. Include extracted hypotheses, deferred details,
dependencies and conditions for reopening. Invite corrections and ask
whether any underlying assumption feels wrong.

- A correction confined to one decision reopens that question.
- A correction to a shared premise reopens every decision that relied on
  it. Hold pending EDRs from the session until those decisions are locked
  again. Repeat the summary after resolving the corrections.
- Silence or agreement confirms the summary only. It cannot settle an
  open question, supply [human sign-off](../../AGENTS.md#74-human-sign-off-mandatory-before-edr)
  or authorize writing a phase context file.

For a hypothesis or concept review, follow the summary with the separate
[teach-back gate](../../AGENTS.md#115-teach-back-gate-for-hypothesis-and-concept-reviews).

## Example

In [Checked Application](../concepts/research/essential/CHECKED_APPLICATION.md#review-scope-and-progress),
first settle the type of an unannotated guarded call. Keep the allowed
proof rules queued. If a correction invalidates the assumed selection
rule, revisit every conclusion about matching and propagation that used it.
