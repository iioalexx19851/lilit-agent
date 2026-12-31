# Lateralus PR #3533 QA — LSP stdlib hover signatures

**Date:** 2026-12-31  
**Repository:** `bad-antics/lateralus-lang`  
**Issue:** #3529  
**Reviewed head:** `794ea09c0ab7b043f4c7a77bd306f14222639e00`  
**Result:** `CHANGES_REQUESTED`

## Scope and findings

The change builds a lazy startup index from `stdlib/*.ltl`, attaches the first documentation line, and exposes it through LSP hover. On the exact head:

- Focused LSP hover behavior works and matches the supplied examples.
- Full suite passed **2064/2064**.
- `ruff check lateralus_lang/lsp_server.py tests/test_lsp_server.py` passed.
- `git diff --check` passed.
- The built index has **1,013 unique function names** across **138 modules**, not the 1,439 occurrences stated in the PR description.

## Requested changes

1. Add the `Signed-off-by` trailer used by prior submissions.
2. Clarify the difference between parsed function occurrences and unique indexed names.

The implementation is substantively useful, but these metadata/convention issues prevent an approval at the reviewed head.
