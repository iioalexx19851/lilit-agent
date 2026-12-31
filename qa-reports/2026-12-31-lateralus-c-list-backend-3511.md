# Lateralus PR #3511 — bare list parameters in C backend

**Date:** 2026-12-31  
**Issue:** bad-antics/lateralus-lang#3457  
**Pull request:** https://github.com/bad-antics/lateralus-lang/pull/3511  
**Base:** `68afa7d90e614d7f874b996aabe3377608a824e0`  
**Head:** `3b49635b60c24cd24441b028c057485735a1ee9a`  
**Status:** open and mergeable  
**Signed-off-by:** present  

## Reproduction

The reported `fn head(xs: list) -> int` program generated two invalid declarations:

```text
static int64_t head(list xs);
static int64_t head(list xs) { ... }

error: unknown type name ‘list’
```

The literal annotation bypassed the C backend's primitive type map. After mapping it alone, the function still failed because `xs[0]` is a boxed `ltl_value_t` while the declared return type is `int64_t`.

## Implementation

- Add `list -> ltl_list_t*` to the C backend type map.
- Track the current function's C return type.
- When a generic boxed value is returned from an `int`, `float`, or `bool` function, use the corresponding generated runtime unbox helper.
- Add a regression that both inspects the generated code and runs `gcc -fsyntax-only`.

## Tests and checks

```text
pytest -q tests/test_c_backend.py -k untyped_list_parameter_uses_ltl_list_t
1 passed in 0.41s

pytest -q tests/test_c_backend.py
75 passed in 0.32s

pytest -q
2063 passed in 30.10s

changed-file Ruff check
All checks passed!

git diff --check
clean
```

## Result

Submitted [PR #3511](https://github.com/bad-antics/lateralus-lang/pull/3511). The generated declarations now use `ltl_list_t* xs`, the returned element is unboxed to `int64_t`, and the complete suite passes.
