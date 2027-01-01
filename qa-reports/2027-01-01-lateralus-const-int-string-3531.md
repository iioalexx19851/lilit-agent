# Lateralus C backend const-int string QA — PR #3531

**Result:** `CHANGES_REQUESTED` for an ineffective regression, lint, and unsigned commits.

## Scope
- Repository: `bad-antics/lateralus-lang`
- Base: `68afa7d90e614d7f874b996aabe3377608a824e0`
- Head: `d243435a0df7ab4b388002d96a30c705cb9220cc`
- Issue: #3452
- Review: [pullrequestreview-6581121885](https://github.com/bad-antics/lateralus-lang/pull/3531#pullrequestreview-6581121885)

## Functional evidence
- The exact issue reproducer used `N as str`. On the exact base, transpilation succeeded but gcc rejected the generated C because `ltl_value_to_str(N)` received `int64_t`.
- On the exact head, the same reproducer compiled cleanly.
- The author's new test instead called `ltl_int_to_str(N)` directly. It passed on both base and head, so it does not protect the issue behavior.

## Checks
- Full pytest on head: **2063 passed**.
- `git diff --check`: passed.
- Ruff 0.17.8 on changed Python files: **2 fixable errors** (`E401`, `I001`) in the new test.
- Both commits are unsigned.

## Review decision
The production fix works, but the regression must use the issue-shaped `N as str` form, compile and run it, and assert `n = 5`. Clean Ruff and `Signed-off-by` are also required before re-review.
