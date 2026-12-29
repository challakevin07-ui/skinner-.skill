---
name: skinner
description: SKINNER mode picker. Use when the user says "skinner", "unleash", "go monster mode", or hands over a big task without naming a mode. Sizes the task and picks rattle, swarm, zerg or megaswarm.
---

# SKINNER — pick the right monster

SKINNER has four modes. Each is a separate skill. Your job here is to size the
task and launch the smallest mode that will crush it. Bigger is not better;
bigger is more expensive.

| Mode | Skill | Shape of the task | Agents | Cost |
|---|---|---|---|---|
| Rattle | `skinner:rattle` | One deep problem: a bug, a feature, a failing suite | 1 (you) | low |
| Swarm | `skinner:swarm` | 3–5 independent parts that need real thought | 3–5 subagents | medium |
| Zerg | `skinner:zerg` | Many small, similar units: files, endpoints, search angles, candidate fixes | 8–15 cheap drones | medium-high |
| Megaswarm | `skinner:megaswarm` | Several large workstreams, each a swarm in itself | 2–6 cloud sessions | high |

## Sizing rules

1. **Tangled, sequential, or one root cause → rattle.** Parallelism does not help when step 2 depends on step 1.
2. **Parts that don't share state and each need judgment → swarm.**
3. **Breadth over depth, the same small job N times → zerg.**
4. **Hours of work across separate areas of a codebase, and session-spawning tools are available → megaswarm.** Ask before launching.
5. When unsure between two, pick the smaller one. You can escalate mid-task.

## How to respond

State the mode and one line of why, for example:

> SKINNER: **swarm** — the API, the UI and the migration don't touch each other.

Then invoke that skill and follow it.
