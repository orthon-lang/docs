# Iteration Sync

Under [EDR-112](../decision_records/process/EDR-112-iteration-sync.md),
pull, commit and push before the final reply whenever an iteration changes
repository files. An iteration spans the author's request through the final
response, including follow-up instructions, progress messages and edits.

## Identify the changes

Check the branch, upstream, index and working tree at the start. Before
responding, compare the final state with that baseline. Include additions,
edits, renames and deletions belonging to the task. Preserve unrelated
work, including staged changes. Skip automatic synchronization if the
iteration made no lasting changes. Honor explicit Git requests separately.

## Synchronize the current branch

1. **Pull.** Inspect `git status --short --branch` and outgoing commits.
   Run `git pull --ff-only` against the configured upstream before committing.
   Recheck the diff after the pull. Preserve overlapping local work without
   automatically stashing or discarding it.
2. **Commit.** Verify content, English text and links. Stage only task paths
   or selected hunks. Review the staged diff and run `git diff --cached --check`.
   Use one commit per intention and the [repository prefixes](../../AGENTS.md#10-ai-agent-constraints).
   Keep unrelated staged content out of each commit.
3. **Push.** Inspect the outgoing range again. Push only the current branch
   to its configured destination. A push includes earlier local commits
   ahead of that branch. Identify them in the report.
4. **Verify.** Compare the remote branch tip with the local commit. Inspect
   the remaining working tree. Report the branch, commits, publication
   result and any remaining changes or blockers.

## Recovery and authority

If the remote advances, fetch, inspect both tips and retry a safe
fast-forward when possible. If histories diverge, the destination is
unclear or edits cannot be isolated, preserve the work, complete independent
checks and report the exact blocker. On push failure retain local commits
and identify what remains unpublished. Never force-push or rewrite history
to complete synchronization.

Publish the current branch, including `main` when working there. Merging a
task branch into `main` and deleting branches still require
[separate decisions](../../AGENTS.md#116-close-the-branch-merge-and-cleanup).
Publication leaves the review status of a draft unchanged.
