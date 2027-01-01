# v0.1 research and scenario checks

This is a planning note for the [roadmap](../ROADMAP.md#v01-research-and-checks).
Keep the [04.1 queue](../phases/04.1-concepts-human-s-verification/04.1-DISCREPANCIES.md)
at 55 IDs. Research outcomes live in the linked hypotheses. An accepted
rule remains in force until the [applicable decision](../../how/process/DECISION_PROCESS.md#decision-tiers)
changes it.

## Proposed research before 04.4

After 04.1, finish the following seven research questions in dependency
order, one subject at a time. Use a separate review window before 04.4.
Keep 04.2 problem mapping and 04.3 infrastructure on their existing scope.
The first two rows reuse completed reviews. Check only the remaining
compatibility issues. The last row records the author's decision to defer
library research on explicit string interning.

| Order | Subject and starting evidence | Stop when the author has a scoped research outcome |
|---|---|---|
| R1 | [CHECKED_APPLICATION](../../how/concepts/research/essential/CHECKED_APPLICATION.md#recoverable-preconditions-amendment-review). The original seven answers and teach-back are complete. | Identify any outstanding change to admission, rejection payloads or inherited contracts. Separate the candidate rule from EDR-020 and EDR-056. Leave the removal test to 04.5. |
| R2 | [INTEGER_SEMANTICS](../../how/concepts/research/essential/INTEGER_SEMANTICS.md#indexing-compatibility). Research complete. Use R1. | Compare the inferred result or diagnostic for a zero divisor and an invalid index under both proposals. Record any incompatibility once and retain unaffected arithmetic decisions. |
| R3 | [BOOLEAN_SEMANTICS](../../how/concepts/research/essential/BOOLEAN_SEMANTICS.md). Use R1 and R2. | Describe evaluation and available evidence for guarded division when the divisor is zero, nonzero or unknown. |
| R4 | [NON_INTEGER_NUMBERS](../../how/concepts/research/essential/NON_INTEGER_NUMBERS.md). Use R2 for conversions. | Describe the default fractional domain, rounding, exceptional results and conversions. Record what additional case would require Decimal or Rational. |
| R5 | [BYTES](../../how/concepts/research/essential/BYTES.md). Use R2. | Test the proposed alias against an unsigned octet, an out-of-range input and a generic argument. Identify any need for distinct identity. |
| R6 | [UNICODE_TEXT](../../how/concepts/research/essential/UNICODE_TEXT.md). Use R5 at the encoding boundary. | Identify the units of indexing, length, iteration and slicing for a decomposed accent and the outcome of invalid decoding. Preserve the library grapheme view. |
| R7 | [String Interning — author decision](../../how/concepts/research/deferrable/STRING_INTERNING.md#research-decision). | Exclude fundamental `Symbol` and defer explicit interning to library research. Reuse the two-scope example. Revisit only if R6 or another concrete case exposes a guarantee that the library cannot provide. |

For each row, link the case, proposed outcome or explicit deferral, and any
remaining amendment or dependency in its source. Apply the [summary and
teach-back](../../how/process/ONE_QUESTION_AT_A_TIME.md#decision-summary-check)
to new review outcomes. Revisit a completed answer only if a case changes
it. A concrete blocker must identify the affected row, the competing
outcomes and the minimum fact needed to choose. Return to that row once
the fact is established. Do not assign grades, prove primitive closure
or choose syntax here.

## Requested v0.1 checks

These 13 checks are included in the v0.1 worklist. Their inclusion
does not require shipping the proposed mechanisms. Use 04.4 for derivation,
04.5 for removal and grading, and Phase 7 for execution guarantees.
For each case record the accepted basis, the result or smallest unresolved
guarantee and a link to its owner. If 04.5 omits the scenario, retain the
reason and reopening condition. Mark a check complete only with that evidence.

| ID | Owner and prerequisite | Case to check | Phase |
|---|---|---|---|
| V1 | [Ownership categories](../../how/concepts/research/essential/OWNERSHIP_TYPE_CATEGORIES.md) | Copy a product containing a resource. Which guarantees survive composition? | 04.4 |
| V2 | [Transfer](../../how/concepts/research/essential/OWNERSHIP_TRANSFER.md) after V1 | Read the original binding after passing ownership to a function. | 04.4 |
| V3 | [Borrowing and exclusivity](../../how/concepts/research/essential/OWNERSHIP_BORROWING_EXCLUSIVITY.md) after V2 | Pass overlapping read and write views to one call. | 04.4 |
| V4 | [Borrow scopes](../../how/concepts/research/essential/OWNERSHIP_BORROW_SCOPES.md) after V3 | Return a view and then destroy or move its owner. | 04.4 |
| V5 | [Resource lifecycle](../../how/concepts/research/essential/OWNERSHIP_RESOURCE_LIFECYCLE.md) after V4 | Exit early with a live resource. Identify who releases it and when. | 04.4, 7 |
| V6 | [CONTROL_TRANSFER](../../how/concepts/research/important/CONTROL_TRANSFER.md) with V5 | Compare a tail call with a remaining cleanup obligation and one without it. Check ordinary control flow before proposing a primitive. | 04.4 |
| V7 | [ERROR_REPRESENTATION_UNIFICATION](../../how/concepts/research/essential/ERROR_REPRESENTATION_UNIFICATION.md) with R1 | Export a failure with a tag and one with a payload. Compare what callers must handle. | 04.4–04.5 |
| V8 | [EFFECT_FOOTPRINT](../../how/concepts/research/essential/EFFECT_FOOTPRINT.md) | Call a function that reads external state through a module boundary. Identify the visible obligation. | 04.4–04.5 |
| V9 | [DEFAULT_VALUES](../../how/concepts/research/important/DEFAULT_VALUES.md) with V8 | Supply or omit an effectful default. Check evaluation count and order relative to admission. | 04.4–04.5 |
| V10 | [ALLOCATION_FAILURE_BOUNDARY](../../how/concepts/research/essential/ALLOCATION_FAILURE_BOUNDARY.md) with R2 | Exact multiplication exhausts available storage. Check EDR-089 before proposing a recoverable boundary. | 04.5, 7 |
| V11 | [Execution context lifecycle](../../how/concepts/research/essential/EXECUTION_CONTEXT_STRUCTURED_LIFECYCLE.md) with V5 | Leave a scope with unresolved work. Determine the obligation before context destruction under EDR-085. | 04.5, 7 |
| V12 | [Cancellation](../../how/concepts/research/essential/EXECUTION_CONTEXT_CANCELLATION.md) after V11 | Stop a context with queued, running and completed work. Identify observable completion. | 04.5, 7 |
| V13 | [Error propagation](../../how/concepts/research/essential/EXECUTION_CONTEXT_ERROR_PROPAGATION.md) with V7 and V11 | Contrast an inline recoverable failure, a submitted failure and a terminal fault. Identify where each becomes observable. | 04.5, 7 |

Check V11–V13 individually during grading even if invocation is ultimately
deferred. Execution details apply to the retained slice. Neither a research
answer nor a planning checkbox grants language acceptance.
