# Lateralus QA — C backend bool operators PR #3530

- PR: https://github.com/bad-antics/lateralus-lang/pull/3530
- Base: 68afa7d90e614d7f874b996aabe3377608a824e0
- Head: 3ef31b88c233b1986936cdc566d5e77aa72d105e
- Decision: CHANGES_REQUESTED

## Reproduction and checks
- Copied only the PR regression into a base worktree at exact base 68afa7d.
- Base focused result: failed because the C backend emitted `if (ltl_unbox_bool((a && b)))` and did not generate the expected plain condition.
- Head focused result: emitted `if ((a && b))`, compiled with gcc, ran successfully, and printed `yes`.
- Full pytest: 2063 passed.
- Ruff 0.17.8: 2 fixable errors — `E401 Multiple imports on one line` and `I001 import block is un-sorted or un-formatted` in `tests/test_c_backend.py:222`.
- `git diff --check`: clean.
- Signed-off-by: absent from both commits.

## Outcome
The C backend now recognizes symbolic `&&` and `||` as boolean operators in addition to keyword forms, preventing an invalid boxing wrapper in conditions. Approval is blocked by the two lint issues and missing developer-certificate sign-off.
