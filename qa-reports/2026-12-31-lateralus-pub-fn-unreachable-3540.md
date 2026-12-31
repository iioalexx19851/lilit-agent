# Lateralus PR #3540 QA — public-function unreachable code

Date: 2026-12-31  
Scope: independent QA of [PR #3540](https://github.com/bad-antics/lateralus-lang/pull/3540) for [issue #3418](https://github.com/bad-antics/lateralus-lang/issues/3418).  
Exact head: `d51535a84fe024aa9567676d19376052aaf750c2`  
Base: `68afa7d90e614d7f874b996aabe3377608a824e0`

## Result

Approved. The fix extends the linter's function-boundary match to optional `pub` before `fn`. It is the smallest source-anchored change needed to make a public function behave like a plain function for unreachable-code detection.

## Verification

- On base, with the PR's regression file applied, the 6 tests produced **4 failed, 2 passed**. All missing warnings were exactly the public-function cases from the issue.
- On exact head, the focused regression file passed **6/6**.
- Full test suite passed **2068/2068**.
- Ruff passed for both changed files.
- `git diff --check` was clean.
- The commit is signed off and the PR is mergeable.

## Notes

The regression compares normal and strict modes, whitespace after `pub`, a clean public function, and function transitions. This covers the reported control-flow equivalence without broadening the fix.
