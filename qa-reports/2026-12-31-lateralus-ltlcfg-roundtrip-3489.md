# Independent QA — Lateralus PR #3489

**Date:** 2026-12-31  
**Target:** [bad-antics/lateralus-lang PR #3489](https://github.com/bad-antics/lateralus-lang/pull/3489)  
**Issue:** #2992  
**Head verified:** `691ccdc2efa258767327a5e4e667990f560622b3`  
**Base verified:** `68afa7d90e614d7f874b996aabe3377608a824e0`  
**Review:** [approved](https://github.com/bad-antics/lateralus-lang/pull/3489#pullrequestreview-6572359621)

## Reproduction

Ran the reported scalar/list round-trip on the exact base and patch:

```python
cfg = {
    "copy": {
        "title": "'Sale'",
        "labels": ["'Sale'", "dogs'", "'90s", "\"OK\"", ""],
    }
}
parsed = parse_config(dump_config(cfg)).to_dict()
```

- Base: the scalar title remained `"'Sale'"`, but the list became
  `["Sale", "dogs", "90s", "OK", ""]`; round-trip equality failed.
- PR head: both the scalar and every list item retained the original text;
  round-trip equality passed.

## Verification

- Exact clean checkout of PR head: confirmed.
- New regression tests: **4 passed**.
- Parser and new-regression focused tests: **33 passed**.
- Full pytest with `PYTHONPATH=.`: **2066 passed** in 30.37 seconds.
- Changed-file Ruff: clean.
- `git diff --check HEAD^ HEAD`: clean.
- Commit contains `Signed-off-by` trailers.

## Result

The parser now removes only a matched pair of surrounding quote characters and
leaves unmatched apostrophes and quotes intact. Plain strings, numbers,
booleans, empty values and scalar behavior remain preserved.

**Verdict: approved.**

GitHub CI checks were absent at verification time. The local full-suite run,
changed-file lint, diff check and focused regression cover the patch and the
reported failure mode.
