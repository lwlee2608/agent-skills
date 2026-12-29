# Review Loop

Review, fix, repeat until a review finds nothing new. At the end, check the linked issue's checklist. With `--merge`, merge only if nothing is open.

With no target or bare `pr` and no PR yet, it first asks whether to open one.

## Flow

```
 /review-loop [target] [--merge]
          │
          ▼
 ┌──────────────────────┐
 │ Round N: review      │  new subagent each round (review-code)
 │ (round 1: full diff, │  round 1 may add -2o
 │  later: diff only)   │
 └─────────┬────────────┘
           ▼
     anything left to fix? ──no─────────────┐
           │yes                             │
           ▼                                │
     round 7? ──yes─────────────────────────┤
           │no                              │
           ▼                                │
     same cause after a redesign,           │
     or fix beyond the PR? ──yes, ask user──┤
           │no                              │
           ▼                                │
 ┌──────────────────────┐                   │
 │ Fix findings         │  every Yes        │
 │                      │  Judgment call    │
 │                      │  if Trivial/Small │
 │                      │  skip No          │
 └─────────┬────────────┘                   │
           ▼                                │
 ┌──────────────────────┐                   │
 │ make build/test/lint │  fix breakage     │
 │ commit each fix      │                   │
 └─────────┬────────────┘                   │
           └──▶ next round                  ▼
                                   ┌──────────────┐
                                   │  LOOP STOPS  │
                                   └──────┬───────┘
                                          ▼
                     ┌────────────────────────────────────┐
                     │ gh issue view <linked issue>       │
                     │ check each checklist item vs code  │
                     │ not done, no reason given          │
                     │   → becomes an open finding        │
                     └──────────────┬─────────────────────┘
                                    ▼
                         --merge given?
                          │no        │yes
                          ▼          ▼
                       report   open findings or checks fail?
                                 │yes             │no
                                 ▼                ▼
                          skip merge,      push → follow merge-pr
                          say why                 │
                                                  ▼
                                           merge PR, then tick
                                           the done checklist
                                           items (merge-pr rule 4)
```

## Example

```
Issue checklist               Code after loop       Result
[ ] add endpoint              done                  ok
[ ] add migration             done                  ok
[ ] update docs               missing               open finding
[ ] add metrics               missing               open finding
                                                    │
                                                    ▼
                                    --merge blocked, both items reported
```

Clean code reviews alone don't mean the issue is done. The checklist check catches the missing work before the merge.

## Limits

Round 7 is review-only. If fixes remain, report the blocker and propose a different approach. Never ask for more rounds. If a finding shares its cause with one fixed in an earlier round, even with a different trigger, stop patching cases and fix the gap behind them once. Stop and ask the user if the cause returns, or if the fix needs an unplanned schema change or goes beyond the PR, issue or plan.

- **Reports undone checklist items, doesn't fix them.** The check runs after the loop stops, so the items go back to you. Missing checklist work is usually real work, not a review fix.
- **No linked issue, no check.** The issue comes from the branch's PR; no PR or no linked issue means no check.
- **Plain `/merge-pr` doesn't block.** On its own, it ticks the items that are done and leaves the rest unticked, but it still merges.
