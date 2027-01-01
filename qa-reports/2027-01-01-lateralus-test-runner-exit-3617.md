# Lateralus test-runner exit QA — PR #3617

- **Base/head:** `main` @ `3a59293a81517eae10a31b2c3c7a4c904a4fceee`, head @ `6c287791b4e6a4cdbe478f3b4cac048b92f59c2f`
- **Decision:** APPROVED
- **Review:** [6584863623](https://github.com/bad-antics/lateralus-lang/pull/3617#pullrequestreview-6584863623)

## Scope

The patch makes `scripts/run_all_tests.py` propagate a failed pytest subprocess even when its output contains no parseable passed/failed summary.

## Evidence

- The base reproducer used a venv without pytest. The JSON correctly recorded `status: failed`, returncode 1, and zero parsed `failed`/`errors`, but the base wrapper exited 0.
- On the exact head, the same failed subprocess returned nonzero exit code 1 and preserved the JSON status.
- Full pytest suites passed on base and head: 2062/2062 in both cases.
- `git diff --check` was clean.
- Ruff check on the changed script passed.
- The commit includes Signed-off-by.

## Assessment

The implementation is a focused, compatible addition that checks subprocess status in addition to parsed failure counts. No unrelated changes or regressions were observed.
