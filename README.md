# File Format Converter

A modern, privacy-first, **100% client-side** file format converter for **PNG**, **JPG/JPEG**, **WebP**, **PDF**, and **TXT/MD** files. Built as a self-contained web page using **HTML5**, **Tailwind CSS**, and **Vanilla JavaScript** — zero server uploads, zero storage, zero tracking.

Designed to complement my [Personal About Page](https://kaushalsome7.github.io/Personal-About-Page/) and companion [Variable File Compressor](https://kaushalsome7.github.io/Variable-File-Compressor/), it features a warm **creamy light mode**, an **obsidian-espresso dark mode** toggle, an **orange/amber** accent theme, and subtle ambient network animations.

**Live Demo:** https://kaushalsome7.github.io/File-Format-Converter/

## Features

- **Clear 3-Step Workflow:** Follow **Step 1 · Choose Conversion Type**, **Step 2 · Drop Files**, and **Step 3 · Output Format** to convert files quickly and accurately.
- **13 Explicit Conversion Routes:** Dedicated grouped selector covering PNG, **JPG / JPEG**, WebP, PDF, and TXT/MD, with dynamic dropzone labels and accepted file filtering.
- **100% Client-Side Processing:** Everything runs locally in browser memory using HTML5 Canvas, `pdf.js`, `jsPDF`, and `JSZip`. Files never leave your device.
- **Multi-File & PDF Merge Options:** Merge multiple images into a single PDF with **Auto Fit**, **A4**, or **US Letter** sizing, adjust orientation, tune **JPEG/WebP quality**, and download individually or as a single `.zip`.
- **Transparent Background Safety:** Automatically fills a clean white background when converting transparent PNG or WebP images to JPG/JPEG.
- **Responsive & Accessible:** Mobile-friendly layout, keyboard Skip to content link, visible focus outlines, `aria-expanded` state for the mobile menu, and `prefers-reduced-motion` support.
- **Dynamic Footer:** Copyright year updates automatically.

## Supported Conversion Routes

| Category | Routes |
| --- | --- |
| **Images & Text → PDF** | `PNG → PDF`, `JPG / JPEG → PDF`, `WebP → PDF`, `TXT / MD → PDF` |
| **PNG ↔ JPG / JPEG** | `PNG → JPG / JPEG`, `JPG / JPEG → PNG` |
| **WebP Conversions** | `PNG → WebP`, `JPG / JPEG → WebP`, `WebP → PNG`, `WebP → JPG / JPEG` |
| **PDF → Images** | `PDF → PNG`, `PDF → JPG / JPEG`, `PDF → WebP` |

## Getting Started

### Run Locally

No build step or package installation is required.

1. Clone the repository:

   ```bash
   git clone https://github.com/kaushalsome7/File-Format-Converter.git
   cd File-Format-Converter
   ```

2. Open `index.html` in any modern web browser.

## Deployment

This tool is hosted on **GitHub Pages**.

To deploy your own copy:

1. Push the website files to the `main` branch of your GitHub repository.
2. Go to **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**.
4. Select the `main` branch and `/ (root)` folder, then click **Save**.

Your site will be published at your GitHub Pages URL.

## Other Projects

- **Personal About Page:** [View Personal About Page](https://kaushalsome7.github.io/Personal-About-Page/)
- **Projects Portfolio:** [View Projects Portfolio](https://kaushalsome7.github.io/Projects-Portfolio/)
- **Variable File Compressor:** [View Variable File Compressor](https://kaushalsome7.github.io/Variable-File-Compressor/)

## Connect

- **GitHub:** [github.com/kaushalsome7](https://github.com/kaushalsome7)
- **LinkedIn:** [linkedin.com/in/kaushalsome](https://www.linkedin.com/in/kaushalsome)

## License

This project is open source and free to use for learning and inspiration.
