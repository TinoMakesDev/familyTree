markdown
# 🌳 Family Tree & Album Builder

A private, offline, single-file web app for building a family tree and
polaroid-style photo albums — your data never leaves your computer.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Single file](https://img.shields.io/badge/single%20file-1%20HTML-brightgreen)]()
[![No dependencies](https://img.shields.io/badge/dependencies-none-brightgreen)]()
[![Offline](https://img.shields.io/badge/offline-100%25-brightgreen)]()

> **Live demo:** <https://tinomakesdev.github.io/familyTree/>

![Family tree canvas](images/01-tree-canvas.png)

<p align="center">
  <img src="images/02-drag-to-connect.png" alt="Drag-to-connect between two cards" width="49%">
  <img src="images/04-export-image-dialog.png" alt="Export image dialog" width="49%">
</p>

---

## Why this project

- **Privacy first** — no servers, no accounts, no tracking, no analytics.
- **Works offline** — after the first load it needs no internet, and it also
  runs straight from a local file.
- **One portable file** — a single `Family_Tree.html`; no installer, no build
  step, no `npm install`, no dependencies. Export a readable `.txt` backup and
  import it on any machine.

---

## Features

### 🌳 Tree

- Infinite canvas in every direction; tested with 500+ cards. Drag & drop cards,
  pan by dragging empty space, zoom with wheel or buttons.
- **➕ Add person** is always visible; **✎ Edit** enables moving, deleting,
  photo tools and linking.
- **Drag-to-connect** — grab the ● handle on a card and drop it on another;
  valid targets glow green, impossible ones turn red, then choose
  *spouses / parent / child*. Cycles are impossible and bad links are refused
  with a short toast.
- **Safe link removal** — click a connection line in Edit mode or use the
  *Existing connections* list in the 🔗 dialog.
- **🏷 Branches** — organize people by family line with their own name and
  color. Cards hold name, dates, `Label: value` details, `**bold**` /
  `*italic*` / `# heading` formatting and a fact box.

### 📷 Album

- Polaroid-style collages on an infinite canvas: add frames, drag photos
  between them, resize and rotate 90°; a pinned `+ Photo / + Frame / Edit`
  toolbar stays visible while scrolling.
- Auto-captions from card names (by file name or photo signature); manual
  captions override; any photo can be re-cropped later without touching the
  original file.

### 🖼️ Photos

- **📁 Photos folder** via the File System Access API; the app remembers the
  folder across sessions. Crop dialogs with live preview handle card thumbnails
  and album photos.
- Stable preview names derived from the photo signature
  (`name_thumb_<hash>.jpg`, `name_album_<hash>.jpg`), so re-cropping replaces a
  file instead of piling up copies.
- Duplicate detection by signature; photos can be shared between cards and album
  frames with reference counting.

### 💾 Data

- Everything is stored in browser `localStorage`, auto-saved after changes and
  synced across open tabs.
- **💾 Export project** writes the tree + album to a readable `.txt` file;
  **📥 Import project** shows a summary and asks *merge vs. replace* first.
- **🖼 Export image** — choose whole tree, visible area or a dragged rectangle,
  set the output long side and see exact dimensions. Tree exports as
  PNG / WebP / SVG; album as PNG / WebP, including a single collage.
- Undo history — 40 steps, `Ctrl+Z` / `Cmd+Z`. Above 16 000 px the app warns
  that very large images may be hard to open elsewhere.

### ❓ Help & ♿ Accessibility

- Built-in **❓ Help** covers people, connections, photos, albums, image export,
  backups, sharing and troubleshooting, with visual steps.
- Cards are keyboard-focusable (`role="button"`, `tabindex="0"`); `Tab` to
  focus, `Enter` or `Space` to open. Dialogs use `role="dialog"` +
  `aria-modal`; the photo viewer closes only with ✕ or `Escape`.

---

## 🚀 Quick start

1. Download `Family_Tree.html` — it is the whole app.
2. Open it in a modern desktop browser (Chrome, Edge or Opera recommended).
3. Click **📁 Photos folder** and pick your family photo folder (grant read &
   write access once).
4. Click **➕ Add person** to create a card, then **✎ Edit** to move cards and
   drag the ● handle to connect people.
5. Rename the default branches in **🏷 Branches**, and use **💾 Export project**
   regularly to keep a `.txt` backup.

---

## 🌐 Browser support

| Feature | Chrome | Edge | Opera | Firefox | Safari |
|---|:---:|:---:|:---:|:---:|:---:|
| Tree & Album (view + edit) | ✅ | ✅ | ✅ | ✅ | ✅ |
| **Photo folder** (File System Access API) | ✅ | ✅ | ✅ | ❌ | ❌ |
| Persistence (`localStorage`) | ✅ | ✅ | ✅ | ✅ | ✅ |
| Image export | ✅ | ✅ | ✅ | ✅ | ✅ |
| Text import / export | ✅ | ✅ | ✅ | ✅ | ✅ |

> ⚠️ **The photo folder requires the File System Access API** — **desktop
> Chromium only**. Firefox, Safari and mobile still get the tree and album, but
> the button is hidden; the API needs `https://` (e.g. GitHub Pages) or local file.

---

## 🛡️ Data & backup model

Data lives in two local places: **browser `localStorage`** (tree, cards, links,
branches, album structure — auto-saved after every change) and **your photo
folder** (originals plus app-generated thumbnails and cropped images; files are
only read from and written to this folder).

Use **💾 Export project** to download a `.txt` file with everything except the
photos; keep it safe. **📥 Import project** restores the tree, cards, links and
album after showing a summary. Re-select the same photo folder and images
reappear through their references. `Ctrl+Z` undoes up to 40 steps; if
`localStorage` is cleared, import the latest backup. Deleting a photo in the app
never deletes the original file.

> `localStorage` and folder permissions are tied to the site's origin. If the app
> moves to another domain (or from a local file to a hosted URL), users must
> re-import their `.txt` project and re-select the photo folder.

---

## 📁 Project structure
.
├── Family_Tree.html # the entire application (single file)
├── README.md # this file
├── LICENSE # MIT
├── images/ # screenshots for README
├── _test/ # zero-dependency headless test harness
└── Other/GitHub_Pages/ # publishing package (deploy guide, checklist)

text

The app is one HTML file; the rest is documentation and developer tooling.

---

## 🧪 Local development / test

`_test/` contains a zero-dependency Node harness (Node 18+; tested on Node 24).
It reads `Family_Tree.html`, injects a test runner, opens the copy in headless
Chrome or Edge and prints a PASS/FAIL table; `node _test/shot.mjs` takes optional
screenshots. It never modifies `Family_Tree.html`.

```bash
node _test/smoke.mjs
❤️ Support the project
The app header has three support buttons: Telegram, Lava.top and
Donate. Replace the placeholders below with the real destinations (the app
routes them through tinomakesdev.github.io/redirect.html):

💬 Telegram — https://timakesdev.github.io/redirect.html?dest=telegram&source=family_tree&utm_medium=app&utm_campaign=telegram&utm_content=button

🌋 Lava.top — https://timakesdev.github.io/redirect.html?dest=subscribe&source=family_tree&utm_medium=app&utm_campaign=subscribe&utm_content=button

❤️ Donate — https://timakesdev.github.io/redirect.html?dest=donate&source=family_tree&utm_medium=app&utm_campaign=donate&utm_content=button
