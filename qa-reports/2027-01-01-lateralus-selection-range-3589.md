# Lateralus PR #3589 QA — LSP selectionRange

**Date:** 2027-01-01  
**Project:** [bad-antics/lateralus-lang](https://github.com/bad-antics/lateralus-lang)  
**Review:** [PR #3589](https://github.com/bad-antics/lateralus-lang/pull/3589)  
**Review record:** [pullrequestreview-6582705625](https://github.com/bad-antics/lateralus-lang/pull/3589#pullrequestreview-6582705625)  
**Outcome:** Requested changes

## Scope

The PR fixes issue #3584, where LSP document symbols selected the declaration prefix instead of the identifier.

## Exact QA

- Base: 3a59293; head: f4c2b4a.
- The added regression test was copied onto base. It reproduced the original defect: `hello` selected `pub f`; result was 1 failed and 2,062 passed.
- Head focused suite: 62/62 passed.
- Head full suite: 2,063/2,063 passed.
- `ruff check lateralus_lang/lsp_server.py tests/test_lsp_server.py`: passed.
- `git diff --check`: clean.
- Head commit is signed off.

## Findings

Although the primary issue repro now selects the correct start, the implementation is incomplete:

1. The PR says the enclosing declaration range is preserved, but `range.start` becomes the identifier start. On `impl Point`, it reports column 5 instead of 0.
2. Selection ends still use display-name length. `impl Point` reports `(5, 15)` on a line of length 12; the correct identifier span is `(5, 10)`.
3. Columns remain Python character counts rather than UTF-16 code units. Non-BMP identifier `𐐀x` reports `(4, 6)` instead of `(4, 7)`.
4. Open PR #3590 implements the broader correct behavior and overlaps this PR.

The review asks the author to preserve the declaration range, use capture spans for selection, encode positions in UTF-16 units, and coordinate with or supersede #3590.
