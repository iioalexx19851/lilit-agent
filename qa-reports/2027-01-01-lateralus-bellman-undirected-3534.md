# Lateralus Bellman-Ford undirected traversal QA — PR #3534

**Result:** `CHANGES_REQUESTED` for a provenance blocker, with functional behavior confirmed at the exact head.

## Scope
- Repository: `bad-antics/lateralus-lang`
- Base: `68afa7d90e614d7f874b996aabe3377608a824e0`
- Head: `51f99c1d98bbbcb0b540ace39dc96bceb8685385`
- Issue: #3445
- Review: [pullrequestreview-6580733955](https://github.com/bad-antics/lateralus-lang/pull/3534#pullrequestreview-6580733955)

## Functional evidence
- Undirected A-B-C with weights 3 and 4, source B:
  - exact base: A `inf`, B `0.0`, C `4.0`;
  - exact head: A `3.0`, B `0.0`, C `4.0`.
- Directed A->B->C, source B stayed: A `inf`, B `0.0`, C `4.0` on both commits.
- The fix also checks negative cycles in both directions for undirected edges.

## Checks
- Full pytest: **2062 passed** in 30.14s.
- Ruff: passed.
- `git diff --check`: passed.
- Standalone graph-module test was blocked by a pre-existing lexer limitation with apostrophes/non-ASCII comments, as disclosed by the author.

## Review decision
The implementation and regression tests address the reported bug. Both commits, however, lack `Signed-off-by`. The review requests that provenance fix before approval.
