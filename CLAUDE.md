# GTA Toolbox

A public GitHub Pages site: https://gtatoolbox.github.io/ (repo `gtatoolbox/gtatoolbox.github.io`, served from the root of `main`). No framework and no build step.

## Layout

- `index.html`: the GTA VI Xbox controls page. HTML, CSS, JavaScript and the Inter font are all in this file. It must work both when double-clicked and when hosted.
- `reference/`: the original design export. Local only, ignored by git. Never commit it.
- Future tools go in their own folders, such as `some-tool/index.html`.

## How index.html works

- Each control has an ID (`LT`, `DU`, `RSC`...). Its card, line and controller button share it as `data-id`, so they highlight together.
- Mode and theme are classes on `<html>`: `m-foot`, `s-foot`, `dk` and so on.
- Desktop is a fixed 1840x920 layout scaled to fit. The phone layout's media query must match `NARROW` in the script.
- Check visual changes in light and dark, in every mode, and at phone size.

## Rules

- Don't add or correct game controls from memory. Ask the owner.
- Keep the "unofficial, not affiliated" disclaimer on the page and in the README.
- Edit the local files so the owner can refresh and look. Commit and push only when the owner says so.
- Commit with the GitHub noreply address set in this repo's git config. Keep personal info out of files and commits.

## Publishing

When the owner approves: commit, then `git push`. Pages updates from `main` within a few minutes. Check the live site afterwards.
