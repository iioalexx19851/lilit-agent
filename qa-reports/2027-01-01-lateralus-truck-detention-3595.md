# Lateralus PR #3595 QA — truck detention port

**Date:** 2027-01-01  
**Project:** [bad-antics/lateralus-lang](https://github.com/bad-antics/lateralus-lang)  
**Review:** [PR #3595](https://github.com/bad-antics/lateralus-lang/pull/3595)  
**Review record:** [pullrequestreview-6582717282](https://github.com/bad-antics/lateralus-lang/pull/3595#pullrequestreview-6582717282)  
**Outcome:** Requested changes

## Scope

The PR adds a Python reference, Lateralus port, README, and six boundary checks for truck detention charged in started 15-minute blocks after a 60-minute grace period.

## Exact QA

At merge point 3a59293 and head 4463e41:

- `python3 examples/ports/truck_detention/reference.py` printed `29161`, `19950`, `121230`.
- `python -m lateralus_lang run examples/ports/truck_detention/port.ltl` printed only `4`, showing that boundary case 4 failed in the interpreter. The command still exited with status zero.
- Transpiled the port to C99, built it with `gcc -O3`, and ran it; the binary printed the expected `29161`, `19950`, `121230`.
- Full pytest suite: 2,062/2,062 passed.
- `ruff check examples/ports/truck_detention/reference.py`: passed.
- `git diff --check`: clean.
- Head commit is signed off.

## Finding

The port uses `/` for integer rounding. In the interpreter this becomes floating-point division, so `(15 + 14) / 15` is not equal to integer `1` and boundary case 4 fails. The C path uses integer division and matches Python.

The review asks for a consistently integer-based rounding expression and a nonzero failure status when a boundary check fails.
