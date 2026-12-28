---
name: hunt-time-wasted
description: Find everything that costs us or makes users wait, and ship one small PR per proven win.
disable-model-invocation: true
---

# Hunt Time Wasted

Dig through this codebase for everything that costs us or makes users wait: repeated database trips, queries that fetch more than they use, missing caches, huge payloads, noisy logs, jobs that run when nobody needs them.

Before any work starts, have a separate agent try to prove each idea wrong. Only build the ones that survive.

Make one small PR per win. Each gets its own subagent, before and after numbers, and someone watching it until CI is green.

When you run out of ideas, ask a fresh subagent "how else can we trim database trips?" and go again. Stop when two rounds in a row find nothing worth shipping.

Write everything you report to me, and the PR titles and descriptions, in Brazilian Portuguese.
