---
name: msg-cc-session
description: Use when the user asks to send or report a message to another Claude Code session, named by session ID (UUID), session name, or "the latest session in <dir>". Works from Claude Code and from other harnesses such as pi.
user-invocable: true
---

# Message a Claude Code Session

Claude Code's `SendMessage` takes a session name, not a UUID or a directory. Other harnesses have no `SendMessage` at all.

## Rules

1. **Find the target in `~/.claude/sessions/*.json`.** Each running Claude Code session has one file with `sessionId`, `name`, `cwd`, `tmux`, `pid` and `startedAt`. Match the UUID, the name, or the `cwd` (resolve symlinks in the user's dir first; for "latest", take the newest `startedAt`). Skip files whose `pid` no longer runs, and skip your own session. Ask the user if nothing matches or several do.

2. **From Claude Code, send with `SendMessage` to the `name`.** Do not call the peer remote while it is in this list.

3. **From another harness, type into the target's tmux pane.** The pane ID is the part of `tmux` after the dot (`0:@5.%60` → `%60`). Send the text on one line, then send `Enter` as a separate `tmux send-keys` call. Start the text with who sent it, because it arrives as user input.
