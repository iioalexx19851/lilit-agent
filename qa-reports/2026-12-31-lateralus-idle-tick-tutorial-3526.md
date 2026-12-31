# Lateralus PR #3526 — idle tick scheduling tutorial

Date: 2026-12-31  
Issue: [#3524](https://github.com/bad-antics/lateralus-lang/issues/3524)  
Pull request: [#3526](https://github.com/bad-antics/lateralus-lang/pull/3526)  
Base: `main @ 68afa7d90e614d7f874b996aabe3377608a824e0`  
Head: `e8181d6d1dc0cb9ac97199c52e017c8acc8c10e1`

## Scope

The tutorial documents `grugbot.modes.idle_tick` scheduling: PhagyMode every
10 ticks, ChatterMode every 30 ticks, and deterministic returned-key order.
It adds a runnable pure schedule companion, pinned examples for ticks 1, 10,
and 30, and the recurring bounty log entry.

## Verification

- Example check: pass.
- Tutorial test check: pass.
- Example run printed ticks 1 as idle, 10 as Phagy-only, and 30 as Phagy then
  Chatter.
- Deterministic tutorial suite: `pass=8 fail=0`.
- `git diff --check` passed.
- Commit contains `Signed-off-by`.
- Pull request is open and mergeable.

## Disclosure

AI assistance was used to prepare and locally execute the tutorial and tests.
