# Lateralus PR #3519 — formatter LF-only diff output

**Date:** 2026-12-31  
**Issue:** bad-antics/lateralus-lang#3505  
**Pull request:** https://github.com/bad-antics/lateralus-lang/pull/3519  
**Base:** `68afa7d90e614d7f874b996aabe3377608a824e0`  
**Head:** `5dcb445cfb207dcce5a142280e6c367255849a4e`  
**Status:** open and mergeable  
**Signed-off-by:** present  

## Reproduction

The issue reproduction used the exact input bytes `// note   \n` and expected a Git-applicable unified patch. On Windows, writing the diff through the text-mode stdout object can translate LF line endings to CRLF. The resulting deletion lines no longer match the LF input and `git apply --check` fails.

## Implementation

- Normalized generated unified-diff lines to LF-only endings.
- Wrote normalized output through stdout's byte buffer when available, avoiding Windows newline translation.
- Kept a plain text fallback for stdout objects without a byte buffer.

## Tests and checks

```text
pytest tests/test_formatter_linter.py -q
29 passed

pytest -q
2063 passed

changed-file Ruff check
All checks passed!

git diff --check
clean
```

The new regression writes the formatter output into a `BytesIO`-backed text stdout with newline translation enabled and asserts the exact LF-only patch bytes:

```text
--- note.ltl
+++ note.ltl
@@ -1 +1 @@
-// note   
+// note
```

## Result

Submitted [PR #3519](https://github.com/bad-antics/lateralus-lang/pull/3519). The formatter now emits a Git-applicable LF-only patch for the issue reproduction instead of CRLF-only Windows output.
