# Lateralus QA — Observable.buffer reentrant emit PR #3547

- PR: https://github.com/bad-antics/lateralus-lang/pull/3547
- Base: 68afa7d90e614d7f874b996aabe3377608a824e0
- Head: 148df40759028ec49c6abf1a0666fa9babc5b7e2
- Decision: APPROVED

## Reproduction and checks
- Copied only the PR regression into a base worktree at exact base 68afa7d.
- Base focused result: 2 failed, 2 passed. The base emitted `[1, 2, 30]` instead of `[30, 3]` and flushed `[1, 2]` twice.
- Head focused result: 4 passed.
- Standalone head repro emitted `[[1, 2], [30, 3]]` and exactly one `[1, 2]` on reentrant completion.
- Full pytest: 2066 passed.
- Ruff: all checks passed.
- `git diff --check`: clean.
- Signed-off-by: present.

## Outcome
The buffer now snapshots and clears a completed batch before invoking user code. Synchronous reentrant emission and completion no longer expose stale buffer contents or duplicate the same batch. A factual APPROVED review was posted at the exact head.
