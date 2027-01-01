# Lateralus PR #3590 — LSP document symbols QA

- **Date:** 2027-01-01
- **Repository:** bad-antics/lateralus-lang
- **Pull request:** [#3590](https://github.com/bad-antics/lateralus-lang/pull/3590)
- **Merge base:** `3a59293a81517eae10a31b2c3c7a4c904a4fceee`
- **Head:** `0fa3a81cc44f9e48fc0c67e8b7a351639705213f`
- **Result:** APPROVED
- **Review:** [#pullrequestreview-6582545480](https://github.com/bad-antics/lateralus-lang/pull/3590#pullrequestreview-6582545480)

## Checks

- Copied the PR regression tests onto base `3a59293`. They failed as expected:
  - `pub fn hello()` selected `pub f` instead of `hello`.
  - The `impl Point` selection started at column 0 instead of 5.
  - The non-BMP identifier selection started at UTF-16 column 0 instead of 4.
- On head `0fa3a81`, the focused LSP suite passed **64/64** and covered declarations, indented methods, and non-BMP identifiers.
- Full pytest suite: base **2001 passed**; head **2065 passed**.
- Ruff `0.17.8` passed for `lateralus_lang/lsp_server.py` and `tests/test_lsp_server.py`.
- `git diff --check` was clean.
- The commit contains a `Signed-off-by` trailer.

## Reason

The patch derives `selectionRange` from declaration match group 2, preserves the full declaration line as the enclosing range, and converts offsets to UTF-16 code units. The regression covers ordinary, nested, and non-BMP identifiers.
