# Lateralus stdlib.arrow_ipc validity-bit tutorial — PR 3549

**Date:** 2026-12-31  
**Issue:** #3545  
**Pull request:** #3549  
**Status:** open

## Outcome

- Added a deterministic tutorial showing little-endian validity-bit order and the second byte for a nine-row column.
- Pinned rows 0, 7, and 8 as valid and the resulting aligned bytes as `[129, 1, 0, 0, 0, 0, 0, 0]`.
- Explicitly distinguished structural padding from null rows and made the row count authoritative.
- Added a runnable companion example and eight deterministic vectors.

## Verification

| Check | Result |
|---|---|
| Example syntax check | OK |
| Runnable example output | `[129, 1, 0, 0, 0, 0, 0, 0]` |
| Deterministic tutorial vectors | `pass=8 fail=0` |
| `git diff --check` | clean |
| Commit | signed-off |

## Notes

The tutorial is a teaching model of validity-bit packing rather than a replacement for Arrow IPC container parsing. It intentionally focuses on the byte-boundary trap requested in the issue.
