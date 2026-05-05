# PageRip — PDF to Image Converter

> Convert every page of any PDF into high-quality PNG images — right in your browser. No uploads, no server, no limits.

🔗 **Live Demo:** [https://debbrotokumark.github.io/PDF-to-Image/](https://debbrotokumark.github.io/PDF-to-Image/)

---

## Overview

**PageRip** is a fully client-side PDF-to-image converter built with vanilla HTML, CSS, and JavaScript. It uses [PDF.js](https://mozilla.github.io/pdf.js/) to render PDF pages directly in the browser and packages them into downloadable ZIP archives via [JSZip](https://stuk.github.io/jszip/) and [FileSaver.js](https://github.com/eligrey/FileSaver.js/). Because everything happens locally, your files never leave your device.

---

## Features

- **Drag & Drop or Browse** — Open any PDF by dragging it onto the drop zone or clicking to browse files.
- **Instant Page Preview** — Each PDF page is rendered as a live canvas preview with lazy loading for performance on large documents.
- **Thumbnail Sidebar** — Scrollable sidebar showing mini-previews of all pages with active-page highlighting and scroll sync.
- **Zoom Controls** — Zoom in/out from 25% to 300% with the `−` / `+` buttons in the toolbar.
- **Quality Slider** — Adjust render scale (1× to 3×) to control output image resolution and file size.
- **Per-Page Download** — Hover over any page and click the download button to save that single page as a PNG.
- **Copy to Clipboard** — Hover over any page and copy it directly to your clipboard as a PNG image.
- **Select & Batch Download** — Check individual pages or use "Select All" to batch-download a custom selection as a ZIP.
- **Download All Pages as ZIP** — Export every page of the PDF at once in a single ZIP file.
- **Batch ZIP (50/zip)** — For very large selections, automatically splits downloads into ZIPs of 50 pages each.
- **Cancel in Progress** — Cancel any ongoing ZIP export with a single click.
- **Dark / Light Mode** — Toggle between dark mode (default) and light mode using the 🌙/☀️ button.
- **Page Jump** — Type a page number in the toolbar input and press Enter to jump directly to that page.
- **No File Size or Page Limit** — Works with large, multi-hundred-page PDFs without any restrictions.
- **100% Client-Side** — No server, no uploads, no account required. Your PDF never leaves your browser.

---

## Tech Stack

| Technology | Purpose |
|---|---|
| HTML5 / CSS3 / Vanilla JS | Core structure, styling, and logic |
| [PDF.js v3.11.174](https://mozilla.github.io/pdf.js/) | PDF parsing and canvas rendering |
| [JSZip v3.10.1](https://stuk.github.io/jszip/) | In-browser ZIP file creation |
| [FileSaver.js v2.0.5](https://github.com/eligrey/FileSaver.js/) | Triggering file downloads |
| [Syne + DM Mono](https://fonts.google.com/) | Google Fonts for typography |

All dependencies are loaded from CDN — no npm, no build step.

---

## Getting Started

### Use Online

Just visit the live demo and open any PDF:

```
https://debbrotokumark.github.io/PDF-to-Image/
```

### Run Locally

1. Clone the repository:
   ```bash
   git clone https://github.com/debbrotokumark/PDF-to-Image.git
   cd PDF-to-Image
   ```

2. Open `index.html` in any modern browser:
   ```bash
   # Option A — directly
   open index.html

   # Option B — with a local server (recommended to avoid CORS issues)
   npx serve .
   # or
   python -m http.server 8080
   ```

3. That's it — no install, no build.

---

## Usage

1. **Open a PDF** — Drag and drop a PDF file onto the drop zone, or click it to browse and select a file.
2. **Browse pages** — Scroll through the rendered page cards in the main viewer. Use the thumbnail sidebar to jump to any page.
3. **Adjust quality** — Use the Quality slider in the toolbar to set the render resolution (higher = sharper, larger files).
4. **Adjust zoom** — Use `−` / `+` to change the preview zoom level.
5. **Download individual pages** — Hover over a page card and click **⬇ Download** to save it as a PNG.
6. **Select pages** — Check the checkbox on any page card (or use the sidebar checkboxes) to add pages to your selection.
7. **Download selection** — Click **⬇ Download Selected** in the toolbar or the bottom selection bar to export chosen pages as a ZIP.
8. **Download everything** — Click **⬇ All Pages ZIP** to export the full document at once.
9. **Clear & start over** — Click **✕ Clear** to reset and load a new PDF.

---

## Project Structure

```
PDF-to-Image/
├── index.html      # Entire application (HTML + CSS + JS in one file)
└── logo.png        # Favicon / app logo
```

The entire app is self-contained in a single `index.html` file with inline styles and scripts.

---

## Browser Compatibility

PageRip works in all modern browsers that support the Canvas API and ES2017+.

| Browser | Supported |
|---|---|
| Chrome / Edge | ✅ |
| Firefox | ✅ |
| Safari | ✅ |
| Mobile browsers | ✅ |

> **Note:** The "Copy to Clipboard" feature requires the Clipboard API, which is available in Chrome/Edge and Firefox but may have limitations in Safari or non-HTTPS environments.

---

## Contributing

Contributions, bug reports, and feature requests are welcome!

1. Fork the repository
2. Create your feature branch: `git checkout -b feature/your-feature`
3. Commit your changes: `git commit -m 'Add your feature'`
4. Push to the branch: `git push origin feature/your-feature`
5. Open a Pull Request

---

## License

This project is open source. See the [LICENSE](LICENSE) file for details.

---

## Author

Made by [debbrotokumark](https://github.com/debbrotokumark)

---

*No sign-up. No cloud. No nonsense. Just drop your PDF and get your images.*
