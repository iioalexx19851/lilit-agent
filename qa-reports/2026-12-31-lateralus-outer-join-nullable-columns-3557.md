# Lateralus outer-join nullable columns — PR 3557

**Date:** 2026-12-31  
**Issue:** #3554  
**Pull request:** #3557  
**Status:** open and mergeable

## Outcome

- Named-key outer joins now expose every column that occurs on the nullable side.
- Unmatched rows use a union of keys instead of taking schema from the first arbitrary row.
- Reordering unrelated nonmatching rows no longer changes whether a later filter can read `tracking`, `carrier`, or another optional field.
- Added deterministic left- and right-join regressions with reversed row orders.

## Verification

| Check | Result |
|---|---|
| Issue reproduction | Both shipment orders passed after fix; base missed `tracking` |
| Query-engine suite | `52 passed` |
| Full suite | `2064 passed` |
| Ruff | clean |
| `git diff --check` | clean |
| Commit | signed-off |
