# Lateralus PR #3604 QA — 2027-01-01

- **Target:** block scoping in Python codegen (`#3600`)
- **Base:** `68afa7d`
- **Head:** `1f27d57e8b8bdef9a48cc3272875cbbf789c1503`
- **Decision:** CHANGES_REQUESTED

## Evidence

1. The issue reproducer compiled on base to function-level Python:
   - outer `x` changed from `1` to `2`;
   - `y` remained visible after its block;
   - loop variable `i` remained visible after the loop.
2. Head applied 4 additions and 38 deletions in `lateralus_lang/compiler.py`.
3. On head, importing `lateralus_lang` failed:
   `ImportError: cannot import name 'compile_file' from 'lateralus_lang.compiler'`.
4. Full pytest could not collect: 32 test modules failed for the same missing public API.
5. `git diff --check` was clean and Ruff passed.
6. The patch removed the public compiler helpers and warning separation, unrelated to scoping. It also passed `IRModule` to `transpile_to_python`, whose parameter is `Program`.
7. The change contained no focused assertions proving lexical isolation or rejection of post-block names.

## Conclusion

The intended bug is real, but this head currently breaks public compilation imports and the test collection. Scope should be narrowed, the public API restored, and focused scoped-codegen tests added before approval.
