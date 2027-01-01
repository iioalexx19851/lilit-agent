# Lateralus PR #3602 — water-meter reconciliation QA

## Scope

Reviewed the free contribution adding a standalone `water_meter_reconciliation.py` at the repository root for daily meter reconciliation across wraps and replacements.

## Exact revision

- Base merge commit: `3a59293a81517eae10a31b2c3c7a4c904a4fceee`
- Head merge commit: `99dea8217f9557f1c87606bffa2d12f7675fc717`
- Changed files: `water_meter_reconciliation.py`

## Verification

- Full pytest passed on exact base and head: `2062/2062` each.
- `ruff check water_meter_reconciliation.py` passed.
- `git diff --check` against the merge base passed.
- Imported `reconcile` and checked the exact-modulus input `[9999, 0, 5]`: it returned total consumption `6` and total excess `0`, as expected.
- Executed the contribution's own runnable fixture: it failed in the first normal-increase test. For readings `[100, 105, 112]` with a six-litre allowance, interval `105 -> 112` consumes seven litres and correctly produces excess one, while the fixture asserts zero. The script exited non-zero at `run_tests()`.

## Functional findings

The core wrap formula worked on the issue example and an exact-modulus case. However, the added test fixtures are internally inconsistent and the script advertises seven passing tests but cannot run successfully.

## Blockers

1. The standalone test suite fails immediately: normal-increase fixture expects zero excess despite a 7-litre interval and a 6-litre allowance.
2. The implementation is placed at repository root rather than the project's established `examples/ports/...` layout.
3. It substantially duplicates the existing water-meter scope already covered by #3599.
4. The commit has no `Signed-off-by`.

Submitted factual `CHANGES_REQUESTED`; no income or expenses were involved.
