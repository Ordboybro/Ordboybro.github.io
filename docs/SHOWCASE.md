# Emoji Drops — showcase

## Live demo

**[Open Emoji Drops](https://ordboybro.github.io/)**

GitHub Pages hosts the interactive frontend. Publication and release verification are separate: successful deployment does not establish that the configured live backend is reachable or that the full quality gate passes.

## Visual QA

The release workflow captures browser screenshots for the current visual-regression pass.

**[Browse QA workflow runs](https://github.com/Ordboybro/Ordboybro.github.io/actions/workflows/static-qa.yml)**

Select a run for the relevant commit. When available, screenshots are stored in the `emoji-drops-visual-qa-<run_id>` artifact. Artifacts expire according to workflow retention settings. A failed or skipped required check is not release acceptance.

## What to inspect in the demo

- Cases and the case-opening flow
- Upgrade interaction and result state
- Market empty/populated states
- Profile and Inventory
- Live Drops
- Responsive mobile and landscape layouts
- Keyboard focus and reduced-motion behavior

This page intentionally links to the live product and CI-generated evidence instead of keeping stale screenshots in the repository.
