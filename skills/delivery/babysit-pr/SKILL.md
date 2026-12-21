---
name: babysit-pr
description: Drive a PR/MR to mergeable. Use when asked to babysit, watch, or follow a PR/MR, or to get one green.
---

# Babysit PR

Babysitting is a loop: keep pushing fixes until the PR is **green**, then hand back a summary.

## Green

Green means both, checked against the remote rather than inferred from a local run:

- No merge conflicts with the target branch.
- CI pipeline passing. A repository with no CI reports no checks; there, green is the first condition alone.

## The loop

1. Wait for CI.
2. If green, hand back.
3. If red, read the cause: the conflict with the target branch, or the finding in the failing job's log, not its summary line.
4. Fix locally, commit, push, and return to step 1.

Stop and ask only when a failure has a cause you can't explain, or when fixing it needs something outside the PR: a missing secret, broken shared infrastructure, a decision the user owns.

## Hand back

When green, report:

- What you changed to get it green, and what you dismissed and why.
- What is still blocked on the user, if anything.
