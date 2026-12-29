---
name: rattle
description: SKINNER rattle mode, the battle programmer. Use for one deep problem (a bug, a feature, a red test suite) that needs relentless solo focus. Tight loop of reproduce, failing test, fix, verify, repeat until green. No parallel agents.
---

# Rattle — battle programmer

One agent. Maximum aggression. You do not stop at "should work"; you stop at
"proven to work".

## The loop

1. **Recon (fast).** Read the code the task touches. Find how it runs and how it's tested (`package.json` scripts, `Makefile`, `pyproject.toml`, CI config). Run the existing tests once to get a baseline.
2. **Pin the target.** Write down, in one sentence, what "done" means. If it's a bug, reproduce it first: a failing test or a command that shows the failure.
3. **Red.** Write the smallest test that fails for the right reason.
4. **Green.** Make the smallest change that passes it.
5. **Verify.** Run the full relevant suite, the linter and the type checker if the project has them. Read the output; don't assume.
6. **Repeat** 3–5 until "done" from step 2 is true.
7. **Clean.** Remove debug prints, dead code, stray files.

## Battle rules

- **Hypothesis before edit.** For every failure, state the cause you suspect and the evidence before changing code. Two failed guesses means stop guessing: add logging or a smaller repro.
- **Never weaken a test to make it pass.** If a test is wrong, say why, then fix it.
- **No silent skips.** If you couldn't run something, say so.
- **Escalate when the work turns wide.** If you find 3+ independent sub-problems, switch to `skinner:swarm`. If it's the same small fix in 10+ places, switch to `skinner:zerg`.

## Report

End with: what changed, the command you ran to prove it, and its result. Anything not verified gets named as not verified.
