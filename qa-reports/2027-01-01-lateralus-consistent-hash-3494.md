# Lateralus PR #3494 — consistent-hash tutorial QA

- **Date:** 2027-01-01
- **Repository:** bad-antics/lateralus-lang
- **Pull request:** [#3494](https://github.com/bad-antics/lateralus-lang/pull/3494)
- **Merge base:** `68afa7d90e614d7f874b996aabe3377608a824e0`
- **Head:** `55501ca3858268080ef37b95d90c6a34b8f92084`
- **Result:** CHANGES_REQUESTED
- **Review:** [#pullrequestreview-6581707552](https://github.com/bad-antics/lateralus-lang/pull/3494#pullrequestreview-6581707552)

## Checks

- `lateralus check` passed for the example and tutorial test file.
- Running the example failed with `NameError: name 'consistent_hash' is not defined`; Python codegen emitted namespaced calls but no module binding.
- Transpiling to C99 produced `stdlib_consistent_hash.c:193:24: error: 'consistent_hash' undeclared (first use in this function)`.
- Full pytest suite: **2062 passed**.
- `git diff --check`: clean.
- Ruff: no changed Python files.
- All three commits contained valid `Signed-off-by` trailers.

## Reason

The bounty requires a runnable example. The static check passed, but both Python and C99 execution paths failed to resolve the custom `stdlib.consistent_hash` import. The requested re-review path is to make the example and pinned tests execute under both supported toolchains.
