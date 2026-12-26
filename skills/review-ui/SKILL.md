---
name: review-ui
description: Use when asked to review, critique, or check the look of a screen, component, or UI change, including one the agent just built. Compares each control with its neighbours and reports visual flaws, worst first; never edits code. To improve a whole app, use polish-ui.
user-invocable: true
argument-hint: "[page|component] [--no-sub]"
---

# Review UI

Find what looks wrong before the user does. A UI can pass every functional check and still look unbalanced, so judge the look on its own.

## Rules

1. **Review rendered pixels, not code.** Run the app and take screenshots. Use any browser automation tool you have (Claude in Chrome, Playwright, browser-use). If the app cannot run, say so and stop. Reading CSS does not show how parts look together.

2. **Capture every state.** Default, hover, keyboard focus, open, selected, disabled or locked, loading, error, and long text, where they exist. Include the state the user sees right after opening it. Take each at desktop and phone width, with enough surroundings to show the neighbours. Zoom in on small controls.

3. **Compare each control with its neighbours.** This is the core of the review. Measure in the browser instead of guessing:
   - **Size:** height, text size, and icon size against similar controls in the same group.
   - **Alignment:** left and right edges, baselines, and centres.
   - **Spacing:** gaps inside a group against gaps between groups.
   - **Weight:** borders, fills, and rings. The most important control should draw the eye first.
   - **Consistency:** radius, colour, and hover, focus, and selected styles. Two states must not look the same.

   The nearest neighbours set the scale, not a control elsewhere on the page.

4. **Flag the vibe-coded look.** A low-effort, AI-generated UI looks generic and unprofessional, even when every part is aligned. Report each sign as a flaw, with a specific fix:
   - Purple-blue gradients, glassmorphism, glowing blobs, and heavy shadows.
   - Emoji as icons, or icons from mixed sets.
   - Pills everywhere, or a card around every item.
   - Every section as a centred grid of icon, title, and blurb.
   - Everything at the same size and weight, so nothing leads the eye.
   - Filler copy: buzzwords like "seamless" and "elevate", em dashes, and subtitles that repeat the title.

   The fix must fit this product: its design system, one accent colour, real content, and a clear hierarchy. Never swap one generic style for another. If the sign comes from the design system itself, say so and let the user decide.

5. **Use a fresh reviewer for your own work.** If you built the UI in this session, give a subagent the screenshots, the measurements, and one line on what the screen is for. Leave out your design reasons, because they excuse flaws. Skip this with `--no-sub`, or if there are no subagents, and say that you reviewed your own work.

6. **Look for at least 5 flaws before you call it clean.** This stops an early "looks good". Rate each one honestly, and mark small ones as nits. If fewer are real, say what you compared. Never invent a flaw to reach 5.

7. **Report flaws only.** No praise and no list of passed checks. Do not edit code unless the user asks after the report.

8. **Name what you could not see.** For example, the operating system draws an open native dropdown outside the page, so browser screenshots miss it.

## Report format

Sort by how much a user would notice it, worst first.

```
| # | Flaw | Evidence | Fix | Rating |
|---|------|----------|-----|--------|
| 1 | Dropdown is too heavy for the menu | 40 px high, the button above is 24 px | 32 px, smaller text | Fix |
| 2 | <flaw> | <measured or seen, and in which state> | <one line> | Nit |

Not seen: <states or parts you could not capture>
```

## Common mistakes to watch for

- **Checking function and calling it a visual review.** Text fit, scrolling, and keyboard tests all passed on a menu whose dropdown was plainly too big.
- **Matching the wrong control.** That dropdown copied the height of buttons in another part of the page, not the items around it.
- **Excusing a flaw you saw.** A double focus ring was dismissed as normal focus, but it showed every time the menu opened.
