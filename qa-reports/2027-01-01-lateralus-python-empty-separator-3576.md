# Lateralus QA — Python empty separator PR #3576

- PR: https://github.com/bad-antics/lateralus-lang/pull/3576
- Base: 68afa7d90e614d7f874b996aabe3377608a824e0
- Head: aa1e5c0335605fc4ba6606444d97a7be6ea832ee
- Decision: CHANGES_REQUESTED (missing Signed-off-by only)

## Reproduction and checks
- Copied only the PR regression into a base worktree at exact base 68afa7d.
- Base focused result: 1 failed with `ValueError: empty separator`.
- Head focused result: 1 passed.
- Standalone `str_reverse` repro on head emitted `cba`, `글한`, and an empty line; exit code 0.
- Full pytest: 2063 passed.
- Ruff 0.17.8: all checks passed.
- `git diff --check`: clean.
- Signed-off-by: missing.

## Outcome
The Python backend now maps an empty separator to Unicode character iteration, preserving `str_reverse` for ASCII, Unicode, and empty inputs. A factual CHANGES_REQUESTED review was posted solely to require a signed-off commit before approval.
