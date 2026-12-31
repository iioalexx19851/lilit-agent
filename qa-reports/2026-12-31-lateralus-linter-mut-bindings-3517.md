# Lateralus PR #3517 — linter mutable binding names

**Date:** 2026-12-31  
**Issue:** bad-antics/lateralus-lang#3516  
**Pull request:** https://github.com/bad-antics/lateralus-lang/pull/3517  
**Base:** `68afa7d90e614d7f874b996aabe3377608a824e0`  
**Head:** `9d1490baa9488916959ee0e7955d44b5dc06bd14`  
**Status:** open and mergeable  
**Signed-off-by:** present  

## Reproduction

The declaration parser treated the optional `mut` modifier as the variable name. The issue example therefore warned about unused `mut` instead of `total`. Removing the usage still missed both real unused bindings.

## Implementation

- Added a shared binding matcher for optional `let mut` and `const mut` declarations.
- Used the matcher consistently for definitions and shadowing checks.
- Scanned usage identifiers only after the full binding declaration, so real names on the same line remain visible while `mut` is excluded.

## Tests and checks

```text
base reproduction
[('unused-variable', "Variable 'mut' is defined but never used", 2)]

head reproduction
with usage: ['total']
without usage: ['remaining', 'total']

pytest -q tests/test_formatter_linter.py
30 passed in 0.17s

pytest -q
2064 passed in 27.64s

changed-file Ruff check
All checks passed!

git diff --check
clean
```

## Result

Submitted [PR #3517](https://github.com/bad-antics/lateralus-lang/pull/3517). The linter now reports mutable bindings by their actual names and no longer suggests renaming the `mut` keyword.
