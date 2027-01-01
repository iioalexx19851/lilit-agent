# Lateralus Vector.dot cancelling-overflow QA — PR #3481

**Result:** `CHANGES_REQUESTED` for a lint and provenance blocker, with functional behavior confirmed at the exact head.

## Scope
- Repository: `bad-antics/lateralus-lang`
- Base: `68afa7d90e614d7f874b996aabe3377608a824e0`
- Head: `6a155786b3150e13157419bf9aac862d4845f21f`
- Issue: #3479
- Review: `CHANGES_REQUESTED`

## Functional evidence
- On exact base main `68afa7d`:
  - `Vector([2**511, 2**511, 3.0]).dot(Vector([2**511, -2**511, 2.0]))` returned `6.0`;
  - the same vector at exponent `512` returned `NaN`.
- On exact head `6a155786`, both exponents returned `6.0`.
- `NaN` in an input stayed `NaN`; genuine positive overflow stayed `inf`.

## Checks
- Focused regression tests: **2/2 passed**.
- Full pytest: **2064 passed** in 30.21s.
- `git diff --check`: passed.
- Ruff: one fixable `I001` in the new test import block.

## Review decision
The numeric fix and regression tests address the reported overflow case. The review requests cleanup of the Ruff import ordering and a `Signed-off-by` before approval.
