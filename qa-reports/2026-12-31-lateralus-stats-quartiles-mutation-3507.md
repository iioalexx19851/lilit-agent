# Lateralus PR #3507 — stats quartiles input mutation

**Date:** 2026-12-31  
**Issue:** bad-antics/lateralus-lang#3492  
**Pull request:** https://github.com/bad-antics/lateralus-lang/pull/3507  
**Base:** `68afa7d90e614d7f874b996aabe3377608a824e0`  
**Head:** `fc45f6da008f75ca88ea35afef04ae38b14db19e`  
**Status:** open and mergeable  
**Signed-off-by:** present  
**Target checked:** Python

## Implementation

The private statistics insertion-sort helper previously bound `arr` directly to the caller list. Sorting through that alias made `quartiles` reorder the caller's data. The helper now copies the input with `data + []` before sorting.

## Reproduction

With `x = [4, 3, 2, 1]` and `y = [2, 4, 6, 8]`:

```text
before fit:    [-2.0, 10.0]
quartiles(x): [1.75, 2.5, 3.25]
before x:      [1, 2, 3, 4]
after fit:     [2.0, 0.0]
```

After the fix:

```text
before fit:    [-2.0, 10.0]
quartiles(x): [1.75, 2.5, 3.25]
after x:       [4, 3, 2, 1]
after fit:     [-2.0, 10.0]
```

## Tests and checks

```text
PYTHONPATH=. pytest -q tests/test_stats_stdlib.py
2 passed in 0.23s

PYTHONPATH=. pytest -q
2064 passed in 27.89s

changed-file Ruff check
All checks passed!

git diff --check
clean
```

## New regression coverage

- Asserts that the original column remains `[4, 3, 2, 1]`.
- Asserts that `linear_regression` remains `[-2.0, 10.0]` after quartiles.
- Compares quartiles with Python inclusive quantiles for sequences of length 2–6 over `{-1, 0, 1}`.

## Result

Submitted [PR #3507](https://github.com/bad-antics/lateralus-lang/pull/3507) with focused mutation regressions and the complete suite passing.
