# Lateralus RK4 Lorenz port — PR #3563

## Claim
- Issue #3562 claims the recurring $25 Python-to-Lateralus port micro-bounty.

## Scope
- Original deterministic 200,000-step binary64 RK4 Lorenz simulation.
- Fixed operation order across Python and Lateralus to preserve bit-comparable checksums.
- Files: `examples/ports/lorenz_rk4/reference.py`, `examples/ports/lorenz_rk4/port.ltl`.

## Verification
- Python reference output: `200000`, checksum `422347881`.
- Lateralus interpreter output: byte-identical.
- `lateralus_lang c` + `gcc -O2 -std=c99`: byte-identical.
- Best-of-7 wall time: C99 `0.01s` vs CPython `0.56s`, approximately 56x faster.
- `git diff --check` clean.
- Head: `6c772b3`, signed-off.
- PR: https://github.com/bad-antics/lateralus-lang/pull/3563

## Result
Open and submitted; no payment or acceptance yet.
