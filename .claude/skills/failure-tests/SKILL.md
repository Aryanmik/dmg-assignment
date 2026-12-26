---
name: failure-tests
description: Writes tests for what happens when things go wrong. Use when code changes data, calls another service, or processes many items.
argument-hint: "[file or pr-number]"
---

# Write failure tests

Input: $ARGUMENTS

First list what must stay true, from the ticket and Part 2 of CLAUDE.md. Then write a test for each case that applies.

| Case | The test must prove |
|---|---|
| Same request sent twice | The work happens once, and the second response matches the first |
| Crash after the other service succeeds, before we save | Recovery finishes the work without repeating it |
| Other service times out | The result is unknown, not failed, and is resolved later |
| Some items in a batch fail | The others succeed, and each failure has a reason code |
| Two requests change the same item together | One wins, and the other gets a clear answer |
| Too many items, or a repeated item | Rejected before anything changes |

## Rules
- Check the outcome, not only that something came back.
- Prove each test can fail: break the code, watch it fail, then restore the code.
- Use fakes for other services. Never call a real one.
- If a test finds a bug, report it. Do not change the test to make it pass.

## Output
- Tests added, and the output of the run
- Bugs found
- Cases skipped, and why
