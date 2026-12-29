<div align="center">

# 🦂 SKINNER

### Turn Claude Code into a monster.

**Four escalating attack modes for [Claude Code](https://claude.com/claude-code): one battle programmer, a swarm, a zerg rush, and a swarm of swarms.**

[![Claude Code Plugin](https://img.shields.io/badge/Claude%20Code-plugin-D97757?style=for-the-badge)](https://code.claude.com/docs/en/plugins)
[![License: MIT](https://img.shields.io/badge/license-MIT-blue?style=for-the-badge)](LICENSE)
[![Modes](https://img.shields.io/badge/modes-4-black?style=for-the-badge)](#-the-four-modes)

</div>

---

```
> /skinner:zerg migrate every file in src/legacy to the new logger

SKINNER: zerg — 38 files, same change each. Launching 12 drones.
  🐛🐛🐛🐛🐛🐛🐛🐛🐛🐛🐛🐛
  ✔ 36 done   ✖ 1 failed (re-run: done)   ⤼ 1 skipped (generated file)
  Full suite: 412 passed.
```

Claude Code is strong alone. SKINNER teaches it **when and how to stop working alone**: split the job, unleash parallel agents, cull the bad output, and prove the result with real test runs.

## ⚡ Install

In Claude Code:

```bash
/plugin marketplace add challakevin07-ui/skinner-.skill
```

```bash
/plugin install skinner@skinner
```

That's it. Five skills and one agent are now available.

## 🦂 The four modes

| | Mode | Command | Use it for | Force |
|---|---|---|---|---|
| ⚔️ | **Rattle** | `/skinner:rattle` | One deep problem: a nasty bug, a feature, a red test suite | 1 battle programmer |
| 🐝 | **Swarm** | `/skinner:swarm` | 3–5 independent parts that each need real thought | 3–5 parallel specialists |
| 🐛 | **Zerg** | `/skinner:zerg` | The same small job ×N: migrations, audits, search angles, racing fixes | 8–15 cheap, fast drones |
| 👑 | **Megaswarm** | `/skinner:megaswarm` | Several huge workstreams, each a swarm in itself | 2–6 sessions, each running a swarm |

Not sure? Just say **`/skinner:skinner <task>`** and it sizes the job and picks the smallest mode that will crush it.

### ⚔️ Rattle: the battle programmer
A relentless solo loop: reproduce → failing test → fix → verify → repeat until proven green. Hypothesis before every edit. Never weakens a test to pass. Escalates to swarm or zerg if the problem turns out to be wide.

### 🐝 Swarm: parallel specialists
Splits the task into disjoint parts (no two agents edit the same file), dispatches them all at once, optionally in isolated git worktrees, then merges, checks the seams, and runs the full suite itself.

### 🐛 Zerg: the rush
One dead-simple order template, a brood list of units, and a flood of cheap `drone` agents running on a fast model. Failed units get a second wave; at least 3 outputs are spot-checked by hand. **Racing mode:** several drones each try a different fix for the same bug, and only the one that passes survives.

### 👑 Megaswarm: the swarm of swarms
The overmind. Writes a `SKINNER_PLAN.md` of contracts, spawns one session per workstream (cloud sessions when available, worktree agents otherwise), each running its own swarm on its own branch, then integrates branch by branch with tests after every merge. **Always asks before launching.**

## 🧠 Why it works

- **The right size for the job.** Parallelism wastes money on sequential problems. SKINNER's first rule is to pick the *smallest* mode that wins.
- **Disjoint ownership.** Agents never fight over the same file.
- **Trust, but verify.** Nothing counts as done without command output. The commander re-runs the suite after every merge.
- **Escalation built in.** Rattle can call in a swarm, a swarm can call in a rattle for the seams, and so on.

## 💸 Cost warning

Zerg and megaswarm run many agents. They're worth it for wide, parallel work and wasteful for a single tangled bug. SKINNER says how many agents it's about to launch before it launches them.

## 📁 What's inside

```
skinner/
├── .claude-plugin/
│   ├── plugin.json        # plugin manifest
│   └── marketplace.json   # lets this repo be its own marketplace
├── skills/
│   ├── skinner/           # mode picker
│   ├── rattle/            # battle programmer
│   ├── swarm/             # parallel specialists
│   ├── zerg/              # drone rush
│   └── megaswarm/         # swarm of swarms
└── agents/
    └── drone.md           # cheap, fast worker for zerg
```

Every mode is a plain-Markdown skill. Read it, fork it, tune it.

## 🤝 Contributing

New modes, better drone orders and battle-tested tweaks are welcome. Open an issue or a PR. If SKINNER saved you an afternoon, a ⭐ helps other people find it.

## License

[MIT](LICENSE)
