# Lateralus subtitle reading-speed port — PR #3566

## Claim
- Implements the Python-to-Lateralus port inquiry in issue #3561.
- Recurring $25 port lane; no acceptance or payment yet.

## Scope
- Original deterministic audit of 1,000,000 synthesized subtitle cues.
- Configurable threshold, multiline captions, and zero-duration cues.
- Reports the first eight flagged cue numbers and exact `cpsx100` values.
- Files: `examples/ports/subtitle_reading_speed/reference.py`, `examples/ports/subtitle_reading_speed/port.ltl`.

## Verification
- Python reference: 8 flags, 931781 flags total, checksum 484880811.
- Lateralus interpreter output: byte-identical.
- `lateralus_lang c` + `gcc -O2 -std=c99`: byte-identical.
- Best-of-7 wall time: C99 0.032553s vs CPython 0.732588s, ~22.5x.
- `lateralus check` and `git diff --check` passed.
- Head: `6c4e1d7`, signed-off.
- PR: https://github.com/bad-antics/lateralus-lang/pull/3566

## Result
Open and mergeable at submission; no payment or acceptance yet.
