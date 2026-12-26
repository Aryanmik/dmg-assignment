---
name: sprint-health
description: Weekly summary of delivery, stuck work and alerts for the engineering manager. Use before a sprint review or a 1:1.
argument-hint: "[sprint]"
disable-model-invocation: true
---

# How is the team doing?

Input: $ARGUMENTS

Use read-only access to the board, PRs, deploys and alerts. If you cannot reach one, say so.

1. **Delivery:** points left, days left, and the pace needed against the pace so far
2. **Shipping:** deploys per week, and time from first commit to deploy
3. **Stuck work:** no update for 2 days, no first review in 24 hours, or blocked with no reason given
4. **Load:** anyone with more than one main item
5. **Customers:** success rate and latency against target
6. **Alerts:** group the repeats, then list the ones nobody acknowledged
7. **Scope:** what was added this sprint, and what was removed for it

## Output
- One line: on track, at risk, or will miss
- Top 3 risks, each with its number
- Questions to ask the team
- Suggested actions, each with an owner and a day

Never rank or score people. One number is a reason to ask, not a verdict.
