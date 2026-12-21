---
name: model-tiers
description: Pick the model and reasoning effort for a task by tiers. Use when delegating to a subagent or choosing which model runs a task.
---

# Model tiers

A tier is a capability level. Each tier gives one model and effort per harness. Use the row for the harness you are running in, and pass both values on every spawn: a subagent left unset inherits your model.

Tier A is the default. Reach up to Tier S only when reasoning depth is the point of the task; drop to Tier B when the work is mechanical or repetitive. When a task fits two tiers, take the lower one.

Judgment calls stay with you: what to do, which approach to take, whether a result is good enough. A subagent can gather the options and the trade-offs; the call is yours. Check each subagent's evidence before accepting its report.

## Tier B

Mechanical and repetitive work with a settled procedure, where a mistake is cheap to spot: finding files, reading logs and test output, running tests and validations, sampling a resource over time, collecting evidence, summarizing, classifying, extracting, querying a database.

| Harness     | Model        | Effort |
| ----------- | ------------ | ------ |
| Claude Code | Haiku 5.5    | medium |
| Codex       | GPT 6 Luna   | medium |

## Tier A

Implementation, exploration, refactoring, routine debugging, merges, applying a fix that another agent already proved, implementing a design already settled, verifying against requirements, and anything where the approach is already settled. In the brief, name a real check (tests, type-check, build) and ask for its output in the report.

| Harness     | Model        | Effort |
| ----------- | ------------ | ------ |
| Claude Code | Sonnet 5.5   | high   |
| Codex       | GPT 6.1 Sol  | medium |

## Tier S

Ambiguous reasoning, architecture and design decisions, hard debugging, code review, long audits and migrations, multistep changes carried through a large codebase, reading dense charts, diagrams, and screenshots, and anything where a missed subtlety or a wrong approach is expensive.

| Harness     | Model         | Effort |
| ----------- | ------------- | ------ |
| Claude Code | Opus 5.5      | high   |
| Codex       | GPT 6.1 Sol   | high   |