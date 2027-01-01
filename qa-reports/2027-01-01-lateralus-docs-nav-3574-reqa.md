# Lateralus PR #3574 — nested docs navigation re-QA

- **Date:** 2027-01-01
- **Repository:** bad-antics/lateralus-lang
- **Pull request:** [#3574](https://github.com/bad-antics/lateralus-lang/pull/3574)
- **Merge base:** `68afa7d90e614d7f874b996aabe3377608a824e0`
- **Updated head:** `dd8c9c6aa6895fdced77e6efcdd934d7d2ae4bf1`
- **Result:** APPROVED
- **Review:** [#pullrequestreview-6582538172](https://github.com/bad-antics/lateralus-lang/pull/3574#pullrequestreview-6582538172)

## Checks

- On base `68afa7d`, the PR regression failed in both nested cases: one-level root links incorrectly resolved under `blog/`, and two-level links under `blog/archive/` (2 failed, 1 passed).
- On updated head `dd8c9c6`, the same regression passed and all five root links resolved to root pages at zero-level, one-level, and two-level depths.
- Full pytest suite: base **2062 passed**; head **2063 passed**.
- Ruff `0.17.8` passed for `scripts/build_docs.py` and `tests/test_build_docs_nav.py`.
- `git diff --check` was clean.
- Both PR commits contain a `Signed-off-by` trailer.

## Reason

The replacement head only reordered the new test's imports after the prior lint request. The parent commit still uses one `../` segment for each source-directory depth, and the regression confirms correct root-page resolution after the lint fix.
