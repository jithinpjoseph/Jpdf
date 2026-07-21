# jPDF

A fully offline, single-file web app for working with PDFs and images — no uploads, no servers, no internet required after the first load.

🔗 **Live demo:** [jithinpjoseph.github.io/jpdf](https://jithinpjoseph.github.io/jpdf)

---

## Features

### 📄 PDF → Image
- Convert any PDF page to JPEG, PNG, or WebP
- Choose render scale (1×, 2×, 3×) for higher quality
- Filter pages: all, odd, even, first, last
- Download individual pages or all at once

### 🖼️ Image → PDF
- Combine multiple images into a single PDF
- Reorder pages with arrows
- Control page size, orientation, fit, and margins

### ✍️ Add Signature
- Three signature types: Draw (canvas), Type (cursive font), Upload (PNG)
- Place signatures anywhere on any page
- Supports multi-page PDFs — each page keeps its own signatures
- Undo last placement
- Download signed document as PDF or PNG

### ⚡ Compress
- **PDF:** Three presets — Low / Medium / High quality
- **Images:** Quality slider, resize %, output format (JPEG / WebP / PNG)
- Shows original vs compressed size and % saved

---

## Tech

- **PDF.js 3.11.174** — PDF rendering (embedded inline)
- **jsPDF 4.2.1** — PDF generation (embedded inline)
- No frameworks, no build step, no dependencies
- Works fully offline after first load

---

## Local use

Just download `index.html` and open it in any modern browser. No server needed.

---

*Built by [AJDesigns](https://github.com/jithinpjoseph)*
