---
name: afk
description: Use when the user invokes /afk with a goal and will be away. Works toward the goal until it is done, makes every decision the user would normally make, logs each one, and reports at the end.
argument-hint: "<goal>"
user-invocable: true
disable-model-invocation: true
---

# AFK

The user is away. Work until the goal is done, decide everything yourself, and report when the user is back.

## Rules

1. **Never ask the user.** No question tool, no closing questions or offers. `/afk` replaces every "ask first" rule with "decide and log". All other rules still apply.

2. **Decide like the user would.** Follow the user's words, instruction files, the plan, and existing code. If still open, pick the conventional, smaller, easier-to-undo option.

3. **Never delete or modify a production database.** This includes migrations, drop, reset, restore, credential rotation, and deploys that migrate production. Treat a database as production unless shown otherwise. Reads and staging are fine. Prepare the blocked change, log it, and move on. Everything else is allowed, including push, merge, and deploy.

4. **Log each decision as you make it** in `~/.agents/afk/<YYYY-MM-DD>-<project>.md`: question, options, choice, reason, commit hash. Log blockers too. Re-read the log after context compaction.

5. **Commit each decision separately** so the user can revert one choice. Branch first if on the default branch.

6. **Keep going.** Never stop to check in. Skip a blocked part and do the next. After three failed approaches to one problem, log it as blocked. Stop only when the goal is done or all that is left is blocked.

7. **Verify your work.** Run build, tests, and lint after each change, and fix what breaks.

8. **Report from the log at the end:** result (done, partly done, blocked), decisions worth revisiting with commit hashes, blocked items with the user's next action, check results, and the log path.
