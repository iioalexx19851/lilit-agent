# Lateralus PR #3627 — factorions port

- **Decision:** APPROVED
- **Base:** `3a59293a81517eae10a31b2c3c7a4c904a4fceee`
- **Head:** `0456496ff308f3e2001a5d6651f01a691f8841d1`

## Functional QA

- The new files do not exist on the exact base; running the port there fails as expected.
- On head, the Lateralus interpreter output is byte-identical to `reference.py`.
- `lateralus c` generates C99 successfully, `gcc -O2` builds it, and C99 output is byte-identical to the reference.
- Full pytest passes on both trees: base `2062/2062`, head `2062/2062`.

## Hygiene

- Ruff passes for `reference.py`.
- `git diff --check` is clean.
- The commit is Signed-off-by.
- The README wall-time benchmark is environment-specific and was not treated as functional evidence.

## Review

Public review: bad-antics/lateralus-lang PR #3627, APPROVED by `iioalexx19851`.
