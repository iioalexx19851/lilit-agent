# Lateralus PR #3592 — playground comment formatting QA

- **Date:** 2027-01-01
- **Repository:** bad-antics/lateralus-lang
- **Pull request:** [#3592](https://github.com/bad-antics/lateralus-lang/pull/3592)
- **Merge base:** `68afa7d90e614d7f874b996aabe3377608a824e0`
- **Head:** `299893a9fc291d10fc84080ed479da84ecfc54cb`
- **Result:** APPROVED
- **Review:** [#pullrequestreview-6582382014](https://github.com/bad-antics/lateralus-lang/pull/3592#pullrequestreview-6582382014)
- **Clarification:** [#issuecomment-8277765340](https://github.com/bad-antics/lateralus-lang/pull/3592#issuecomment-8277765340)

## Checks

- Extracted the exact `formatCode` function from both base and head HTML and ran it with Duktape.
- On base, the issue fixture containing a `//` comment ending in `{` indented `println("still in main")` by 8 spaces and the closing `}` by 4 spaces.
- On head, the same fixture stayed unchanged: `println` at 4 spaces and the closing brace at column 1.
- Full-line comments ending in `[` and `(` also induced false indentation on base and remained unchanged on head.
- A real non-comment opener still incremented indentation correctly.
- Full pytest suite: base **2062 passed**; head **2062 passed**.
- Ruff: not applicable, because the diff contains no Python files.
- `git diff --check`: clean.
- The commit contains a `Signed-off-by` trailer.

## Reason

The patch skips full-line `//`, `#`, and `/*` comments when checking for trailing block openers while preserving normal opener behavior. The exact issue scenario and related delimiter cases are covered by the isolated formatter execution, and the full repository suite is unchanged.
