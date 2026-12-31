# Lateralus PR 3572 — amicable pairs port

- **Head:** `5395b7b`
- **Issue:** #3453
- **Status:** open, submitted
- **Scope:** deterministic Python-to-Lateralus port listing every amicable pair with both members at most 10000, plus the scan limit and pair count.
- **Verification:** Python reference, interpreted Lateralus run, and C99 build all printed pairs 220/284, 1184/1210, 2620/2924, 5020/5564, 6232/6368, then `10000` / `5`.
- **Benchmark:** Best of 7 on Linux — C99 `0.01s`, CPython `0.10s`, about 10x.
- **Checks:** full pytest 2062/2062, Ruff and `git diff --check` passed; commit is signed-off.
