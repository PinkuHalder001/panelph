# Contributing to PanelpH

Thank you for helping make publication figures free and private for every
researcher.

## Reporting bugs
Use GitHub Issues (Bug report template). Include browser + version, operating
system, steps to reproduce, expected vs actual behaviour, and a screenshot
**only if it contains no unpublished data** — synthetic/demo panels are ideal.

## Suggesting features
Use the Feature request template. Explain the researcher workflow it helps.

## Code contributions
PanelpH is intentionally **one self-contained HTML file** (`index.html` /
`panelph.html`): no build step, no CDN, no external libraries, no network
requests — privacy depends on it. Please keep it that way:
- vanilla HTML/CSS/JavaScript only;
- no `fetch`/XHR/WebSocket/analytics/external fonts or scripts;
- controls docked above/around the canvas — never covering the figure;
- every change undoable where it alters the figure;
- update the in-app guide when behaviour changes;
- test export (TIFF/PNG/JPEG/PDF, 300/600/1200 dpi) before submitting.

Small, focused pull requests are easiest to review. By contributing you agree
your contribution is licensed under the MIT licence.
