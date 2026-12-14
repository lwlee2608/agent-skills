# Compare pages

Users cannot judge UI changes from words, or many findings at once. So show one finding at a time, with each option built and rendered.

1. **Build each option in a throwaway git worktree.** Screenshot it with the same data, at the compare detail the user picked.

2. **Put the shots on an HTML compare page outside the repo, and open it.**
   - Label each image in large text: "Before", "A: header centered (recommended)". Use the question's letters.
   - Before each shot, inject arrows with short callouts at each changed spot, like "← title now lines up with content". On the before shot, point at the problem. Outline only what changed. Never commit these.
   - Use the same crop and scale for all images.
