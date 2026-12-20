# implement-plan-feature on Pi

**Check `subagent` before the mode question.** Only `@lwlee2608/pi-subagent` supports Orchestrator. Check the exact `action` set: `start`, `message`, `wait`, `status`, `stop`, `reply`, `recover`. Without `subagent`, stop and ask the user to install `@lwlee2608/pi-subagent`. For a different tool, explain the requirement, omit Orchestrator and use Solo with its own one-shot reviewer API. Never install, swap or load a second tool.

```json
{"action":"start","agent":"worker","lifetime":"retained","cwd":"<slice-worktree>","label":"Slice <n>","model":"<provider/model>","effort":"<effort>","task":"BUILD: <slice brief>"}
{"action":"start","agent":"reviewer","lifetime":"once","cwd":"<slice-worktree>","parentWorkerId":"<worker-id>","model":"<provider/model>","effort":"<effort>","task":"<review brief>"}
{"action":"wait","runIds":["<run-id>"]}
{"action":"reply","questionId":"<question-id>","message":"<answer>"}
{"action":"message","workerId":"<worker-id>","mode":"task","label":"Slice <n> round <r>","message":"FIX: <full report + fix brief>"}
{"action":"message","workerId":"<worker-id>","mode":"task","label":"Slice <n> verify","message":"VERIFY <sha>: <requirement or risk>. Confirm SHA, run full slow suite, report only."}
{"action":"recover","workerId":"<worker-id>"}
{"action":"stop","workerId":"<worker-id>"}
```

**Start** with the recorded model and effort; unsupported picks fail. Save `workerId` and `runId`. Admission is not completion.

**Orchestrator:** Create the worker's branch and worktree first: `git worktree add -b <plan>-slice-<n> <path> integrate/<plan-name>`. Set both agents' `cwd` there or they read integration code. Nest reviewers under the worker with `parentWorkerId`. In Solo omit both fields. Use `--no-sub`; Pi children can't delegate. One-shot reviewers retire automatically.

**Wait, never poll.** On `timeout`, wait again. On `attention`, check `pendingQuestionIds` and `status` across all workers. Reply within your authority or ask the user. Replace `message` with `cancelled: true` to interrupt, never to guess. Resume the same wait. Check `runs[].result.outcome` for `completed`, `failed` or `interrupted`.

**Relay the full review, not the wait text.** Run result text is capped at 4 KiB. Extract the reviewer's final reply from `workers[].sessionFile` in the wait result:

```sh
jq -rs '[.[] | select(.type=="message" and .message.role=="assistant")] | last | .message.content[] | select(.type=="text") | .text' <sessionFile>
```

Empty output or an error blocks the review cycle — never relay the capped text instead.

**Message the original idle worker** separately for `FIX` and any required `VERIFY`. Wait on each new run ID. Busy workers accept only `mode: "steer"`. The parent handles final verification.

**Resume:** In the original parent, use `status`, then `recover` for a closed worker. Send context via `message`: recovery replays nothing and old questions stay cancelled. If refused, stop and report it. Never remove locks, switch models or adopt another parent's worker. In a new parent, brief a fresh worker.

**After merge:** `stop`, confirm `processAlive: false`, then `git worktree remove <path>` before branch deletion. If `stop` fails, leave the worktree intact.
