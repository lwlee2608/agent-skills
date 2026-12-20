---
name: implement-plan-feature
description: Use when implementing a sliced feature plan from a plan file or GitHub issue. Builds each slice on its own branch and PR into a feature integration branch, reviews and fixes in rounds, merges, then runs the plan's demo and leaves the final merge to main to the user.
argument-hint: "[<path to plan file> | <issue # or URL>]"
user-invocable: true
disable-model-invocation: true
---

# Build a Feature, Slice by Slice

One slice, one PR, reviewed and fixed in rounds before merge. A feature built in one branch can't be tried, and code merged after one review pass merges its fixes unreviewed.

```
main
 └─ integrate/<plan>                         cut once, before the first slice
     ├─ <plan>-slice-1 ──PR──▶ integrate     build, verify, review, fix until clean, merge
     ├─ <plan>-slice-2 ──PR──▶ integrate
     ├─ <plan>-slice-N ──PR──▶ integrate
     ├─ full slow suite, then demo
     └──────────────────PR──▶ main           user merges

one slice: feat/<plan> ──PR──▶ main          no integrate branch
```

**Start from the plan, never memory.** Take the path or issue from the argument, or look under `plans/` and ask if several match. A plan file not on this branch may sit on `integrate/<plan-name>` or `feat/<plan-name>`; check that branch out. Re-read it each slice. If any decision is `_open_`, stop and send the user back to planning. Before slice 1, check every Verify line and `## Demo`: a slice with no proof and no deferral is a planning bug, cheapest to raise now. Older plans say `### Phase N`: treat each phase as a slice, but keep `phase` in branch names, PR titles, and the route, so they match the plan.

**A plan in a GitHub issue follows every rule here, with these changes.** An edit replaces the whole body, so parallel writers would erase each other's ticks.
- The body is the plan; comments are not. A body with no `## Progress` is not a plan: stop and send the user to planning.
- `<plan-name>` is the slug of the issue title. The route's first line names the issue.
- Only you edit the body. Workers read it and put notes in their reports. Re-fetch it right before each edit, and write with `gh issue edit --body-file`.
- Update `Active:` when a slice starts. Tick its boxes and update the task count when it merges, not in its commits. On resume, merged PRs outrank the boxes: tick any that lag.
- Slice PRs say `Refs #<issue>`. Only the PR into `main` says `Closes #<issue>`, so the issue closes when the feature lands.

**Branch as the diagram shows.** Cut `integrate/<plan-name>` from up-to-date `main`, or reuse it if it exists, and push it. Every slice branches from it and targets it, so `main` never holds half a feature. A one-slice plan skips it: branch `feat/<plan-name>` off `main`, or reuse it, and after the demo stop at the green PR for the user to merge.

**Start every slice with unchecked boxes whose `Blocked by:` slices have merged, and build only its tasks.** Solo takes them one at a time, in plan order. Never pull work forward from a slice not started, even three lines; the boundary keeps the PR reviewable. Unrelated bugs and tempting refactors become a one-line note in the plan. Tick boxes and update `## Progress` in the same commit as the work. `Active:` lists every slice in progress, e.g. `Active: 2a, 2b · 7/15 tasks`.

**Resume, don't restart.** First look for open PRs against the integration branch. An open PR for an unmerged slice means you are mid-cycle; its commits and review comments show which rounds ran. Outside solo mode, continue the slice's worker if the runtime still has it. Otherwise say so, and brief a fresh worker from the plan and PR.

**Show the route before any work.** Once you know where you stand, print the flow as a plain-text diagram from the plan's slices, merged PRs, and open PRs. Mark each step done, in progress, or pending, so the user sees what is left. With `Blocked by:` lines, group slices into waves: a wave holds the slices whose blockers all sit in earlier waves. Name each slice's blockers, since a slice starts once its own blockers merge, not the whole wave before it. Without them, list slices in order. Use the plan's slice IDs as written, such as `2a`. A one-slice plan shows `feat/<plan>` instead of the integrate branch.

```
plans/<plan>.md
main
 └─ integrate/<plan>
     ├─ wave 1
     │   └─ [x] slice 1  <title>   merged #12
     ├─ wave 2
     │   ├─ [~] slice 2a <title>   PR #14, review round 2
     │   └─ [~] slice 2b <title>   building
     ├─ wave 3
     │   └─ [ ] slice 3  <title>   blocked by 2a, 2b
     ├─ [ ] full slow suite
     ├─ [ ] demo
     └─ [ ] final PR ──▶ main      user merges
```

**Ask how to build before slice 1,** with `AskUserQuestion`. Record the answers as `**Build mode**` under Decisions so a resume keeps them. A one-slice plan skips this and builds solo.
- **Orchestrator** `(Recommended)` — a fresh worker subagent per slice, so slice 6 doesn't run on slice 1's context. Slices whose `Blocked by:` slices have merged run at once, each worker in its own git worktree. Without `Blocked by:` lines, run one at a time. Parallel workers tick only their own boxes; the agent updates `## Progress` at each merge.
- **Solo** — the agent builds every slice, with a fresh reviewer subagent per round. Later slices run on a crowded context.

