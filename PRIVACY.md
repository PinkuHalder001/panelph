# Privacy — Your figures never leave your computer

PanelpH is built for **unpublished research data**. Privacy is not a setting in
PanelpH — it is the architecture.

## The short version

**Your figures never leave your computer.** Everything you add, paste, crop,
recolour, label and export is processed locally by your own browser, on your
own machine. There is **no server, no upload, no account, no analytics and no
tracking**. PanelpH has nowhere to send your data.

## How it works

- **100% local processing.** PanelpH is a single self-contained HTML file.
  Its code contains no network-request functions at all (no `fetch`, no
  `XMLHttpRequest`, no WebSockets, no beacons) and loads **no external code,
  fonts, libraries or CDN content**. Everything needed is inside the one file.
- **Works fully offline.** Download `panelph.html` once and use it forever with
  the internet disconnected — ideal for cautious labs, clean rooms and
  air-gapped computers.
- **The web version is equally private.** If you open PanelpH from a website
  (for example GitHub Pages), the host only delivers the *empty tool* to your
  browser, like handing you a blank sheet of paper. Your panels, labels and
  exports are created locally afterwards and are never transmitted back.
- **Open source and inspectable.** PanelpH is free software under the MIT
  licence. You, your PI, or your institute's IT security team can read every
  line of the single file and confirm there is no upload code to find.
- **Remote images are blocked.** If pasted content only *links* to an image on
  the web, PanelpH refuses to fetch it. Copy the image itself instead. Nothing
  in PanelpH ever reaches out to the network for your content, and project or
  autosave files pointing at remote image URLs are likewise ignored.

## What PanelpH stores, and where

Only in **your own browser's local storage, on your own computer** — never
uploaded and never synced by PanelpH:

- an autosave of your current figure (only when images are small enough),
- your custom colours,
- your favourite templates,
- your export preferences (format, dpi, file name).

Exported figures (TIFF/PNG/JPEG/PDF) and project files (`.panelph.json`) are
saved by your browser to the folder **you** choose. PanelpH cannot see, copy
or share them afterwards.

## How to clear saved data

- **Autosaved figure:** open **? Help** in PanelpH and click
  **Clear saved work**.
- **Custom colours:** open the 🎨 colour picker and click
  **Clear custom colours**.
- **Everything:** clear this site's data in your browser settings. That
  removes the autosave, custom colours, favourites and export preferences.

## Verify it yourself (30 seconds)

1. **Turn off Wi-Fi.** Open PanelpH, disconnect from the network, load a
   template, add your panels and export a TIFF. Everything still works,
   because nothing was ever being sent.
2. **Watch the Network tab.** Open your browser's developer tools, go to the
   Network tab, reload PanelpH and use it. After the page itself loads, there
   are no requests carrying your data — no uploads, no beacons, no analytics.
3. **Read the file.** PanelpH is one HTML file. Search it for network
   functions: there are none.

## Honest limits

PanelpH cannot control your browser extensions, your operating system, or what
you do with exported files after saving them — those are outside any web
tool's reach. If you open the web version, the hosting provider necessarily
serves you the page itself, as with any website. Within PanelpH, your data
stays on your computer.

---

*PanelpH — companion to ChromapH. Created by Pinku Halder · MIT licence ·
Free for every researcher.*
