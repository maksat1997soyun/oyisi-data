---
name: model-ladder
description: Use when a task has failed twice at the current level, a test or command still fails after a fix, the cause cannot be found, or the user says the result is wrong or asks for a stronger model.
---

# Model ladder

Start on the main session (Sonnet, medium). Move up one step at a time:

| Step | Who does the work |
|------|-------------------|
| 1 | main session (Sonnet medium) |
| 2 | agent `sonnet-high` |
| 3 | agent `opus-medium` |
| 4 | agent `opus-high` |

A step has failed when, after two real attempts, the check still fails
(test, build, error message) or the user says the result is wrong.

To move up, call the Agent tool with the next `subagent_type`. Do not pass
`model` or `effort`; the agent file sets them. The agent cannot see this chat,
so the prompt must contain:

1. The goal and how to check that it is done
2. File paths involved
3. What was tried, and the exact error output

Run the check yourself after the agent returns. Tell the user in one line
which step you moved to and why. The next new task starts again at step 1.
If step 4 fails, stop and report what was tried.

The user is not asked to run /model, /effort or /advisor.
