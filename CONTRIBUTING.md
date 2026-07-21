# Contributing to ProfileForge

Thanks for your interest in improving ProfileForge! This is a single-file,
zero-dependency project, so contributing is refreshingly simple.

## Getting started

1. Fork the repo and clone your fork.
2. Open `index.html` directly in your browser — there is no build step.
3. Make your change and refresh the page to see it.

## Good first contributions

- **New tech badges** — add entries to the `SKILLS` array and matching
  `SLUG` values in `index.html`.
- **New widgets** — wire up another stats/graph widget behind a checkbox.
- **Themes** — expose the widget `theme=` parameter as a dropdown.
- **Accessibility** — improve labels, focus states, and contrast.

## Guidelines

- Keep it dependency-free: no frameworks, no build tooling.
- Match the existing code style (2-space indent, plain ES6).
- Test in at least one Chromium and one Firefox-based browser.
- One focused change per pull request.

## Reporting bugs

Open an issue with steps to reproduce, your browser/OS, and a screenshot if
the problem is visual. Thanks for helping make ProfileForge better!
