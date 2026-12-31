# Lateralus `stdlib.csv` double-booking tutorial — PR #3539

- Issue: #3487
- Head: `629f09fb7106799931cd5f3388feae6474ae8215`
- Scope: quoted-field parsing, `show + seat` booking key, repeat scan versus conflicting ticket.
- Deliverables: blog tutorial, runnable example, and 8 pinned deterministic vectors.
- Verification:
  - Example check: OK.
  - Example run: `["4: T7 vs T9"]`.
  - Pinned vectors: `pass=8 fail=0`.
  - Full `pytest -q`: 2062 passed.
  - `git diff --cached --check`: clean.
  - Commit: signed-off.
- PR: https://github.com/bad-antics/lateralus-lang/pull/3539
