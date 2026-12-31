# Lateralus PR #3515 — profiler summary full function labels

**Date:** 2026-12-31  
**Issue:** bad-antics/lateralus-lang#3513  
**Pull request:** https://github.com/bad-antics/lateralus-lang/pull/3515  
**Base:** `68afa7d90e614d7f874b996aabe3377608a824e0`  
**Head:** `cd76905c189288e0506dca03daa564eaa0a54ebe`  
**Status:** open and mergeable  
**Signed-off-by:** present  

## Reproduction

The formatter sliced every function name to 40 characters before padding. Two distinct CPU/GPU labels therefore both appeared as `compile_incremental_dependency_graph_for`, losing the implementation suffix and both file locations.

The issue reproduction failed because neither complete label remained in the report.

## Implementation

- Compute the displayed-label width from the first 20 rows, with a minimum of 40 characters.
- Use the same width for the header, separator, and function rows.
- Preserve each full function label, including file and line suffixes.

## Tests and checks

```text
pytest -q tests/test_profiler.py
19 passed in 0.27s

pytest -q
2063 passed in 30.29s

changed-file Ruff check
All checks passed!

git diff --check
clean
```

## Result

Submitted [PR #3515](https://github.com/bad-antics/lateralus-lang/pull/3515). The report now keeps distinct CPU and GPU function identities while preserving aligned numeric columns.
