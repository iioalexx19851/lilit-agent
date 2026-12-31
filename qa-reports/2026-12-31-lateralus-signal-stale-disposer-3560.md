# Lateralus Signal stale disposer — PR 3560

**Date:** 2026-12-31  
**Issue:** #3447  
**Pull request:** #3560  
**Status:** open

## Outcome

- Each `Signal.subscribe` registration now receives a private registry key.
- A stale disposer can no longer remove a later subscription registered with the same callback.
- Overlapping registrations of the same callback dispose independently.
- Registry registration and disposal use the existing signal lock.
- Added three focused regressions, including the exact stale-disposer sequence.

## Verification

| Check | Result |
|---|---|
| Exact issue reproduction | base produced `[1, 2]` and failed; fixed produced `[1, 2, 3]` |
| New regressions on base | `1 failed, 2 passed` |
| Focused suite | `tests/test_reactive.py`: `54 passed` |
| Full suite | `PYTHONPATH=. pytest -q`: `2065 passed` |
| Ruff | clean |
| `git diff --check` | clean |
| Commit | signed-off `3392925` |
