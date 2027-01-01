# Lateralus PR 3603 QA

## Scope
Exact merge-base/head QA for LQL tab-separated `AND`/`OR` operators.

## Evidence
- Base: `68afa7d90e614d7f874b996aabe3377608a824e0`.
- Head: `262b69508d692d89ae96e40bfc47fd338fcfa64e`.
- Base reproduced the issue: tab-delimited `AND` and `OR` returned no matching rows.
- Head returned `[1]` for both `AND` variants and `[1, 2, 3]` for both `OR` variants.
- Full pytest passed: base 2062/2062, head 2063/2063.
- Ruff and `git diff --check` passed on both trees.
- Head commit includes `Signed-off-by`.

## Result
APPROVED: review 6583220049.
