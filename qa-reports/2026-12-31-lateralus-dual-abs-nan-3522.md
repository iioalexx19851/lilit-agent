# Lateralus PR #3522 — Dual NaN propagation QA

Date: 2026-12-31  
Issue: [#3521](https://github.com/bad-antics/lateralus-lang/issues/3521)  
Pull request: [#3522](https://github.com/bad-antics/lateralus-lang/pull/3522)  
Base: `main @ 68afa7d90e614d7f874b996aabe3377608a824e0`  
Head: `df5acecb97dbd1f3f2c604545f75f497f6b81ccd`

## Scope

`Dual.__abs__` previously treated the unordered `NaN` comparison as the zero
case, so an invalid residual reported a finite zero value and slope. The patch
propagates `NaN` in both fields while preserving positive, negative, and
signed-zero behavior.

## Verification

- Reproduced the issue with `abs(Dual(2.0, 1.0) - Dual(math.nan, 0.0))`.
- Added focused regressions for the unordered case and signed-zero/sign paths.
- Focused pytest: `tests/test_math_engine.py` — 44 passed.
- Full pytest: 2064 passed.
- Changed-file Ruff check passed.
- `git diff --check` passed.
- Commit contains `Signed-off-by`.
- Pull request is open and mergeable.
