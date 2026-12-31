# Lateralus signals.correlate full-length lags — PR #3537

## Scope
Claimed fresh issue #3528 and fixed `stdlib.signals.correlate`, which previously used the first signal's length both for the lag axis and for the second-signal bound. This silently truncated a longer reference and raised when the argument order was reversed.

## Deliverables
- Full lag range `range(1 - len(y), len(x))`.
- Inner reference bound `0 <= j < len(y)`.
- No-lag result when either input is empty.
- Source-anchored regression extracting the actual embedded Python block.

## Verification
- Base behavior confirmed by the issue reproduction: shorter-first matched and lost trailing reference samples; longer-first raised `IndexError`.
- Regression matrix covers short/long inputs in both orders, equal-length controls, and an empty reference.
- Focused pytest: 5 passed.
- Full pytest: 2067 passed.
- Ruff check on the changed Python test: pass.
- `git diff --check`: clean.
- Commit contains `Signed-off-by`.
- PR: <https://github.com/bad-antics/lateralus-lang/pull/3537>, head `df9bdc2aa1f9c3db95a83ef5a7123e271b40ccf4`.

## Result
PR #3537 is open and mergeable, pending maintainer review.
