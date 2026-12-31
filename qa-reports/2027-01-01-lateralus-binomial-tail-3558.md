# Lateralus PR #3558 QA — binomial PMF far tail

- Scope: competing open-source contribution for issue #3297; `stdlib` science `binomial_pmf`.
- Exact head: `0f078ad9efa23cdbf0a88bd42d3746ac532de0a6`.
- Base behavior: direct-form reproduction returned `0.0` for `k=359` and `k=360` at `n=1024, p=1/8`; exact nonzero values are approximately `5.43108336249e-77` and `1.43320255399e-77`.
- Head behavior: log-space `lgamma` evaluation returned both expected far-tail probabilities; edge cases `p=0`, `p=1`, and out-of-range `k` were also handled.
- Verification: `tests/test_binomial_pmf_tail.py` 4/4; full suite 2066/2066 on Linux and Python 3.14; `ruff check .` passed; `git diff --check` clean.
- Review: APPROVED with reproduction, full-suite, lint, and whitespace evidence.
