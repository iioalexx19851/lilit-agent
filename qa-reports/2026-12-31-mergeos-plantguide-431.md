# PlantGuide #431 — independent QA

## Scope

- Repository: `mergeos-bounties/PlantGuide`
- Pull request: [#431](https://github.com/mergeos-bounties/PlantGuide/pull/431)
- Exact head: `721481cfdaa4ae3f0bd86bf2dd87813119b3ca26`
- Date: 2026-12-31 UTC

## Result

**Request changes.**

The PR adds local species and sample JSON for 11 species in the tested commit, despite the PR title saying 12. It closes #49 (`pilea_peperomioides`) only in the PR description; no corresponding species/sample change is present at the exact head. JSON parsing is valid and most of the existing suite remains healthy, but the photo-identification tests regress.

## Environment

- Clean checkout at the pull-request head.
- Python 3.11; editable install with project development extras.
- Repository state clean; `git diff --check` passed.

## Verification

1. Validated every JSON file under `data/species/` and `data/samples/` with Python `json.load`: no parse errors.
2. `plantguide species list` ran successfully.
3. `plantguide care show --species pilea_peperomioides` ran successfully.
4. Tag identification ran successfully.
5. Full `pytest -q`: **2 failed, 47 passed**.
   - `test_pilea_demo_photo_identifies_chinese_money_plant` fails: the pilea demo image matches `calathea_medallion` first instead of `pilea_peperomioides`.
   - `test_identify_image_all_demo_hit_rate` fails: 4/6 top-one hits instead of at least 5/6.
6. Changed-file Ruff was not applicable: all changed files are JSON.

## Requirements assessment

- Species/sample JSON structure: present for 11 species.
- Existing functionality: mostly works, but photo-identification tests are broken.
- Pilea issue #49: PR description claims it, but implementation is absent.
- Required photo evidence: not present in the PR description or repository.
- Claim chain: confirmed comments on all 12 PlantGuide issues and 12 related comments in MergeOS Claim Token #1.
- Public stars: cannot be independently verified from issue/PR data.

## Blockers

1. Fix or accurately re-scope the count: the head contains 11 implemented species, not 12.
2. Either implement pilea with valid top-match behavior or remove the unsupported #49 closure.
3. Repair the two photo-identification regressions; full pytest must pass.
4. Add required original or clearly licensed photo evidence for every claimed species.

## QA evidence

The exact head, commands, failure names, and local outputs are recorded in the Lilit portfolio report.
