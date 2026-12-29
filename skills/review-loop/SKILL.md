---
name: review-loop
description: Use only when the user explicitly asks to review and fix in a loop until clean. Not for plain reviews (use review-code); never invoke proactively.
argument-hint: "[diff|pr <number>|all|<path>] [--commit each|end] [-2o] [--merge]"
user-invocable: true
---

# Review Loop

Review, fix, re-review until a round finds nothing worth fixing. Fixes are new code — they need their own review.

## Before round 1

If the target is empty or bare `pr` and the branch has no PR, ask whether to push and open one. Yes: push (branch first if on the default branch), open it with `gh-create-pr`, review it. No: review `diff`, no push.

## Rules

1. **Review in a fresh subagent every round.** Invoke `review-code` with `<target>` (default `diff`). If `review-code` is missing, spawn a subagent to review for correctness, security, resource, and performance defects, rating each finding Yes / Judgment call / No for worth fixing. Never review your own fixes inline.

2. **Pass `-2o` only if the user passed it, and only to round 1.** Without it, no round gets a second opinion. Round 1 reviews the full change; later rounds review small fix diffs, where another agent adds cost but little coverage. Its Final Call reads code before any fixes exist, so it does not break rule 1.

3. **Use `diff` from round 2 for every target, including paths.** GitHub does not see unpushed fixes, re-reviewing the whole codebase wastes context, and path-scoped reviews can miss fixes in related files. For `pr <number>`, check out the PR first.

4. **Fix every Yes; fix a Judgment call only if Trivial or Small.** Skip No. When a round has a Final Call, act on it instead: Fix → fix, Optional → fix only if Trivial or Small, Skip → skip. The reviewer has not seen this session: skip a finding that contradicts a decision you can quote from the user, plan, or issue, never your own choice. Leave it open if Critical or High. Do not re-fix or re-argue a skipped item when a later round raises it again.

   **Fix the cause, not the example.** Before the first edit, identify why the defect occurs and what must hold true. Check for other cases in scope that share the cause. Make the smallest fix that covers them all and preserves intended behavior. Verify the reported case and, where applicable, a different case that would expose an incomplete fix.

   If a defect can cause physical harm, financial loss, unauthorized access or irreversible data loss, list the failure cases and expected result for each before the first fix. Verify each case after the fix.

5. **Run the repo's checks after each round's fixes** (`make build` / `make test` / `make lint`, else native commands). Fix breakage before the next review.

6. **Stop when there's nothing new to fix or after round 7 (review-only).** Count previous rounds on resume. If fixes remain at the cap, report the blocker and propose a different approach. Do not merge or ask for more rounds.

   **Ask for decisions, not permission to continue assigned work.** Fix in-scope defects automatically. Ask only if the user must resolve a conflict, change scope or choose a material trade-off. Give options and a recommendation.

   - **Repeat:** Same case, conditions, and cause. Cite the earlier round and evidence. For behavior bugs, give a table with an example and expected result per affected behavior. If another review round remains, change the approach, fix the whole table under rule 4 and verify it before the next review. Do not retry the same fix.
   - **New case:** A different trigger, input, path, or cause explains the same symptom. Apply rule 4 within the round limit. Verify both cases after the fix.
   - **Same root cause, new trigger:** Overrides New case. If two rounds find defects from one cause, stop patching cases. Name the missing data, rule or owner that makes them possible, and fix that. If the fix needs a schema or scope change, stop the loop and ask the user.

   At every stop, report open findings. Check each linked issue checklist item against the code. Use the target or current branch's PR (`gh pr view --json closingIssuesReferences`) for any target. Report unmet items unless explicitly dropped with a reason.

7. **Commit each fix unless told otherwise.** `--commit each` (default) — one commit per fixed finding. `--commit end` — one commit after the loop stops. Never push, except under `--merge` (rule 8). On the default branch, branch before the first commit — otherwise `diff` anchors at HEAD and committed fixes drop out of the next review.

8. **With `--merge`, merge only a clean loop.** Merge only if no findings are open and checks pass; otherwise skip it and say why. If the branch has no PR or `merge-pr` is missing, say so and stop without a push. Otherwise push, then merge its PR by reading and following `merge-pr`'s SKILL.md. The Skill tool refuses it because it is user-only; the flag is the user's go-ahead.

9. **Report at the end:** rounds run and why it stopped, fixes (`path:line` — what changed), skipped findings with a reason each, open findings, check results, and the merge result under `--merge`.

10. **Report scope creep after the last round.** List each fix that went beyond the change round 1 reviewed, and any later finding on that code, with its round and what changed. Write "none" if there is none.
