# Lateralus PR #3593 — empty-list min/max index QA

- **Date:** 2027-01-01
- **Repository:** bad-antics/lateralus-lang
- **Pull request:** [#3593](https://github.com/bad-antics/lateralus-lang/pull/3593)
- **Merge base:** `3a59293a81517eae10a31b2c3c7a4c904a4fceee`
- **Head:** `6eb447b21361485a36d9d7024b29c51ec152253e`
- **Result:** CHANGES_REQUESTED
- **Review:** [#pullrequestreview-6582212106](https://github.com/bad-antics/lateralus-lang/pull/3593#pullrequestreview-6582212106)

## Checks

- On exact base, `find_min_index([])` and `find_max_index([])` returned `-1 -1`; for `[2, 1]` they returned `1 0`.
- On head, the same inputs returned `0 0` and `1 0`, matching the documented LTL stdlib behavior.
- Focused regression tests passed **10/10**.
- Full pytest suite on base: **2062 passed**.
- Full pytest suite on head: **2072 passed**.
- `git diff --check`: clean.
- Ruff found one fixable `I001` and one unused `pytest` import (`F401`) in `tests/test_algorithms.py`.
- The commit lacks a `Signed-off-by` trailer.

## Reason

The functional change resolves issue #2791 and its regression tests cover empty, singleton, multi-element, duplicate, and negative cases. The reported Ruff issues and missing commit signature remain merge blockers, so I requested changes and left a clear re-review path.
