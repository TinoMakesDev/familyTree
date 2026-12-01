<img width="413" height="61" alt="image" src="https://github.com/user-attachments/assets/dcc0c35f-4763-4030-8676-f89ea0e4f7da" /># 🌳 Family Tree & Album Builder

A private, offline, single-file web app for building a family tree and polaroid-style photo albums — your data never leaves your computer.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Single file](https://img.shields.io/badge/single%20file-1%20HTML-brightgreen)]()
[![No dependencies](https://img.shields.io/badge/dependencies-none-brightgreen)]()
[![Offline](https://img.shields.io/badge/offline-100%25-brightgreen)]()

👉 **[🚀 Launch the App](https://tinomakesdev.github.io/familyTree/index.html)** 👈

![Family tree canvas](images/01-tree-canvas.png)

---

## Why this project

- **Privacy first** — no servers, no accounts, no tracking, no analytics.
- **Works offline** — runs straight from a local file.
- **One portable file** — a single `Family_Tree.html`; no installer, no build step. Export a readable `.txt` backup and import it on any machine.

## Features

### 🌳 Tree
- Infinite canvas, tested with 500+ cards. Drag & drop, zoom, pan.
- **Drag-to-connect** — grab the handle on a card and drop it on another to link spouses, parents or children.
- **Branches** — organize people by family line with their own name and color.
- Rich card content: names, dates, `Label: value` details, bold/italic text, and fact boxes.

### 📷 Album & Photos
- Polaroid-style collages on an infinite canvas.
- Drag photos, resize, rotate, and add captions automatically.
- **📁 Photos folder** via the File System Access API (Chrome, Edge, Opera). Originals are never renamed or overwritten; re-crop without losing the original.

### 💾 Data & Export
- Auto-saved in browser `localStorage`.
- **Export project** to a human-readable `.txt` file. **Import project** with a preview and merge/replace options.
- Export tree images as PNG, WebP, or SVG; albums as PNG or WebP.
- Undo history with `Ctrl+Z` (40 steps).

---

## 🚀 Quick start

1. Open **[Family_Tree.html](Family_Tree.html)**.
2. Click **📁 Photos folder** to select your local photos.
3. Click **➕ Add person** to create a card.
4. Click **✎ Edit** to move cards and connect people.

---

## 🌐 Browser support

| Feature | Chrome | Edge | Opera | Firefox | Safari |
|---|:---:|:---:|:---:|:---:|:---:|
| Tree & Album | ✅ | ✅ | ✅ | ✅ | ✅ |
| **Photo folder** (API) | ✅ | ✅ | ✅ | ❌ | ❌ |
| Local persistence | ✅ | ✅ | ✅ | ✅ | ✅ |
| Image export | ✅ | ✅ | ✅ | ✅ | ✅ |

> ⚠️ **The photo folder requires the File System Access API** — desktop Chromium only. Firefox and Safari can still use the tree and album, but the photo folder button is hidden.

---

## 🖼️ Gallery

<p align="center">
  <img src="images/02-drag-to-connect.png" alt="Drag to connect" width="49%">
  <img src="images/04-export-image-dialog.png" alt="Export dialog" width="49%">
</p>
<p align="center">
  <img src="images/05-share-backup.png" alt="Share and backup" width="49%">
  <img src="images/06-help-panel.png" alt="Help panel" width="49%">
</p>

---

## ❓ Frequently asked questions

**Is it really offline?**
Yes. It is a single HTML file. Data stays in your browser, photos stay in your folder. Nothing is uploaded.

**Do I need an account?**
No. Once downloaded, you can use it without an internet connection.

**What happens if I clear my browser data?**
`localStorage` is wiped, so keep regular `.txt` project backups. Use **Import project** to restore.

**How do I share my tree with relatives?**
Send three things: `Family_Tree.html`, the exported `.txt` project, and the photos folder. They open the HTML, import the `.txt`, and connect the folder.

**Can I export my tree as an image?**
Yes. Export the whole tree, visible area, or a dragged rectangle as PNG, WebP, or SVG.

**Does it work on a phone?**
The tree and album work, but the photo folder is desktop Chromium only.

---

## ❤️ Support the project

- 💬 [Telegram](https://timakesdev.github.io/redirect.html?dest=telegram&source=family_tree&utm_medium=app&utm_campaign=telegram&utm_content=button)
- 🌋 [Lava.top](https://timakesdev.github.io/redirect.html?dest=subscribe&source=family_tree&utm_medium=app&utm_campaign=subscribe&utm_content=button)
- ❤️ [Donate](https://timakesdev.github.io/redirect.html?dest=donate&source=family_tree&utm_medium=app&utm_campaign=donate&utm_content=button)

---

## 📄 License

MIT — free to use, modify and distribute. See [LICENSE](LICENSE).
