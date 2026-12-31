# Lateralus formatter diff fix — issue #3495 / PR #3499

**Date:** 2026-12-31 UTC  
**Base revision:** `68afa7d90e614d7f874b996aabe3377608a824e0`  
**Head revision:** `5bc3c9b3481706a0a2c3152e4f3c81fa72d85120`  
**Pull request:** <https://github.com/bad-antics/lateralus-lang/pull/3499>  
**Signed-off-by:** present.

## Problem

`ltlfmt --diff` used Python universal line splitting. Characters such as form
feed were counted as extra diff lines even though Git treats LF as the line
boundary. Git therefore reported `error: corrupt patch at line 7` for the
minimal reproduction in issue #3495.

## Fix

Build diff inputs with `StringIO(...).readlines()`, which treats LF as a
physical line boundary and leaves other universal line separators within the
line intact.

## Verification

- Before the fix, the minimal issue reproduction produced `@@ -1,3 +1,3 @@`
  and `git apply --check` failed.
- After the fix, the same patch uses `@@ -1,2 +1,2 @@`, retains the form feed
  in the unchanged line, and passes `git apply --check`.
- New regression coverage includes form feed, vertical tab, NEL, U+2028 and
  U+2029.
- Formatter test module: **33 passed**.
- Full local suite: **2067 passed in 28.12s**.
- Changed-file Ruff check: **passed**.
- `git diff --check`: **passed**.
