<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    
    <!-- SEO Meta Tags -->
    <title>Family Tree & Album Builder — Offline, Single-File Genealogy Tool</title>
    <meta name="description" content="Build a private family tree and photo album in one HTML file. No install, no account, no tracking. Data stays local, with .txt backups and PNG/WebP/SVG export.">
    
    <!-- Open Graph / Social -->
    <meta property="og:title" content="Family Tree & Album Builder — Private & Offline">
    <meta property="og:description" content="A single HTML file that builds your family tree and photo album entirely offline.">
    <meta property="og:image" content="https://tinomakesdev.github.io/familyTree/images/01-tree-canvas.png">
    <meta property="og:type" content="website">
    <meta property="og:url" content="https://tinomakesdev.github.io/familyTree/">

    <!-- JSON-LD Structured Data -->
    <script type="application/ld+json">
    {
      "@context": "https://schema.org",
      "@type": "FAQPage",
      "mainEntity": [
        {
          "@type": "Question",
          "name": "Is the Family Tree & Album Builder really offline?",
          "acceptedAnswer": {
            "@type": "Answer",
            "text": "Yes. It is a single HTML file that runs from your computer. Tree and album data stay in your browser's localStorage, photos stay in a folder you pick, and nothing is uploaded or tracked."
          }
        },
        {
          "@type": "Question",
          "name": "Do I need an account or an internet connection?",
          "acceptedAnswer": {
            "@type": "Answer",
            "text": "No account and no sign-in. Once the file is downloaded you can open and use it without an internet connection."
          }
        },
        {
          "@type": "Question",
          "name": "Does the photo folder work in every browser?",
          "acceptedAnswer": {
            "@type": "Answer",
            "text": "No. The optional photo folder uses the File System Access API, which works in desktop Chromium browsers (Chrome, Edge, Opera). Firefox, Safari and mobile browsers can build the tree and album but hide the folder button."
          }
        }
      ]
    }
    </script>

    <style>
        :root {
            --bg: #fcf9f2;
            --text: #2d2d2d;
            --text-light: #5a5a5a;
            --accent: #3b6b4a;
            --accent-light: #e8f2ec;
            --border: #e0dbd0;
            --card-bg: #ffffff;
        }
        * { box-sizing: border-box; margin: 0; padding: 0; }
        body {
            font-family: -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
            background-color: var(--bg);
            color: var(--text);
            line-height: 1.6;
            -webkit-font-smoothing: antialiased;
        }
        .container { max-width: 900px; margin: 0 auto; padding: 40px 20px; }
        header { text-align: center; margin-bottom: 40px; }
        h1 { font-size: 2.5rem; line-height: 1.2; margin-bottom: 20px; color: var(--accent); letter-spacing: -0.5px; }
        .subtitle { font-size: 1.2rem; color: var(--text-light); max-width: 700px; margin: 0 auto 30px auto; }
        .btn-primary {
            display: inline-block;
            background-color: var(--accent);
            color: white;
            padding: 14px 32px;
            border-radius: 8px;
            text-decoration: none;
            font-weight: 600;
            font-size: 1.1rem;
            transition: background-color 0.2s;
        }
        .btn-primary:hover { background-color: #2c5237; }
        .meta-tags { display: flex; gap: 10px; justify-content: center; margin-bottom: 20px; flex-wrap: wrap; font-weight: 500; }
        .hero-image { width: 100%; border-radius: 12px; box-shadow: 0 10px 30px rgba(0,0,0,0.08); margin-bottom: 40px; border: 1px solid var(--border); }
        h2 { font-size: 1.8rem; margin-top: 50px; margin-bottom: 20px; color: var(--accent); border-bottom: 1px solid var(--border); padding-bottom: 10px; }
        h3 { font-size: 1.3rem; margin-top: 30px; margin-bottom: 10px; }
        p { margin-bottom: 15px; }
        ul, ol { margin-bottom: 20px; padding-left: 24px; }
        li { margin-bottom: 8px; }
        .feature-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(280px, 1fr)); gap: 20px; margin-bottom: 30px; }
        .feature-card { background: var(--card-bg); padding: 24px; border-radius: 8px; border: 1px solid var(--border); }
        .feature-card h3 { margin-top: 0; font-size: 1.1rem; color: var(--text); }
        .feature-card p { font-size: 0.95rem; color: var(--text-light); margin-bottom: 0; }
        .screenshot-grid { display: grid; grid-template-columns: repeat(auto-fit, minmax(400px, 1fr)); gap: 20px; margin: 30px 0; }
        .screenshot-grid figure { margin: 0; }
        .screenshot-grid img { width: 100%; border-radius: 8px; border: 1px solid var(--border); box-shadow: 0 4px 12px rgba(0,0,0,0.05); }
        .screenshot-grid figcaption { font-size: 0.9rem; color: var(--text-light); margin-top: 8px; text-align: center; }
        table { width: 100%; border-collapse: collapse; margin: 30px 0; background: var(--card-bg); border-radius: 8px; overflow: hidden; border: 1px solid var(--border); }
        th, td { padding: 12px 16px; text-align: left; border-bottom: 1px solid var(--border); }
        th { background-color: var(--accent-light); font-weight: 600; color: var(--accent); }
        tr:last-child td { border-bottom: none; }
        .faq-item { background: var(--card-bg); border: 1px solid var(--border); border-radius: 8px; margin-bottom: 12px; padding: 20px; }
        .faq-item h3 { margin-top: 0; margin-bottom: 10px; font-size: 1.1rem; }
        .faq-item p { margin-bottom: 0; color: var(--text-light); font-size: 0.95rem; }
        .warning-box { background: #fff8e6; border-left: 4px solid #e6a817; padding: 16px; margin: 20px 0; border-radius: 0 8px 8px 0; font-size: 0.95rem; }
        footer { margin-top: 60px; padding-top: 20px; border-top: 1px solid var(--border); text-align: center; font-size: 0.9rem; color: var(--text-light); }
        footer a { color: var(--accent); text-decoration: none; }
        @media (max-width: 600px) { h1 { font-size: 2rem; } .screenshot-grid { grid-template-columns: 1fr; } .container { padding: 20px 16px; } }
    </style>
</head>
<body>

<div class="container">
    <header>
        <div class="meta-tags">
            <span>🌳 Offline</span> | <span>🔒 Private</span> | <span>📄 Single File</span>
        </div>
        <h1>Family Tree & Album Builder</h1>
        <p class="subtitle">A private, offline family tree builder in one HTML file. No install, no account, no tracking. Your data never leaves your computer.</p>
        <a href="Family_Tree.html" class="btn-primary">🚀 Launch the App</a>
    </header>

    <img src="images/01-tree-canvas.png" alt="Family tree canvas in the Family Tree & Album Builder showing connected cards with coloured branches and rounded relationship lines." class="hero-image">

    <h2>What is the Family Tree & Album Builder?</h2>
    <p>It is a private genealogy tool delivered as one self-contained <code>.html</code> file. You double-click it in a desktop browser and start working. People are cards on an infinite canvas, connections are drawn as smooth rounded lines, and a separate album area turns family photos into polaroid-style collages. Everything runs locally in the page — there is no server, no build step and no dependency to install.</p>
    
    <h2>What can I do with it?</h2>
    <div class="feature-grid">
        <div class="feature-card">
            <h3>🌳 Build an unlimited tree</h3>
            <p>The canvas expands in any direction and has been tested with more than 500 cards.</p>
        </div>
        <div class="feature-card">
            <h3>🔗 Connect by dragging</h3>
            <p>Grab the handle on a card, drop it on another. Valid targets glow green, then choose the relationship.</p>
        </div>
        <div class="feature-card">
            <h3>🏷 Organize by branch</h3>
            <p>Each family line gets its own name and colour, managed from one dialog.</p>
        </div>
        <div class="feature-card">
            <h3>📷 Create album collages</h3>
            <p>Add frames, drag photos between them, resize, rotate and caption them automatically from card names.</p>
        </div>
        <div class="feature-card">
            <h3>✂️ Crop photos later</h3>
            <p>Re-crop a card thumbnail or an album photo at any time without replacing the original file.</p>
        </div>
        <div class="feature-card">
            <h3>↩️ Undo mistakes</h3>
            <p>A 40-step history is available with <kbd>Ctrl+Z</kbd> (or <kbd>Cmd+Z</kbd> on Mac).</p>
        </div>
    </div>

    <h2>Is it really offline and private?</h2>
    <p>Yes. The app makes no network requests to store your data and includes no analytics or tracking. Your tree and album are written to <code>localStorage</code> in your own browser profile, auto-saved after each change. Photographs are physical files in a folder you select; the app reads them in place and never uploads them.</p>
    <div class="warning-box">
        <strong>The honest trade-off:</strong> "Offline and private" also means "your responsibility". Browser storage can be cleared by the browser or by you, so the <code>.txt</code> project export is the real safety net. Export it regularly and keep a copy somewhere else.
    </div>

    <h2>Gallery</h2>
    <div class="screenshot-grid">
        <figure>
            <img src="images/02-drag-to-connect.png" alt="Dragging a connection handle between two cards.">
            <figcaption>Drag the round handle onto another card to link spouses, parents or children.</figcaption>
        </figure>
        <figure>
            <img src="images/04-export-image-dialog.png" alt="Export tree image dialog.">
            <figcaption>Choose the area, format and size, then export as PNG, WebP or SVG.</figcaption>
        </figure>
    </div>

    <h2>Frequently asked questions</h2>
    <div class="faq-item">
        <h3>Is the Family Tree & Album Builder really offline?</h3>
        <p>Yes. It is a single HTML file that runs from your computer. Tree and album data stay in your browser's <code>localStorage</code>, photos stay in a folder you pick, and nothing is uploaded or tracked.</p>
    </div>
    <div class="faq-item">
        <h3>Do I need an account or an internet connection?</h3>
        <p>No account and no sign-in. Once the file is downloaded you can open and use it without an internet connection.</p>
    </div>
    <div class="faq-item">
        <h3>Does the photo folder work in every browser?</h3>
        <p>No. The optional photo folder uses the File System Access API, which works in desktop Chromium browsers (Chrome, Edge, Opera). Firefox, Safari and mobile browsers can build the tree and album but hide the folder button.</p>
    </div>

    <footer>
        <p><a href="https://github.com/tinomakesdev/familyTree" target="_blank">View on GitHub</a> &middot; MIT License &middot; Made for privacy.</p>
    </footer>
</div>

</body>
</html>
