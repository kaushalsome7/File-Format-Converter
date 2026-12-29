# File Format Converter

A modern, privacy-first, **100% client-side** file format converter built with **HTML5**, **Tailwind CSS**, and **Vanilla JavaScript**. Convert **PNG**, **JPG/JPEG**, **WebP**, **PDF**, and **TXT/MD** files directly inside your browser — zero server uploads, zero storage, zero tracking.

Styled to match my [Personal About Page](https://kaushalsome7.github.io/Personal-About-Page/) and companion [Variable File Compressor](https://kaushalsome7.github.io/Variable-File-Compressor/) with a warm **creamy light mode**, **obsidian-espresso dark mode** toggle, **orange/amber** accent theme, and subtle ambient animations.

---

## Features

- **Clear 3-Step Workflow**
  1. **Step 1 · Choose Conversion Type** — Dedicated grouped buttons covering all 13 conversion routes (with **JPG / JPEG** explicitly labeled).
  2. **Step 2 · Drop Files** — Smart dropzone that dynamically updates its accepted file filter (`accept`) and prompt to match your chosen conversion.
  3. **Step 3 · Output Format** — Fine-tune PDF page size (**Auto Fit**, **A4**, **US Letter**), orientation (**Auto**, **Portrait**, **Landscape**), multi-image merge, or **JPEG/WebP quality slider**.
- **100% Local Processing** — Everything runs inside browser memory. Files never leave your device.
- **Multi-File & ZIP Export** — Merge multiple images into a single PDF, convert batches in one click, and download individually or all together as a `.zip`.
- **Transparent Background Safety** — Converting transparent PNG or WebP images to JPG/JPEG automatically fills a clean white background.
- **Responsive & Accessible** — Mobile-friendly layout, keyboard **Skip to content** link, clear focus outlines, theme toggle, and reduced-motion support.

---

## Supported Conversion Routes

| Category | Routes |
| --- | --- |
| **Images & Text → PDF** | `PNG → PDF`, `JPG / JPEG → PDF`, `WebP → PDF`, `TXT / MD → PDF` |
| **PNG ↔ JPG / JPEG** | `PNG → JPG / JPEG`, `JPG / JPEG → PNG` |
| **WebP Conversions** | `PNG → WebP`, `JPG / JPEG → WebP`, `WebP → PNG`, `WebP → JPG / JPEG` |
| **PDF → Images** | `PDF → PNG`, `PDF → JPG / JPEG`, `PDF → WebP` |

---

## Companion Tool

Need to shrink a converted PDF or image? Check out my client-side **[Variable File Compressor](https://kaushalsome7.github.io/Variable-File-Compressor/)** with a live 10%–90% slider for PDF, DOCX, PNG, and JPG/JPEG.

---

## Repository Structure

```text
File-Format-Converter/
├── index.html   # Rename converter.html to index.html for GitHub Pages
└── README.md    # Project documentation
```

---

## Getting Started

### Run Locally
No build step or package installation is required:

1. Clone this repository:
   ```bash
   git clone https://github.com/kaushalsome7/File-Format-Converter.git
   cd File-Format-Converter
   ```
2. Open `index.html` directly in any modern browser.

### Deploy on GitHub Pages
1. Push `index.html` and `README.md` to the `main` branch.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**.
4. Select `main` and `/ (root)`, then click **Save**.
5. Your live converter will be available at:
   `https://kaushalsome7.github.io/File-Format-Converter/`

---

## Tech Stack

- **UI & Layout:** HTML5, Tailwind CSS (CDN), Lucide Icons
- **Logic & Animations:** Vanilla JavaScript, HTML5 Canvas API
- **Client-Side Libraries:** `pdf.js` (3.11.174), `jsPDF` (2.5.1), `JSZip` (3.10.1)

---

## Author

**Kaushal Some** · Siliguri, Paschim Banga, India

- **About Page:** [kaushalsome7.github.io/Personal-About-Page](https://kaushalsome7.github.io/Personal-About-Page/)
- **File Compressor:** [kaushalsome7.github.io/Variable-File-Compressor](https://kaushalsome7.github.io/Variable-File-Compressor/)
- **GitHub:** [github.com/kaushalsome7](https://github.com/kaushalsome7)
- **LinkedIn:** [linkedin.com/in/kaushalsome](https://www.linkedin.com/in/kaushalsome)

---

## License

This project is open source and free to use for learning and personal projects.
