---
name: hunt-history-corrections
description: Turn the corrections I repeated across recent sessions into short, checked rules.
disable-model-invocation: true
---

# Hunt History Corrections

Read my last 100 sessions with you in T3 Code / Claude Code across all my machines. Find each time I corrected you, rejected your work, or repeated an instruction. Use only messages I typed.

If a machine accepts no remote access, its sessions are only readable from there. If you cannot read one of them, stop and tell me where to run this instead.

1. Group the corrections that mean the same thing. Count the separate sessions for each group and quote one example.
2. Drop anything that came up only once.
3. For each group that none of my rules covers, write one short rule. Have a fresh subagent check it: would this rule have prevented the real mistake?
4. If a rule already existed and you still broke it, say so. That rule needs better wording, a better place, or an automatic check.

Show me the rules with their counts.

Leave private details out of the rules.

Write everything you report to me in Brazilian Portuguese. Write each rule in the language of the file it belongs in.