Show each mode's diagram in its option's `preview`. In the question, name the actor as "user" or "agent", never "you" or "I". If the question tool has no preview, print both diagrams before asking.

```
Orchestrator
agent ─┬─ worker 1 ── slice 1 ── reviewers
       ├─ worker 2 ── slice 2 ── reviewers
       └─ worker 3 ── slice 3 ── reviewers
fresh context per slice; unblocked
slices run in parallel

Solo
agent ─┬─ slice 1 ── reviewers
       ├─ slice 2 ── reviewers
       └─ slice 3 ── reviewers
one context, grows each slice
```

**Ask which model and effort each subagent uses,** in one more call: the reviewer always, the worker only in Orchestrator mode. Recommend your model, your effort for the reviewer, and one step lower for the worker. Read your effort from the environment; never guess it. Record the picks with the build mode.

**No subagent tool?** Stop and tell the user to install one. Never build your own spawner. **On Pi,** read `pi.md` beside this file before asking how to build.

**Workers build; you orchestrate.** A slice's code and verification stay with its worker: it cuts the slice branch, builds, verifies, opens the PR, and applies review fixes. You own the integration branch, reviews, merges, reports, final verification and the demo. Brief the worker with the plan's path or issue, its slice, this skill's rules on scope, verifying, PRs, fixes, and locked decisions, and its common mistakes. Keep the same worker for every review round by messaging it (e.g. `SendMessage`); it already holds the diff. Relay each report that needs fixes with a `FIX` brief. Skip `VERIFY` by default. A reviewer's idle notice after its report needs no reply. An idle notice with no report means the reviewer stalled, whatever it says it's waiting on. Tell it to finish now, and don't report the round as running. In solo mode, you are the worker.

```
slice N
  worker W ── spawned once: BUILD, verify the slice, open PR
     │  round 1  reviewer R1 (new) ──report──▶ you ──relay──▶ W runs FIX if needed
     │  round 2  reviewer R2 (new) ──report──▶ you ──relay──▶ W runs FIX if needed
     │  repeat with a fresh reviewer until clean (round 9: review only)
     │  clean from round 2 onward ──▶ skip VERIFY unless an exception applies
     ▼
  merge ── W retired; slice N+1 gets a new worker
```

**Verify locally before the PR.** Run the scoped checks below plus proof the slice does what it promised. Proof is the plan's Verify line; failing that, a test that fails without this slice's code, or a run against a local fixture or dev server. "It compiles" is not proof.
- Use something disposable. If proof needs a deployed host, shared database, or admin login, stop and ask, naming what it would change. Never open a credential file to make it runnable.
- For a `deferred` Verify line (older plans say `**Demo:**`), run the checks, say the proof is deferred to the demo, and move on. Don't invent one.
- For a step that needs the user's own device or personal account, with no scratch account possible, run the rest, defer that step to the demo without asking, and name it in the slice report.

**Start each worker brief with the task type.** Use the same steps in solo mode. The plan's explicit check requirements take priority.

- `BUILD` — Before the PR, run fast checks, the slice's proof and only the slow cases that cover the slice. Include new cases.
- `FIX` — After each fix commit, run fast checks and only the slow cases that cover the change. Never request the full slow suite in a fix brief. Push and report the commit and checks.
- `VERIFY <sha>` — Skip the full slow suite per slice unless the plan requires it or a specific regression risk cannot be covered by focused tests. State the plan requirement or risk in the brief. After a clean review in round 2 or later, confirm the reviewed SHA and run the suite only if CI does not cover that commit. Report results without edits or commits. If a failure requires a change, send a separate `FIX` and resume review within the round limit.

In a monorepo, scope fast checks to the changed package. Run repo-wide fast checks before the PR and after cross-package changes. Slow checks include E2E, Playwright and integration tests that boot services or sleep. Reviewers never run slow checks or start background work. If proof is missing, ask the reviewer to inspect the risk, not to run the check.

**Open the PR against the integration branch, never `main`.** Title it `Slice <n>: <imperative title>`. The body is a `## Summary` of what the user gains, bullets in proportion to the change, and the plan file path or issue reference. No test plan, checklist, or co-author line. A one-slice plan's PR is its final PR: it targets `main`, takes the plan's feature name as its title with no slice prefix, and its body follows the `gh-create-pr` skill, with the plan file path or issue reference. Without that skill, use the slice body. Without `gh` or a GitHub remote, stop at the pushed branch and say so; don't fake a review cycle.

**Review in a new subagent every round,** never reused and never the writer, who is the last to spot what it assumed. Use the repo's review skill if installed, as `review-code` with target `pr <number> --no-sub`: the subagent is already the fresh context, and nesting another adds nothing. Otherwise have the subagent review the diff for correctness, security, resource, and performance defects, rating severity, likelihood, and worth-fixing. Ask for plain prose; an output schema fails the task before the review starts. Block on the runtime's wait, never poll. Relay the report as-is.

