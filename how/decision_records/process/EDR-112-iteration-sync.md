# EDR-112: Iteration Sync

**Status:** Accepted

**Date:** 2026-12-26

**Category:** Process

**Scope:** Project

### Context

Reviews span multiple chats. Local documents can change while another
session sees an earlier revision. Waiting for separate Git requests makes
the repository an unreliable point of return.

### Decision

Adopt [Iteration Sync](../../process/ITERATION_SYNC.md). The author
authorizes the agent to pull, commit and push at the end of each iteration
that changes repository files, before reporting completion. Apply this
sequence to the current branch and verify publication. Preserve unrelated
edits and commit each intention separately.

The [agent guide](../../../AGENTS.md#117-iteration-sync) retains separate
authorization for branch merges and deletion. Review status, gates and
human sign-off remain independent of publication.

### Without It

| Risk | Severity | Manifestation |
|---|---|---|
| Missing review history | High | The next session uses an outdated decision. |
| Local-only commits | Medium | Work appears finished but the remote branch lacks it. |

### Consequences

- **Benefit.** Another session can resume from the published branch.
- **Cost.** Each writing iteration requires network access and verification.
- **New contradiction.** Frequent publication can include unrelated work.
  Isolate task edits and inspect outgoing history.

### Evolution

Revisit this rule if branch protection, upstream configuration or the
author's collaboration model changes.

### Compliance

Check that a read-only exchange creates no commit, a writing iteration
publishes task changes while preserving unrelated edits, and a rejected
push leaves local commits intact and visibly unpublished.

### Alternatives Considered

| Alternative | Reason for rejection |
|---|---|
| Wait for a Git request | Completed work can remain local across sessions. |
| Publish each file edit | References can be visible before their targets exist. |
| Stage the entire working tree | Concurrent changes can enter the wrong commit. |

### Gate Validation

| Gate | Method | Verdict | Evidence |
|---|---|---|---|
| User value | Working Backwards | Pass | The next session can locate a published revision. |
| Logical consistency | Socratic Method | Pass | Publishing a branch grants no merge or deletion authority. |
| Conceptual simplicity | Scientific Method | Pass | One check distinguishes writing and read-only exchanges. |
| Long-term maintainability | Einstein's Method | Pass | Standard Git operations and the configured upstream suffice. |

Language architecture, implementation independence and LLM generability
are outside this workflow. See the [gate reasoning](../../gates/DECISION_LOG.md#entry-iteration-sync-edr-112).
