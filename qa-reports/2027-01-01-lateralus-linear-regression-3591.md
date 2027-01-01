# Lateralus PR #3591 — linear regression overflow QA

- **Date:** 2027-01-01
- **Repository:** bad-antics/lateralus-lang
- **Pull request:** [#3591](https://github.com/bad-antics/lateralus-lang/pull/3591)
- **Merge base:** `68afa7d90e614d7f874b996aabe3377608a824e0`
- **Head:** `3236e6c8dea7f72755af396d71384fe3c0a317c8`
- **Result:** APPROVED
- **Review:** [#pullrequestreview-6582057575](https://github.com/bad-antics/lateralus-lang/pull/3591#pullrequestreview-6582057575)

## Checks

- On exact base, `linear_regression([-2.0**511, 2.0**511], [-1.0, 1.0])` returned `(1.4916681462400413e-154, 0.0)`, while the duplicated fit returned `(0.0, 0.0)`.
- On head, the single and duplicated fits both returned `(1.4916681462400413e-154, 0.0)`, preserving the expected slope.
- The regression test compares `(slope, intercept)` directly without an absolute tolerance.
- Full pytest suite: **2063 passed**.
- Ruff: clean for both changed Python files.
- `git diff --check`: clean.
- The commit contains a `Signed-off-by` trailer.

## Reason

The patch scales both centered sums by the same maximum-deviation factor before accumulation, avoiding overflow while preserving the slope. The exact issue case and regression tests are covered, and all repository checks pass.
