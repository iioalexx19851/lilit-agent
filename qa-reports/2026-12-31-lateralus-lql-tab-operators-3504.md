# Lateralus PR #3504 — whitespace-delimited LQL boolean operators

**Date:** 2026-12-31  
**Issue:** bad-antics/lateralus-lang#3503  
**Pull request:** https://github.com/bad-antics/lateralus-lang/pull/3504  
**Base:** `68afa7d90e614d7f874b996aabe3377608a824e0`  
**Head:** `8684f8282d8aa62a88cf6d815404d5c587852b2e`  
**Status:** open and mergeable  
**Signed-off-by:** present

## Implementation

- Recognizes `AND` and `OR` when surrounded by any whitespace, not only spaces.
- Preserves existing AND-before-OR precedence.
- Skips logical words inside single- or double-quoted literals, including escaped and doubled quotes.
- Leaves adjacent words such as `ANDROID` unsplit by requiring both boundaries.

## Reproduction

Before, on the exact base:

```text
' AND ' [{'id': 1}]
'\tAND\t' []
' OR ' [{'id': 1}, {'id': 2}, {'id': 3}]
'\tOR\t' []
```

After, on the exact head:

```text
' AND ' [{'id': 1}]
'\tAND\t' [{'id': 1}]
' OR ' [{'id': 1}, {'id': 2}, {'id': 3}]
'\tOR\t' [{'id': 1}, {'id': 2}, {'id': 3}]
```

## Tests and checks

```text
PYTHONPATH=. pytest -q tests/test_query_engine.py
52 passed in 0.24s

PYTHONPATH=. pytest -q
2064 passed in 27.76s

changed-file Ruff check
All checks passed!

git diff --check
clean
```

## New regression coverage

- Tab-delimited `AND` returns the expected single row.
- Tab-delimited `OR` returns all three matching rows.
- A quoted `A AND B` literal remains a single comparison value.

## Result

Submitted [PR #3504](https://github.com/bad-antics/lateralus-lang/pull/3504) with two focused regressions and the complete suite passing.
