# Compare pages

Users cannot judge UI changes from words, or many findings at once. So show one finding at a time, with each option built and rendered.

1. **Build each option in a throwaway git worktree.** Screenshot it with the same data, at the compare detail the user picked. Shoot every page or tab the finding touches, at desktop and mobile widths.

2. **Put the shots on one HTML viewer page outside the repo, and open it.** Show one shot at a time, at full width. Add a header with:
   - One button per option and one for "Before". Label each with the question's letter, like "A: Compact grid". Select the recommended option first.
   - A page selector, if the finding touches more than one page or tab.
   - Toggles for Mobile and Callouts.

   Show the selected option's name in large text above the shot. Use the same crop and scale for all shots.

3. **Shoot each view twice, with and without callouts.** Before the callout shot, inject arrows with short callouts at each changed spot, like "← title now lines up with content". On the before shot, point at the problem. Outline only what changed. Never commit these.
