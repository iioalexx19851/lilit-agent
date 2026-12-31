# MergeOS NeraJob PR #149 — independent QA

- Date: 2026-12-31
- Target: mergeos-bounties/NeraJob PR #149, Himalayas remote jobs API scraper
- Author/issue: iyop666 / issue #5
- Head: db2df106b720f123efd5fdc45785b6d92c8a211e
- Base: a35c242e715fb91d5d8b7e078cf643d02d8ed8ac
- Verdict: request changes
- Review: https://github.com/mergeos-bounties/NeraJob/pull/149#pullrequestreview-6572897166

## Checks run

1. Verified exact head and diff against stated base; PR remained open/mergeable.
2. Focused tests: `PYTHONPATH=src pytest -q tests/test_himalayas.py` — 3 passed.
3. Full tests: `PYTHONPATH=src pytest -q` — 152 passed.
4. Offline direct registry: 1 deterministic `himalayas` result for query `automation`.
5. Offline CLI: `PYTHONPATH=src python -m nerajob scan -s himalayas -q automation -n 5` succeeded.
6. Claim evidence: issue #5 claim is present; public stars include NeraJob, mergeos, and mergeos-contracts.

## Blockers

- Changed-file Ruff: 7 errors, including BLE001 in `himalayas.py:77` and TRY002 in `tests/test_himalayas.py:58`.
- `git diff --check HEAD^..HEAD`: 8 trailing-whitespace errors (`greenhouse.py` 1, `himalayas.py` 7).
- Required PR evidence missing: rate-limit/robots.txt/ToS notes and raw test/CLI output.
- MergeOS Claim Token #1 link from iyop666 was not found in its full 762 comments.

## Assessment

The implementation, mocked tests, and offline degradation are useful. It is not acceptance-ready until lint/whitespace cleanup and mandatory claim/evidence items are completed.
