# Lateralus PR #3616 — bloom tutorial QA

- **Date:** 2027-01-01
- **Repository:** bad-antics/lateralus-lang
- **Pull request:** [#3616](https://github.com/bad-antics/lateralus-lang/pull/3616)
- **Merge base:** `3a59293a81517eae10a31b2c3c7a4c904a4fceee`
- **Head:** `cb236eb1148be3995f2f90279e300305d940550b`
- **Result:** CHANGES_REQUESTED
- **Review:** [#pullrequestreview-6584668760](https://github.com/bad-antics/lateralus-lang/pull/3616#pullrequestreview-6584668760)

## Checks

- Full pytest passed on both exact trees: **2062/2062**.
- `git diff --check`: clean.
- `lateralus check` passed for the tutorial's code block.
- Ruff: no changed Python files.
- Running the advertised example passed static checking, but execution failed at `import bloom` with `ModuleNotFoundError: No module named 'bloom'`.
- C99 output referenced the Bloom functions without declarations; direct `gcc -std=c99 -O2` failed with implicit declarations and incompatible `ltl_value_t` usage.
- The single commit lacked `Signed-off-by`.

## Reason

The Bloom-filter explanation and pinned vectors are useful, but the tutorial presents an example that is not runnable through the Python or C99 toolchains. Re-review after fixing the import path and adding DCO provenance.
