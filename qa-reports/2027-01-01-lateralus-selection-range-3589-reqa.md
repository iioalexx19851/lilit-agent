# Lateralus PR #3589 re-QA — LSP selectionRange

**Date:** 2027-01-01  
**Project:** [bad-antics/lateralus-lang](https://github.com/bad-antics/lateralus-lang)  
**Review:** [PR #3589](https://github.com/bad-antics/lateralus-lang/pull/3589)  
**Review record:** [pullrequestreview-6584067442](https://github.com/bad-antics/lateralus-lang/pull/3589#pullrequestreview-6584067442)  
**Outcome:** Approved

## Scope

Re-review of the signed replacement head after the first changes-requested review. The PR fixes issue #3584 by targeting document-symbol selection to the identifier while preserving declaration ranges, handling `impl Point`, and using UTF-16 code-unit offsets.

## Exact QA

- Base: `3a59293a81517eae10a31b2c3c7a4c904a4fceee`; head: `f46aa306f15a7e94c2174655f21115c8b0d64fba`.
- On base, an independent reproducer selected `pub f` for `hello` and `co` for `PI`, reproducing the reported defect.
- At head, the three focused regression cases passed:
  1. normal function and constant selection;
  2. `impl Point` selecting `Point` with a full-line declaration range;
  3. non-BMP identifier positions encoded in UTF-16 units.
- Full pytest: base 2,062/2,062; head 2,065/2,065.
- `git diff --check`: clean.
- Full-repository Ruff: passed.
- Head commit: Signed-off-by present.

## Conclusion

The replacement addresses the prior blockers. The overlap with already-approved #3590 is non-blocking for correctness: both patches can be functionally correct while maintainers choose the preferred integration.