**Review at least twice per PR.** Run round 2 even if round 1 is clean. After each round that needs fixes, fix, verify, push and start a fresh review automatically. Stop at the first clean round from round 2 onward. Count previous rounds on resume. Round 9 is review-only: if fixes remain, leave the PR open, report the blocker and propose a different approach. Never reset the count to bypass the cap.

**Ask for decisions, not permission to continue assigned work.** A round number or a High or Critical finding is not a decision. Ask only when the user must resolve a conflict, change scope or choose a material trade-off. Give the options and a recommendation, not a request for more rounds. Continue independent slices where possible.

**Fix only what's worth fixing.** Fix every worth-fixing finding. Fix a judgment call if it is small and in this slice's scope; otherwise log it in the plan. Leave nits. One finding can name several defects; the fix brief lists each one, and a fix covers them all. Commit fixes separately so the next round sees them. Name what you skipped in one line; a silently dropped finding reads as one that never existed.

**Fix the cause, not the example.** Before the first edit, identify why the defect occurs and what must hold true. Check for other cases in scope that share the cause. Make the smallest fix that covers them all and preserves intended behavior. Verify the reported case and, where applicable, a different case that would expose an incomplete fix.

If two rounds expose the same cause, stop patching individual examples. Before the next edit, list what must hold true, the affected paths, failure cases and expected results. Fix the shared cause within scope and test each case. For risks of physical harm, financial loss, unauthorized access or irreversible data loss, do this before the first fix.

**Merge a slice only when its required checks pass:** fast checks pass after the last fix commit, slow cases after the last fix that changed what they cover, any required slice-level full suite passes on the reviewed head, a clean review covers the latest fixes after at least two rounds, no worth-fixing finding is left, and CI is green. Wait on CI with one blocking call, not a poll loop. If the PR is behind the integration branch, merge it in and re-verify first. Use a merge commit, never squash; the per-slice history is the record. Once GitHub reports the PR merged, delete the slice branch and return to an up-to-date integration branch.

**Report each slice in one block, then start the next** without asking, unless the user asked you to pause. Include the PR link, tasks done, findings fixed and skipped, and what you ran.

**Report scope creep in each slice report.** List each fix that went beyond the slice's tasks, and any later finding on that code, with its round and what changed. Write "none" if there is none.

**A locked decision proved wrong stops the build.** Name the decision, what the code showed, and which later slices it invalidates. The user amends the plan; never quietly re-plan around their choice.

**Run the full slow suite once before the demo.** After all slices merge, verify the integration head. For a one-slice plan, verify the reviewed feature head instead. This step is mandatory even if `## Demo` is `none`. Reuse a full pass on that exact SHA, including CI. Otherwise run the suite yourself. Record the SHA and result. On failure, stop before the demo or final PR. Route code fixes through the responsible slice’s review cycle, then verify the new head.

**Run the demo once at the end, exactly as the plan says.** After final verification passes, run `## Demo` and report what you saw. `none` skips to the final PR. If you can't run it yourself, hand the user the steps and wait. Never invent a demo or stage one per slice. Add every deferred user-only Verify step to the handoff. If the plan has no `## Demo` (older plans), ask, record the answer in the plan, then run it. A broken demo gets fixed in the slice that owns it, through the same branch, review, and merge cycle. When the fix changes something the user sees, show them the worker's real output and get a yes before any review round. If the user finds a demo result wrong, ask what's wrong first, and include options a locked decision rules out, marked as such.

**Open the final PR from the integration branch to `main` with the `gh-create-pr` skill.** Put the feature summary in Summary; the slice PRs, the demo and its result, any deferred Verify steps still unrun, and commands the user can run in Reviewer notes; and any post-merge steps from the plan in Deploy notes. Without that skill, put all of it under `## Summary`. If `main` moved, merge it in and re-run the checks. Then stop; the user merges that PR.

## Common mistakes to watch for

- **Chaining merge and branch delete with `;`.** A hung merge let the delete run and closed the PR.
- **A PR or issue body in a shared `/tmp` file.** The write hit another session's file of the same name and failed, and `gh` posted that text publicly. Use `/tmp/<owner>/<repo>/<plan-name>/` (`slice-<n>/pr-body.md`, `issue-body.md`, `final-pr-body.md`). Read an old file before overwriting it, and run `gh` only after the write succeeds.
- **Tests or `git fetch` with no timeout.** A hang blocks the call until the tool gives up. Set the shell tool's timeout parameter; macOS has no `timeout` command.
- **Complex shell commands in a worktree.** The isolation guard rejects `cd /abs/worktree &&`, `git -C`, a `cd` to a path computed at runtime, chained or piped commands it can't trace, heredocs, and Python that starts other programs. Run one plain command per call from the worktree root; put a multi-step verify flow in a script file, and write scripts with the file tool.
- **Probing a fresh worktree for dependencies.** It has none of the repo's ignored files. Run the repo's install command first.
- **Relaying a cut-off review.** If a report ends mid-finding, ask the reviewer for the rest.
