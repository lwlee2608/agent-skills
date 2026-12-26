---
name: review-ui
description: Use when asked to review, critique, or check the look of a screen, component, or UI change, including one the agent just built. Reports visual flaws, worst first; never edits code. To improve a whole app, use polish-ui.
user-invocable: true
argument-hint: "[page|component] [--no-sub]"
---

# Review UI

Find what looks wrong before the user does. A UI can pass every functional check and still look bad, so judge the look on its own. Be picky: judge it as a senior product designer would before launch.

## Rules

1. **Review rendered pixels, not code.** Run the app and take screenshots with any browser automation tool you have (Claude in Chrome, Playwright, browser-use). If the app cannot run, say so and stop.

2. **Capture every state that exists.** Default, just opened, hover, keyboard focus, selected, disabled, loading, error, and long text. Use desktop and phone width. Show the neighbours, and zoom in on small controls.

3. **Compare each control with its nearest neighbours.** This is the core of the review. They set the scale, not a control elsewhere on the page. Measure in the browser instead of guessing:
   - **Size:** height, text, and icons.
   - **Alignment:** edges, baselines, and centres.
   - **Spacing:** gaps inside a group against gaps between groups.
   - **Weight:** borders, fills, and rings. The most important control should draw the eye first.
   - **Consistency:** radius, colour, and state styles. Two states must not look the same.

4. **Flag the vibe-coded look.** Low-effort, AI-generated UI looks generic and unprofessional, even when every part is aligned. Signs:
   - Glassmorphism, glowing blobs, and heavy shadows.
   - Emoji as icons, or icons from mixed sets.
   - Pills everywhere, or a card around every item.
   - Every section as a centred grid of icon, title, and blurb.
   - Filler copy: buzzwords like "seamless", em dashes, and subtitles that repeat the title.

   Suggest a fix that fits this product, not another generic style. If the sign comes from the design system, say so and let the user decide.

5. **Use a fresh reviewer for your own work.** If you built the UI in this session, give a subagent the screenshots, the measurements, and one line on what the screen is for. Leave out your design reasons, because they excuse flaws. With `--no-sub` or no subagents, review it yourself and say so.

6. **Look for at least 5 flaws before you call it clean.** This stops an early "looks good". Do not dismiss a flaw as normal browser behaviour, such as a double focus ring. If fewer are real, say what you compared. Never invent one to reach 5.

7. **Report flaws only.** No praise and no list of passed checks. Do not edit code unless the user asks after the report.

## Report format

Sort by how much a user would notice it, worst first.

```
| # | Flaw | Evidence | Fix | Rating |
|---|------|----------|-----|--------|
| 1 | Dropdown is too heavy for the menu | 40 px high, the button above is 24 px | 32 px, smaller text | Fix |
| 2 | <flaw> | <measured or seen, and in which state> | <one line> | Nit |

Not seen: <what you could not capture, such as an open native dropdown>
```
