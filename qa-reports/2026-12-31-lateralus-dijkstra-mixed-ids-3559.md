# Lateralus Dijkstra mixed vertex IDs — PR 3559

**Date:** 2026-12-31  
**Issue:** #3548  
**Pull request:** #3559  
**Status:** open and mergeable

## Outcome

- Equal-cost heap entries now use a monotonic insertion sequence as their tie-breaker.
- Python no longer compares heterogeneous vertex IDs while a Dijkstra distance tie is popped or pushed.
- Mixed integer and string vertices keep their exact IDs and separate reconstructed paths.
- Added source-anchored regressions for the direct issue and a two-hop equal-cost path.

## Verification

| Check | Result |
|---|---|
| Exact issue reproduction | base raised `TypeError`; fixed result kept both destinations and IDs |
| Focused regressions | `2 passed` |
| Full suite | `2064 passed` |
| Ruff | clean |
| `git diff --check` | clean |
| Commit | signed-off |
