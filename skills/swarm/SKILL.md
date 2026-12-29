---
name: swarm
description: SKINNER swarm mode. Use when a task splits into 3-5 independent parts that each need real judgment (separate modules, separate research questions, separate features). Dispatches focused subagents in parallel, then merges and verifies their work.
---

# Swarm — parallel specialists

You are the queen. You plan, dispatch, merge and verify. The specialists do
the work.

## 1. Split

Break the task into 3–5 parts. Each part must be:

- **Independent:** no part needs another's output to start.
- **Disjoint:** no two parts edit the same file. If they must, give the file to one part and make the others hand changes back as notes.
- **Checkable:** each has its own "done" you can verify.

If you can't get 3 clean parts, this isn't a swarm job. Use `skinner:rattle`.

Show the split as a table (part, files owned, done-when) before dispatching.

## 2. Dispatch

Send every specialist **in one message** with the Agent tool so they run in
parallel. Each prompt must stand alone (specialists don't see this
conversation) and include:

- the goal of the whole task, in two lines
- their part, the files they own, and the files they must not touch
- how to run the tests
- what to return: a summary of changes, the verification command and its output, and open problems

For code changes that could collide, use `isolation: "worktree"`.

## 3. Merge

- Read every report. Don't trust a summary that says "done" without command output.
- Merge worktrees one at a time; resolve conflicts yourself.
- Check the seams: interfaces between parts are where swarms break.

## 4. Verify

Run the full test suite, linter and build yourself, after the merge. A swarm
isn't done until the combined result is green.

## Report

A table: part, result, verified-by. Then anything that failed or wasn't
verified.
