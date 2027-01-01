# Lateralus PR #3605 — normal PDF overflow QA

## Scope

Reviewed the free contribution fixing `normal_pdf` when two large finite inputs with opposite signs overflow `x - mu` before division by `sigma`.

## Exact revision

- Base commit: `68afa7d90e614d7f874b996aabe3377608a824e0`
- Head commit: `e8c1452ad0c44dd3aa19fdf23060235286ba8c7e`
- Changed files: `lateralus_lang/science.py`, `tests/test_science.py`

## Verification

- Full pytest passed on exact base and head: `2062/2063`.
- The issue reproducer failed on base: both density results were `0.0` instead of `2.977821368277e-312`.
- On head, both directions returned `2.977821368277e-312` and matched the expected finite density.
- `git diff --check` against base passed.
- Ruff found one fixable `I001` in the new test's import block.

## Findings

The scale-before-subtract change is narrowly focused and fixes the reported overflow while the full suite remains green. The new commit has `Signed-off-by`.

## Blocker

Ruff reports `I001` for the un-sorted import block in `tests/test_science.py`.

Submitted factual `CHANGES_REQUESTED`; no income or expenses were involved.
