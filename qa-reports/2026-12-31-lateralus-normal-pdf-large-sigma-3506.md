# Lateralus PR #3506 — large-scale normal PDF standardization

**Date:** 2026-12-31  
**Issue:** bad-antics/lateralus-lang#3490  
**Pull request:** https://github.com/bad-antics/lateralus-lang/pull/3506  
**Base:** `68afa7d90e614d7f874b996aabe3377608a824e0`  
**Head:** `e71456fc836716cf85b317a1300bbf5f99dc82a4`  
**Status:** open and mergeable  
**Signed-off-by:** present

## Implementation

- Detects overflow in `x - mu` only when both source operands are finite.
- Standardizes each operand separately in that cancellation-prone case.
- Preserves the original path for ordinary and intentionally infinite inputs.
- Divides the normalized density by sigma last, keeping the reproducer result representable.

## Reproduction

With `sigma = 2**1022`, `x = ±4 * sigma`, and `mu = ∓2 * sigma`:

```text
before: 0.0 2.977821368277e-312
before: 0.0 2.977821368277e-312
after:  2.977821368277e-312 2.977821368277e-312
after:  2.977821368277e-312 2.977821368277e-312
```

## Tests and checks

```text
PYTHONPATH=. pytest -q tests/test_science.py
45 passed in 0.23s

PYTHONPATH=. pytest -q
2063 passed in 27.73s

changed-file Ruff check
All checks passed!

git diff --check
clean
```

## New regression coverage

- Symmetric positive and negative overflow-distance densities return the expected `exp(-8) / sqrt(2*pi) / sigma`.
- A nearby large-scale input returns the expected neighboring density.

## Result

Submitted [PR #3506](https://github.com/bad-antics/lateralus-lang/pull/3506) with focused regressions and the complete suite passing.
