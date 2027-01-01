# Lateralus PR #3496 — bloom tutorial QA

- **Date:** 2027-01-01
- **Repository:** bad-antics/lateralus-lang
- **Pull request:** [#3496](https://github.com/bad-antics/lateralus-lang/pull/3496)
- **Merge base:** `68afa7d90e614d7f874b996aabe3377608a824e0`
- **Head:** `4c58d19c4068b9b9fc06f6dcc210dc8b942e8dbb`
- **Result:** CHANGES_REQUESTED
- **Review:** [#pullrequestreview-6581867573](https://github.com/bad-antics/lateralus-lang/pull/3496#pullrequestreview-6581867573)

## Checks

- `lateralus check` passed for both the example and tutorial test file.
- Running the example reached `main()`, then failed with `NameError: name 'bloom' is not defined`; Python codegen emitted `bloom.*` calls but no module binding.
- Transpiling to C99 also emitted unresolved `bloom.*` calls. `gcc -std=c99 -O2` failed with `error: 'bloom' undeclared`, then surfaced incompatible `ltl_value_to_str` use and invalid `->` access on `ltl_value_t`.
- Full pytest suite: **2062 passed**.
- `git diff --check`: clean.
- Ruff: no changed Python files.
- All three commits contained `Signed-off-by` trailers.

## Reason

The tutorial content and pinned vectors are useful, but the bounty example is not runnable. Re-review after making the same import path execute through both supported Python and C99 toolchains.
