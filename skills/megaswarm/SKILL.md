---
name: megaswarm
description: SKINNER megaswarm mode, a swarm of swarms. Use for very large jobs with several big, independent workstreams (hours of work each). Spawns separate Claude Code sessions (cloud sessions or worktree sessions), each running its own swarm, and commands them all. Always asks before launching.
---

# Megaswarm — the swarm of swarms

The overmind. You don't write code here; you command sessions that command
agents. This is the most expensive mode. Use it only when the job is truly
that big.

## 0. Gate

Before anything else, tell the user:

- the workstreams you plan (2–6)
- how many sessions that launches
- that it costs far more than a normal session

Launch only after an explicit yes.

## 1. Carve workstreams

Each workstream is a large, self-contained chunk: a service, a package, a
feature area. Rules:

- No two workstreams edit the same directory.
- Each gets its own branch: `skinner/<workstream>`.
- Each has a written contract: what it delivers, the interface it exposes to the others, and its done-when.

Write the plan to `SKINNER_PLAN.md` at the repo root and commit it, so every
session can read the contracts.

## 2. Spawn

Pick the strongest launcher you have:

1. **Cloud sessions** (a `create_session` tool exists): one session per workstream, with `source_url` set to the repo, `source_revision` at the plan commit, and `outcome_branch` set to that workstream's branch. The prompt tells it to read `SKINNER_PLAN.md`, run `/skinner:swarm` on its workstream, push its branch, and report back.
2. **Worktree agents** (no session tools): one Agent per workstream with `isolation: "worktree"`, each told to run the swarm procedure itself.

Launch them all at once.

## 3. Command

- Track every session in a table: workstream, session, status, last report.
- Check in on long runs at a sensible interval; don't poll every minute.
- If a session goes off-track, interrupt it and send corrected orders.
- A session that reports "done" must show test output from its branch.

## 4. Integrate

Merge the branches one by one into an integration branch, in dependency
order. Run the full suite after each merge. Fix seam bugs yourself, or with
`skinner:rattle`.

## 5. Report

The table of workstreams with final status, the integration branch, the
verification command and its result, and anything left undone. Archive
finished sessions once the user has seen the results.
