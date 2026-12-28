# Skills

[![skills.sh](https://skills.sh/b/henriquearthur/skills)](https://skills.sh/henriquearthur/skills)

The agent skills I use every day, published so you can steal them.

A skill is a small Markdown file that teaches a coding agent a discipline it doesn't have by default — how to pick a model for a subagent, how to drive a set of issues to completion without losing the thread. They're deliberately small and composable: no framework owns your process, nothing is hidden behind a runtime. Read them, fork them, make them yours.

Every skill here is **harness-agnostic**. They're written for Claude Code and Codex, and the ideas port to any agent that reads Markdown.

## Quickstart

Install with the [skills.sh](https://skills.sh) CLI, which supports Claude Code, Codex, Cursor, Copilot, and ~20 other agents:

```bash
npx skills@latest add henriquearthur/skills
```

Pick the skills you want and the agents to install them on. That's it.

<details>
<summary>Install manually instead</summary>

Each skill is a plain directory. Copy or symlink the ones you want into your agent's skills directory:

```bash
git clone https://github.com/henriquearthur/skills.git
ln -s "$PWD/skills/orchestration/model-tiers" ~/.claude/skills/model-tiers
```

Use `~/.claude/skills` for Claude Code, `~/.codex/skills` for Codex, or the project-local `.claude/skills` to scope a skill to one repo. Symlinking (rather than copying) means `git pull` keeps your installed skills current.

</details>

## Skills

Skills live in buckets under `skills/`, one bucket per domain. Within a bucket they split on one axis — **who can invoke them**.

**User-invoked** skills are reachable only when you type them explicitly. They own a whole flow from start to finish, and they burn a lot of tokens, so you decide when they run.

**Model-invoked** skills can be typed by you _or_ reached for by the agent on its own when the task fits. They hold reusable discipline that other skills lean on.

### Orchestration

Running agents with other agents: how work gets decomposed, dispatched, and gated.

**Model-invoked**

- **[model-tiers](./skills/orchestration/model-tiers/SKILL.md)** — Pick a subagent's model and effort by tiers, from Tier S for hard reasoning down to Tier B for mechanical work, with one row per harness. Pass both values on every spawn so nothing silently inherits your model.

### Delivery

Getting finished work merged.

**Model-invoked**

- **[pr](./skills/delivery/pr/SKILL.md)** — Ship finished work as a PR/MR: branch naming, Conventional Commits, a title that states the effect in plain language, then hand off to `babysit-pr`.

- **[babysit-pr](./skills/delivery/babysit-pr/SKILL.md)** — Drive a PR/MR to green. A loop, not a report: poll the remote, read the full CI finding, fix, push, poll again, and only hand back once there are no conflicts and the pipeline passes.

- **[ship-it](./skills/delivery/ship-it/SKILL.md)** — Own a request from "ship it" to a merged PR, without you watching: finish the change, prove it, file the PR with `pr`, babysit it with `babysit-pr`, and merge once the merge gate passes.

### Writing

Documents an agent produces: for a model to read, or for a human to.

**Model-invoked**

- **[atomic-docs](./skills/writing/atomic-docs/SKILL.md)** — Build documentation as a graph of atoms: one reader need each, canonical for the facts it owns, reachable from a thin index. Use it to restructure monolithic or fragmented docs, organise agent context for selective retrieval, or audit a doc set for scope, duplication, discoverability, and drift.

### Hunting

Sweeping a codebase, or your own session history, for wins.

**User-invoked**

- **[hunt-100x-faster](./skills/hunting/hunt-100x-faster/SKILL.md)** — Make an app 100x faster: measure it, find what takes the most time, and rethink that part instead of tuning around it.

- **[hunt-10x-win](./skills/hunting/hunt-10x-win/SKILL.md)** — Send another thread after a "hidden" 10x performance win, and keep telling it that it hasn't found the right one yet.

- **[hunt-ci](./skills/hunting/hunt-ci/SKILL.md)** — Make CI at least 2x faster, aiming for 4x, with one ranked PR per win stating time saved, cost saved, and risk.

- **[hunt-compute](./skills/hunting/hunt-compute/SKILL.md)** — Audit your session history for work bottlenecked by CPU, RAM, or compute, and open ranked PRs for the wins.

- **[hunt-history-corrections](./skills/hunting/hunt-history-corrections/SKILL.md)** — Turn the corrections you keep repeating to your agent into short rules, each checked against the real mistake.

- **[hunt-slop](./skills/hunting/hunt-slop/SKILL.md)** — Read every source and test file against a catalog of LLM slop, and report what can go. Changes no code.

- **[hunt-tests](./skills/hunting/hunt-tests/SKILL.md)** — Purge slow, flaky, and junk tests in one PR with before and after numbers, keeping the ones that caught real mistakes.

- **[hunt-time-wasted](./skills/hunting/hunt-time-wasted/SKILL.md)** — Find everything that costs money or makes users wait, try to disprove each idea, and ship one small PR per survivor.

- **[hunt-tool-calls](./skills/hunting/hunt-tool-calls/SKILL.md)** — Audit your session history for slow tool calls and time spent waiting, and open ranked PRs for the wins.

## Credits

Inspired by [mattpocock/skills](https://github.com/mattpocock/skills) — the shape of this repo, and the user-invoked / model-invoked split I use to organise it, both come from there. Go read his too.

The `hunt-*` skills are inspired by tweets from [Theo Browne](https://x.com/theo).

## License

[MIT](./LICENSE) — do whatever you want with them.
