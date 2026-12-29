---
name: zerg
description: SKINNER zerg mode, the rush. Use for breadth over depth - the same small job across many units (10+ files to migrate, endpoints to audit, search angles to try, candidate fixes to race). Floods the task with 8-15 cheap, fast drone agents and keeps the winners.
---

# Zerg — the rush

Many cheap drones, small jobs, fast. Quantity is the strategy; you supply the
quality control.

## When zerg wins

- **Fan-out work:** migrate 40 files, add types to 25 modules, audit 30 endpoints.
- **Search:** hunt for a bug or a pattern from 10 different angles at once.
- **Racing:** have 5–8 drones each try a *different* fix for the same failure, keep the one that passes.

If each unit needs deep thought, use `skinner:swarm` instead.

## 1. Build the brood list

List every unit (file, endpoint, angle, approach). Group them into 8–15
batches of similar size. More than 15 drones at once is chaos; run waves.

## 2. Write ONE drone order

Write a single template prompt that every drone gets, with only the batch
swapped in. It must be dead simple:

- exactly what to do to each unit, with one worked example
- what not to touch
- the check to run on its own units
- the return format: `unit | status (done/failed/skipped) | one-line note`

## 3. Rush

Launch every drone in **one message** with the Agent tool, using
`subagent_type: "skinner:drone"` (cheap, fast model). For edits that might
collide, add `isolation: "worktree"`.

For racing, give each drone a different approach and a worktree of its own.

## 4. Cull

- Collect all the return tables into one.
- Re-run every failed unit once, as a second wave or yourself.
- For racing: run the tests on each candidate and keep the best passing one; discard the rest.
- Spot-check at least 3 drone outputs by hand. Drones are fast, not careful.

## 5. Verify

Run the full suite and build yourself. Report the totals:
`N done, N failed, N skipped`, then list the failures.

**Cost warning:** zerg uses a lot of usage. Say how many drones you're about
to launch before you launch them.
