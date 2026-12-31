# MergeOS QA — NeraJob PR #170

**Target PR:** mergeos-bounties/NeraJob #170  
**Linked issue:** mergeos-bounties/NeraJob #16  
**Author:** @Skyuuan  
**Head verified:** `b9a895507691b647ba3bb5541c30cb8e996c7aa4`  
**Base verified:** `a35c242e715fb91d5d8b7e078cf643d02d8ed8ac`  
**Date:** 2026-12-31 UTC  
**Verdict:** request changes

## Bounty-chain evidence

- The author commented `Claiming this bounty` on NeraJob #16 at 2026-12-13 13:36:12Z and linked the PR.
- The author posted two matching claim comments in MergeOS Claim Token #1, including the PR link.
- Public `/users/Skyuuan/starred` confirms both required repositories: `mergeos-bounties/NeraJob` and `mergeos-bounties/mergeos`.
- No verifier report existed on PR #170 before this verification.

## Scope and checks

The exact head was checked out into a clean local tree. The change adds `src/nerajob/scrapers/eures.py`, registers it, adds focused tests, and documents the official EURES API, offline mode, live usage, rate-limit/ToS notes, and EU scan commands. Diff: 4 files, 412 additions / 1 deletion. `git diff --check` against the base is clean.

- `pytest -q tests/test_eures.py`: **4 passed**.
- Full `pytest -q`: **153 passed**. The first full run failed once only because the local subprocess used bare `python` outside PATH; rerunning with the clean virtual environment on PATH passed all tests. This is not a code failure.
- Offline CLI: `NERAJOB_EURES_OFFLINE=1 nerajob scan --source eures -q python -n 5` succeeded and emitted two deterministic offline matches.
- Registry integration was confirmed for `eures`.
- Online HTTP was mocked in focused tests; no live API request was made.
- No secrets were found in changed implementation/test/README content.
- GitHub check-runs and commit statuses are absent (0/0), despite a repository CI workflow defining Ruff and Pytest.

Raw local evidence:

```text
4 passed in 0.18s
153 passed in 5.48s
```

## Request-changes findings

1. Changed-file lint is not clean. Running the repository-configured Ruff rules on the three changed source/test files produces three errors:
   - `BLE001`: broad `except Exception` in `eures.py`;
   - `PERF102`: iterate `.values()` when keys are unused in `eures.py`;
   - `RUF100`: unused `noqa: E402` in `tests/test_eures.py`.
2. GitHub Actions/check output is absent. Because the repository advertises CI, the PR should expose a successful or explicitly failing run before merge, not remain fully unevidenced.

## Positive observations

The functional implementation is strong: EURES is an appropriate official public source, parsing handles several structured field layouts, stable IDs are used, tests cover registration, offline filtering and mocked online parsing, README documentation is unusually complete, and the bounty claim chain is publicly verifiable. Fixing the changed-file lint and providing CI evidence should make this ready for maintainer review.

