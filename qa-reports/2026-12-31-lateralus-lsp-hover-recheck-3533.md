# Lateralus PR #3533 QA recheck — LSP stdlib hover signatures

**Date:** 2026-12-31
**Repository:** `bad-antics/lateralus-lang`
**Issue:** #3529
**Reviewed head:** `d7e89b2db12de149e978468b39279922ae018c06`
**Result:** `APPROVED`

## Verification

- The amended commit contains the required `Signed-off-by` trailer.
- The PR body now accurately distinguishes **1,013 unique indexed names** across **138 modules** from **1,439 raw declarations**.
- Changed-file Ruff checks passed.
- The LSP-focused suite passed **63/63**.
- `git diff --check` passed.
- The broader runner produced **2050 passed / 14 failed** at head. The same **14 failures** reproduced at clean `main` commit `68afa7d90e614d7f874b996aabe3377608a824e0`, confirming that they are pre-existing and unrelated to the PR.
