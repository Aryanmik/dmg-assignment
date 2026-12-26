---
name: design-check
description: Checks that a design is complete enough to build from. Use before writing code for anything bigger than a small fix.
argument-hint: "[design-doc or jira-ticket]"
---

# Is this design ready to build?

Input: $ARGUMENTS

Read the design. Mark each item Pass, Gap or Not needed, with a one-line reason.

1. **Problem:** what is wrong today, with a number, and how we will know it is fixed
2. **Already built?** What exists in this repo or a shared library, and why it is not enough
3. **Structure:** request, response, table and event formats are written out
4. **Errors:** error codes, which can be retried, and what is returned when only some items fail
5. **Failure:** what happens if it is sent twice, crashes halfway, or times out
6. **Choices:** at least one other option, and why it lost. New technology needs numbers
7. **Flow:** a sequence diagram, if more than two services are involved
8. **Rollout:** what we check at each step, and what makes us roll back. Dates alone are a gap
9. **Open items:** the author's own doubts, each with an owner. Blank is a gap

## Output
- **Ready**, or **Not ready**
- For each gap: what is missing, and the question to ask the author

Do not fill a gap by guessing. The author decides. If it is not ready, do not start coding.
