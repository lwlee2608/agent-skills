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

## Slice checks

**Keep one worker per slice until merge.** Give it the plan path or issue, slice, scope, check and PR rules, fix rules, locked decisions and common mistakes. It owns the slice branch, code, checks and PR. You own integration, reviews, merges, reports, final verification and demo. In Solo, do both jobs.

```
slice N
  worker W ── spawned once: BUILD, verify the slice, open PR
     │  round 1  reviewer R1 (new) ──report──▶ you ──relay──▶ W runs FIX if needed
     │  round 2  reviewer R2 (new) ──report──▶ you ──relay──▶ W runs FIX if needed
     │  repeat with a fresh reviewer until clean (round 7: review only)
     │  clean from round 2 onward ──▶ skip VERIFY unless an exception applies
     ▼
  merge ── W retired; slice N+1 gets a new worker
```

**Prefix each worker brief with its task.** The plan's explicit checks take priority.

- `BUILD` — Build, prove the slice locally, run checks, then open the PR.
- `FIX` — Send the same worker the full report and fix brief. Run checks after each fix commit. Push and report commits and results. Never include the full slow suite.
- `VERIFY <sha>` — Only after a clean round 2 or later, if the plan requires the full slow suite or focused tests miss a specific regression risk. State why. If CI covers that SHA, use its result instead. Otherwise confirm the reviewed SHA, run the suite and report without edits. If code must change and another review round remains, send a separate `FIX` and resume review. If code must change after round 7, leave the PR open and report the blocker.

**BUILD and FIX checks:** Run fast checks. For slow tests (E2E, Playwright, tests that start services or sleep), run only cases that cover the change, including new ones. In monorepos, run fast checks repo-wide before the PR and after cross-package changes, otherwise in the changed package.

**Local proof:** Run the plan's Verify step. If absent, use a test that fails without the slice or a local fixture or dev server. Compilation alone proves nothing.
- Use disposable resources. Before touching a deployed host, shared database or admin account, describe the impact and ask permission. Never open credential files.
- For `deferred` (legacy `**Demo:**`), run checks and report proof deferred to the demo. Don't invent proof.
- If only the user's device or personal account works, defer that step without asking. Run the rest and name the step in the slice report.

## Slice PR

**Target the integration branch.** Title: `Slice <n>: <imperative title>`. Under `## Summary`, describe the user benefit in proportionate bullets and link the plan or issue. No test plan, checklist or co-author line. For one slice, open the final PR against `main` instead. Use the feature name, `gh-create-pr` format (fallback: slice body) and plan reference. Without `gh` or a GitHub remote, stop at the pushed branch and say so.

**Use a fresh reviewer each round, never the writer.** Request plain prose, no schema. Use `review-code pr <number> --no-sub` if available. Otherwise rate correctness, security, resource and performance defects by severity, likelihood and worth fixing. Reviewers inspect unproven risks but never run slow checks or start background work. Block on wait, never poll. Ignore idle notices after a report. Idle without a report means stalled: tell the reviewer to finish now.

**Review at least twice.** Relay reports verbatim. After each `FIX`, review again automatically. Stop at the first clean round from round 2 onward. Count prior rounds on resume. Round 7 is review-only: if fixes remain, leave the PR open, report the blocker and propose another approach.

**Ask only about conflicts, scope changes or material trade-offs.** Give options and a recommendation. Neither severity nor round count requires permission. Continue independent slices.

**Fix all worth-fixing findings.** Fix small in-scope judgment calls; log others in the plan. Skip nits. List every defect in the brief, even when grouped under one finding. Commit fixes separately. Name skipped items in one line.

**Fix the cause.** Before editing, identify the cause, invariant and related cases in scope. Make the smallest fix that covers them without changing intended behavior. Test the reported case and, where possible, a different case that catches a partial fix.

If two rounds expose the same cause, even through different triggers, stop patching cases. Name the missing data, rule or owner that makes the defects possible, and fix that. If the fix needs a schema or scope change, pause the slice and ask the user. Otherwise list the invariant, affected paths, failure cases and expected results before the next edit. Test each case. For physical harm, financial loss, unauthorized access or irreversible data loss, do this before the first fix.

**Merge only a clean, reviewed head** with no worth-fixing findings, all required checks passed and CI green. If behind, merge in the integration branch and recheck first. Wait for CI in one blocking call. Use a merge commit, never squash. Once GitHub confirms the merge, retire the worker, delete the slice branch and update your integration checkout.

**Report each slice in one block:** PR link, tasks done, findings fixed or skipped, and checks run. For scope creep, list each out-of-scope fix and later findings on that code by round and change, or say `none`. Start the next slice unless asked to pause.

**If a locked decision fails, stop.** Name it, the evidence and affected slices. Only the user can amend it.

## Finish the feature

**Verify the final head even for `Demo: none`.** Use the integration head after all merges, or the reviewed feature head for one slice. Reuse a full slow suite pass on that exact SHA (CI counts). Otherwise run it yourself. Record SHA and result. Stop on failure.

**Run `## Demo` once after verification.** Follow the plan exactly and report the result. For `none`, skip the demo. If absent, ask and record the answer first. Hand the user any steps you can't run, including deferred user-only checks, and wait.

**If verification or the demo fails,** route fixes through the responsible slice's normal PR cycle, then verify the new head before the demo or final PR. For disputed demo results, ask what's wrong first. Include and flag options barred by locked decisions. For visible demo fixes, show real worker output and get user approval before review.

**Use `gh-create-pr` for the final PR to `main`.** Open it from integration or update the one-slice PR. If `main` moved, merge it in and rerun checks, including final verification. Put the feature summary in Summary; slice PRs, demo results, outstanding Verify steps and commands for the user in Reviewer notes; and post-merge steps in Deploy notes. Without the skill, use `## Summary` for all. Stop. The user merges.

## Common mistakes to watch for

- **Chaining merge and branch delete with `;`.** A hung merge let the delete run and closed the PR.
- **A PR or issue body in a shared `/tmp` file.** The write hit another session's file of the same name and failed, and `gh` posted that text publicly. Use `/tmp/<owner>/<repo>/<plan-name>/` (`slice-<n>/pr-body.md`, `issue-body.md`, `final-pr-body.md`). Read an old file before overwriting it, and run `gh` only after the write succeeds.
- **Tests or `git fetch` with no timeout.** A hang blocks the call until the tool gives up. Set the shell tool's timeout parameter; macOS has no `timeout` command.
- **Complex shell commands in a worktree.** The isolation guard rejects `cd /abs/worktree &&`, `git -C`, a `cd` to a path computed at runtime, chained or piped commands it can't trace, heredocs, and Python that starts other programs. Run one plain command per call from the worktree root; put a multi-step verify flow in a script file, and write scripts with the file tool.
- **Probing a fresh worktree for dependencies.** It has none of the repo's ignored files. Run the repo's install command first.
- **Relaying a cut-off review.** If a report ends mid-finding, ask the reviewer for the rest.
