# PanelpH <img src="assets/logo.svg" align="right" height="150" alt="PanelpH logo" />

<!-- badges: start -->
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Lifecycle: experimental](https://img.shields.io/badge/lifecycle-experimental-orange.svg)](https://lifecycle.r-lib.org/articles/stages.html#experimental)
[![Privacy: 100% local](https://img.shields.io/badge/privacy-100%25%20local-brightgreen.svg)](PRIVACY.md)
[![No install](https://img.shields.io/badge/install-none-blue.svg)](#quick-start)
[![Installable PWA](https://img.shields.io/badge/PWA-installable%20app-0B132B.svg)](#install-as-an-app-windows--mac--optional)
<!-- badges: end -->

**PanelpH** (*panel* + **pH**) — publication panels for bioinformaticians and
life-science researchers.

> ## 🔒 Your figures never leave your computer.
> PanelpH is a free, single-file, offline figure-panel assembler. No server,
> no upload, no account, no analytics, no tracking. Open it, paste your
> panels, arrange, label, export — everything happens locally in your browser.

![PanelpH — publication panels](assets/banner.png)

![Real screenshot of PanelpH canvas with a multi-panel figure](assets/panelph-panels.png)
*Real screenshot: a multi-panel figure on the PanelpH canvas, with panel thumbnails, effective-dpi readouts, replace/crop controls and divider grips for resizing each panel.*

## 🖼️ Inside PanelpH

![Real screenshot of PanelpH main interface with journal size and docked editing bars](assets/interface-main.png)
*Real screenshot — main interface: journal & figure size (Nature 183×150 mm), upload/paste, docked editing bars that never cover the figure, font/B/I/U and custom colours, equal spacing/grid, panel tools and colourblind preview.*

![Real screenshot of PanelpH omics templates and layout section](assets/interface-templates.png)
*Real screenshot — omics example panels and prebuilt multi-panel templates: the actual figure is shown on every card (Nature, Immunity, Developmental Cell…), with portrait/landscape badges and exact mm sizes, beside the layout grids.*

Arranging multi-panel figures in PowerPoint or Illustrator is slow, costly,
and journals reject figures with the wrong size, fonts or resolution.
PanelpH gives every researcher — including those who cannot afford costly
software — journal-ready assembly in minutes.

**👉 Use it now (no install): https://PinkuHalder001.github.io/panelph/**
*(link goes live when GitHub Pages is enabled — see PUBLISH_CHECKLIST.md)*

Or download the single file [`panelph.html`](panelph.html) and open it in
Chrome/Edge. It works fully offline, forever. You can also
[install PanelpH as an app](#install-as-an-app-windows--mac--optional)
(Windows/Mac) from the web version — free, no app store, no admin rights.

![Synthetic sample figures made with PanelpH templates](assets/sample-figures.png)
*Synthetic demo figures (not real data), rendered from PanelpH templates.*

## ✨ Features

- 📰 **33 journal presets** — Nature family, Science, Cell Press, The Lancet,
  NEJM, JAMA, BMJ, PNAS, eLife, PLOS, Genome Biology, NAR, Bioinformatics
  and more: single/double column widths, max-height guidance, journal label
  styles (Nature lowercase a b c, Cell CAPITALS, Science bold capitals…)
- 🧩 **43 prebuilt templates** — transcriptomics, genomics, proteomics,
  metagenomics, multiomics, single-cell & spatial, clinical; portrait and
  landscape, with the actual figure shown on every template card
- 📋 **Copy-paste from anywhere** — PowerPoint, Excel, Word, browser,
  screenshots (Ctrl/Cmd+V); drag-drop and upload too
- 🖼️ **Free placement & free crop** — place every image anywhere on the
  canvas, in any layout; crop with draggable handles, per panel
- ✂️ **Remove background** locally (edge flood-fill), only when you want it —
  plain upload is separate
- 🏷️ **Editable labels, captions, title and text** — font family, size (pt),
  **bold / italic / underline**, colours with saved custom colours
- ⬟ **14 shapes**, arrows, brackets, scale bars (with µm calibration)
- ⇔ **Equal horizontal/vertical spacing**, separate gap sliders (mm),
  alignment grid with snap-to-grid, align & distribute
- 👁️ **Colourblind preview** of the whole figure (deuteranopia, protanopia,
  tritanopia) — preview only, never exported
- ⚠️ **Warnings that help** — highlight the exact control to change with a
  one-click quick fix; effective-dpi readout warns when a pasted image is
  too low-resolution for its placed size
- ✅ **Journal submission checklist** with one-click fixes
- 💾 **Project files** (`.panelph.json`) — reopen a figure weeks later when
  reviewers ask for changes; legend builder for the manuscript
- 🖨️ **Export TIFF / PNG / JPEG / PDF at 300 / 600 / 1200 dpi**, exact
  journal millimetre size, DPI metadata embedded; batch export included
- ↩️ **Undo/redo**, autosave in your own browser, keyboard shortcuts
- 🔒 **100% private & offline** — see [PRIVACY.md](PRIVACY.md)

![All 43 PanelpH templates](assets/templates-43.png)

## 🚀 Quick start

1. Open **https://PinkuHalder001.github.io/panelph/** — or download
   `panelph.html` and open it in Chrome/Edge (works offline).
2. Pick a journal preset and a template — or start from a blank canvas.
3. Paste (Ctrl/Cmd+V), drop or upload your panels. Replace template panels
   with your own images; layout, labels and captions are preserved.
4. Drag images freely, crop, label, add text/shapes, equalise spacing.
5. Check the submission checklist, then **Export** TIFF/PNG/JPEG/PDF at
   300/600/1200 dpi and choose where to save.

## 📲 Install as an app (Windows / Mac — optional)

PanelpH is an **installable web app (PWA)** — the best free, trusted route
to a desktop app, with no `.exe`/`.dmg` download, no installer warnings and
no code-signing costs. Installed, it gets its own icon and window, opens
offline, and updates automatically when you are online. Your figures still
never leave your computer: the service worker caches only the empty tool
(app shell), never your data.

- **Windows (Chrome/Edge):** open https://PinkuHalder001.github.io/panelph/
  → click **⬇ Install PanelpH app** in the header (or the install icon in
  the address bar / ⋯ menu → *Apps → Install PanelpH*) → **Install**.
  PanelpH appears in the Start menu / desktop like any app.
- **Mac (Chrome/Edge):** open the same link → **⬇ Install PanelpH app**
  (or ⋯ menu → *Save and share / Apps → Install PanelpH*) → **Install**.
  PanelpH appears in Launchpad / Applications.
- **Mac/iPhone/iPad (Safari):** open the link → Share → *Add to Dock*
  (Mac) / *Add to Home Screen* (iOS).
- **No install at all:** the single downloaded `panelph.html` keeps working
  alone, fully offline — PWA features simply stay absent on `file://`.

*Why no `.exe`/`.dmg` yet?* Native installers trigger Windows SmartScreen /
macOS Gatekeeper “unidentified developer” warnings unless signed and
notarised (paid certificates, e.g. Apple Developer Program), and every
update needs rebuilding for both platforms. The PWA gives researchers the
same icon-and-offline experience free and trusted. A native Tauri build
(`.exe`/`.dmg`) remains a possible v1.1 if users ask for it.

## 📰 Journal presets & templates

| Family | Presets include | Typical widths* |
|---|---|---|
| Nature | Nature, Nature Methods/Genetics/Medicine/Communications/Biotechnology/Immunology/Microbiology/Protocols | 89 / 183 mm |
| Science | Science, Science Advances | 55 / 183 mm |
| Cell Press | Cell, Cell Reports, Immunity, Molecular Cell, Developmental Cell, Cancer Cell, Neuron | 85 / 114 / 174 mm |
| Clinical | The Lancet, Lancet Oncology, NEJM, JAMA, JAMA Oncology, BMJ, Gut, Hepatology | 85–170 mm |
| Others | PNAS, eLife, PLOS Biology, Genome Biology, Nucleic Acids Research, Bioinformatics, Custom | varies |

\* Widths/label styles are guidance curated from journal figure guidelines;
always check your target journal's current instructions before submission.
Some journals (e.g. Lancet/NEJM) redraw figures in-house — exact widths are
not published, so those presets are labelled guidance.

Templates: 43 synthetic, original layouts (landscape + portrait) across
transcriptomics, genomics, proteomics, metagenomics, multiomics,
single-cell & spatial and clinical research. No published figure is copied.

## 🔒 Privacy

**Your figures never leave your computer.** PanelpH is one self-contained
HTML file (~550 KB) with no figure-data network code and no external libraries,
fonts or CDN content. The web version only delivers the empty tool; your
data is processed locally and never transmitted. Verify it yourself: turn
off Wi-Fi and export — everything still works. (The optional installed-app
service worker caches only the empty tool so it opens offline; it never
sees or stores your figures.) Full details:
[PRIVACY.md](PRIVACY.md).

## ⚠️ Honest limitations

- **PDF panel import** extracts embedded raster images; vector-only
  R/Python PDFs cannot be rendered faithfully by one offline file — export
  those panels as 600 dpi PNG/TIFF/SVG instead. PanelpH tells you plainly.
- **PowerPoint paste quality** is limited by PowerPoint's clipboard
  resolution (~96–150 dpi at slide size). PanelpH shows effective dpi and
  warns below ~300; for sharp 600 dpi, use *Save as Picture* or a high-res
  file from the source.
- **PDF export** embeds the rendered figure at exact page size (image PDF,
  not vector text).
- Browser support: Chrome/Edge recommended (save dialog, clipboard);
  Safari/Firefox work with download-folder saving. TIFF import depends on
  the browser. Fonts render if available on your system, with fallbacks.

## 🧬 The pH family

- **[ChromapH](https://github.com/PinkuHalder001/chromaph)** colours your
  figures — 150 publication colour palettes for R/ggplot2.
- **PanelpH** assembles them.
- A dedicated Graphical Abstract builder is planned as a separate tool.

## 📖 How to cite

> Halder, P. (2026). *PanelpH: Publication Panels for Bioinformatics and
> High-Impact Journals* (Version 1.0.0) [Computer software].
> https://github.com/PinkuHalder001/panelph

See [CITATION.cff](CITATION.cff) — GitHub's "Cite this repository" button
uses it automatically.

## 👤 Author

**Pinku Halder** — life-science researcher (bioinformatics), Strasbourg, France.
Maintainer email: pinkuhaldericm@gmail.com

## 🤝 Contributing & support

Bug reports and feature requests: please use
[GitHub Issues](https://github.com/PinkuHalder001/panelph/issues) with your
browser, steps to reproduce, and (only if safe) a screenshot — never attach
unpublished data. See [CONTRIBUTING.md](CONTRIBUTING.md) and
[CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md).

## 📄 Licence

MIT — free for every researcher. See [LICENSE](LICENSE).

## ⚠️ Disclaimer

PanelpH is a figure-assembly aid provided as-is under the MIT licence,
without warranty. Journal presets are guidance, not a guarantee of
acceptance; always check the target journal's current figure guidelines,
and verify final size, fonts, resolution and data integrity before
submission. PanelpH is not affiliated with or endorsed by Nature, Science,
Cell Press, The Lancet, NEJM, GraphPad Prism or any journal/publisher;
journal names are used only to describe preset sizes/styles. Sample/template
figures are synthetic and contain no real research data. You are responsible
for the scientific content and integrity of your figures.
