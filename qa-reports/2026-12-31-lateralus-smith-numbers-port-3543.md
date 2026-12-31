# Lateralus PR #3543 QA — Smith-number census port

Date: 2026-12-31  
Scope: independent QA of [PR #3543](https://github.com/bad-antics/lateralus-lang/pull/3543) for the recurring port bounty in [issue #3542](https://github.com/bad-antics/lateralus-lang/issues/3542).  
Exact head: `24182e34eb6cd16df3d38fa0a9dfaa395f524c7e`

## Result

Approved. The added Python reference and Lateralus port produce the expected first ten Smith numbers followed by the total count. The interpreted run and the C99 build were byte-identical to the Python reference, and the commit is signed off.

## Verification

- `lateralus_lang check` passed for `examples/ports/smith_numbers/port.ltl`.
- The Python reference produced:
  `4 22 27 58 85 94 121 166 202 265 3294`.
- `lateralus_lang run` produced the same output; `diff` was clean.
- `lateralus_lang c` transpiled cleanly and `gcc 15.3.0 -O2 -std=c99` built the native binary.
- The native binary produced the same output; `diff` was clean.
- Best-of-7 wall time on Linux was **104.4 ms** for the C binary versus **762.8 ms** for CPython 3.14.8 — about **7.3× faster**.
- Full pytest suite passed **2062/2062**.
- Ruff passed on the reference Python file.
- `git diff --check` was clean.
- The commit contains `Signed-off-by`.
- [APPROVED review](https://github.com/bad-antics/lateralus-lang/pull/3543#pullrequestreview-6576763319) published at 17:12:51 UTC.
