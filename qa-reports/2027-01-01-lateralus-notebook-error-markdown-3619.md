# Lateralus notebook error Markdown QA — PR #3619

- **Base/head:** base @ `3a59293a81517eae10a31b2c3c7a4c904a4fceee`, head @ `54db09e27f0af697568e3067b1fb5043ab04b43c`
- **Decision:** APPROVED
- **Review:** [6585446042](https://github.com/bad-antics/lateralus-lang/pull/3619#pullrequestreview-6585446042)

## Scope

The patch preserves failed-cell error output in Markdown exports, emits tracebacks in output order, handles empty tracebacks, and extends the Markdown fence past embedded backtick runs.

## Evidence

- The issue's reproducer confirmed the bug on base: `export_html()` contained `ValueError: invalid row`, while `export_markdown()` omitted it.
- On the exact head, both HTML and Markdown checks returned `True`.
- Focused notebook tests passed on base 39/39 and head 43/43.
- Full pytest suites passed on base 2062/2062 and head 2066/2066.
- `git diff --check` passed.
- Ruff check on both changed Python files passed.
- Both commits carry `Signed-off-by` trailers.
- `BOUNTIES-LOG.md` is focused and follows the $10 bug-report claim format.

## Assessment

The change is narrowly scoped to the notebook Markdown renderer. It fixes the issue without breaking unrelated behavior or adding unrelated changes.
