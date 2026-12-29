# agent-skills

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Skills](https://img.shields.io/badge/Skills-26-blue.svg)]()

Reusable AI agent skills for Claude Code, OpenCode, and other skills-compatible agents.

## Install

```bash
npx skills add lwlee2608/agent-skills
```

## Supported agents

- Claude Code
- OpenCode
- Other agents that support the `skills` ecosystem

## Included skills

Repository layout: `skills/<skill-name>/SKILL.md`

### prefer-make

Prefer `make` targets over raw Go commands in repositories that use a `Makefile`.

- Uses `make build`, `make test`, `make lint`, `make run`, and `make fmt` when available.
- Falls back to raw `go` commands only when no relevant `make` target exists.
- Recommended when you want consistent local and CI behavior.

### gh-create-pr

Create GitHub PRs with short, feature-focused descriptions.

- Produces a `## Summary` section only — no test plan or co-author lines.
- Bullet points proportional to PR size.
- Uses imperative mood for titles.

### merge-pr

Merge a GitHub PR, close the issues it fixes, and delete its branch.

- Merges with a merge commit (not squash) and deletes the branch.
- Closes linked issues GitHub left open (e.g. PR into a non-default branch).
- Merges only when checks pass or are skipped.
- Asks before merging a stack, and moves stacked PRs to the new base before deleting the branch.

### create-skill

Guide the creation of new SKILL.md files that meet quality standards.

- Covers naming, descriptions, rule structure, verification procedures, and common mistakes.
- Includes a 7-point self-review checklist for validating newly created skills.
- Enforces conciseness (under 4KB) and single-responsibility scope.

### ascii-diagram

Validate and fix alignment issues in ASCII diagrams written to files (docs, README, code comments). Not for inline chat diagrams.

- Redraws diagrams from scratch with correct padding and border widths.
- Supports both plain ASCII (`+`, `-`, `|`) and Unicode box-drawing characters.
- Validates alignment with a quick `awk` one-liner after redrawing.

### writing-markdown-documents

Write markdown files that read well in a terminal and a browser.

- Limits each table line to 120 characters; shortens cells or converts wide tables to lists.
- Keeps diagrams in code fences with columns checked by a script.

### whiteboard-explain

Explain technical concepts the way an engineer would at a whiteboard.

- Writes in ASD-STE100 Simplified Technical English: active voice, simple tenses, one word per meaning.
- Analogy before jargon; short sentences capped at 20 words.
- Pairs the explanation with a small diagram whenever it adds clarity.
- One concept per response, no preamble or recap.

### writing-system-prompts

Apply prompt-engineering and prompt-caching best practices when authoring LLM system prompts.

- Orders content static-first, dynamic-last so cache prefixes stay reusable.
- Marks explicit cache breakpoints and keeps churning content (timestamps, IDs, history) below them.
- Uses structural delimiters and literal, scoped instructions instead of ALL-CAPS shouting.

### handoff

Condense the current conversation into a handoff document for another agent to pick up.

- Writes a summary to `/tmp` with a "Suggested skills" section.
- References existing artifacts (PRDs, ADRs, commits) by path or URL rather than duplicating them.
- Redacts API keys, passwords, and other sensitive information.

### whoami

Show this session's ID so another agent session can find or message it.

- Reads `CLAUDE_CODE_SESSION_ID` (Claude Code) or `PI_SESSION_ID` (pi).
- OpenCode has no session-ID env var, so it takes the newest session for the current directory.
- Prints harness, session ID, working directory, git branch, PID, transcript path, and resume command.

### msg-cc-session

Send a message to another Claude Code session by session ID, `/rename` name, or "the latest session in <dir>". Uses `SendMessage` from Claude Code and tmux from other harnesses such as pi.

### retro

Review a Claude Code or pi session transcript and report how well it ran.

- Defaults to the current session; takes a session ID or transcript path.
- Condenses the transcript to a timeline instead of reading megabytes of raw output.
- Times each phase: understanding, implementing, testing, reviewing, and user wait.
- Flags slow suites (Playwright, e2e, integration, CI) rerun with nothing changed, tool-call errors by cause, and skill inefficiencies.
- Reports only — suggests the file and one-line change, never edits.

### trim-comments

Remove comment noise from code at two levels.

- **normal** (default) shortens verbose comments while keeping their meaning.
- **aggressive** deletes comments that merely restate the code.
- Always preserves "why"/workaround comments, TODO/FIXME, license headers, and linter directives.

### review-code

Review a local diff, a GitHub PR, or a whole codebase and report findings.

- Target is passed as an argument: `diff` (default), `pr <number>`, `<base>...<head>`, `all`, or a path.
- For a diff or PR, reads the PR description first, then reports missing claimed behavior and unrelated changes.
- Each finding gets a severity, a likelihood, a worth-fixing verdict, and a high-level fix.
- Reports only — never edits code.
- Runs in a subagent by default; `--no-sub` reviews inline; `-2o` adds a second opinion.

### review-loop

Review, fix, and re-review until nothing worth fixing is left.

- Runs `review-code` in a fresh subagent every round and fixes what it rates worth fixing.
- Runs up to 7 rounds. Round 7 is review-only.
- Commits each fix by default, or once at the end with `--commit end`.

### second-opinion

Get a second-opinion review from another agent: `pi`, or Claude Code when already running inside pi.

- Runs a fresh headless session (`pi -p` / `claude -p`) on the reviewer's default model, or one you name.
- Triggered by `review-code -2o`, which runs it in the background alongside its own review.
- Delegates the rubric to the `review-code` skill rather than duplicating it.
- Read-only: edit and write tools are excluded; the review is relayed verbatim.

### linear-issues

Read, create, update, and comment on Linear issues through the Linear MCP server.

- Routes everything through `mcp__linear__*` tools — never the web UI or raw GraphQL.
- Resolves team/state/label/assignee names to IDs before writing.
- Keeps ticket comments to 1–3 sentences: outcome first, link the PR, no filler.
- Leaves PR-linked issues alone — the GitHub integration moves them to Done on merge.

### plan-feature

Plan a feature with decisions to settle as a single markdown plan, in a file under `plans/` or a GitHub issue.

- Asks where the plan lives, recommending an issue for a small feature and a file for a bigger one.
- Settles every open decision first, asking the user in batches of up to four questions.
- Reads the codebase to answer what it can, so it never asks what it could look up.
- Cuts the work into as few slices as it needs, each one a vertical cut you can prove works — never a backend slice followed by a frontend slice.
- Every slice carries a verify line and unchecked task boxes.
- Plans only — never implements.

### build-feature

Build one feature end to end from a description, without a plan file.

- Spawns one worker subagent that builds on `feat/<slug>`, verifies, opens a PR to `main`, and fixes review findings.
- Reviews in two or three rounds, each in a fresh subagent; runs slow checks only where the change is.
- Merges with a merge commit once checks and CI pass.
- Asks first if given a plan file, since that flow moved to `implement-plan-feature`.

### implement-plan-feature

Implement a sliced plan from a file or GitHub issue one slice at a time, one PR per slice.

- Builds only the slice's tasks, ticks its boxes, and proves the slice's verify line before opening the PR.
- Reviews each PR at least twice, then until clean. Round 7 is review-only. Asks for decisions, not for more rounds.
- Fixes only findings the review rates worth fixing, and says which it skipped.
- Merges with a merge commit once verification passes and CI is green, then starts the next slice.
- Demos the whole feature after the last slice, asking the user how they want it shown, then leaves the final merge to `main` to them.

### generate-media

Generate or edit one image or video through a provider API — OpenRouter today, one file per provider under `providers/`.

- Picks the cheapest model that fits by querying `/api/v1/models`, never a hardcoded list.
- Quotes the model and rough cost before spending, and waits when the call is not cheap.
- Drafts video cheap before paying for the final — Seedance 2.0 Mini at 480p costs ~5% of a Kling clip.
- Saves outside the repo to `~/.cache/generate-media/` and reports the real `usage.cost` from the response.
- Needs `OPENROUTER_API_KEY` only. No scripts, no dependencies.

### codebase-design

Shared vocabulary and principles for designing deep modules — a lot of behaviour behind a small interface.

- Glossary of exact terms: module, interface, implementation, depth, seam, adapter, leverage, locality.
- The deletion test, seam discipline, and designing interfaces for testability.
- `DEEPENING.md` classifies dependencies (in-process, local-substitutable, remote-owned, true external) and picks the testing strategy.
- `DESIGN-IT-TWICE.md` fans out parallel sub-agents to design the same interface several radically different ways, then compares them.
- Adapted from [mattpocock/skills](https://github.com/mattpocock/skills/tree/main/skills/engineering/codebase-design).

### drafting-messages

Draft a message for the user to send to another person, ready to copy and paste.

- Writes plain text, never `>` blockquotes, so the bars do not get copied.
- Uses short, full sentences instead of a terse reply style.

### polish-ui

Improve an existing app's UI/UX without rewriting it.

- Asks what to improve: UI, UX, aesthetic, or all.
- Asks which pages, using routes found in the code.
- Asks whether to use fake data (default) or a real record.
- Screenshots the running app at desktop and mobile widths.
- Per finding, renders each option as a real change side by side, then asks, its pick first.
- Applies only picked fixes, reusing the design system.
- Avoids the AI-generated look (cheap, generic, low effort) and aims for premium: no em dashes, no hero title punctuation, no buzzwords, no pills everywhere.
- Shows before and after.

### review-ui

Critique the look of a screen or component and report flaws, worst first.

- Compares each control with its neighbours: size, alignment, spacing, weight, and consistency.
- Captures every state, including hover, focus, and phone width.
- Flags the vibe-coded look: generic, low-effort, AI-generated design.
- Uses a fresh subagent when the agent built the UI itself; `--no-sub` reviews inline.
- Reports only — never edits code.

### afk

Work toward a goal without asking the user, for when the user is away.

- Makes every decision itself and logs each one to `~/.agents/afk/`.
- Commits each decision separately so the user can revert one choice.
- Never deletes or modifies a production database; prepares the change and marks it blocked.
- Reports decisions to revisit and blocked items at the end.

## Why trust these skills

- Small and auditable: each skill is plain text in `skills/*/SKILL.md`.
- Narrow scope: each skill handles one workflow only.
- Easy to review before install: inspect this repo and each skill definition directly.

## Security note

Always review third-party skills before installing. See <https://skills.sh/docs> for ecosystem and telemetry details.
