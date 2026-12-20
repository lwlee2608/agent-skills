# implement-plan-feature on Pi

Maps implement-plan-feature's spawn, wait, continue, resume, and retire steps to the `subagent` tool from `@lwlee2608/pi-subagent`.

**Check the tool before asking how to build.** It is `@lwlee2608/pi-subagent` only if `action` accepts exactly `start`, `message`, `wait`, `status`, `stop`, `reply`, and `recover` — npm `pi-subagents` also has an `action` parameter, so its presence proves nothing. No `subagent` tool: stop and tell the user to install `@lwlee2608/pi-subagent`. Any other `subagent` tool: ignore the calls below and build Solo with its one-shot reviewer through its own API; leave Orchestrator out of the mode question and say it needs `@lwlee2608/pi-subagent`. Never install or swap extensions yourself, and never load two `subagent` tools.

```json
{"action":"start","agent":"worker","lifetime":"retained","cwd":"<slice-worktree>","label":"Slice <n>","model":"<provider/model>","effort":"<effort>","task":"BUILD: <slice brief>"}
{"action":"start","agent":"reviewer","lifetime":"once","cwd":"<slice-worktree>","parentWorkerId":"<worker-id>","model":"<provider/model>","effort":"<effort>","task":"<review brief>"}
{"action":"wait","runIds":["<run-id>"]}
{"action":"reply","questionId":"<question-id>","message":"<answer>"}
{"action":"message","workerId":"<worker-id>","mode":"task","label":"Slice <n> round <r>","message":"FIX: <full report + fix brief; scoped checks only>"}
{"action":"message","workerId":"<worker-id>","mode":"task","label":"Slice <n> verify","message":"VERIFY <sha>: <plan requirement or specific risk that scoped tests miss>. Run the full slow suite on this reviewed commit. Report only; no edits or commits."}
{"action":"recover","workerId":"<worker-id>"}
{"action":"stop","workerId":"<worker-id>"}
```

**Start returns admission, not success.** Keep the returned `workerId` and `runId`, then `wait`. Pass the recorded model and effort on every `start`; an unsupported pick fails instead of falling back.

**You own the worktree.** Create it on the slice branch before starting the worker — `git worktree add -b <plan>-slice-<n> <path> integrate/<plan-name>` — so the worker skips cutting the branch.

**Reviewers run in the slice worktree.** An omitted `cwd` is your checkout on the integration branch, where the reviewer reads pre-PR code. Solo: omit it, your checkout is the slice branch. Pass `--no-sub` to `review-code` — Pi children can't delegate. A `once` reviewer retires itself and keeps its result. Orchestrator: pass the slice worker's ID as `parentWorkerId` so the panel nests its reviewers; Solo: omit it.

**Wait, never poll.** `reason: "timeout"` is not failure — wait again. `reason: "attention"` means any owned worker asked a question, maybe not one you waited on: read `pendingQuestionIds` and `status`, `reply` if the answer is within your authority, else ask the user. `cancelled: true` in place of `message` interrupts the worker; it never licenses a guess. After replying, wait on the same run ID. Finished runs report `runs[].result.outcome`: `completed`, `failed`, or `interrupted`.

**Relay the full review, not the wait text.** Run result text is capped at 4 KiB. Extract the reviewer's final reply from `workers[].sessionFile` in the wait result:

```sh
jq -rs '[.[] | select(.type=="message" and .message.role=="assistant")] | last | .message.content[] | select(.type=="text") | .text' <sessionFile>
```

Empty output or an error blocks the review cycle — never relay the capped text instead.

**Send `FIX` and `VERIFY` to the original worker** as separate `message` tasks. Wait for the worker to be idle first, then wait on each new run ID. A working worker accepts only `mode: "steer"`. A clean first round goes straight to review 2. From round 2 onward, a clean review normally needs no worker message. Send `VERIFY` only for a stated plan requirement or regression risk that scoped tests miss, and only if CI does not cover the reviewed SHA. Never merge on a failed or stale result.

**Final verification belongs to the parent.** Check the full slow suite on the final head before the demo as `SKILL.md` requires. Do not restart a retired slice worker for this step.

**Resume only in the original parent session.** `status` lists its saved workers. A closed one: `recover` reopens it idle and replays nothing, so follow with a `message` task carrying the context it needs; old question IDs stay cancelled. Refused recovery is a blocker — report it; never remove locks, swap models, or adopt another parent's worker. A different parent session: brief a fresh worker, as SKILL.md says.

**Retire before cleanup.** After the merge: `stop` the worker, confirm `processAlive: false`, `git worktree remove <path>`, then delete the slice branch — git refuses to delete a branch checked out in a worktree. A failed stop blocks the removal.
