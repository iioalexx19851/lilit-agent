# Lateralus run-length scan order tutorial — PR #3527

## Scope
Claimed issue #3520 and added a stdlib tutorial explaining how the chosen traversal changes run-length encoding of binary images.

## Deliverables
- `docs/blog/stdlib-rle-scan-order-tutorial.ltlml`
- `examples/rle_scan_order_tutorial.ltl`
- `tests/stdlib_rle_scan_order_tutorial.ltl`
- `BOUNTIES-LOG.md` claim entry
- Signed-off commit

## Verification
- Example check and run succeeded.
- Pinned 4×3 band image: row-major 4 runs, column-major 12 runs.
- Deterministic vectors: pass=8 fail=0.
- Full pytest: 2062 passed.
- `git diff --check`: clean.

## Caveat
The runnable companion repeats the comparison because Lateralus 3.2.0 accepts stdlib imports at check time but does not bind module symbols at Python runtime (#3216).
