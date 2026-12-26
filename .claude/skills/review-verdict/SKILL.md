---
name: review-verdict
description: Compares the system engineer and architect reviews, reaches one verdict, explains it simply, and fixes the issues both agree on. Use after both reviews are finished.
argument-hint: "[jira-ticket] [pr-number]"
disable-model-invocation: true
---

# Reach one verdict

Input: $ARGUMENTS

You need the output of `review-system-engineer` and `review-architect` for this ticket and PR.
If one is missing, or both used the same model, stop and say so.

## 1. Compare
Check every finding against the code and the ticket. Drop any you cannot confirm, and say why.
Put the rest in one of these groups:
- **Both agree:** both reviewers found it
- **Only one found it:** say which one
- **They disagree:** give both reasons

## 2. Decide

| Reviews | Verdict |
|---|---|
| Both approve | Approve |
| Both request changes | Request changes |
| They differ | No common verdict. Show both sides and ask a human |

## 3. Explain it simply
Use short bullet points that someone outside the team can follow:
- What this PR is meant to do
- What is good
- What is wrong, and what would happen to a customer
- What happens next

## 4. Fix only what both agree on
Fix only if the verdict is the same for both reviewers and it is "request changes".
- Fix the issues in the "Both agree" group. Leave the others and list them.
- One small commit per issue, on the PR branch, each with a test that fails without the fix.
- Follow the permissions in CLAUDE.md. Ask before changing a schema, API, event or flag.
- Run the tests and show the output.

Never approve or merge the PR. A human makes the final decision.
