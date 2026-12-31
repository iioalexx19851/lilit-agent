# Lateralus PR #3553 QA — cancellation callback re-entry

- Scope: competing open-source contribution for issue #3344; `CancellationToken.on_cancel`.
- Exact head: `c30bc375164d40248027fcc1a63abc8820ff7792`.
- Base behavior: the two new late-callback re-entry tests failed on base `68afa7d`; both worker threads remained alive because the callback was invoked while holding the non-reentrant token lock.
- Head behavior: pending callbacks are registered under the lock, then a cancellation-time callback receives the snapshotted reason and runs outside the lock. Both re-entry cases finish, the original `shutdown` reason is preserved, and early/late callbacks each receive it once.
- Verification: focused regression 3/3; full suite 2065/2065 on Linux and Python 3.14; Ruff passed; `git diff --check` clean.
- Review: APPROVED with base-failure, focused-test, full-suite, lint, whitespace, and signed-off evidence.
